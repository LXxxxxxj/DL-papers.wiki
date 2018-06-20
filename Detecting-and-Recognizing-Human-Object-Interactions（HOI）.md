论文：[https://arxiv.org/pdf/1704.07333.pdf](https://arxiv.org/pdf/1704.07333.pdf)
# Introduction
* 图像理解——人与物体的交互动作，用三元组<**human, verb, object**>来表示
* 根据**human appearance**来估计目标对象的可能位置
* 数据集：V-COCO（26%），HICO-DET（27%）
* 评价标准：role AP, Average Precision on a triplet
* 速度：135ms / image
# Architecture
* 以Fast/Faster R-CNN为基础框架
