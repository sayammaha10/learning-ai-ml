# Learning AI/ML

This repository documents my learning journey in Artificial Intelligence (AI) and Machine Learning (ML). It serves as a record of the concepts I study, the code I write, and the practical exercises I complete as I develop my understanding of AI/ML.

## Table of Contents

<details open>
<summary><strong>1. Supervised Machine Learning: Regression and Classification</strong></summary>
<br>

**Resource:** [Machine Learning Specialization - DeepLearning.AI](https://deeplearning.ai)

| Section | Title                                        | Link                                                                          |
| :------ | :------------------------------------------- | :---------------------------------------------------------------------------- |
| 1.1     | Overview of Machine Learning                 | [Notes & Labs](./1.1%20Overview%20of%20Machine%20Learning/)                   |
| 1.2     | Supervised vs. Unsupervised Machine Learning | [Notes & Labs](./1.2%20Supervised%20vs.%20Unsupervised%20Machine%20Learning/) |
| 1.3     | Regression Model                             | [Notes & Labs](./1.3%20Regression%20Model/)                                   |
| 1.4     | Train the Model with Gradient Descent        | [Notes & Labs](./1.4%20Train%20the%20Model%20with%20Gradient%20Descent/)      |
| 1.5     | Multiple Linear Regression                   | [Notes & Labs](./1.5%20Multiple%20Linear%20Regression/)                       |
| 1.6     | Gradient Descent in Practice                 | [Notes & Labs](./1.6%20Gradient%20Descent%20in%20Practice/)                   |
| 1.7     | Classification with Logistic Regression      | [Notes & Labs](./1.7%20Classification%20with%20Logistic%20Regression/)        |
| 1.8     | Cost Function for Logistic Regression        | [Notes & Labs](./1.8%20Cost%20Function%20for%20Logistic%20Regression/)        |
| 1.9     | Gradient Descent for Logistic Regression     | [Notes & Labs](./1.9%20Gradient%20Descent%20for%20Logistic%20Regression/)     |
| 1.10    | The Problem of Overfitting                   | [Notes & Labs](./1.10%20The%20Problem%20of%20Overfitting/)                    |

</details>

## 1. Supervised Machine Learning: Regression and Classification

### 1.1 Overview of Machine Learning

- **Introduction to Machine Learning:** Learned what machine learning is and how it enables computers to learn from data to make predictions or decisions.
- **Applications of Machine Learning:** Explored how machine learning is applied in areas such as recommendation systems, image recognition, speech recognition, and other real-world problems.

[Notes & Labs](./1.1%20Overview%20of%20Machine%20Learning/)

### 1.2 Supervised vs. Unsupervised Machine Learning

- **Supervised Learning:** Learned how algorithms use labeled data to map inputs to outputs, including its two major types: regression and classification.
- **Unsupervised Learning:** Learned how algorithms discover patterns and structures in unlabeled data through techniques such as clustering, anomaly detection, and dimensionality reduction.

[Notes & Labs](./1.2%20Supervised%20vs.%20Unsupervised%20Machine%20Learning/)

### 1.3 Regression Model

- **Linear Regression Model:** Learned how linear regression uses a straight line to predict numerical values, including how input features, target values, and training examples are represented in a training set.
- **Cost Function:** Learned how the cost function measures the prediction errors of a linear regression model using squared errors.
- **Cost Function Intuition:** Explored how different values of the model parameter affect the cost and how the cost function helps identify better-fitting models.
- **Visualizing the Cost Function:** Learned how three-dimensional surface plots and contour plots represent the cost function and help visualize its minimum.
- **Visualization Examples:** Compared different parameter values to understand how the prediction line's fit relates to its corresponding cost.

[Notes & Labs](./1.3%20Regression%20Model/)

### 1.4 Train the Model with Gradient Descent

- **Gradient Descent:** Learned how gradient descent systematically finds parameter values that minimize a cost function by repeatedly taking steps in the direction of steepest descent.
- **Implementing Gradient Descent:** Learned the update rules for the parameters $w$ and $b$, the role of the learning rate $\alpha$, and the importance of simultaneous updates.
- **Gradient Descent Intuition:** Developed an understanding of how the size and direction of each step depend on the learning rate and the derivative of the cost function.
- **Learning Rate:** Explored how different values of the learning rate affect the behavior of gradient descent, including the risks of steps that are too large or too small.
- **Gradient Descent for Linear Regression:** Derived the specific derivatives of the squared error cost function and applied them to train a linear regression model.
- **Running Gradient Descent:** Observed how the algorithm iteratively improves the model parameters until it converges to a minimum of the cost function.

[Notes & Labs](./1.4%20Train%20the%20Model%20with%20Gradient%20Descent/)

### 1.5 Multiple Linear Regression

- **Multiple Features:** Learned how linear regression extends to handle multiple input features ($x_1, x_2, \dots, x_n$) and weights ($w_1, w_2, \dots, w_n$).
- **Vectorization:** Learned how to use NumPy and dot products to write cleaner, faster, and parallelized code for model predictions and updates.
- **Gradient Descent for Multiple Linear Regression:** Learned how gradient descent updates multiple weight parameters ($w_1, \dots, w_n$) and $b$ simultaneously to minimize the cost function.

[Notes & Labs](./1.5%20Multiple%20Linear%20Regression/)

### 1.6 Gradient Descent in Practice

- **Feature Scaling:** Learned how rescaling features (such as mean normalization, z-score normalization, or range scaling) speeds up gradient descent and improves contour shapes.
- **Checking Gradient Descent for Convergence:** Learned how to plot cost over iterations to verify convergence.
- **Choosing the Learning Rate:** Explored how learning rate choices affect convergence speed and stability.
- **Feature Engineering:** Learned how creating new features from existing inputs improves model representation.
- **Polynomial Regression:** Learned how polynomial features allow linear regression models to fit non-linear curves.

[Notes & Labs](./1.6%20Gradient%20Descent%20in%20Practice/)

### 1.7 Classification with Logistic Regression

- **Motivations for Classification:** Learned why linear regression is poorly suited for binary classification tasks (such as predicting $0$ or $1$) and how classification predicts discrete categories.
- **Logistic Regression:** Learned how the sigmoid (or logistic) function $g(z) = \frac{1}{1 + e^{-z}}$ outputs probabilities between $0$ and $1$ for binary classification.
- **Decision Boundary:** Explored how setting a prediction threshold creates linear and non-linear decision boundaries that separate classes.

[Notes & Labs](./1.7%20Classification%20with%20Logistic%20Regression/)

### 1.8 Cost Function for Logistic Regression

- **Cost Function for Logistic Regression:** Learned why squared error produces a non-convex cost surface with local minima for logistic regression and how the logistic loss (log-loss) function creates a convex cost function.
- **Simplified Cost Function for Logistic Regression:** Combined the two piecewise logistic loss cases ($y = 1$ and $y = 0$) into a single, compact formula used for optimization.

[Notes & Labs](./1.8%20Cost%20Function%20for%20Logistic%20Regression/)

### 1.9 Gradient Descent for Logistic Regression

- **Gradient Descent Implementation:** Learned how to apply gradient descent to minimize the logistic regression cost function by simultaneously updating parameters $\vec{w}$ and $b$.
- **Comparison with Linear Regression:** Explored how the gradient descent update rule looks identical to linear regression, but differs fundamentally because $f_{\vec{w},b}(\vec{x})$ uses the sigmoid function rather than a linear function.

[Notes & Labs](./1.9%20Gradient%20Descent%20for%20Logistic%20Regression/)

### 1.10 The Problem of Overfitting

- **The Problem of Overfitting:** Learned the difference between underfitting (high bias), a good fit (generalization), and overfitting (high variance) across regression and classification models.
- **Addressing Overfitting:** Explored three main techniques to reduce overfitting: collecting more training data, selecting a subset of relevant features, and applying regularization to shrink parameter values $\vec{w}$.
- **Cost Function with Regularization:** Learned how adding a regularization term $\frac{\lambda}{2m} \sum_{j=1}^n w_j^2$ penalizes large weights and balances fitting the training data against keeping parameters small.
- **Regularized Linear & Logistic Regression:** Derived and implemented regularized gradient descent updates for both linear regression and logistic regression.

[Notes & Labs](./1.10%20The%20Problem%20of%20Overfitting/)
