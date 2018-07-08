### Measuring Accuracy using Cross-Validation

A good way to evaluate a model is to use cross-validation. use the cross_val_score() function to evaluate your SGDClassifier model using K-fold cross-validation, with three folds. Remember that K-fold cross-validation means splitting the training set into K-folds (in this case, three), then making predictions and evaluating them on each fold using a model trained on the remaining folds

However, accuracy is generally not the preferred performance measure for classifiers, especially when you are dealing with skewed datasets (i.e., when some classes are much more frequent than others).


### Confusion Matrix 

The confusion matrix gives you a lot of information, but sometimes you may prefer a more concise metric. An interesting one to look at is the accuracy of the positive predictions; this is called the precision of the classifier. 

**Precision**

![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/eq_8.png) 

**Recall**

precision is typically used along with another metric named recall, also called sensitivity or true positive rate (TPR): this is the ratio of positive instances that are correctly detected by the classifier.

![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/eq_9.png)

### F1 score (Harmonic Mean) 

It is often convenient to combine precision and recall into a single metric called the F1 score, in particular if you need a simple way to compare two classifiers. The F1 score is the harmonic mean of precision and recall (Equation 3-3). Whereas the regular mean treats all values equally, the harmonic mean gives much more weight to low values. As a result, the classifier will only get a high F1 score if both recall and precision are high.

![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/eq_10.png)



### Precision Recall Curve (Precision Recall trade-off) 

Precision and recall versus the decision threshold
![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_0304.png)

 you can simply select the threshold value that gives you the best precision/recall tradeoff for your task. Another way to select a good precision/recall tradeoff is to plot precision directly against recall, as shown in 
![](https://www.safaribooksonline.com/library/view/hands-on-machine-learning/9781491962282/assets/mlst_0305.png)