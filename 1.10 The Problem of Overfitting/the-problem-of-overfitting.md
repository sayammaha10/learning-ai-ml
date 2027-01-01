# The Problem of Overfitting

Learning algorithms such as linear regression and logistic regression can sometimes fit the training data too closely or too poorly. These two failure modes are called **overfitting** and **underfitting**. One common technique for addressing overfitting is **regularization**.

## 1. Underfitting (High Bias)

Consider predicting housing prices with linear regression across five training examples, where the input feature $x$ is the size of a house and the target value $y$ is the price. As the size of the house increases, housing prices appear to flatten out.

If a straight line is fit to this data, it fails to capture the curved trend. This situation is called **underfitting**, meaning the algorithm does not fit the training data well. Another term for it is **high bias**.

In machine learning, the term "bias" has two meanings. Checking algorithms for unfair bias based on characteristics such as gender or ethnicity is critical, but in the technical sense used here, high bias means the algorithm has a strong preconception about the form of the solution (for example, that housing prices must be a strictly linear function of size) and is unable to capture a clear pattern present in the training data.

<img src="images/the-problem-of-overfitting/underfitting-linear.png" alt="Underfitting: a straight line that fails to capture a curved trend in housing prices" width="500">

## 2. A Well-Fitting Model (Generalization)

Fitting a quadratic function using features $x$ and $x^2$ (with parameters $w_1$ and $w_2$) produces a curve that follows the data much more closely without becoming excessively complex.

Even if it does not pass through every training example, this model is likely to make accurate predictions on a new house not in the original set of five training examples. The ability of a model to make good predictions on brand new examples it has never seen before is called **generalization**. A model that is neither underfitting nor overfitting is often described as **just right**.

<img src="images/the-problem-of-overfitting/just-right-quadratic.png" alt="A quadratic model that fits the housing price data reasonably well" width="500">

## 3. Overfitting (High Variance)

If a fourth-order polynomial is used (with features $x$, $x^2$, $x^3$, and $x^4$), the model can fit a curve that passes through all five training examples exactly. In that case, the cost function becomes equal to $0$ because the error on every training example is $0$.

However, the resulting curve is highly oscillatory and unrealistic. For some house sizes, it may even predict a lower price than for smaller houses. This situation is called **overfitting**, and another term for it is **high variance**.

High variance means the algorithm tries very hard to fit every single training example, making it extremely sensitive to small changes in the data. If one house price were slightly higher or lower, the fitted function could change dramatically, leading to highly variable predictions and poor generalization to new examples.

<img src="images/the-problem-of-overfitting/overfitting-high-order.png" alt="Overfitting: a fourth-order polynomial that passes through every training example with a wiggly curve" width="500">

## 4. Overfitting in Classification

The same phenomena appear in classification. Consider a logistic regression model with two features, $x_1$ (tumor size) and $x_2$ (patient age), classifying tumors as malignant or benign, where $g$ is the sigmoid function applied to $z$ and the decision boundary lies where $z = 0$:

- **Underfitting (High Bias):** A simple linear model produces a straight-line decision boundary ($z = 0$) that does not fit the data very well.
- **Just Right:** Adding quadratic terms to $z$ produces a curved decision boundary resembling an ellipse or part of an ellipse. Although a few training examples may be misclassified, the model fits the overall pattern well and is likely to generalize to new patients.
- **Overfitting (High Variance):** Using many high-order polynomial features allows the model to twist into an overly complex decision boundary that fits the training examples perfectly, but is unlikely to generalize well to new examples.

<img src="images/the-problem-of-overfitting/overfitting-classification.png" alt="Underfitting, just right, and overfitting decision boundaries in classification" width="500">

## 5. Goal of Learning

The goal of machine learning is to find a model that is neither underfitting nor overfitting, meaning a model that has neither high bias nor high variance and generalizes well to new data (the "just right" middle ground, similar to Goldilocks choosing porridge that is neither too cold nor too hot).

## 6. Key Takeaways

- **Underfitting (high bias)** occurs when a model has too few features or too strong a preconception to capture the pattern in the training data.
- **Overfitting (high variance)** occurs when a model has too many features and fits the training data too closely, causing poor generalization and high sensitivity to small changes in the data.
- **Generalization** is the ability to make accurate predictions on unseen examples.
- The same concepts of underfitting, a just-right fit, and overfitting apply to both regression and classification.
