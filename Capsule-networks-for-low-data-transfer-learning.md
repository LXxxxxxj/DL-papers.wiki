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
  1. 两个卷积层（原capsule无），精度没有显著提高，但是网络速度快了3倍，但是会有不稳定问题
  2. 三个全连接层（与原capsule同）
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-97df6114a18d2155.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 第二个decoder网络：将digit capsule层的输出decode成10张36*36的图片，其中两张最好的被结合在一起作为原图的重建图片
  1. 一共**11张**图片
  2. 建立了10个one-hot编码，每个激活一个capsule(分段重建)
  3. 用3个全连接层来重建
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-89221a9d7e28ebaf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 第二个encoder网络：
  1. 没有使用动态路由->没有两个相邻的capsule层，只有一个Primary Cap层 
  2. primary capsule层后接两个全连接层
  3. 最后一个全连接层的输出160->reshape成16*10的capsule向量
  4. 输入是第二个decoder网络输出的11张图片
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-f53a696cea854625.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 网络结构
  1. 两个encoder + 两个decoder
  2. 两个loss函数：原capsule网络的**main loss**(margin loss+0.005*reconstruction loss),memo encoder-decoder的**memo loss** 
  3. Pre-training：前“1000”次迭代时，只优化main loss，“1000”次迭代后，两个loss同时优化。
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4a86ea70c043df1b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Methods
* 三个网络：
  1. 普通CNN：三个卷积层，两个全连接层，softmax输出
  2. 原capsule网络
  3. generative capsule network
* 三个数据集：
  1. multiMNIST：由MNIST数据集的两张图片重叠得到
  2. subMMNIST：只包含9个数字，一个测试集包含九个数字，另一个包含10个
  3. ldMMNIST：有一个数字只有少量训练样本
  4. 训练过程：先在subMMNIST数据集上训练，然后转到另外两个训练集，测量速度和精度
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-7bb1bbe9993bcac8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Experimental results
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-721cd2c6a1e39fdd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-ef31378d1b3b283b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)