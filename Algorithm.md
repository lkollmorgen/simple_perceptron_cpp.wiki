On this page, we'll review how the simple perceptron works in a __BROAD OVERVIEW__ and if there are errors, __MAYBE__ that is why my code doesn't work (:

### Introduction
A simple perceptron is basically a single-node neural network that takes in a set of inputs and labels and learns how to better predict the labels of those inputs over a defined number of epochs.

### Data
The data the perceptron will use to make its predictions are often called features or inputs. The binary classifications, 0 or 1, are the labels of each row that the perceptron will learn to predict, with varying levels of success. The input data has a shape of $mxn$, where $m$ are the number of samples (rows), and $n$ are the number of features (cols). Labels don't count as features so it's actually shaped $mx(n+1)$, but that's not as nice-looking as the previous format so we'll use the other one.

### Initializing the Weights and Bias
There will be the number of weights equivalent to the number of features (columns) in the dataset. The weights are randomly assigned and are between 0 and 1. The weights will be updated at each epoch to attribute the level of impact a feature has on accurately predicting the label. The bias is just 1. IDK what to do with it yet.

## Steps at Each Epoch
#### Move Forward Through the Network
After initializing the weights($\omega)$ and biases($b$), at each epoch, the model will process the features ($x$) to calculate what are known as intermediates, $z$, for each row:<br><br>
$$z_m = (\Sigma_{i}^{n}\omega_ix_i) + b$$

#### Calculate the Threshold
A threshold must be defined to categorize a sample as 0 or 1. Right now, the threshold is set to the average intermediate value, $z$. This might suck, so I'm thinking about changing it to 0 or something. We'll see.

#### Predict
The model predicts the label of each sample by looking at the intermediate, $z$. If the intermediate is greater than the threshold, the label will be a 1. If it's less than the threshold, it'll be a 0.

#### Calculate Loss
Loss is basically how wrong the model is: <br><br> 
$$\text{actual value - predicted value}$$<br><br>
Remember that the labels can be 0 or 1. That means that loss can be categorized into 4 categories (I wish I had the willpower to rephrase that):<br>
1. True positive = 0 =  $1-1$
2. True negative = 0 =  $0-0$
3. False negative = 1 =  $1-0$
4. False positive = -1 = $0-1$<br>

The loss is then saved into a m-dim vector, one for each sample.

#### Update the Weights
Now the perceptron gets to learn from its mistakes (the loss, $\hat{y} - y$),  and update its weights ($\omega$) with a preset learning rate, ($l$):<br>
$$\omega_n = \omega_n + l (\hat{y} - y) x_n$$<br><br>
After this step, the process will repeat until the preset number of epochs is reached.

----
### Accuracy
Accuracy is measured with the following equation:<br><br> 
$$\frac{\text{true positive + true negative}}{\text{true positive + true negative + false positive + false negative}}$$<br><br>
So, feasibly, with this equation, you might see an accuracy less than 50%. That doesn't mean that the model is necessarily worse than random chance, though. But it might be.