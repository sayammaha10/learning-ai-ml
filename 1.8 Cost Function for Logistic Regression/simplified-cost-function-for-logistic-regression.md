# Simplified Cost Function for Logistic Regression

The loss and cost functions for logistic regression can be written in a simpler, single-line form. This makes implementation and applying gradient descent to fit the model parameters more straightforward.

## 1. Simplified Loss Function

Recall the piecewise loss function defined for a single training example:

$$
L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr) =
\begin{cases}
-\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) & \text{if } y^{(i)} = 1 \\
-\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr) & \text{if } y^{(i)} = 0
\end{cases}
$$

Because this is a binary classification problem, the label $y^{(i)}$ can only take on the values $0$ or $1$. This allows the two cases to be combined into a single expression:

$$
L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr) = -y^{(i)}\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) - (1 - y^{(i)})\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
$$

This one-line equation is completely equivalent to the piecewise definition above.

**Verification**

Case 1: When $y^{(i)} = 1$, the first $y^{(i)}$ becomes $1$ and $(1 - y^{(i)})$ becomes $1 - 1 = 0$, so the second term drops out:

$$
L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), 1\bigr) = -1 \cdot \log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) - (1 - 1)\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr) = -\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
$$

Case 2: When $y^{(i)} = 0$, the first $y^{(i)}$ becomes $0$ so the first term drops out, and $(1 - y^{(i)})$ becomes $1 - 0 = 1$:

$$
L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), 0\bigr) = -0 \cdot \log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) - (1 - 0)\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr) = -\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
$$

In both cases, the simplified formula recovers the exact corresponding branch of the original loss function.

## 2. Overall Cost Function

The cost function $J(\vec{w}, b)$ is the average loss across all $m$ training examples:

$$
J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr)
$$

Substituting the simplified loss function directly into the summation gives:

$$
J(\vec{w}, b) = \frac{1}{m} \sum_{i=1}^{m} \Bigl[-y^{(i)}\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) - (1 - y^{(i)})\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)\Bigr]
$$

Factoring the negative sign outside the summation yields the standard cost function used to train logistic regression:

$$
J(\vec{w}, b) = -\frac{1}{m} \sum_{i=1}^{m} \Bigl[y^{(i)}\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) + (1 - y^{(i)})\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)\Bigr]
$$

## 3. Why This Cost Function Is Used

This particular cost function is derived from a statistical principle called **maximum likelihood estimation**, which is used in statistics to efficiently find parameters for different models. It also has the important property of being **convex**, which allows gradient descent to reliably converge to the global minimum.

## 4. Key Takeaways

- Because $y^{(i)}$ is strictly $0$ or $1$, the piecewise loss function simplifies to a single expression:

$$
L\bigl(f_{\vec{w},b}(\vec{x}^{(i)}), y^{(i)}\bigr) = -y^{(i)}\log\bigl(f_{\vec{w},b}(\vec{x}^{(i)})\bigr) - (1 - y^{(i)})\log\bigl(1 - f_{\vec{w},b}(\vec{x}^{(i)})\bigr)
$$

- Substituting this loss into the average over all $m$ training examples and factoring out the negative sign gives the standard logistic regression cost function $J(\vec{w}, b)$.
- This cost function is derived from maximum likelihood estimation and is convex.
