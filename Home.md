### deeplearning4chatbot
#### models
* 分类模型
  * Embedding->GRU->CrossEntropy
* 检索式对话模型
  * Embedding->GRU_1 -> Merge -> GRU2
  * Embedding->GRU_1 -> Merge -> GRU2 -> Cosine -> hinge Loss
  * Embedding->GRU_1 -> Merge -> GRU2
  * Embedding->GRU_1 -> Merge -> GRU2 -> Cosine -> hinge Loss
  * ......
* 产生式对话模型
  * Embedding->GRU_1 -> Merge -> GRU2
  * Embedding->GRU_1 -> Merge -> GRU2 -> GRU_3 -> CrossEntropy Loss
  * Embedding->GRU_1 -> Merge -> GRU2
  * Embedding->GRU_1 -> Merge -> GRU2 -> GRU_3 -> CrossEntropy Loss
  * ......