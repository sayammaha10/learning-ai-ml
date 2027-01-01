# Addressing Overfitting

When a model has high variance (overfits the training data), several techniques can be used to reduce the problem and improve generalization.

## 1. Collect More Training Data

The most effective way to address overfitting is often to obtain a larger training set.

With more training examples (such as additional house sizes and prices), even a model that uses many features (for example, a high-order polynomial) fits a smoother, less wiggly function. The additional data constrains the model and improves its ability to generalize.

Collecting more data is not always possible. For example, only a limited number of houses may have been sold in a particular location. When additional data cannot be obtained, other approaches must be considered.

<img src="images/addressing-overfitting/more-training-data.png" alt="A high-order polynomial model fitting a smoother curve when more training data is added" width="500">

## 2. Use Fewer Features (Feature Selection)

Another approach is to reduce the number of features used by the model.

In a polynomial model with features such as $x, x^2, x^3, x^4$, reducing the number of polynomial features can help curb overfitting. More generally, when a model has many features relative to the number of training examples, it can easily overfit.

**Example**  
Suppose a housing-price model includes $100$ features, ranging from size, number of bedrooms, number of floors, and age of the house to the average income of the neighborhood and the distance to the nearest coffee shop. Instead of using all $100$ features, one can select a smaller subset of the most relevant ones (such as size, number of bedrooms, and age of the house).

This process is called **feature selection**. It can be performed using intuition and domain knowledge, or with automated algorithms that select an appropriate subset of features.

A disadvantage of feature selection is that discarding features also discards information about the examples. If all $100$ features are genuinely useful for predicting housing prices, throwing some of them away may hurt performance.

<img src="images/addressing-overfitting/feature-selection.png" alt="Feature selection reducing a large set of house attributes to a smaller subset of the most relevant features" width="500">

## 3. Regularization

Regularization provides a gentler alternative to discarding features outright.

In an overfit polynomial model (using features such as $x, x^2, x^3, \dots$), the parameter values are often relatively large. Eliminating a feature such as $x^4$ is equivalent to setting its parameter to $0$. Regularization instead encourages the learning algorithm to shrink the values of the parameters ($w_1, w_2, w_3, w_4, \dots$) without forcing them all the way to $0$.

By keeping parameter values small, regularization lets the model retain all of its features while preventing any individual feature from having an overly large effect. This typically yields a smoother function that fits the training data better and reduces overfitting.

By convention, regularization is applied to the parameters $w_1, w_2, \dots, w_n$. Whether or not the bias parameter $b$ is also regularized makes very little difference in practice; it is common to leave $b$ unregularized.

<img src="images/addressing-overfitting/regularization-shrinkage.png" alt="Regularization keeping all polynomial features while shrinking parameters to produce a smoother curve" width="500">

## 4. Summary of Approaches

Three main ways to address overfitting are:

1. Collect more training data (when available).
2. Select and use only a smaller subset of the most relevant features (feature selection).
3. Reduce the size of the parameters using regularization while keeping all features.

Regularization is a widely used technique for training learning algorithms, including linear regression, logistic regression, and neural networks.

## 5. Key Takeaways

- Collecting more training data is often the number one tool for reducing overfitting.
- Feature selection reduces overfitting by keeping a subset of relevant features, but it discards information from the removed features.
- Regularization keeps all features while encouraging parameters $w_1, w_2, \dots, w_n$ to stay small, preventing overly large effects that cause overfitting.
- Regularizing the bias parameter $b$ makes little practical difference and is commonly omitted.
