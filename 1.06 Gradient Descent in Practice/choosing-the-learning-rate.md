# Choosing the Learning Rate

An appropriate choice of the learning rate $\alpha$ is important for gradient descent to work well. If $\alpha$ is too small, the algorithm runs very slowly. If $\alpha$ is too large, it may fail to converge.

## 1. Signs That the Learning Rate Is Too Large

Plotting the cost $J$ against the number of iterations can reveal problems with gradient descent.

- If the cost sometimes goes up and sometimes goes down, gradient descent is not working properly. This is often caused by a learning rate that is too large, or by a bug in the code.
- When the learning rate is too large, each update step can overshoot the minimum. The parameter (such as $w_1$) jumps from one side of the minimum to the other, causing the cost to increase instead of decreasing. Using a smaller learning rate allows the updates to step down consistently toward the global minimum.

<img src="images/choosing-the-learning-rate/learning-rate-too-large.png" alt="Cost increasing due to a learning rate that is too large" width="500">

- If the cost consistently increases after every iteration, the learning rate is also likely too large and can be fixed by choosing a smaller $\alpha$. However, this pattern can also indicate a bug in the code, such as adding the derivative term instead of subtracting it, which moves the cost $J$ further away from the global minimum rather than closer.

A correct update uses a minus sign:

$$
w_1 = w_1 - \alpha \frac{\partial}{\partial w_1} J
$$

## 2. Debugging Tip

With a small enough learning rate, a correct implementation of gradient descent should cause the cost function $J$ to decrease on every single iteration.

- If gradient descent is not working properly, set $\alpha$ to a very small number and check whether the cost decreases on every iteration.
- If $J$ still fails to decrease on every iteration (and sometimes increases) even with a very small $\alpha$, there is likely a bug somewhere in the code.

Note that setting $\alpha$ to a very small value is meant strictly as a debugging step. It is not an efficient choice for actually training the model, because convergence will require too many iterations.

## 3. Choosing a Good Learning Rate

There is an important trade-off: if the learning rate is too small, gradient descent can take a large number of iterations to converge.

A practical approach is to try a range of values for $\alpha$. While one might initially think of testing powers of ten ($0.001,\ 0.01,\ 0.1,\ \dots$), a more effective strategy is to increase the learning rate roughly threefold at each step:

$$
0.001,\ 0.003,\ 0.01,\ 0.03,\ 0.1,\ \dots
$$

For each candidate value:

1. Run gradient descent for a small number of iterations.
2. Plot the cost function $J$ as a function of the number of iterations.
3. Observe whether the cost decreases rapidly and consistently.

Test values across a range until identifying a value that is clearly too small and a value that is too large. Then, select the largest reasonable learning rate—or a value slightly smaller than the largest reasonable value found—that still causes the cost to decrease rapidly and consistently.

<img src="images/choosing-the-learning-rate/choosing-learning-rate.png" alt="Comparison of learning curves for different learning rate values" width="500">

## 4. Key Takeaways

- A learning rate $\alpha$ that is too large can cause the cost $J$ to oscillate or consistently increase; a learning rate that is too small makes convergence very slow.
- If the cost increases on any iteration, the learning rate is usually too large or there is a bug in the code (such as using $+$ instead of $-$ in the parameter update).
- Setting $\alpha$ to a very small value is a useful debugging step: if the implementation is bug-free, the cost should decrease on every single iteration.
- Test a range of learning rates—increasing each candidate by roughly a factor of $3$—until finding values that are too small and too large, and plot their learning curves.
- Choose the largest reasonable value of $\alpha$ (or slightly smaller) that produces a rapid, consistent decrease in cost.
