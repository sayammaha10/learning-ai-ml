# Regularized Logistic Regression

Regularization can be applied to logistic regression in the same way it is applied to linear regression. The goal is to keep the parameters $w_1, w_2, \dots, w_n$ from becoming too large, which helps prevent overfitting when many features (including high-order polynomial features) are used.

## 1. Regularized Cost Function

The ordinary logistic regression cost function is modified by adding the regularization term $\frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2$:

$$
J(\vec{w}, b) = -\frac{1}{m} \sum_{i=1}^{m} \Bigl[
y^{(i)} \log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
+ (1 - y^{(i)}) \log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
\Bigr]
+ \frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2
$$

- The first term is the usual logistic loss averaged over the $m$ training examples.
- The second term penalizes large values of the parameters $w_j$ for $j = 1, \dots, n$.
- $\lambda$ is the regularization parameter that controls the strength of the penalty.
- By convention, the bias parameter $b$ is not regularized.

## 2. Effect of Regularization

In logistic regression, a high-order polynomial expression $z$ can be passed into the sigmoid function to compute $f_{\vec{w},b}(\vec{x})$. Without regularization, using many high-order polynomial features can produce an overly complex decision boundary that overfits the training set.

When the regularized cost function is minimized, the penalty discourages large values of $w_1, w_2, \dots, w_n$. Even when fitting a high-order polynomial with many features, regularization produces a smoother, more reasonable decision boundary that separates positive and negative examples while generalizing better to unseen data.

<img src="images/regularized-logistic-regression/logistic-regularization-boundary.png" alt="Comparison of an overly complex unregularized decision boundary and a smoother regularized decision boundary for logistic regression" width="500">

## 3. Gradient Descent Updates

To minimize the regularized cost function $J(\vec{w}, b)$, gradient descent uses the same general update structure as before with a positive learning rate $\alpha$:

$$
\begin{aligned}
&\text{repeat } \{ \\
&\qquad w_j = w_j - \alpha \frac{\partial}{\partial w_j} J(\vec{w}, b) \quad \text{for } j = 1, \dots, n \\
&\qquad b = b - \alpha \frac{\partial}{\partial b} J(\vec{w}, b) \\
&\}
\end{aligned}
$$

## 4. Partial Derivatives

With the regularized cost function, the partial derivatives are:

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)}
+ \frac{\lambda}{m} w_j
$$

$$
\frac{\partial}{\partial b} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)
$$

The only change relative to ordinary logistic regression is the extra term $\frac{\lambda}{m} w_j$ in the derivative with respect to each $w_j$. Because $b$ is not regularized, its derivative is unchanged.

As with regularized linear regression, these updates must be performed as **simultaneous updates**.

## 5. Complete Update Rules

Substituting the partial derivatives yields the gradient descent update rules for regularized logistic regression:

$$
\begin{aligned}
&\text{repeat } \{ \\
&\qquad w_j = w_j - \alpha \Biggl(
\frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)}
+ \frac{\lambda}{m} w_j
\Biggr) \quad \text{for } j = 1, \dots, n \\
&\qquad b = b - \alpha \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) \\
&\} \text{ simultaneous updates}
\end{aligned}
$$

These update equations are identical in form to those for regularized linear regression. The difference is the definition of $f_{\vec{w},b}(\vec{x})$, which for logistic regression is the sigmoid function applied to $z = \vec{w} \cdot \vec{x} + b$:

$$
f_{\vec{w},b}(\vec{x}) = g(z) = \frac{1}{1 + e^{-z}} = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}
$$

## 6. Key Takeaways

- Regularized logistic regression adds $\frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2$ to the ordinary logistic regression cost function.
- The gradient descent update for each $w_j$ includes the extra term $\frac{\lambda}{m} w_j$, while the update for $b$ remains unchanged because $b$ is not regularized.
- All parameters are updated using simultaneous updates.
- The gradient descent update equations match those of regularized linear regression, except that $f_{\vec{w},b}(\vec{x}) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}$.
- Regularization allows models with many features (including high-order polynomials) to learn smoother decision boundaries that generalize better to new examples.
