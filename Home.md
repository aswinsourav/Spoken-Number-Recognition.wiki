## Speech Recognition Architecture:
The below diagram illustrates the architecture of the project.

![](https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/architecture.PNG)

## Long-Short Term Memory (LSTM):
LSTM are a special kind of RNN which has the capability to learn long term dependencies. Hence they are especially suited for language modeling. 
![](https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/LSTM.png)

In the above diagram the horizontal line at the top contains the cell state information. Information can be added or removed from this cell state. The first sigmoid from the left in the above diagram is called the “forget gate”. This decides which information in the cell state to be purged. The sigmoid layer sees ht-1 and Xt and outputs 0 or 1. Where 1 means retain and 0 means purge.
The next step is to add new information to cell state. This has two layers, a sigmoid and a tanh. The sigmoid layer is for updating the existing information while tanh is for adding net new information.
Next, we need to decide what we are going to output in ht. This is decided by final sigmoid layer followed by tanh transformation. It decides what part of the current cell state we are going to output.
Ref: http://colah.github.io/posts/2015-08-Understanding-LSTMs/

## Bi-Directional RNN:
The LSTM architecture described above has the ability to see the current input Xt and past outputs ht-1. But this cannot see the future inputs Xt+1 to decide the current out ht. To overcome this drawback, we stack together two LSTM networks of opposite directions to the same output. By this structure, the output layer can get information from past and future states.
![](https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/bi-rnn.png)

## Tensorflow-Graph:

![](https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/graph.png)

## Results:

### Train Accuracy:

![](https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/accuracy_train.png)

### Validation Accuracy:

![](https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/accuracy_valid.png)

### Confusion Matrix:

https://github.com/aswinsourav/Spoken-Number-Recognition/blob/master/accuracy_chart.png
