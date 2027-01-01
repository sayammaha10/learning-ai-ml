# Gradient Descent for Logistic Regression

To fit the parameters of a logistic regression model, the parameters $\vec{w}$ and $b$ are chosen to minimize the cost function $J(\vec{w}, b)$. Gradient descent is used to find these parameters.

## 1. Goal

The objective is to minimize the logistic regression cost function:

$$
J(\vec{w}, b) = -\frac{1}{m} \sum_{i=1}^{m} \Bigl[
y^{(i)}\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
+ (1 - y^{(i)})\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
\Bigr]
$$

Once good values of $\vec{w}$ and $b$ are found, the model can take a new input $\vec{x}$ (for example, a new patient at a hospital with a tumor size and age) to make a prediction or estimate the probability that the target label $y$ is $1$ (class $1$).

## 2. Gradient Descent Updates

For a model with $n$ features, the index $j$ runs from $1$ through $n$. Parameters are updated according to:

$$
\begin{aligned}
&\text{repeat } \{ \\
&\qquad w_j = w_j - \alpha \frac{\partial}{\partial w_j} J(\vec{w}, b) \quad \text{for } j = 1, \dots, n \\
&\qquad b = b - \alpha \frac{\partial}{\partial b} J(\vec{w}, b) \\
&\}
\end{aligned}
$$

where $\alpha$ is the learning rate.

## 3. Derivatives

Applying the rules of calculus yields the partial derivatives of the cost function:

**Derivative with respect to $w_j$:**

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)}
$$

**Derivative with respect to $b$:**

$$
\frac{\partial}{\partial b} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)
$$

Here $x_j^{(i)}$ is the $j$-th feature of the $i$-th training example.

As with linear regression, these updates must be carried out as **simultaneous updates**, meaning every right-hand side is computed first, and then all parameter values on the left are overwritten at the same time.

<img src="images/gradient-descent-implementation/simultaneous-updates.png" alt="Diagram showing simultaneous updates for gradient descent where all right-hand sides are computed before overwriting wj and b" width="500">

## 4. Complete Algorithm

Substituting the partial derivatives into the update rules gives the gradient descent algorithm for logistic regression:

$$
\begin{aligned}
&\text{repeat } \{ \\
&\qquad w_j = w_j - \alpha \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)} \quad \text{for } j = 1, \dots, n \\
&\qquad b = b - \alpha \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) \\
&\} \text{ simultaneous updates}
\end{aligned}
$$

All parameters must be updated simultaneously.

## 5. Comparison with Linear Regression

The update equations look identical to those used for linear regression. The algorithms remain distinct because the definition of $f_{\vec{w},b}(\vec{x})$ has changed:

- Linear regression: $f_{\vec{w},b}(\vec{x}) = \vec{w} \cdot \vec{x} + b$
- Logistic regression: $f_{\vec{w},b}(\vec{x}) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}$

## 6. Same Concepts as Linear Regression

Convergence monitoring, vectorization, and feature scaling work the same way for logistic regression as they do for linear regression:

- Convergence can be monitored by plotting the cost $J(\vec{w}, b)$ against the number of iterations (the learning curve), using the same method as linear regression.
- Vectorization can be applied in the same way to speed up gradient descent instead of updating parameters one at a time.
- Feature scaling (scaling features to similar ranges, such as between $-1$ and $+1$) speeds up convergence for logistic regression just as it does for linear regression.

## 7. Key Takeaways

- Gradient descent minimizes the logistic regression cost function $J(\vec{w}, b)$ to find parameters $\vec{w}$ and $b$.
- The partial derivatives produce simultaneous update rules for $w_j$ ($j = 1, \dots, n$) and $b$.
- Although the update equations match those of linear regression, logistic regression differs because $f_{\vec{w},b}(\vec{x})$ uses the explicit sigmoid formula $\frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}$.
- Simultaneous updates, learning-curve monitoring, vectorization, and feature scaling carry over directly from linear regression.
