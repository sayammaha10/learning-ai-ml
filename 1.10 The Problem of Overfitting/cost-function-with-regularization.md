# Cost Function with Regularization

Regularization reduces overfitting by encouraging the parameters $w_1, w_2, \dots, w_n$ to take smaller values. This is achieved by adding a penalty term to the ordinary cost function.

## 1. Intuition

A high-order polynomial can fit the training data too closely and produce an overly complex, wiggly curve, whereas a quadratic function may give a much better fit.

If the parameters $w_3$ and $w_4$ associated with $x^3$ and $x^4$ could be kept very small (close to $0$), those higher-order terms would be nearly canceled out. One way to do this is to modify the linear regression cost function by adding a large penalty term:

$$
1000 w_3^2 + 1000 w_4^2
$$

Here $1000$ is simply a large number; any other very large number would work. To minimize this modified cost function, the algorithm must make $w_3$ and $w_4$ very close to $0$, leaving only tiny contributions from $x^3$ and $x^4$. The resulting fit stays much closer to a smooth quadratic curve.

In general, smaller parameter values correspond to a simpler model that is less prone to overfitting.

<img src="images/cost-function-with-regularization/penalty-intuition.png" alt="Penalizing higher-order polynomial parameters to produce a smoother curve closer to a quadratic fit" width="500">

## 2. Regularized Cost Function for Linear Regression

When a model has many features (for example, $100$ features for each house, with parameters $w_1$ through $w_{100}$ and $b$), it is often unclear which features are most important and which should be penalized. Rather than penalizing only specific parameters such as $w_3$ and $w_4$, regularization typically penalizes all of the parameters $w_j$ for $j = 1, \dots, n$:

$$
J(\vec{w}, b) = \frac{1}{2m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)^2
+ \frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2
$$

- The first term is the ordinary mean-squared-error cost, which encourages the model to fit the training data well by minimizing the squared differences between predictions and actual values.
- The second term is the **regularization term**, which penalizes large values of the parameters $w_j$ and tends to reduce overfitting.
- $\lambda$ (lambda) is the **regularization parameter**. Similar to the learning rate $\alpha$, $\lambda$ is a value that must be chosen. It controls the relative trade-off between fitting the training data and keeping the parameters small.

By convention, the bias parameter $b$ is not regularized. Some implementations also include a $\frac{\lambda}{2m} b^2$ term, but whether or not $b$ is regularized makes very little difference in practice.

Dividing the regularization term by $2m$ scales both terms by $\frac{1}{2m}$, making it easier to choose a good value of $\lambda$. In particular, when the training-set size $m$ grows, a previously chosen value of $\lambda$ is more likely to continue to work well.

<img src="images/cost-function-with-regularization/regularized-cost-formula.png" alt="Regularized cost function showing the squared-error term plus the scaled penalty term" width="500">

## 3. Effect of the Regularization Parameter

Consider the housing-price prediction example using linear regression with polynomial features:

- If $\lambda = 0$, the regularization term is multiplied by $0$ and has no effect. The model fits an overly wiggly, complex curve and **overfits**.
- If $\lambda$ is extremely large (for example, $\lambda = 10^{10}$), the regularization term carries a very heavy weight. The only way to minimize the cost is to drive all parameters $w_1, w_2, w_3, w_4$ very close to $0$. The model then simplifies to approximately $f_{\vec{w},b}(\vec{x}) \approx b$, fitting a horizontal straight line and **underfitting**.
- If $\lambda$ is a moderate value between these two extremes, it balances minimizing the mean squared error and keeping the parameters small. Even while keeping all features of a fourth-order polynomial, the model can produce a smoother curve that fits the data well.

<img src="images/cost-function-with-regularization/lambda-effect.png" alt="Comparison of fitted curves for zero, moderate, and very large regularization parameter lambda" width="500">

## 4. Why Regularization Helps

Smaller parameter values correspond to a simpler model that is less sensitive to any single feature. A simpler model is less prone to overfitting, even when many features are retained.

Regularization therefore allows all features to be kept while still limiting their influence.

## 5. Key Takeaways

- Regularization adds a penalty term on the size of the parameters $w_j$ to the cost function.
- The regularized cost function for linear regression is:

$$
J(\vec{w}, b) = \frac{1}{2m} \sum_{i=1}^{m} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)^2
+ \frac{\lambda}{2m} \sum_{j=1}^{n} w_j^2
$$

- Scaling the regularization term by $\frac{1}{2m}$ helps keep a chosen $\lambda$ effective even as the training-set size $m$ changes.
- $\lambda$ controls the trade-off between fitting the training data and keeping the parameters small: $\lambda = 0$ can lead to overfitting, while an enormous $\lambda$ (such as $\lambda = 10^{10}$) can lead to underfitting.
- By convention, the bias parameter $b$ is left unregularized.
