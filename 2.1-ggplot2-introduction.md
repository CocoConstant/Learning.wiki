# 1. install package
R软件包的最主要的软件包仓库是CRAN (Comprehensive R Archive Network)，不过也有其他的仓库，例如Bioconducor和Omegahat。从CRAN安装 `ggplot2` 可以使用下面的命令。

```R
install.packages("ggplot2")
```

加载已下载的包可以使用 `library()`。

```R
library(ggplot2)
```

`ggplot2`包并不是R绘制图形的唯一方法，有时使用R基础包的绘图函数会很有用。

# 2. 快速绘制图形
## 2.1 绘制散点图
使用`plot()`函数可以绘制散点图。这里使用R自带的数据`mtcars`, 先理解数据的结构才能更好的理解图形的结构。
```R
plot(x = mtcars$wt, y = mtcars$mpg)
```
![image from author](https://user-images.githubusercontent.com/110228235/185853929-1132c374-8cfb-4d6e-bdd7-32e0838c7f7c.png)

也可以使用`ggplot2`绘制散点图。
```r
ggplot(mtcars, aes(x = wt, y = mpg)) + geom_point()
```
![image from author](https://user-images.githubusercontent.com/110228235/185857013-25efa4eb-b6e0-4bc6-b556-edc51c0051db.png)

## 2.1 绘制折线图
同样以可以使用`plot()`函数绘制折线图，相较与散点图，多了一个参数`type='l'` (*注意这里面是字母line的缩写，不是数字一*)
```r
plot(x = pressure$temperature, y = pressure$pressure,type = 'l')
```
![image from author](https://user-images.githubusercontent.com/110228235/185859506-a7f96de2-6556-4f91-ad94-2f65cc4711d4.png) 
  
像图中添加数据点或者多条折线，则需先用`plot()`函数先绘制一条折线，再通过`points()`函数和`lines()`函数分别添加数据点和更多折线：
```r
plot(x = pressure$temperature, y = pressure$pressure,type = 'l')
points(x = pressure$temperature, y = pressure$pressure)
lines(x = pressure$temperature, y = pressure$pressure/2, col='red')
points(x = pressure$temperature, y = pressure$pressure/2,col = 'red')
```
  
![image from author](https://user-images.githubusercontent.com/110228235/185860328-79bd59a0-97ec-4c38-9d37-1ad80ffb2b66.png)
  
同样也可以使用`ggplot2`绘制折线图
```r
ggplot(pressure, aes(x = temperature, y = pressure)) + geom_line() + geom_point()
```

![image](https://user-images.githubusercontent.com/110228235/185860501-19aa4ae6-9a3f-46ad-a572-2be6d223ea43.png)
  
## 2.3 绘制条形图
使用`barplot()`函数绘制条形图，第一个向量用来设定条形的高度，第二个向量用来设定每个条形对应的标签（可选）  
如果向量中的元素已被命名，系统会自动使用元素的名字作为条形标签：
```r
barplot(BOD$demand, names.arg = BOD$Time, col=c('red','skyblue','pink','yellow','green','purple'))
```
![image](https://user-images.githubusercontent.com/110228235/185861667-ce76e423-4916-42ba-b75b-4049348d4913.png)

同样也可以使用`ggplot2`绘制条形图，但是会将x当成连续型变量，所以导致`6`空了。
```R
ggplot(BOD, aes(x=Time, y=demand)) + geom_bar(stat='identity')
```
  
需要将其转化为离散型变量。使用`factor()`函数。
```r
ggplot(BOD, aes(factor(Time), demand)) + geom_bar(stat = 'identity')
```
x为连续型变量 | x为离散型变量
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/110228235/185862128-a5c33955-be84-4dd4-a2bf-ae51215a9cfa.png) | ![image](https://user-images.githubusercontent.com/110228235/185862679-93c22ef4-9a22-4dbf-a104-2b1980c3e784.png)
  
  
## 2.4 绘制直方图
使用`hist()`函数绘制直方图，使用时需要传递一个向量。
```r
hist(mtcars$mpg)
# 通过breaks参数指定大致组距
hist(mtcars$mpg, breaks = 10)
```
没有breaks参数            |  breaks参数为10
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/110228235/185864322-cfc9a092-8c86-4c52-aae3-21ede133c502.png) | ![image](https://user-images.githubusercontent.com/110228235/185865855-a94f62fb-9f24-4f55-b6de-53b8c4685231.png)
  
`ggplot`绘制直方图：
```r
ggplot(data = mtcars, aes(x = mpg)) + geom_histogram(binwidth = 3)
```
![image](https://user-images.githubusercontent.com/110228235/185866070-78b39c08-cbc7-4521-937a-d9e6e466fabe.png)

## 2.5 绘制箱线图
使用`plot()`函数也能绘制箱线图，使用方式与绘制散点图相似，但是数据结构不同。可以使用`View()`查看数据结构。
```r
plot(ToothGrowth$supp, ToothGrowth$len)
```
```r
boxplot(len ~ supp, data = ToothGrowth)
```
两代码绘制的结果近乎完全相同，除了标签。
![image](https://user-images.githubusercontent.com/110228235/185870019-b8b43e63-e47b-4a31-a8bc-610247726741.png)
  
`ggplot`同样也能绘制箱线图：
```r
ggplot(ToothGrowth, aes(supp, len)) + geom_boxplot()
```
![image](https://user-images.githubusercontent.com/110228235/185870567-b5f10408-dfc6-4b74-8ef6-cd3f491de656.png)
  
当两个参数向量包含在同一数据框中时，也可以使用`boxplot()`函数在x轴上进行变量组合：
```r
boxplot(len ~ supp + dose, data = ToothGrowth)
```
同样也可以使用`ggplot`绘制变量组合的箱线图：
```r
ggplot(ToothGrowth, aes(x=interaction(supp,dose), y=len)) + geom_boxplot()
```
boxplot | ggplot
:-------------------------:|:-------------------------:
![image](https://user-images.githubusercontent.com/110228235/185871519-3005774c-d18a-43fc-957e-61064c508307.png) | ![image](https://user-images.githubusercontent.com/110228235/185872547-613d44c5-6e6a-4b3b-9774-a632e517d3d9.png)

