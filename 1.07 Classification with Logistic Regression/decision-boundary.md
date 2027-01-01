# Decision Boundary

The **decision boundary** is the line or curve where a logistic regression model is neutral about whether $y$ is $0$ or $1$. Understanding the decision boundary helps visualize how the model makes predictions.

## 1. When the Model Predicts 1 or 0

The logistic regression model computes its output in two steps:

1. Compute $z = \vec{w} \cdot \vec{x} + b$.
2. Apply the sigmoid (logistic) function $g(z) = \frac{1}{1 + e^{-z}}$ to $z$:

$$
f_{\vec{w},b}(\vec{x}) = g(\vec{w} \cdot \vec{x} + b) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}
$$

This output is interpreted as the probability that $y = 1$ given $\vec{x}$ and parameters $\vec{w}$ and $b$.

To make a class prediction $\hat{y}$ of either $0$ or $1$, a common choice is to pick a threshold of $0.5$:

- Predict $\hat{y} = 1$ if $f_{\vec{w},b}(\vec{x}) \ge 0.5$
- Predict $\hat{y} = 0$ if $f_{\vec{w},b}(\vec{x}) < 0.5$

We can trace when the model predicts $1$:

1. $f_{\vec{w},b}(\vec{x}) \ge 0.5$ whenever $g(z) \ge 0.5$.
2. From the sigmoid function, $g(z) \ge 0.5$ whenever $z \ge 0$.
3. Because $z = \vec{w} \cdot \vec{x} + b$, $z \ge 0$ whenever $\vec{w} \cdot \vec{x} + b \ge 0$.

Therefore, the prediction rule is equivalent to:

- Predict $\hat{y} = 1$ when $\vec{w} \cdot \vec{x} + b \ge 0$
- Predict $\hat{y} = 0$ when $\vec{w} \cdot \vec{x} + b < 0$

## 2. Linear Decision Boundary

Consider a classification problem with two features, $x_1$ and $x_2$. On the plot, red crosses denote positive examples ($y = 1$) and blue circles denote negative examples ($y = 0$).

The logistic regression model computes $f_{\vec{w},b}(\vec{x}) = g(z)$, where:

$$
z = w_1 x_1 + w_2 x_2 + b
$$

Suppose the parameters are $w_1 = 1$, $w_2 = 1$, and $b = -3$. Then:

$$
z = x_1 + x_2 - 3
$$

To determine where $\vec{w} \cdot \vec{x} + b \ge 0$ and where $\vec{w} \cdot \vec{x} + b < 0$, set $z = 0$:

$$
x_1 + x_2 - 3 = 0 \implies x_1 + x_2 = 3
$$

The line $x_1 + x_2 = 3$ is the **decision boundary**, where the model is nearly neutral between predicting $0$ or $1$.

- For features $\vec{x}$ to the right of this line, the model predicts $1$.
- For features $\vec{x}$ to the left of this line, the model predicts $0$.

<img src="images/decision-boundary/linear-decision-boundary.png" alt="Linear decision boundary x1 + x2 = 3 separating positive red crosses and negative blue circles" width="500">

A different choice of parameters $w_1$, $w_2$, and $b$ produces a different straight-line decision boundary.

## 3. Non-linear Decision Boundaries

Polynomial features can be used in logistic regression just as in linear regression, allowing the decision boundary to be curved instead of a straight line.

Again, let red crosses denote class $y = 1$ and blue circles denote class $y = 0$. Suppose we define:

$$
z = w_1 x_1^2 + w_2 x_2^2 + b
$$

With $w_1 = 1$, $w_2 = 1$, and $b = -1$:

$$
z = x_1^2 + x_2^2 - 1
$$

Setting $z = 0$ gives the decision boundary:

$$
x_1^2 + x_2^2 = 1
$$

This equation plots a circle on the feature plane:

- Outside the circle ($x_1^2 + x_2^2 \ge 1$), the model predicts $y = 1$.
- Inside the circle ($x_1^2 + x_2^2 < 1$), the model predicts $y = 0$.

<img src="images/decision-boundary/circular-decision-boundary.png" alt="Circular decision boundary x1^2 + x2^2 = 1 separating positive red crosses outside the circle and negative blue circles inside" width="500">

## 4. More Complex Decision Boundaries

Even more complex decision boundaries can be created by adding higher-order polynomial terms, such as:

$$
z = w_1 x_1 + w_2 x_2 + w_3 x_1^2 + w_4 x_1 x_2 + w_5 x_2^2
$$

Depending on the parameters, the model can form boundaries such as ellipses or more complex closed shapes. For example, a complex boundary might predict $y = 1$ inside the shape and $y = 0$ outside the shape.

<img src="images/decision-boundary/complex-decision-boundary.png" alt="Complex non-linear decision boundary separating positive red crosses and negative blue circles" width="500">

Without higher-order polynomial features (using only linear features $x_1, x_2, x_3, \dots$), the decision boundary of logistic regression is always linear (a straight line).

## 5. Key Takeaways

- With a threshold of $0.5$, logistic regression predicts $\hat{y} = 1$ when $\vec{w} \cdot \vec{x} + b \ge 0$ and $\hat{y} = 0$ when $\vec{w} \cdot \vec{x} + b < 0$.
- The decision boundary is the line or curve where $z = \vec{w} \cdot \vec{x} + b = 0$.
- Using only linear features ($x_1, x_2, x_3, \dots$), the decision boundary is always linear.
- Using polynomial features allows logistic regression to learn non-linear decision boundaries, such as circles, ellipses, or more complex shapes.
