# Cost Function for Logistic Regression

The cost function measures how well a specific set of parameters fits the training data and provides a way to choose better parameters. For logistic regression, the squared-error cost function is not an ideal choice, so a different cost function is used instead.

## 1. Training Set Setup

Consider a training set for a binary classification task, such as patient visits resulting in a diagnosis:

- $m$ denotes the number of training examples (each row corresponds to one example).
- Each training example has $n$ features, $x_1$ through $x_n$ (such as tumor size, patient age, and so on).
- The target label $y^{(i)}$ takes on only two values, either $0$ or $1$.

The logistic regression model is defined as:

$$
f_{\vec{w},b}(\vec{x}^{(i)}) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x}^{(i)} + b)}}
$$

The goal is to choose parameters $\vec{w}$ and $b$ given this training set.

<img src="images/cost-function-for-logistic-regression/training-set-table.png" alt="Tabular representation of a logistic regression training set with m rows, features x1 through xn, and binary labels y" width="500">

## 2. Why the Squared-Error Cost Function Does Not Work

For linear regression, the squared-error cost function can be written with the $\frac{1}{2}$ factor placed inside the summation:

$$
J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \frac{1}{2} \bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)^2
$$

where $\vec{x}^{(i)}$ and $y^{(i)}$ denote the features and label of the $i$-th training example.

- When $f_{\vec{w},b}(\vec{x}^{(i)}) = \vec{w} \cdot \vec{x}^{(i)} + b$ (linear regression), this cost function is **convex** (bowl-shaped), so gradient descent converges to the global minimum.
- When $f_{\vec{w},b}(\vec{x}^{(i)}) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x}^{(i)} + b)}}$ (logistic regression), the squared-error cost function becomes **non-convex**. A non-convex surface has many local minima where gradient descent can get stuck.

Because of these local minima, the squared-error cost function is not a good choice for logistic regression. A different cost function is needed to keep the cost convex so gradient descent can reliably reach the global minimum.

<img src="images/cost-function-for-logistic-regression/convex-vs-non-convex.png" alt="Comparison of a convex bowl-shaped cost function for linear regression and a non-convex cost surface with multiple local minima for logistic regression using squared error" width="500">

## 3. Loss on a Single Training Example

Putting $\frac{1}{2}$ inside the summation allows the cost function to be written as the average of a **loss function** $L$, which measures how well the model performs on a single training example given the prediction $f_{\vec{w},b}(\vec{x}^{(i)})$ and the true label $y^{(i)}$:

$$
J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr)
$$

In the squared-error case, the loss is $\frac{1}{2}\bigl(f_{\vec{w},b}(\vec{x}^{(i)}) - y^{(i)}\bigr)^2$. For logistic regression, a different loss function is used:

$$
L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr) =
\begin{cases}
-\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) & \text{if } y^{(i)} = 1 \\
-\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr) & \text{if } y^{(i)} = 0
\end{cases}
$$

## 4. Behavior When the True Label Is 1

When $y^{(i)} = 1$, the loss is $-\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr)$. Because the output $f$ of logistic regression is always between $0$ and $1$, only the region $0 \le f \le 1$ is relevant.

<img src="images/cost-function-for-logistic-regression/loss-y-equals-1.png" alt="Plot of the logistic loss function -log(f) for f between 0 and 1 when y equals 1" width="500">

Using the tumor classification example where $y^{(i)} = 1$ means the tumor really is malignant:

- If the model predicts a value close to $1$, the loss is very small (nearly $0$), because the prediction is close to the true answer.
- If the model predicts $0.5$, the loss is higher, though still moderate.
- If the model predicts $0.1$ (only a $10\%$ chance of malignancy), the loss is much higher.
- As the prediction $f_{\vec{w},b}(\vec{x}^{(i)})$ approaches $0$, the loss approaches infinity.

When $y^{(i)} = 1$, this loss function strongly incentivizes the algorithm not to predict values close to $0$ and pushes it toward values close to $1$.

## 5. Behavior When the True Label Is 0

When $y^{(i)} = 0$, the loss is $-\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)$. Again, because logistic regression only outputs values between $0$ and $1$, only the region $0 \le f \le 1$ is relevant.

<img src="images/cost-function-for-logistic-regression/loss-y-equals-0.png" alt="Plot of the logistic loss function -log(1 - f) for f between 0 and 1 when y equals 0" width="500">

Using the tumor classification example where $y^{(i)} = 0$ means the tumor is not malignant:

- If the model predicts $0$ (or very close to $0$), the loss is very small (nearly $0$).
- The larger the prediction $f_{\vec{w},b}(\vec{x}^{(i)})$ gets, the bigger the loss, because the prediction is further from $0$.
- If the model predicts a very high probability of malignancy (such as $99.9\%$) when $y^{(i)} = 0$, the model is penalized with a very large loss.
- As the prediction approaches $1$, the loss approaches infinity.

Just as in the $y^{(i)} = 1$ case, the further the prediction $f_{\vec{w},b}(\vec{x}^{(i)})$ is from the true label $y^{(i)}$, the higher the loss.

## 6. Overall Cost Function

The overall cost function $J(\vec{w}, b)$ measures performance over the entire training set by taking the average of the losses across all $m$ training examples:

$$
J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr)
$$

With this logistic loss function, $J(\vec{w}, b)$ is **convex**, so gradient descent can reliably find the global minimum. Finding the parameters $\vec{w}$ and $b$ that minimize $J(\vec{w}, b)$ yields a good fit for logistic regression.

## 7. Key Takeaways

- The squared-error cost function is non-convex when used with logistic regression, creating local minima where gradient descent can get stuck.
- The loss function $L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr)$ measures performance on a single training example: $-\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr)$ when $y^{(i)} = 1$, and $-\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)$ when $y^{(i)} = 0$.
- The further the prediction is from the true label $y^{(i)}$, the larger the loss becomes, approaching infinity as the prediction approaches the opposite extreme.
- Averaging these losses over all $m$ training examples yields a convex cost function $J(\vec{w}, b)$ that gradient descent can reliably minimize to find the global minimum.
