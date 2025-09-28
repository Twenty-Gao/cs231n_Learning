Image Classification : A core task in Computer Vision

the semantic gap.(语义鸿沟)

data -driven approach: 

1.我们抓取大量的图片的数据集等等，

2.use machine learning to train a classifier

3.evaluate the classifier on new images

first classifier : nearest neighbor（最近邻）

we have two functions ： one is train ,the other is predict

一个叫做CIFRA-10的数据集：

10 classes ; 50,000 training images; 10,000 testing images;

k近邻算法：

instead of copying label from nearest neighbor ,take majority vote from k closest points.



  Hyperparameters 超参数：这是没有办法直接从数据中学习到的；

what is the difference  between the training and the validation set?

so ,if you think about the k_nearest neighbor classifier 

k_nearest neighbor no images never used:

- very slow at test time 

- distance metrics on pixels are not informative 

  k_nearest 还有一个问题叫做维度灾难；它有点像是用训练数据把样本空间分成几块。假设一维空间中有4个点，那么二维中要达到与一维一样的稠密度的话，就需要4的平方根同理三维需要4的三次方个；数据量成指数增加；

  ![image-20250928103640744](C:/Users/Lexus_Twenty/AppData/Roaming/Typora/typora-user-images/image-20250928103640744.png)

这里四张图明显不同，但是计算出来的l2距离相等，所以只用l2无法很好的区分这些图片之间的差异；