论文：[https://arxiv.org/pdf/1804.10172.pdf](https://arxiv.org/pdf/1804.10172.pdf)
# Abstract
* 提出了基于capsule的体系结构——generative capsule network，用于low-data迁移学习
* 达到相同的精度时，比CNN**快**25倍
  * 测量方法：缺少了一个数字的multiMNIST数据集作为训练集，训练达到最大精度后，在训练集中加入1-100个缺失数字的example，然后测试达到差不多的精度水平所需要的batches数
  * multiMNIST数据集：识别出两个重叠的数字图像中的两个数字
* **准确度提高**
# Architectures
**The generative capsule architecture——memo architecture**
* 用原capsule网络的digit capsule层来memo reconstruction
* 第一个encoder网络：与原capsule结构类似，不同的是：
  1. 两个卷积层；
  2. LeakyReLU激活函数
  3. Conv2层->PrimaryCaps：ReLU activation
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-0115ff4aff978127.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 第一个decoder网络：将digit capsule层的输出decode成1张36*36的图片
  1. 两个卷积层（原capsule无）
  2. 三个全连接层（与原capsule同）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-97df6114a18d2155.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 第二个decoder网络：将digit capsule层的输出decode成10张
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-89221a9d7e28ebaf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f53a696cea854625.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4a86ea70c043df1b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Methods
# Experimental results