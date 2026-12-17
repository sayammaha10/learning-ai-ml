# Polynomial Regression

Polynomial regression combines the ideas of multiple linear regression and feature engineering by creating new features that are powers of the original feature. This allows the model to fit curves (nonlinear functions) instead of only straight lines.

## 1. Motivation

When a dataset does not follow a straight-line relationship, a linear model may fit poorly. In such cases, it can be useful to include higher-order terms of the original feature.

**Example**  
Consider predicting house prices from the size $x$ (in square feet). A straight line may not fit the data well. Including the square of the size produces a quadratic model:

$$
f_{\mathbf{w},b}(x) = w_1 x + w_2 x^2 + b
$$

A quadratic curve may fit the data better initially, but it eventually curves back down as $x$ becomes large. Because housing prices are not expected to decrease as house size increases, a quadratic model may not be appropriate.

## 2. Cubic Model

A cubic model includes both the square and the cube of the original feature:

$$
f_{\mathbf{w},b}(x) = w_1 x + w_2 x^2 + w_3 x^3 + b
$$

In this model, the first feature is the size ($x$), the second feature is the size squared ($x^2$), and the third feature is the size cubed ($x^3$). The resulting curve rises again for larger values of $x$, which produces a more realistic fit for housing prices.

These models are examples of **polynomial regression**: the original feature $x$ is raised to the power of $2$, $3$, or any other power and treated as additional features.

<img src="images/polynomial-regression/quadratic-vs-cubic.png" alt="Comparison of quadratic and cubic curves fitted to housing price data" width="500">

## 3. Importance of Feature Scaling

When powers of a feature are created, the ranges of the new features become very different from the original feature.

**Example**  
If the size of a house ranges from $1$ to $1{,}000$ square feet:

- $x$ ranges from $1$ to $1{,}000$
- $x^2$ ranges from $1$ to $1{,}000{,}000$
- $x^3$ ranges from $1$ to $1{,}000{,}000{,}000$

Because these features take on vastly different scales, applying feature scaling to get them into comparable ranges becomes especially important when using gradient descent.

## 4. Alternative Feature Choices

Other transformations beyond integer powers can also be useful. One reasonable alternative is to use the square root of the original feature:

$$
f_{\mathbf{w},b}(x) = w_1 x + w_2 \sqrt{x} + b
$$

The square-root function becomes less steep as $x$ increases, never completely flattens out, and never comes back down, making it another effective choice for datasets such as housing prices.

<img src="images/polynomial-regression/square-root-feature.png" alt="Curve showing a square-root feature model fitted to housing price data" width="500">

## 5. Choosing Features

There is a wide range of possible features that can be created from the original inputs (such as powers, roots, and other transformations). Choosing which features to include affects how well the model fits the data.

Feature engineering and polynomial functions together provide a flexible way to build much better models than simple straight-line regression.

## 6. Key Takeaways

- Polynomial regression creates new features by raising the original feature to higher powers, allowing the model to fit nonlinear curves.
- A quadratic model uses $x$ and $x^2$ (which eventually curves downward), whereas a cubic model uses $x$, $x^2$, and $x^3$ (which rises again for larger $x$).
- Higher-order features take on vastly different ranges of values, making feature scaling essential for gradient descent.
- Alternative transformations, such as the square root ($\sqrt{x}$), grow less steeply without ever flattening completely or turning downward.
- Selecting appropriate engineered and polynomial features can produce a significantly better fit than linear regression alone.
