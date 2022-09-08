# 1. Introduction of Machine Learning
Machine learning is pervasive in our daily lives, such as automatically recommending movies, food and goods you want.  In addition to commercial applications, it is also used to solve scientific problems, which is a cross-disciplinary field. There are some important concepts of machine learning that will be introduced and tell you how to construct the first machine learning model.

The most successful machine learning algorithms are those that can automatically accomplish process decision-making, which is called supervised learning. In this method, users fed paired input and anticipated output to the algorithm and then it will find an approach to give expected output based on fed input. 

Another algorithm is an unsupervised learning algorithm in which the input data is known, but not the output data provided.

Every entity or every row is called a sample and every column (to describe property of those entities) is called a feature.

The first application is iris classification. We need to construct a model to predict its species based on its measured data like sepal length.

Our goal is to predict unknown species based on the input data. There is an iris dataset, including measured data and species information, so we know the input and output data, which is a supervised learning problem. Moreover, each predicted species belongs to the three species, so this is a tri-classification problem.

# 2. Construct first machine learning model
## 2.1 Observation data
Firstly, we need to observe the iris data to estimate if it suits machine learning.
```python
import sys
import sklearn
from sklearn.datasets import load_iris

iris_dataset = load_iris()
print(iris_dataset['data'])
print(iris_dataset['target'])
```
## 2.2 Dividing test set and train set
The model is designed to predition the species. However, how do we to verify its function. Using data that was constructed model can't be used to test our model since it remember the whole train dataset all the time, which cause we don't know the generalize capacity of our model. So we should split dataset into two section, one is train dataset and another is test dataset. We can use `train_test_split` function in `scikit-learn` to do this.
```python
from sklearn.model_selection import train_test_split

# random_state is a function to ensure the consistency of generating data
X_train, X_test, y_train, y_test = train_test_split(iris_dataset['data'], iris_dataset['target'], random_state=0)
```

## 2.3 Observation dividing data
The best way to observe data is visualized. The `mglearn` library is a beautifying library.
```python
import mglearn

iris_dataframe = pd.DataFrame(X_train, columns=iris_dataset.feature_names)
grr = pd.plotting.scatter_matrix(iris_dataframe, c=y_train, figsize=(15,15), marker='o', hist_kwds={'bins':20}, s = 60, alpha=0.8, cmap=mglearn.cm3)
```
![image](https://user-images.githubusercontent.com/110228235/189094240-9559fec1-68ef-4c84-9e38-5feb8c2d6cc9.png)

## 2.4 Train model and test it
There are many useful classification algorithm in `scikit-learn`. Here, we use k-Nearest Neighbor (KNN) algorithm but not introduct details impermanently. The k meaning is that the algorithm will consider the nearest points of new data in trained data rather than the nearst one only. Here, we just consider the nearest one.
 
```python
from sklearn.neighbors import KNeighborsClassifier

knn = KNeighborsClassifier(n_neighbors=1)
# train model
knn.fit(X_train, y_train)
```

We can use model to prediction after trained. We can see that the `X_new` is predited is setasa. And then we need to check the model.

```python
X_new = np.array([[5,2.9,1,0.2]])
prediction = knn.predict(X_new)
print(prediction)
print(iris_dataset['target_names'][prediction])
```

```python
test_pred = knn.predict(X_test)
knn.score(X_test, y_test)
```