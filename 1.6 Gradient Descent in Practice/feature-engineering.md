# Feature Engineering

The choice of features can have a large impact on the performance of a learning algorithm. Designing or transforming features so that they are more useful for the task is called **feature engineering**.

## 1. Motivating Example

Consider predicting the price of a house built on a rectangular plot of land using two features:

- $x_1$: width of the lot (called **frontage** in real estate)
- $x_2$: depth of the lot

A possible model using these original features is:

$$
f_{\mathbf{w},b}(\mathbf{x}) = w_1 x_1 + w_2 x_2 + b
$$

This model may work reasonably well. However, the area of the rectangular plot of land can be calculated as:

$$
\text{area} = x_1 \times x_2
$$

Intuitively, the area of the land is often more predictive of the house price than the frontage and depth considered separately.

## 2. Creating a New Feature

A new feature $x_3$ can be defined as the product of the original features:

$$
x_3 = x_1 x_2
$$

With this additional feature representing the area of the plot, the model becomes:

$$
f_{\mathbf{w},b}(\mathbf{x}) = w_1 x_1 + w_2 x_2 + w_3 x_3 + b
$$

The learning algorithm can now choose appropriate values for parameters $w_1$, $w_2$, and $w_3$ depending on whether the data shows that the frontage, the depth, or the area ($x_3$) turns out to be most important for predicting the price.

## 3. What Feature Engineering Means

Feature engineering is the process of using domain knowledge or intuition about the problem to design new features. This is usually done by transforming or combining the original features to make it easier for the learning algorithm to make accurate predictions.

Depending on the insights available for a given application, defining new features, rather than using only the features initially provided, can produce a much better model.

<img src="images/polynomial-regression/lot-area-example.png" alt="Rectangular plot of land showing frontage x1, depth x2, and area x3 = x1 * x2" width="500">

## 4. Key Takeaways

- The choice of features strongly affects the performance of a learning algorithm.
- Feature engineering is the process of creating new features by transforming or combining existing ones using domain knowledge or intuition.
- Designing a well-chosen feature (such as calculating lot area $x_3 = x_1 x_2$ from frontage and depth) makes it easier for the model to learn accurate predictions.
- Combining engineered features with original features lets the algorithm learn which attributes matter most from the data.
