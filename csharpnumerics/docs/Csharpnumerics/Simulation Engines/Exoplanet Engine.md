---
sidebar_label: "🛰️ Exoplanet Engine"
sidebar_position: 6
---

An analysis engine for exoplanet transit detection and ML-assisted classification. Combines transit physics, time-series analysis, feature extraction, and sequence model classification into a single pipeline - from raw light curve to transit prediction.

**Namespace:** `CSharpNumerics.Engines.Exoplanet`

---

## 🔄 Pipeline Overview

```text
LightCurve  ->  Preprocess  ->  BLS Period Search  ->  Transit Fit  ->  Validate  ->  Feature Extract  ->  ML Classify
```

The engine builds on existing library capabilities:

| Step | Uses |
|------|------|
| Preprocessing | `TimeSeriesDetrending`, `LightCurveSanitizer` |
| Period search | `BoxFittingLeastSquares`, `LombScarglePeriodogram` |
| Transit model | `Physics.Astro.TransitModel`, `LimbDarkening`, `TransitGeometry` |
| Fitting | `NonlinearLeastSquaresFitter`, `GoodnessOfFit` |
| Feature extraction | `TransitFeatureExtractor`, `WindowedFeatureExtractor`, `VettingFeatureExtractor`, `TransitViewBuilder` |
| Candidate vetting | `CandidateVetter` (`RandomForest`, `StratifiedGroupKFoldCrossValidator`, `ClassificationMetrics`) |
| ML classification | `CNN1DClassifier`, `LSTMClassifier`, `BiLSTMClassifier` via `SupervisedExperiment` |
| Statistics | `SigmaClipping`, `SlidingWindowStatistics`, `FalseAlarmProbability` |
| Engine infra | `ISimulationEngine`, `EventBus` from `Engines.Common` |

---

## 📦 Data Model

Light curves use a format compatible with Kepler/TESS FITS columns:

```csharp
using CSharpNumerics.Engines.Exoplanet.Data;

// Create from arrays
var lc = new LightCurve(time, flux, fluxError, qualityFlags,
    new LightCurveMetadata
    {
        TargetId = "TIC-12345678",
        Mission = "TESS",
        TimeOffset = 2457000.0,
        Cadence = CadenceType.Short
    });

// Or from a TimeSeries
var lc2 = LightCurve.FromTimeSeries(ts, "TIME", "PDCSAP_FLUX", "PDCSAP_FLUX_ERR");

// Sanitize
var clean = LightCurveSanitizer.RemoveBadQuality(lc, qualityMask: 0);
clean = LightCurveSanitizer.RemoveOutliers(clean, sigmaThreshold: 5.0);
clean = LightCurveSanitizer.NormalizeFlux(clean);
```

## 🔎 Classical Detection

Detect transit candidates without ML - uses BLS period search, transit model fitting, and validation:

```csharp
using CSharpNumerics.Engines.Exoplanet.Pipeline;

var config = new TransitDetectionConfig
{
    MinPeriodDays = 0.5,
    MaxPeriodDays = 100.0,
    SnrThreshold = 7.0,
    MinTransitDepthPpm = 100,
    MaxPlanets = 3,
    DetrendingMethod = DetrendingMethod.MedianFilter,
    PeriodSearchMethod = PeriodSearchMethod.BLS
};

TransitCandidate[] candidates = TransitDetectionPipeline.Detect(lc, config);

foreach (var c in candidates)
{
    Console.WriteLine($"Period: {c.Parameters.Period:F4} d");
    Console.WriteLine($"Depth:  {c.Parameters.Depth * 1e6:F0} ppm");
    Console.WriteLine($"Score:  {c.Score:F3}");
}
```

## 🧬 Feature Extraction

Extract transit-specific features for ML classification:

```csharp
using CSharpNumerics.Engines.Exoplanet.Features;

// Per-candidate features
TransitFeatureSet features = TransitFeatureExtractor.Extract(candidate, lc);
double blsSnr = features["SnrBls"];
double vShape = features["VShapeMetric"];

// Windowed training data (phase-folded + feature columns)
var (X, y) = WindowedFeatureExtractor.CreateTrainingData(
    curves, candidates, labels, windowSize: 50);
```

