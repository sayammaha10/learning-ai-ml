# Checking Gradient Descent for Convergence

When running gradient descent, it is important to check whether the algorithm is converging—that is, whether it is finding parameters $w$ and $b$ close to the global minimum of the cost function $J(w,b)$. Learning to recognize a well-running implementation also helps in choosing a good learning rate $\alpha$.

## 1. The Learning Curve

One common way to monitor gradient descent is to plot the cost function $J(w,b)$ (computed on the training set) against the number of iterations.

- The horizontal axis shows the number of iterations of gradient descent run so far (rather than a single parameter like $w$ or $b$).
- The vertical axis shows the value of the cost $J(w,b)$ after each iteration.

Each point on the curve corresponds to the cost obtained after a certain number of simultaneous updates of the parameters $w$ and $b$.

This plot is called a **learning curve**. Note that there are a few different types of learning curves used in machine learning, and this specific type tracks training cost over iterations.

<img src="images/checking-gradient-descent-for-convergence/learning-curve.png" alt="Learning curve showing cost decreasing over iterations of gradient descent" width="500">

## 2. What a Well-Running Implementation Looks Like

If gradient descent is working properly, the cost $J(w,b)$ should decrease after every single iteration.

- If the cost ever increases after an iteration, the learning rate $\alpha$ is chosen poorly (usually meaning $\alpha$ is too large), or there is a bug in the code.
- As the algorithm approaches the minimum, the curve levels off and eventually flattens out. When the cost is no longer decreasing significantly, gradient descent has more or less converged.

The number of iterations required for convergence varies widely depending on the application. It may take just $30$ iterations in one application, or $1,000$ to $100,000$ iterations in another. Because it is difficult to predict the required number of iterations in advance, plotting a learning curve is a practical way to determine when to stop training.

## 3. Automatic Convergence Test

An alternative way to decide when a model has finished training is to use an automatic convergence test.

Let $\varepsilon$ (epsilon) be a variable representing a small number, such as $0.001$ or $10^{-3}$.

If the cost $J(w,b)$ decreases by less than $\varepsilon$ on a single iteration, the algorithm is likely on the flattened part of the curve and convergence can be declared.

In practice, choosing the right threshold $\varepsilon$ is difficult. Inspecting the learning curve graph is often more reliable than relying solely on an automatic convergence test, and it can also provide advance warning if gradient descent is not working properly.

## 4. Key Takeaways

- Plot the cost $J(w,b)$ against the number of iterations (not parameters $w$ or $b$) to monitor gradient descent. This plot is called a learning curve.
- When gradient descent is working properly, the cost decreases after every iteration.
- An increase in cost indicates that the learning rate $\alpha$ is too large or that there is a bug in the code.
- Convergence occurs when the cost curve levels off and flattens out, indicating parameters close to the minimum possible value of $J(w,b)$.
- An automatic test declares convergence when the cost decrease falls below a small threshold $\varepsilon$ (such as $10^{-3}$), though visually inspecting the learning curve is generally preferred.
