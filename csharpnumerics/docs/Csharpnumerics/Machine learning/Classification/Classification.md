---
sidebar_label: "🏷️ Classification"
---

All classifiers implement `IClassificationModel` and operate directly on `Matrix` and `Vector` primitives. Most can also return class probabilities and train with sample weights; see [Probabilities & sample weights](#-probabilities--sample-weights) and [Classification metrics](#-classification-metrics).

## 📊 Logistic Regression

Class: `Logistic`

| Hyperparameter | Values |
|---|---|
| `LearningRate` | Step size |
| `MaxIterations` | Convergence limit |
| `FitIntercept` | Include bias term |
| `RegularizationStrength` | L2 penalty |
| `Tolerance` | Convergence threshold | 


## 🌳 Decision Tree

Class: `DecisionTree`

| Hyperparameter | Values |
|---|---|
| `MaxDepth` | Maximum tree depth |
| `MinSamplesSplit` | Minimum samples to split |
| `MinSamplesLeaf` | Fewest rows a leaf may hold (default 1) |
| `MaxFeatures` | Features tried at each split, chosen at random; 0 (default) tries all |
| `Seed` | Seed for the feature choice when `MaxFeatures` is set |

Thresholds are searched over sorted values, O(n log n) per feature and node. Leaves keep their class distribution, which is what `PredictProbabilities` returns.


## 🌲 Random Forest

Class: `RandomForest`

| Hyperparameter | Values |
|---|---|
| `NumTrees` | Number of trees (default 50) |
| `MaxDepth` | Maximum tree depth (default 10) |
| `MinSamplesSplit` | Minimum samples to split |
| `MinSamplesLeaf` | Fewest rows a leaf may hold; larger values give smoother probabilities |
| `MaxFeatures` | Features tried at each split; 0 (default) tries all, √(features) is the usual choice |
| `Seed` | Seed for the bootstrap samples and feature choices (default 123); training is repeatable |

Trees are trained in parallel on weighted bootstrap samples. The probability of a class is the mean of the trees' leaf probabilities, and `Predict` returns the most probable class.



## 👥 K-Nearest Neighbors

Class: `KNearestNeighbors`

| Hyperparameter | Values |
|---|---|
| `K` | Number of neighbors |

## 🎲 Naive Bayes

Class: `NaiveBayes`

No tunable hyperparameters.

## ➡️ Support Vector Classifier (Linear)

Class: `LinearSVC`

| Hyperparameter | Values |
|---|---|
| `C` | Regularization strength |
| `LearningRate` | Step size |
| `Epochs` | Training iterations |

## 🎯 Support Vector Classifier (Kernel)

Class: `KernelSVC`

| Hyperparameter | Values |
|---|---|
| `C` | Regularization strength |
| `Kernel` | `RBF`, `Polynomial` |
| `LearningRate` | Step size |
| `Epochs` | Training iterations |
| `Gamma` | Kernel coefficient |
| `Degree` | Polynomial degree |

## 🧠 Multilayer Perceptron (Classifier)

Class: `MLPClassifier`

| Hyperparameter | Values |
|---|---|
| `HiddenLayers` | e.g. `64`, `64,32` |
| `LearningRate` | Step size |
| `Epochs` | Training iterations |
| `Activation` | `ReLU`, `Tanh`, `Sigmoid` |

## 🎯 Probabilities & sample weights

Classifiers that implement `IProbabilisticClassifier` return one probability per class:

```csharp
var forest = new RandomForest();
forest.SetHyperParameters(new() { ["NumTrees"] = 200, ["MaxFeatures"] = 4, ["MinSamplesLeaf"] = 3 });
forest.Fit(X, y, ClassWeights.Balanced(y));   // ISampleWeightedModel: rare classes weigh as much

Matrix p = forest.PredictProbabilities(Xtest);              // n × NumClasses, rows sum to 1
VectorN pPositive = ClassificationMetrics.ProbabilityOf(p); // column 1

// Through a pipeline (scaler etc. applied first)
pipeline.Fit(X, y, ClassWeights.Balanced(y));
Matrix pp = pipeline.PredictProbabilities(Xtest);
```

| Model | `IProbabilisticClassifier` | `ISampleWeightedModel` |
|---|---|---|
| `DecisionTree`, `RandomForest` | ✅ leaf class distribution | ✅ weighted Gini, weighted bootstrap |
| `Logistic` | ✅ sigmoid (binary) | ✅ weighted gradient |
| `MLPClassifier` | ✅ softmax | ✅ weighted loss |
| `CNN1DClassifier`, `LSTMClassifier`, `BiLSTMClassifier`, `TCNClassifier` | ✅ softmax | ❌ |

`ClassWeights.Balanced(y)` gives each row n / (classes × n_class), so every class carries the same total weight. A weight of 2 counts a row as if it appeared twice.

## 📏 Classification metrics

`CSharpNumerics.ML.Evaluation.ClassificationMetrics` scores binary classifiers (labels 0/1) from scores or probabilities, all with optional sample weights:

```csharp
using CSharpNumerics.ML.Evaluation;

RocCurve roc = ClassificationMetrics.Roc(yTest, pPositive);          // FPR, TPR, thresholds, Auc
PrecisionRecallCurve pr = ClassificationMetrics.PrecisionRecall(yTest, pPositive);
double ap = pr.AveragePrecision;
var (precision, threshold) = ClassificationMetrics.PrecisionAtRecall(yTest, pPositive, minRecall: 0.9);
double brier = ClassificationMetrics.BrierScore(yTest, pPositive);
double logLoss = ClassificationMetrics.LogLoss(yTest, pPositive);
CalibrationCurve cal = ClassificationMetrics.Calibration(yTest, pPositive, bins: 10);
```

| Metric | Meaning |
|---|---|
| `RocAuc` | Probability that a random positive scores above a random negative (ties count half) |
| `AveragePrecision` | Σ (Rₖ − Rₖ₋₁) Pₖ; area under the precision–recall curve without interpolation |
| `PrecisionAtRecall` | Best precision among thresholds that reach a given recall, and that threshold |
| `BrierScore` | Mean squared error of the probabilities (0 perfect, 0.25 for a constant 0.5) |
| `LogLoss` | Mean negative log-likelihood; probabilities clipped to [1e−15, 1 − 1e−15] |
| `Calibration` | Mean predicted probability against the observed share of positives, per bin |

To measure a model on data it has not seen, use the out-of-fold probabilities of a [grouped cross-validation](../Crossvalidation/Crossvalidation.md#-group-k-fold).
