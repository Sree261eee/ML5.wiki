**Task-1**.
Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

_**Solution:->**_ here we imported keras libraries , and used recurrent neural network.It is good for sequence of data , which uses less tensor operations with good computation.whereas LSTM, and Gru are good for long sequence of text because it uses gates . RNN is having long term memory loss if data is huge .in RNN, we will give one word as input and get some encoded integer output.it should remember that word while we pass next word as input to RNN.

->here we preprocessed by lowering and removing other chars except ^[A-Za-z0-9]., then we used tokenizer and converted to sequences, then used label encoder to convert into categorical values

-> now we are fitting the data and checking the accuracy we got 0.6457 , and then saving the model

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/1.JPG)

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/2.JPG)

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/3.JPG)





-->in the code , we passed the long sequence of words , and predicting the output is positive or not.

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/4.JPG)


**Task2**.Apply GridSearchCV on the source code provided in the class

_**Solution:->**_ here we have used same code by giving epochs and batch size , and then applied GridsearchCV, which is a model hyper parameter and also used kerasclassifier and then fitted data on model

->we calculated accuracy score and also displayed the best batch size and epochs used for it as shown below

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/5.JPG)


**Task-3**: Apply the code on spam data set available in the source code (text classification on the spam.csv data set)

_**Solution:->**_ In this task, we have taken spam dataset and done the same task as 1 , we got accuracy score as 0.983 . we can see the screenshot below

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/6.JPG)

![](https://github.com/Sree261eee/ML5/blob/main/screenshot/7.JPG)


Here I have attached video link : https://youtu.be/GUnpqyzcAq4



Thank You !!