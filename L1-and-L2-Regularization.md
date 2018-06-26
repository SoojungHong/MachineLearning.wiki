### Regularization 

Regularization basically adds the penalty as model complexity increases. Regularization parameter (lambda) penalizes all the parameters except intercept so that model generalizes the data and won’t overfit.

J(theta) is cost function
![](https://cdn-images-1.medium.com/max/800/1*-kA1uR2nBKf_1rsrKLFfkQ.png)

In above function shows, as the complexity is increasing, regularization will add the penalty for higher terms. This will decrease the importance given to higher terms and will bring the model towards less complex equation.

### L1 regularization technique is called Lasso Regression
![](https://cdn-images-1.medium.com/max/600/1*4MlW1d3xszVAGuXiJ1U6Fg.png)

“absolute value of magnitude” of coefficient as penalty term to the loss function.

### L2 regularization technique is called Ridge Regression
![](https://cdn-images-1.medium.com/max/600/1*jgWOhDiGjVp-NCSPa5abmg.png)

### Key difference

The key difference between these techniques is that Lasso shrinks the less important feature’s coefficient to zero thus, removing some feature altogether. So, this works well for feature selection in case we have a huge number of features.
Ridge regression adds “squared magnitude” of coefficient as penalty term to the loss function.

