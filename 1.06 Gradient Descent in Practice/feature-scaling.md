# Feature Scaling

When different features take on very different ranges of values, gradient descent can run slowly. Feature scaling transforms the features so they take on comparable ranges of values, which can make gradient descent run much faster.

## 1. Relationship Between Feature Size and Parameter Size

Consider predicting the price of a house (in thousands of dollars) using two features:

- $x_1$: size of the house (typically ranges from 300 to 2000 square feet)
- $x_2$: number of bedrooms (typically ranges from 0 to 5)

$x_1$ takes on a relatively large range of values, while $x_2$ takes on a relatively small range of values.

**Example**  
A house of 2000 square feet with 5 bedrooms that costs $500{,}000$ ($500\text{K}$).

One possible set of parameters is $w_1 = 50$, $w_2 = 0.1$, and $b = 50$.  
The estimated price in thousands of dollars becomes $100{,}000\text{K} + 0.5\text{K} + 50\text{K}$, which is slightly over $100{,}000{,}000$. This is far from the actual price of $500{,}000$, so these parameter values are not reasonable.

Another set of parameters is $w_1 = 0.1$, $w_2 = 50$, and $b = 50$.  
The estimated price in thousands of dollars is:

$$
0.1 \times 2000 + 50 \times 5 + 50 = 200\text{K} + 250\text{K} + 50\text{K} = 500\text{K}
$$

This predicts a price of $500{,}000$, which matches the true price. Here $w_1$ is relatively small and $w_2$ is relatively large.

**General pattern**

- When a feature takes on a large range of values (such as size in square feet), a good model is more likely to learn a relatively small parameter for that feature.
- When a feature takes on a small range of values (such as number of bedrooms), a reasonable parameter for that feature tends to be relatively large.

## 2. Effect on the Cost Function and Gradient Descent

Plotting the training data with size ($x_1$) on the horizontal axis and number of bedrooms ($x_2$) on the vertical axis shows that the horizontal axis has a much larger scale than the vertical axis.

<img src="images/feature-scaling/features-different-scales.png" alt="Training data with features on very different scales" width="500">

Because of the different scales, the contour plot of the cost function forms tall, skinny ovals (ellipses).

- A small change in $w_1$ can have a large impact on the predicted price (and therefore on the cost $J$), because $w_1$ is multiplied by a large number (the size in square feet).
- A much larger change in $w_2$ is needed to produce a similar change in the prediction, so small changes in $w_2$ do not change the cost function nearly as much.

<img src="images/feature-scaling/tall-skinny-contours.png" alt="Tall and skinny contour plot caused by features on different scales" width="500">

When gradient descent is run on data with such different feature ranges, it may bounce back and forth for a long time before reaching the global minimum.

## 3. Scaling the Features

Feature scaling transforms the training data so that the features take on comparable ranges of values. After rescaling, the data points occupy a more balanced region, and the contours of the cost function become more circular (less elongated).

<img src="images/feature-scaling/scaled-features-and-circular-contours.png" alt="Rescaled features and more circular cost function contours" width="550">

With more circular contours, gradient descent can follow a much more direct path to the global minimum.

## 4. Methods for Feature Scaling

### Dividing by the Maximum

If $x_1$ ranges from 300 to 2000, a scaled version can be obtained by dividing each value by 2000 (the maximum). The scaled $x_1$ then ranges from $0.15$ to $1$.

If $x_2$ ranges from 0 to 5, dividing each value by 5 produces a scaled $x_2$ that ranges from $0$ to $1$.

<img src="images/feature-scaling/dividing-by-maximum.png" alt="Training data scaled by dividing each feature by its maximum value" width="500">

### Mean Normalization

Mean normalization centers the features around zero so that they have both negative and positive values (usually between roughly $-1$ and $+1$).

1. Compute the mean (average) of the feature on the training set, denoted $\mu$.
2. Subtract the mean from each value.
3. Divide by the range ($\text{maximum} - \text{minimum}$).

For $x_1$ (mean $\mu_1 = 600$):

$$
x_1 := \frac{x_1 - \mu_1}{2000 - 300}
$$

The normalized $x_1$ ranges from approximately $-0.18$ to $0.82$.

For $x_2$ (mean $\mu_2 = 2.3$):

$$
x_2 := \frac{x_2 - \mu_2}{5 - 0}
$$

The normalized $x_2$ ranges from approximately $-0.46$ to $0.54$.

<img src="images/feature-scaling/mean-normalization.png" alt="Training data scaled using mean normalization centered around zero" width="500">

### Z-score Normalization

Z-score normalization uses the mean and the standard deviation of each feature.

1. Compute the mean $\mu$ and the standard deviation $\sigma$ of the feature.
2. Subtract the mean and divide by the standard deviation:

$$
x := \frac{x - \mu}{\sigma}
$$

**Example**

- For $x_1$ ($\mu_1 = 600$, $\sigma_1 = 450$): the normalized values range from approximately $-0.67$ to $3.1$.
- For $x_2$ ($\mu_2 = 2.3$, $\sigma_2 = 1.4$): the normalized values range from approximately $-1.6$ to $1.9$.

<img src="images/feature-scaling/z-score-normalization.png" alt="Training data scaled using z-score normalization" width="500">

## 5. Practical Guidelines

As a rule of thumb, aim for each feature to take values somewhere around $-1$ to $+1$. These bounds can be somewhat loose:

- Ranges such as $-3$ to $+3$ or $-0.3$ to $+0.3$ are generally acceptable.
- A feature ranging from $0$ to $3$ or from $-2$ to $+0.5$ is usually fine and may not need rescaling.

However, rescaling is recommended when a feature takes on a very different range of values:

- A feature ranging from $-100$ to $+100$ should be rescaled.
- A feature ranging from $-0.001$ to $+0.001$ should be rescaled.
- A feature with values clustered around a large number (for example, hospital patient body temperature ranging from $98.6$ to $105$ degrees Fahrenheit) should be rescaled, because such values will slow down gradient descent.

There is almost never any harm in performing feature scaling. When in doubt, it is better to scale the features.

<img src="images/feature-scaling/feature-range-guidelines.png" alt="Examples of acceptable feature ranges versus ranges that should be rescaled" width="550">

## 6. Key Takeaways

- Features with very different ranges of values can cause gradient descent to run slowly.
- A feature with a large range tends to have a relatively small parameter; a feature with a small range tends to have a relatively large parameter.
- Different feature scales produce tall, skinny contours, leading to inefficient paths for gradient descent.
- Feature scaling makes the features take on comparable ranges of values and produces more circular contours.
- Common methods include dividing by the maximum, mean normalization, and z-score normalization.
- Aim for features to range roughly between $-1$ and $+1$. Very large or very small ranges should be rescaled.
- Feature scaling almost never hurts and often makes gradient descent run much faster.
