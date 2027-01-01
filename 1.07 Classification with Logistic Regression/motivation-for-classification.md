# Classification and Motivation for Logistic Regression

Classification is a type of supervised learning problem in which the output variable $y$ can take on only one of a small handful of possible values, rather than any number in an infinite range of numbers.

## 1. Examples of Classification Problems

Common examples of classification problems include:

- Determining whether an email is spam (no or yes)
- Determining whether an online financial transaction is fraudulent, such as from a stolen credit card
- Classifying a tumor as malignant or not

## 2. Binary Classification

In each of the examples above, the target variable $y$ can only take on one of two possible values. A classification problem with only two possible outputs is called **binary classification**, where the two possible outputs are called **classes** or **categories** (used interchangeably).

By convention, the two classes can be represented in several equivalent ways:

- **no / yes**
- **false / true**
- **$0$ / $1$** (following the computer science convention where $0$ denotes false and $1$ denotes true)

Using $0$ and $1$ to represent $y$ fits most easily with learning algorithms. In addition, the two classes are commonly named:

- **Negative class ($0$ / false / no):** Indicates the absence of the property being looked for (for example, an email that is not spam, a non-fraudulent transaction, or a tumor that is not malignant).
- **Positive class ($1$ / true / yes):** Indicates the presence of the property being looked for (for example, a spam email, a fraudulent transaction, or a malignant tumor).

The terms "negative" and "positive" do not mean bad versus good; they simply convey the absence ($0$) or presence ($1$) of what is being predicted.

Which outcome is designated as $0$ and which is designated as $1$ is somewhat arbitrary. For example, the positive class ($1$) could instead be defined as a legitimate email, a real financial transaction, or a healthy patient.

## 3. Why Linear Regression Is Not Suitable for Classification

Consider a training set for classifying whether a tumor is malignant ($y = 1$, positive class, or "yes") or benign ($y = 0$, negative class, or "no"), with tumor size plotted on the horizontal axis and the label $y$ plotted on the vertical axis.

One approach is to apply linear regression to this training set and fit a straight line $f(x)$ to the data. However, linear regression predicts not just $0$ and $1$, but all numbers between $0$ and $1$, and even numbers less than $0$ or greater than $1$, whereas the goal here is to predict categories.

To turn those outputs into categories, a threshold such as $0.5$ can be chosen:

- If the model outputs a value below $0.5$ ($f(x) < 0.5$), predict $y = 0$ (not malignant).
- If the model outputs a value equal to or greater than $0.5$ ($f(x) \ge 0.5$), predict $y = 1$ (malignant).

The threshold value of $0.5$ intersects the best-fit straight line at a specific point. Drawing a vertical dividing line, called the **decision boundary**, at that intersection separates the predictions: everything to the left is predicted as $y = 0$, and everything to the right is predicted as $y = 1$. On this particular dataset, it looks like linear regression could do something reasonable.

<img src="images/classification/linear-regression-classification-initial.png" alt="Linear regression best-fit line with a 0.5 threshold and initial vertical decision boundary separating benign and malignant tumor predictions" width="500">

Now consider what happens if the horizontal axis is extended and one more training example is added far to the right. Intuitively, this extra training example should not change how the data points are classified: a large tumor should clearly be classified as malignant, and the vertical dividing line drawn before still makes sense as the cutoff where smaller tumors are classified as $0$ and larger tumors are classified as $1$.

However, once that extra training example on the right is added, the best-fit line for linear regression shifts over to the right. Continuing to use the same threshold of $0.5$, the intersection point moves further right as well - meaning everything to the left of the new vertical line is now predicted as $y = 0$ (non-malignant), and everything to the right is predicted as $y = 1$ (malignant).

<img src="images/classification/linear-regression-classification-shifted.png" alt="Extended tumor dataset with an extra training example on the right causing the linear regression best-fit line and decision boundary to shift to the right" width="500">

This is not the desired behavior. Adding a single example far to the right feels like it should not change any conclusions about how to classify malignant versus benign tumors, yet linear regression ends up learning a much worse function for the classification problem.

Adding that one extra example to the right causes linear regression's best-fit line to shift over, and thus causes the vertical dividing line (the **decision boundary**) to shift over to the right. Although linear regression can occasionally get lucky and work on a particular dataset, it often does not work well, which is why it is generally not used for classification.

## 4. Logistic Regression

To solve binary classification problems ($y$ equal to $0$ or $1$) without these problems, **logistic regression** is used instead. It is one of the most popular and widely used learning algorithms today.

- Despite having the word "regression" in its name (given for historical reasons), logistic regression is actually used for **classification**.
- Its output value is always between $0$ and $1$, avoiding the boundary-shifting problems seen when linear regression is applied to classification tasks.

## 5. Key Takeaways

- Classification predicts one of a small number of possible categories rather than a continuous number.
- Binary classification has two classes, conventionally labeled $0$ (negative class, indicating absence) and $1$ (positive class, indicating presence).
- Linear regression is not suitable for classification because it predicts continuous values and adding an extreme example causes both the best-fit line and the decision boundary to shift.
- Logistic regression is a widely used binary classification algorithm whose output is always between $0$ and $1$.
