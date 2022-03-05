**# STOCK PRICE PREDICTION**

Predicting the stock price trend by interpreting the seemly chaotic market data has always been an attractive topic to both investors and researchers.. Among those popular methods that have been employed, Machine Learning techniques are very popular due to the capacity of identifying stock trend from massive amounts of data that capture the underlying stock price dynamics.

In this project, we applied supervised learning methods to stock price trend forecasting. We have used the  k-nearest neighbors algorithm (k-NN) , Linear Regression algorithm and also LSTM .

We compare these methods on bases of confidence value and analyzed that LSTM provide best result compare to KNN model and Linear regression.

**Software and Libraries**

This project uses the following software and Python libraries:

* Python 3.7
* NumPy
* pandas
* quandl
* Keras
* Tensor-flow
* Jupyter Notebook

# Clone this repository

```
https://github.com/se4ai2122-cs-uniba/Stock-Prediction.git

cd Stock-Prediction
```

Install libraries

```
pip install -r src/requirements.txt
```

Train Dataset

```
python src/train.py
```

Evaluate Dataset

```
python src/evaluate.py
```

DATASET :

We will use dataset from Quandl (A website where you can find historical data of stocks) mainly the (TATAGLOBAL) stock.

![image](https://user-images.githubusercontent.com/95639326/155750895-88fe4744-1fc5-4e6c-9a76-7ca9444a975d.png)

Graphical Representation of Dataset:

![image](https://user-images.githubusercontent.com/95639326/155755441-9292ba4c-e4b1-41b1-b5b7-064dce08397c.png)