Features extracted: `Depth`, `Duration`, `Period`, `SnrBls`, `OddEvenRatio`, `VShapeMetric`, `SecondaryDepth`, `ScatterInTransit`, `ScatterOutTransit`, `LimbDarkeningU1`, `LimbDarkeningU2`, `IngressEgressRatio`.

## 🔭 Phase-Folded Views

Build the views a vetting model looks at, from a detected candidate or a known ephemeris (period, epoch and duration in days, epoch in the light curve's time system):

```csharp
using CSharpNumerics.Engines.Exoplanet.Features;

var candidate = TransitCandidate.FromEphemeris(period: 3.85, epoch: 1325.73, duration: 0.11, depth: 0.0021);
TransitViews views = TransitViewBuilder.Build(lc, candidate);

double[] global = views.Global;       // whole orbit, 201 bins, transit in the middle bin
double[] local = views.Local;         // ±2 durations around the transit, 61 bins
double[] odd = views.LocalOdd;        // odd-numbered transits only
double[] even = views.LocalEven;      // even-numbered transits only
double[] secondary = views.Secondary; // half an orbit later, where a secondary eclipse would be
```

Each bin is the median flux of its points; empty bins are interpolated. All views share one normalisation: out-of-transit is 0 and the bottom of the local view is −1, so an odd/even difference or a secondary eclipse keeps its size relative to the transit. `views.DepthScale` is the flux drop that was divided out. Bin counts and the local window width are set with `TransitViewConfig`.

## 🧾 Vetting Features

Scalar features for a vetting model, in a fixed, versioned order:

```csharp
TransitFeatureSet f = VettingFeatureExtractor.Extract(lc, candidate.Parameters, star); // star may be null
double[] x = VettingFeatures.ToVector(f);     // VettingFeatures.Names order, missing values filled
int schema = VettingFeatures.SchemaVersion;   // 2; store with the model, compare when loading
```

| Feature | Meaning |
|---|---|
| `LogPeriod`, `LogDurationHours`, `LogDepthPpm` | Size of the signal |
| `Snr` | depth / σ × √N(in-transit points), σ from the MAD out of transit |
| `TransitCount`, `MaxSingleTransitFraction` | How many transits have data, and how much of the SNR² the strongest one carries (near 1 = one glitch) |
| `OddEvenSigma` | Significance of an odd/even depth difference (binary at twice the period) |
| `SecondaryDepthRatio`, `SecondarySigma` | Dip half an orbit later, relative to the transit and in σ |
| `ShapeRatio` | Outer-half depth / inner-half depth: ~1 flat-bottomed, ~1/3 V-shaped |
| `DurationRatio`, `LogPlanetRadiusEarth` | Duration vs. a central transit around this star, and planet radius (need stellar mass or log g, and radius) |
| `StellarTeff`, `StellarLogg`, `HasStellarParameters` | Host star |
| `DepthChi2` | Reduced χ² of the individual transit depths: about 1 when every transit has the same depth, far above 1 for unrelated dips (schema 2) |
| `PartialTransitFraction` | Share of transits with under half their points, cut by a gap or the edge of the data (schema 2) |
| `GapEdgeFraction` | Share of transits within max(duration, 0.5 d) of a gap or the ends of the data, where instrument ramps are common (schema 2) |
| `LocalNoiseRatio` | Scatter near the transits divided by the scatter everywhere; above 1 when the transits sit in noisier stretches (schema 2) |

Schema 1 (Engines 1.2) had the first 15 features; schema 2 (Engines 1.3) adds the last four, aimed at instrument effects and stellar activity.

## 📉 Time-Window Detrending

Detrend with a window in days, split at data gaps, optionally masking known transits:

```csharp
bool[] mask = TransitMask.Create(lc.Time, new[] { candidate.Parameters }); // ±1 duration
LightCurve flat = TimeWindowDetrender.Detrend(lc, windowDays: 0.75, DetrendingMethod.Biweight, mask);
```

`DetrendingMethod.Biweight` is Tukey's biweight location as in wotan (Hippke et al. 2019). In `TransitDetectionConfig`, `DetrendingMethod.Biweight` or a positive `DetrendingWindowDays` switches `LightCurvePreprocessor` to the time window.

## 💉 Injection & Synthetic Negatives

Training and test signals on real light curves:

```csharp
using CSharpNumerics.Engines.Exoplanet.Simulation;

// Limb-darkened planet transit (Mandel & Agol); orbit size from the star or from Duration.
var planet = new TransitParameters(period: 5.2, epoch: 1330.1, depth: 0, duration: 0,
    radiusRatio: 0.03, impactParameter: 0.3, ingressDuration: 0);
LightCurve withPlanet = TransitInjector.Inject(lc, planet, star);
double duration = TransitInjector.Duration(5.2, 0.03, 0.3, star);

// Signals that are not planets
LightCurve inverted = SyntheticNegatives.Invert(lc);            // dips become bumps and vice versa
LightCurve scrambled = SyntheticNegatives.Scramble(lc, 1.0, 7); // 1-day chunks in random order
LightCurve binary = SyntheticNegatives.InjectEclipsingBinary(lc, period: 2.4, epoch: 1330.5,
    duration: 0.15, primaryDepth: 0.02, secondaryDepth: 0.006, oddDepthRatio: 0.7);
```

## ✅ Candidate Vetting

`CandidateVetter` scores a candidate: the probability that it is a planet rather than an eclipsing binary, stellar activity or an instrument effect. It is a random forest (CSharpNumerics `RandomForest`, see [Classification](../Machine%20learning/Classification/Classification.md)) on the `VettingFeatures`, with Platt calibration.

```csharp
using CSharpNumerics.Engines.Exoplanet.Vetting;

// One example per labelled signal; Group = the star, so a star never sits on both sides of a split.
var examples = new List<VettingExample>
{
    new("TOI-1031.01", group: 304021498, label: 0, features),            // a false positive
    new("TIC 304021498 injected", 304021498, 1, injected, synthetic: true),
    // ...
};

// Grouped, stratified 5-fold CV; metrics on the real (non-synthetic) examples only.
VetterEvaluation eval = CandidateVetter.CrossValidate(examples, new VetterConfig(), folds: 5);
Console.WriteLine($"AUC {eval.RocAuc:F3}, AP {eval.AveragePrecision:F3}, Brier {eval.BrierScore:F3}");

CandidateVetter vetter = CandidateVetter.Train(examples, new VetterConfig(), name: "vetter-2026-11");
File.WriteAllBytes("vetter.bin", vetter.Serialize());

// Later: score a candidate on a detrended light curve
var loaded = CandidateVetter.Deserialize(File.ReadAllBytes("vetter.bin"));
VettingScore score = loaded.Score(detrended, candidate.Parameters, star);   // score.Probability
```

| `VetterConfig` | Default | |
|---|---|---|
| `NumTrees` | 300 | |
| `MaxDepth` | 12 | |
| `MinSamplesLeaf` | 5 | Smoother probabilities than fully grown trees |
| `MaxFeatures` | 0 | Features per split; 0 = √(feature count) |
| `Seed` | 1 | Training is repeatable |
| `BalanceClasses` | true | Planets and non-planets get the same total weight (on top of `VettingExample.Weight`) |
| `Calibrate` | true | Fit Platt scaling so a score reads as a probability |
| `CalibrationFolds` | 5 | Folds (grouped by star) of the cross-validation the calibration is fitted on |

**Calibration.** A random forest's probabilities are squeezed towards the middle. With `Calibrate`, `Train` cross-validates the forest over the stars and fits `PlattScaling` — σ(`Slope` · logit(p) + `Intercept`), with Platt's smoothed targets — to the out-of-fold probabilities of the real examples, so that of the candidates given 0.8, about 80 % are planets. `CrossValidate` calibrates each fold's model on its own training stars, so the reported metrics are of calibrated models. Training takes about `CalibrationFolds` + 1 times as long. `vetter.Calibration` holds the fitted slope and intercept, or null.

`VetterEvaluation` holds the out-of-fold probability of every example, its fold, and on the evaluated examples: ROC-AUC, average precision, precision and threshold at 90 % recall, accuracy, Brier score, log loss and a 10-bin calibration curve.

**Saved models.** `Serialize` stores the settings, the calibration and the training examples (features as 32-bit floats), not the trees: `Deserialize` trains the forest again, which takes a few seconds for 10,000 examples and gives the same model because training is seeded and deterministic. A fingerprint of the model's output is saved too, and loading fails with `InvalidDataException` if the retrained model differs (for example after a CSharpNumerics change), so a model never changes silently. `Score` also refuses a model trained on another `VettingFeatures.SchemaVersion`. Models saved by Engines 1.3.0-preview.1 still load, uncalibrated.

**In use:** the planet score in [Exoplanet Hunter's Transit Lab](https://exoplanethunter.com) comes from a `CandidateVetter` trained on about 2,300 TESS objects of interest that astronomers have confirmed or ruled out (ROC-AUC 0.915, Brier score 0.111 under grouped cross-validation).

## 🤖 ML Training & Inference

Train a sequence classifier (CNN1D / LSTM / BiLSTM) on labeled transit data:

```csharp
using CSharpNumerics.Engines.Exoplanet.Pipeline;
using CSharpNumerics.ML.Experiment;

var trainerConfig = new TrainerConfig
{
    WindowSize = 50,
    CandidateModels = new[] { TransitModelType.CNN1D, TransitModelType.LSTM },
    Epochs = 150,
    LearningRate = 0.02,
    Filters = 8,
    KernelSize = 5,
    HiddenUnits = 8,
    Cv = CrossValidatorConfig.KFold(folds: 3)
};

// Train with grid search + cross-validation
TrainedTransitModel model = TransitClassifierTrainer.Train(
    curves, labels, trainerConfig, detectionConfig);

Console.WriteLine($"Best model: {model.ModelName}");
Console.WriteLine($"Accuracy:   {model.Metrics.Accuracy:P1}");
Console.WriteLine($"F1 Score:   {model.Metrics.F1Score:F3}");

// Serialize for deployment
byte[] bytes = ModelSerializer.Serialize(model);
ModelSerializer.SaveToFile(model, "transit_model.bin");

// Load and predict
var restored = ModelSerializer.LoadFromFile("transit_model.bin", model);
TransitPrediction[] predictions = restored.Predict(newLightCurve);
```

## ⚙️ Engine Integration

`ExoplanetEngine` implements `ISimulationEngine` for batch processing with event-driven notifications:

```csharp
using CSharpNumerics.Engines.Exoplanet;

var engineConfig = new ExoplanetEngineConfig
{
    Detection = new TransitDetectionConfig
    {
        MinPeriodDays = 0.5,
        MaxPeriodDays = 50.0,
        SnrThreshold = 7.0
    }
};

var engine = new ExoplanetEngine(engineConfig);

// Subscribe to detection events
engine.Bus.Subscribe<TransitDetectedEvent>(evt =>
{
    Console.WriteLine($"[t={evt.Timestamp:F1}s] Transit found: " +
        $"P={evt.Candidate.Parameters.Period:F3} d, " +
        $"depth={evt.Candidate.Parameters.Depth * 1e6:F0} ppm");
});

// Classical detection (no ML)
engine.Init();

// Or with a pre-trained model for ML-assisted classification:
// engine.Init(trainedModel);

// Process light curves
engine.Enqueue(lightCurve1);
engine.Enqueue(lightCurve2);
engine.Step(dt: 1.0);

Console.WriteLine($"Processed: {engine.ProcessedCount}");
Console.WriteLine($"Detections: {engine.Detections.Count}");
```