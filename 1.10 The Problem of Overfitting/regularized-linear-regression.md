# Regularized Linear Regression

Regularization can be incorporated into linear regression by modifying the cost function and the corresponding gradient descent updates. The goal is to minimize the regularized cost function and keep the parameters $w_j$ from becoming too large while still fitting the training data.

## 1. Regularized Cost Function

The cost function used for regularized linear regression is:

$$
J(\vec{w}, b) = \frac{1}{2m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)^2
+ \frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2
$$

The first term is the ordinary mean-squared-error cost function. The second term is the regularization penalty, where $\lambda$ is the regularization parameter. The bias parameter $b$ is not regularized.

## 2. Gradient Descent Updates

Before adding regularization, gradient descent for the unregularized cost function used a positive learning rate $\alpha$ to update the parameters:

$$
\begin{aligned}
&\text{repeat } \{ \\
&\qquad w_j = w_j - \alpha \frac{\partial}{\partial w_j} J(\vec{w}, b) \quad \text{for } j = 1, \dots, n \\
&\qquad b = b - \alpha \frac{\partial}{\partial b} J(\vec{w}, b) \\
&\}
\end{aligned}
$$

The update equations for regularized linear regression have the same form, with $J(\vec{w}, b)$ now defined as the regularized cost function.

## 3. Partial Derivatives

With the regularized cost function, the partial derivatives are:

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)}
+ \frac{\lambda}{m} w_j
$$

$$
\frac{\partial}{\partial b} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)
$$

The only change relative to ordinary linear regression is the extra term $\frac{\lambda}{m} w_j$ in the derivative with respect to each $w_j$. Because $b$ is not regularized, its derivative is unchanged.

As with unregularized linear regression, these updates must be carried out as **simultaneous updates**.

## 4. Complete Update Rules

Substituting the partial derivatives into the update rules gives:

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

## 5. Intuition for the Parameter Update

Rewriting the update rule for $w_j$ separates the shrinkage factor from the ordinary gradient step:

$$
\begin{aligned}
w_j &= w_j - \alpha \frac{\lambda}{m} w_j - \alpha \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)} \\
&= w_j \Bigl(1 - \alpha \frac{\lambda}{m}\Bigr) - \alpha \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)}
\end{aligned}
$$

Here $\alpha \frac{\lambda}{m}$ is a small positive number, so $\bigl(1 - \alpha \frac{\lambda}{m}\bigr)$ is slightly less than $1$. For example, if $\alpha = 0.01$, $\lambda = 1$, and $m = 50$, then $\alpha \frac{\lambda}{m} = 0.0002$ and $1 - \alpha \frac{\lambda}{m} = 0.9998$. On every iteration, each $w_j$ is multiplied by a number slightly less than $1$ (such as $0.9998$) before the usual gradient update is applied, which gently shrinks the parameter values.

## 6. Derivative Calculation Steps

1. Start with the regularized cost function, using $f_{\vec{w},b}(\vec{x}^{(i)}) = \vec{w} \cdot \vec{x}^{(i)} + b$:

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{\partial}{\partial w_j} \left[
\frac{1}{2m} \sum_{i=1}^{m} \bigl(\vec{w} \cdot \vec{x}^{(i)} + b - y^{(i)}\bigr)^2
+ \frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2
\right]
$$

2. Apply the rules of calculus to differentiate each term with respect to $w_j$. Note that the summation over $j$ drops from the regularization term because only the $w_j^2$ term depends on $w_j$:

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{1}{2m} \sum_{i=1}^{m} \bigl(\vec{w} \cdot \vec{x}^{(i)} + b - y^{(i)}\bigr) \cdot 2 x_j^{(i)}
+ \frac{\lambda}{2m} \cdot 2 w_j
$$

3. Cancel the factors of $2$ in both the numerator and denominator of each term:

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(\vec{w} \cdot \vec{x}^{(i)} + b - y^{(i)}\bigr) x_j^{(i)}
+ \frac{\lambda}{m} w_j
$$

4. Substitute $f_{\vec{w},b}(\vec{x}^{(i)})$ back for $\vec{w} \cdot \vec{x}^{(i)} + b$:

$$
\frac{\partial}{\partial w_j} J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr) x_j^{(i)}
+ \frac{\lambda}{m} w_j
$$

## 7. Key Takeaways

- Regularized linear regression minimizes a cost function that combines the squared-error term and a regularization penalty on $w_1, \dots, w_n$.
- The gradient descent update for each $w_j$ includes the extra term $\frac{\lambda}{m} w_j$, while the update for $b$ remains unchanged.
- All parameters are updated using simultaneous updates.
- Rewriting the update shows that each $w_j$ is multiplied by $\bigl(1 - \alpha \frac{\lambda}{m}\bigr)$ (slightly less than $1$) on every iteration before the unregularized gradient step.
- Regularization reduces overfitting when there are many features relative to the training set size.
