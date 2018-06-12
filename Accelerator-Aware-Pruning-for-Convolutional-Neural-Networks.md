# Abstract
* 嵌入式环境：
  1. prune(修剪)：将不重要的权重置零——未考虑FPGA/ASIC加速器架构 （internal buffer mis-alignment and load imbalance）
  2. 本文：a pruning scheme that reflects accelerator architectures
* 条件约束：In the proposed scheme, pruning is performed so that the same number of weights remain for each weight group corresponding to activations fetched simultaneously.？？？