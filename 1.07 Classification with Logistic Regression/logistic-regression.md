# Logistic Regression

Logistic regression is one of the most widely used classification algorithms in the world. It is designed for binary classification problems where the output variable $y$ takes on only the values $0$ or $1$.

## 1. Motivation

Consider classifying whether a tumor is malignant ($y = 1$, positive class, or "yes") or benign ($y = 0$, negative class, or "no"). On a graph of this dataset, the horizontal axis represents tumor size and the vertical axis takes on only the values $0$ and $1$.

Linear regression is not a good algorithm for this classification problem. Instead, logistic regression fits an S-shaped curve to the data. For a given input tumor size on the horizontal axis, the model outputs a value between $0$ and $1$ (for example, $0.7$, suggesting the tumor is more likely to be malignant than benign). Note that the actual label $y$ is never $0.7$; it is only ever $0$ or $1$.

<img src="images/logistic-regression/logistic-regression-curve.png" alt="S-shaped logistic regression curve fitted to tumor size classification data with values 0 and 1" width="500">

## 2. The Sigmoid Function

An important mathematical function used to build logistic regression is the **sigmoid function** (also called the **logistic function**).

Unlike the tumor classification graph, whose horizontal axis shows positive tumor sizes, the sigmoid function is plotted against a variable $z$ that takes on both negative and positive values (for example, from $-3$ to $+3$).

The sigmoid function $g(z)$ outputs values between $0$ and $1$ and is defined as:

$$
g(z) = \frac{1}{1 + e^{-z}}
$$

where $e$ is a mathematical constant equal to about $2.7$, and $e^{-z}$ is that constant raised to the power of $-z$.

<img src="images/logistic-regression/sigmoid-function.png" alt="Sigmoid function curve g(z) plotted over z from -3 to 3, crossing the vertical axis at 0.5" width="500">

Properties of the sigmoid function:

- **Large positive $z$:** If $z$ is very large (for example, $z = 100$), then $e^{-z}$ is $e^{-100}$, which is a tiny number. The denominator $1 + e^{-z}$ is very close to $1$, so $g(z)$ is very close to $1$.
- **Large negative $z$:** If $z$ is a very large negative number, then $e^{-z}$ is very large, making $g(z)$ equal to $1$ divided by a giant number. As a result, $g(z)$ is very close to $0$.
- **At $z = 0$:** When $z = 0$, $e^{-0} = 1$, so:

  $$
  g(0) = \frac{1}{1 + 1} = 0.5
  $$

  This is why the sigmoid curve crosses the vertical axis at $0.5$.

Because of this behavior, the sigmoid function starts very close to $0$ and gradually grows toward $1$.

## 3. The Logistic Regression Model

The logistic regression algorithm is built in two steps.

1. Compute a straight-line function of the input features (as in linear regression) and store the result in a variable $z$:

   $$
   z = \vec{w} \cdot \vec{x} + b
   $$

2. Pass $z$ into the sigmoid function $g(z)$ to produce a value between $0$ and $1$:

   $$
   g(z) = \frac{1}{1 + e^{-z}}
   $$

Combining these two equations gives the logistic regression model:

$$
f_{\vec{w},b}(\vec{x}) = g(\vec{w} \cdot \vec{x} + b) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}
$$

The model takes an input feature (or set of features) $\vec{x}$ and outputs a number between $0$ and $1$.

## 4. Interpreting the Output

The output of logistic regression can be thought of as the probability that the label $y$ equals $1$ given a certain input $\vec{x}$.

**Example**
In the tumor classification problem, suppose a patient has a tumor of size $x$ and the model outputs $0.7$. This means the model estimates a $70\%$ chance that the true label $y$ is $1$ (that the tumor is malignant).

Because $y$ must be either $0$ or $1$, the probabilities of $y = 0$ and $y = 1$ must add up to $1$ (or $100\%$). Therefore, if the chance that $y = 1$ is $0.7$ ($70\%$), the chance that $y = 0$ must be $0.3$ ($30\%$).

In research papers and technical writing, this probability is often written as:

$$
f_{\vec{w},b}(\vec{x}) = P(y = 1 \mid \vec{x}; \vec{w}, b)
$$

Here, the vertical bar means "given" the input features $\vec{x}$, and the semicolon simply indicates that $\vec{w}$ and $b$ are the parameters affecting the computation of the probability that $y = 1$.

## 5. Key Takeaways

- Logistic regression is a widely used binary classification algorithm that fits an S-shaped curve and outputs values between $0$ and $1$.
- The sigmoid (logistic) function is defined as $g(z) = \frac{1}{1 + e^{-z}}$, where $e$ is about $2.7$. It approaches $1$ for large positive $z$, approaches $0$ for large negative $z$, and equals $0.5$ when $z = 0$.
- The logistic regression model computes $z = \vec{w} \cdot \vec{x} + b$ and passes it through the sigmoid function: $f_{\vec{w},b}(\vec{x}) = g(\vec{w} \cdot \vec{x} + b) = \frac{1}{1 + e^{-(\vec{w} \cdot \vec{x} + b)}}$.
- The output is interpreted as the probability that $y = 1$ given the input features $\vec{x}$, written as $P(y = 1 \mid \vec{x}; \vec{w}, b)$. Because $y$ is either $0$ or $1$, the probabilities for both outcomes add up to $1$.
