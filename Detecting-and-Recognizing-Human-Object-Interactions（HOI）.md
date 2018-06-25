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
* 以Fast/Faster R-CNN为基础框架
## Model Components
* **Object Detection** 
  1. 与Faster R-CNN相同
* **Action Classification**
* **Target Localization**
* **Interaction Recognition**
## Multi-task Training