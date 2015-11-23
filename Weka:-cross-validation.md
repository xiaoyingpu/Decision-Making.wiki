Using:

- `rawOut_1438360869083.csv`
- `dumped_model_1439139928037.arff`
- Weka GUI


## 10-fold cross validation

weka output:

```
=== Run information ===

Scheme:weka.classifiers.functions.SMO -C 1.0 -L 0.001 -P 1.0E-12 -N 0 -V -1 -W 1 -K "weka.classifiers.functions.supportVector.PolyKernel -C 250007 -E 1.0"
Relation:     train
Instances:    20
Attributes:   7
              State
              Attribute0
              Attribute1
              Attribute2
              Attribute3
              Attribute4
              Attribute5
Test mode:10-fold cross-validation

=== Classifier model (full training set) ===

SMO

Kernel used:
  Linear Kernel: K(x,y) = <x,y>

Classifier for classes: LOW_WORKLOAD, HIGH_WORKLOAD

BinarySMO

Machine linear: showing attribute weights, not support vectors.

        -1.2208 * (normalized) Attribute0
 +      -0.2664 * (normalized) Attribute1
 +       1.2752 * (normalized) Attribute2
 +       1.1694 * (normalized) Attribute3
 +      -0.5672 * (normalized) Attribute4
 +      -0.5261 * (normalized) Attribute5
 -       0.0148

Time taken to build model: 0.05 seconds

=== Stratified cross-validation ===
=== Summary ===

Correctly Classified Instances          15               75      %
Incorrectly Classified Instances         5               25      %
Kappa statistic                          0.5
Mean absolute error                      0.25
Root mean squared error                  0.5
Relative absolute error                 50      %
Root relative squared error            100      %
Total Number of Instances               20

=== Detailed Accuracy By Class ===

               TP Rate   FP Rate   Precision   Recall  F-Measure   ROC Area  Class
                 0.6       0.1        0.857     0.6       0.706      0.75     LOW_WORKLOAD
                 0.9       0.4        0.692     0.9       0.783      0.75     HIGH_WORKLOAD
Weighted Avg.    0.75      0.25       0.775     0.75      0.744      0.75

=== Confusion Matrix ===

 a b   <-- classified as
 6 4 | a = LOW_WORKLOAD
 1 9 | b = HIGH_WORKLOAD
```