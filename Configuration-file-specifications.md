To make it easy to decipher the config file while allowing for high flexibility in what can be included or excluded, the config file will be split into sections, which will be clearly demarcated with a special keyword or sequence of characters such as a line of the same character (it doesn’t really matter as long as it’s not something that would ever appear in actual configurations), as well as the name of the section so the parser knows what to do next.

Parsing for each section will have to be programmed separately, but this is fine as there should not be a need to add or remove them very frequently. The main section will be one that configures simple hyperparameters, i.e. learning rate, number of Monte Carlo searches, etc. It will have a simple structure, with each hyperparameter be set on a line like this:

```
LEARNING_RATE = 0.01
```

We may want to add type declarations if need be. Note that this section can also be used to set discrete options, like whether to use CNNs, whether to add data augmenting, etc.

Another group of sections will be those defining scheduled hyperparameters like scheduled learning rate changes. Each section will be dedicated to a particular hyperparameter. These can probably be formatted as follows:

```
LEARNING_RATE
0: 0.1
10000: 0.01
```

Meaning the learning rate is 0.1 in the beginning and decreases to 0.01 after 10000 training steps. There are other ways to trigger changes, such as number of generations without improvement, or update size, and probably other I don’t know, so there may be a need to introduce various subsections within these.

I can’t think of any other types of things we might want to configure, but there’s a pretty good chance they exist, so we will add them when they come up.
