论文：Learning a Similarity Metric Discriminatively, with Application to Face Verification(2005 cvpr)
# 介绍
Siamese网络是一种相似性度量方法，当类别数多，但每个类别的样本数量少的情况下可用于类别的识别、分类等。传统的用于区分的分类方法是需要确切的知道每个样本属于哪个类，需要针对每个样本有确切的标签。而且相对来说标签的数量是不会太多的。当类别数量过多，每个类别的样本数量又相对较少的情况下，这些方法就不那么适用了。其实也很好理解，对于整个数据集来说，我们的数据量是有的，但是对于每个类别来说，可以只有几个样本，那么用分类算法去做的话，由于每个类别的样本太少，我们根本训练不出什么好的结果，所以只能去找个新的方法来对这种数据集进行训练，从而提出了siamese网络。siamese网络从数据中去学习一个相似性度量，用这个学习出来的度量去比较和匹配新的未知类别的样本。这个方法能被应用于那些类别数多或者整个训练样本无法用于之前方法训练的分类问题。
# 网络结构
![Siamese Architecture](https://upload-images.jianshu.io/upload_images/10860788-6f7b37d3cfbe9ff1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
<br>上图是论文中的网络结构图，左右两边两个网络是**完全相同的网络结构，它们共享相同的权值W**，输入数据为一对图片(X1,X2,Y)，其中Y=0表示X1和X2属于同一个人的脸，Y=1则表示不为同一个人。即相同对为(X1,X2,0)，欺骗对为(X1,X2’,1)。针对两个不同的输入X1和X2，分别输出低维空间结果为Gw(X1)，Gw(X2)，它们是由X1，X2经过网络映射得到。然后将得到的这两个输出结果使用能量函数Ew(X1,X2)进行比较。
![image.png](https://upload-images.jianshu.io/upload_images/10860788-5b10b126d20c135f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# 损失函数
假设损失函数只和输入和参数有关，那么损失函数的形式为：


