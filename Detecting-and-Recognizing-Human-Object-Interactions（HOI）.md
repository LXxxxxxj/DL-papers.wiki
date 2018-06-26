论文：[https://arxiv.org/pdf/1704.07333.pdf](https://arxiv.org/pdf/1704.07333.pdf)
# Introduction
* 图像理解——人与物体的交互动作，用三元组<**human, verb, object**>来表示
* 根据**human appearance**来估计目标对象的可能位置
  * 主要根据 person’s appearance 来给出action的**类别概率**及**关联物体的位置**。使用了 Faster R-CNN 检测框架，对于含有人的一个候选区域 RoI， human-centric recognition 分支进行 action classification 和 action 关联的物体位置的 density estimation。密度估计器给出一个4维的高斯分布，对于每个 action type，主要对人和物体的相对位置进行建模。这种预测纯粹基于 person appearance
* 数据集：V-COCO（26%），HICO-DET（27%）
* 评价标准：role AP, Average Precision on a triplet
* 速度：135ms / image
* 检测效果：
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-694d0ae93bad454e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
# Method
## 模型框架
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-3cbb2c861bb648a2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* 以Fast/Faster R-CNN为基础框架，三个分支：
  1. object detection branch，与原来Faster R-CNN相同，用来提取特征，计算class score
  2. human-centric branch，核心，仅根据人的appearance来分类动作和计算目标物体的位置，输出action score和一个**四维**的概率密度矩阵
  3. interaction branch，可选，同时考虑人和目标物体
* 目标是检测和识别三元组<human, verb, object>
* bh：包含人的候选框； bo：包含与人相关的物体的候选框，都是使用**RPN网络**提取出来的
* 通过一个**triplet score**来扩展Faster R-CNN
<br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-4cdae881e8a4cb14.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  1. ![https://latex.codecogs.com/gif.latex?s_h%5Ea](https://latex.codecogs.com/gif.latex?s_h%5Ea)表示人具有动作a的score
  2. ![https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea](https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea)根据人的appearance（human/action pair）来预测的目标物体的位置
  3. ![https://latex.codecogs.com/gif.latex?g_%7Bh%2Co%7D%5Ea](https://latex.codecogs.com/gif.latex?g_%7Bh%2Co%7D%5Ea)由![https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea](https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea)计算得到，表示候选框bo中的物体是与人交互的真实物体的概率
## Model Components
* **Object Detection** 
  1. 与Faster R-CNN相同
  2. 首先，RPN网络产生候选框
  3. 然后，对于每个候选框，使用RoiAlign提取特征，进行分类和回归计算，得到一组固定尺寸的新的候选框，每个候选框对应着一个score(so/sh)
* **Action Classification**
  1. human-centric branch的第一个作用，对每个候选框bh和action分配一个![https://latex.codecogs.com/gif.latex?s_h%5Ea](https://latex.codecogs.com/gif.latex?s_h%5Ea)
  2. 使用RoiAlign从bh中提取特征，为每一个action预测一个score
  3. 一个人可以同时做很多件事，所以输出层使用多个sigmoid函数来计算score
  4. 训练目标：最小化ground-truth action labels和score ![https://latex.codecogs.com/gif.latex?s_h%5Ea](https://latex.codecogs.com/gif.latex?s_h%5Ea)之间的交叉熵损失
* **Target Localization**
  1. human-centric branch的第二个作用，根据人的appearance来计算目标物体的位置
  2. 计算精确位置很困难，所以**对可能位置估计一个密度矩阵**
  3. 使用高斯方程来建模，均值根据人和action来计算，标准差：超参数，设为0.3
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-dd3537d5bcd488c8.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  4. g衡量了bo和预测的位置![https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea](https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea)之间的兼容性，bo|h是根据bh对bo的编码
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-13ab51ae41301796.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
  5. 训练目标：最小化![https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea](https://latex.codecogs.com/gif.latex?%5Cmu%20_h%5Ea)和bo|h之间的L1损失
  6. 结果
  <br>![image.png](https://upload-images.jianshu.io/upload_images/10860788-97d519da311a57fc.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* **Interaction Recognition**
  1. 考虑目标物体的appearance，使用![https://latex.codecogs.com/gif.latex?s_%7Bh%2Co%7D%5Ea](https://latex.codecogs.com/gif.latex?s_%7Bh%2Co%7D%5Ea)替换![https://latex.codecogs.com/gif.latex?s_h%5Ea](https://latex.codecogs.com/gif.latex?s_h%5Ea)
  2. 从bo和bh中同时提取特征（RoiAlign），**相加**，预测A个score
## Multi-task Training
* 三个分支同时训练
* 总体损失，所有损失求和，包括
  1. 分类回归损失
  2. action分类，目标定位损失（交叉熵+L1）——human-centric branch
  3. action分类损失——interaction branch
* human-centric branch最多计算16个box bh，interaction branch仅考虑正样本
* human-centric branch中的action分类损失的权重是2，其余都是1
## Cascaded Inference
* 目标：根据![https://latex.codecogs.com/gif.latex?S_%7Bh%2Co%7D%5Ea](https://latex.codecogs.com/gif.latex?S_%7Bh%2Co%7D%5Ea)找到高分三元组。
* 不同点：Object Detection Branch产生的新的box输入后面两个分支
