If you're wondering how this all works, you won't find it [here](https://github.com/lkollmorgen/simple_perceptron_cpp/wiki/_Usage), you'll find it [here](https://github.com/lkollmorgen/simple_perceptron_cpp/wiki/_Algorithm).<b>

This page is dedicated on a more thorough explanation of how to use the simple perceptron.

### Data
The input data can be of any shape __BUT__, know that the perceptron will dedicate the final column as labels for each sample. You can also pass in the number of rows and columns, but I did allow functionality for the dimensions to be detected automatically <br>![](https://github.com/lkollmorgen/simple_perceptron_cpp/blob/main/Images_for_wiki/shrek%20rizz.jpg)<br>
Hire me <br>
//You can input the path to your datafile when running the shell script:<br>
```
./thewholeshabang.sh path_to_data
```

### Hyperparameters
Currently, the only two hyperparameters for this perceptron are the learning rate and the number of epochs. You can change this in the `Test` file whenever you want, but the defaults are ___ and ___ (idk yet).

### Verbosity
Setting the verbosity to `true` will cause an output at each epoch of the epoch number and the accuracy at that epoch. You can also uncomment the other print methods, but that will really clog up your terminal so I don't recommend it.

### Instantiation
Here's how you create and instance of the perceptron class and get the party started:
```
Perceptron p = Perceptron(data_path, number_of_epochs, verbosity, rows(optional), columns(optional))
```
- __data_path__ (string) - the path to your data
- __number_of_epochs__ (int) - number of epochs
- __verbosity__ (bool):
    - 0 = non-verbose
    - 1 = verbose 