# 美团机器学习实践 - 第14章：深度学习在NLP中的应用 (Deep Learning in NLP)

> **核心观点**：自然语言处理（NLP）是人工智能皇冠上的明珠。从理解用户的每一次搜索，到读懂每一条评论，NLP 技术渗透在美团业务的方方面面。

随着深度学习的发展，NLP 从基于规则和统计的方法全面转向了基于神经网络的方法，尤其是在 BERT 出现后，各项任务的效果都得到了质的飞跃。

## 1. 文本表示 (Text Representation)

让机器理解语言的第一步是将文本转化为向量（Vector）。

*   **静态词向量**: Word2Vec (Skip-gram, CBOW), GloVe。
    *   *缺点*: 无法解决一词多义问题（如“苹果”既是水果也是手机）。
*   **动态词向量 (Contextual Embeddings)**: ELMo, BERT, GPT。
    *   **Meituan BERT (MT-BERT)**: 美团基于海量的业务语料（用户评论、搜索日志、商家描述）对 BERT 进行了增量预训练（Domain-Adaptive Pretraining）。这使得模型能理解 O2O 领域的特有词汇（如“炸鸡啤酒”、“撸串”的语义关联）。

## 2. 核心任务与模型

### 2.1 文本分类 (Text Classification)
应用场景：情感分析、意图识别、垃圾广告过滤。
*   **FastText**: 简单高效，适合作为 Baseline。
*   **TextCNN**: 利用卷积神经网络提取局部特征（N-Gram），并行计算速度快。
*   **TextRNN (BiLSTM)**: 擅长捕捉长距离依赖关系。
*   **R-CNN**: 结合了 RNN 的序列建模能力和 CNN 的池化机制。
*   **BERT Fine-tuning**: 目前工业界的 SOTA（State of the Art）方案，效果最好但计算成本高。

### 2.2 语义匹配 (Semantic Matching)
应用场景：搜索相关性（Query vs POI）、智能客服问答（Question vs FAQ）。
*   **表示型 (Representation-based)**: 如 **DSSM (Deep Structured Semantic Models)**。
    *   双塔结构，分别编码 Query 和 Doc，最后计算余弦相似度。
    *   *优点*: 适合大规模离线向量索引，检索速度快。
*   **交互型 (Interaction-based)**: 如 **ESIM, BERT-Interaction**。
    *   让 Query 和 Doc 的词与词之间进行 Attention 交互。
    *   *优点*: 精度更高，但计算量大，通常用于精排阶段。

### 2.3 序列标注 (Sequence Labeling)
应用场景：命名实体识别 (NER)、分词、词性标注。
*   **BiLSTM-CRF**: 经典架构。BiLSTM 提取特征，CRF 学习标签转移规则（如“B-LOC”后面不能接“I-ORG”）。
*   **BERT-CRF**: 利用 BERT 强大的上下文表征能力，进一步提升 NER 效果。

## 3. 典型应用

### 3.1 智能客服 (Smart Customer Service)
*   **任务**: 自动回答用户的常见问题（如“退款进度”、“骑手位置”）。
*   **流程**:
    1.  **意图识别**: 判断用户是想查单、催单还是投诉。
    2.  **槽位填充 (Slot Filling)**: 提取关键信息（订单号、时间）。
    3.  **答案检索/生成**: 匹配知识库中最相似的问题。

### 3.2 智能写作 (NLG)
*   **商家回复生成**: 自动生成礼貌得体的评论回复。
*   **推荐理由生成**: 根据商家的特色标签（“环境优雅”、“老字号”），自动生成吸引人的推荐文案展示在 Feed 流中。

## 4. 总结

深度学习让 NLP 技术从“关键词匹配”进化到了“语义理解”。BERT 等预训练模型的工业化落地，极大地降低了下游任务的标注成本和开发门槛，使得 NLP 能力像水电一样赋能各项业务。
