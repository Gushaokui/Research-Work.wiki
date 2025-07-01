# Topic Model

### Wu X, Nguyen T, Luu A T. A survey on neural topic models: methods, applications, and challenges[J]. Artificial Intelligence Review, 2024, 57(2): 18. [pdf](https://arxiv.org/pdf/2401.15351)
这篇综述系统梳理了神经主题模型（NTM）的发展与前沿，介绍了基于深度学习的主题建模方法、主流结构（如VAE、嵌入、图神经网络、对抗/对比学习等）、及其在文本分析、生成和推荐等领域的应用优势。文章指出，NTM相比传统主题模型具备更好的灵活性和可扩展性，但仍面临评价体系不统一、低质量话题、超参数敏感等挑战。作者还提出了更贴合语义的多样性评价新指标（TSD），并展望了未来需在评价标准、模型泛化和实用性等方面进一步突破。

### Liu L, Huang H, Gao Y, et al. Neural variational correlated topic modeling[C]//The World Wide Web Conference. 2019: 1142-1152. [pdf](https://dl.acm.org/doi/abs/10.1145/3308558.3313561)
这篇文章提出了Neural Variational Correlated Topic Model，通过引入Centralized Transformation Flow方法，将传统假设独立的各主题向量转化为能够捕捉全协方差关系的相关主题向量，从而有效建模主题之间的相关性，解决了现有神经变分主题模型无法表达主题相关性的局限。作者还提出了变换流下界来优化训练目标。实验在20News和RCV1等数据集上显示，该方法不仅提升了主题建模的困惑度（perplexity）和主题连贯性（coherence），还在文档分类任务中优于多个主流基线方法，证明了其在建模主题相关性和提升文本分析效果上的有效性。

### Yang L, Wu F, Gu J, et al. Graph attention topic modeling network[C]//Proceedings of the web conference 2020. 2020: 144-154. [pdf](https://dl.acm.org/doi/abs/10.1145/3366423.3380102)
这篇文章提出了一种全新的图注意力主题建模网络，通过将文档-词语结构建模为二分图，并结合图神经网络中的注意力机制，实现了对词共现关系和词向量语义相似性的统一建模。与传统主题模型相比，该方法用带参数共享的推断函数取代了海量隐变量推断，显著缓解了过拟合与推断复杂度高的问题，还克服了LDA等模型无法有效捕捉主题相关性的缺陷。实验结果显示，GATON在主题连贯性、文本分类以及词向量质量等多个评测任务上均优于主流基线模型，验证了其在提升主题发现效果和实用性的有效性。

### Nguyen T, Luu A T. Contrastive learning for neural topic model[J]. Advances in neural information processing systems, 2021, 34: 11974-11986. [pdf](https://proceedings.neurips.cc/paper/2021/hash/6467c327eaf8940b4dd07a08c63c5e85-Abstract.html)
这篇文章提出了一种对比学习神经主题模型的新方法，创新性地将对比学习目标与神经主题模型的训练目标联合优化，通过自适应控制正负样本的关系，使模型更好地捕捉文档间的语义相似性和区分性。作者设计了一种基于 tf-idf 的单词级采样策略来高效生成正负样本，并证明相比以往对抗式主题建模，能够更合理地利用相似文档关系、支持外部信息的引入。实验结果显示，该方法在多个基准数据集上的主题连贯性均优于现有主流神经主题模型，同时提升了下游文本分类任务的性能，有效改善了传统神经主题模型在捕捉主题语义和模型泛化性方面的不足。

### Meng Y, Zhang Y, Huang J, et al. Topic discovery via latent space clustering of pretrained language model representations[C]//Proceedings of the ACM web conference 2022. 2022: 3143-3152. [pdf](https://dl.acm.org/doi/abs/10.1145/3485447.3512034)
这篇文章提出了一种基于PLM表征的主题发现新方法，针对传统主题模型无法有效建模词序信息、难以利用外部知识、推断效率低等问题，作者设计了TopClus框架，首先将PLM的高维文本嵌入投影到低维球面空间，并在该空间中联合学习主题-词与文档-主题分布，通过自注意力机制提升文档嵌入质量，实现潜在空间的聚类优化。实验表明，该方法无需概率推断、易于训练，能够显著提升主题的连贯性和多样性，并在文档主题表征上超过主流主题建模方法，有效突破了传统主题模型的多项核心瓶颈。

### Churchill R, Singh L, Ryan R, et al. A guided topic-noise model for short texts[C]//Proceedings of the ACM Web Conference 2022. 2022: 2870-2878. [pdf](https://dl.acm.org/doi/abs/10.1145/3485447.3512007)
这篇文章提出了一种面向短文本的半监督主题建模方法（GTM），通过让用户预先设定感兴趣的种子主题和少量关键词，结合交互式扩展和新颖的采样算法，有效引导主题生成过程，同时结合噪声判别器过滤社交媒体等领域中常见的无关噪声词。该方法不仅能显著提升低频或分散的领域主题的召回率和完整性，还能发现漏掉的新主题，实验结果在多项社交媒体推文和调查问卷数据上显示，GTM在主题多样性、召回率和信息量等指标上均优于主流无监督和半监督基线模型，极大改善了传统主题模型在短文本下噪声多、指导性弱、主题不全等问题。

### Wang D, Xu Y, Li M, et al. Knowledge-aware Bayesian deep topic model[J]. Advances in Neural Information Processing Systems, 2022, 35: 14331-14344. [pdf](https://proceedings.neurips.cc/paper_files/paper/2022/hash/5c60ee4d6e8faf0f3b2f2701c983dc8c-Abstract-Conference.html)
这篇文章提出了一种知识感知的贝叶斯深度主题模型，创新性地将先验领域知识（如人工构建的主题树或知识图谱）与深层嵌入式主题建模方法结合起来，通过将文档与预定义的主题树在同一嵌入空间中联合建模，并利用图神经网络（GCN）和变分推断优化，使主题建模过程能够自动整合、修正和补充先验结构，从而克服了传统主题模型无法有效利用外部知识、结构僵化和主题解释性不强的问题。实验表明，该方法不仅提升了主题的可解释性与一致性，还能根据实际语料自动完善和细化主题体系，在主题质量和文档分类等任务上均优于现有主流方法，展现了高效、灵活和泛化能力强的特点。

### Zhang D C, Lauw H. Meta-complementing the semantics of short texts in neural topic models[J]. Advances in Neural Information Processing Systems, 2022, 35: 29498-29511. [pdf](https://proceedings.neurips.cc/paper_files/paper/2022/hash/bda5c35eded86adaf0231748e3ce071c-Abstract-Conference.html)
这篇文章提出了一种元补全主题模型，通过引入元学习和语义补全机制，解决了现有主题模型在短文本（如社交媒体、新闻标题等）上因词共现稀疏导致主题质量差的问题。其核心思想是利用长文本中学到的丰富语义，设计对比学习和缺失语义补全模块，将长文档的语义迁移到短文档，提升短文本的主题分布表达力。同时，该模型可以灵活整合预训练词向量和文档网络等外部信息。实验结果显示，MCTM在短文本分类、主题连贯性、困惑度和链接预测等多项任务上均显著优于现有主流模型，特别有效提升了短文本的主题建模质量。

### Zhang D C, Ying R, Lauw H W. Hyperbolic graph topic modeling network with continuously updated topic tree[C]//Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining. 2023: 3206-3216. [pdf](https://dl.acm.org/doi/abs/10.1145/3580305.3599384)
这篇文章提出了一种超曲面图主题建模网络，创新性地将超曲面图神经网络与主题树结构相结合，能够同时建模文档间的网络层级结构和文本内容的语义层级结构。通过在超曲面空间中构建双层文档图和连续更新的主题树，HGTM不仅实现了文档网络层次的表达，还捕捉了主题的多层次语义，使得主题更具可解释性。实验结果表明，该方法在文档分类、主题建模等任务上显著优于主流平面主题模型、层次主题模型和其它图主题模型，尤其在大规模文档网络上的表现更为出色，充分验证了其在捕捉网络与语义双层结构和提升主题发现质量方面的有效性。

### Wu X, Dong X, Nguyen T T, et al. Effective neural topic modeling with embedding clustering regularization[C]//International Conference on Machine Learning. PMLR, 2023: 37335-37357. [pdf](https://proceedings.mlr.press/v202/wu23c.html)
这篇文章提出了一种嵌入聚类正则化主题模型（ECRTM），针对现有神经主题模型普遍存在的主题塌缩（即不同主题语义高度重合、难以区分）问题，创新性地引入了嵌入聚类正则化（ECR）：该方法通过将每个主题嵌入强制作为一个独立词嵌入聚类的中心，使不同主题能覆盖不同的词语语义区域，从而有效避免主题聚合和重复。与以往只最小化重构误差的神经主题模型不同，ECRTM将主题建模目标与聚类正则化目标联合优化，在多个数据集上的实验结果显示，该方法极大提升了主题的多样性与连贯性，文档-主题分布的区分度，以及文本分类等下游任务的表现，全面优于主流的神经主题模型和概率主题模型。



# Long Text Summarization

### Zhang H, Yu P S, Zhang J. A systematic survey of text summarization: From statistical methods to large language models[J]. ACM Computing Surveys, 2025, 57(11): 1-41. [pdf](https://dl.acm.org/doi/abs/10.1145/3731445)
这篇文章系统性调研了文本自动摘要领域的发展脉络，全面回顾了从传统统计方法、深度学习方法、预训练语言模型（PLM）微调到当前大语言模型（LLM）时代的研究进展。文章不仅梳理了各类主流方法、评价指标与常用数据集，还首次系统总结了LLM时代在摘要任务上的最新建模、评测与基准研究，深入讨论了不同范式的优缺点、当前面临的挑战及未来趋势。该综述为研究者理解文本摘要领域的历史演变、当前热点和未来方向提供了权威参考。


# Dataset & Benchmark

### 20NewsGroups is a collection of newsgroup documents that consists of 11,314 training and 7,531 testing articles. [link](http://qwone.com/jason/20Newsgroups)

### Reuters RCV1-v2 is a huge dataset that consists of Reuters newswire stories with 794,414 training and 10,000 testing cases. [link](http://trec.nist.gov/data/reuters/reuters.html)

### Reuters-21578, Reuters for short, contains about 10,000 documents. [link](http://www.daviddlewis.com/resources/testcollections/reuters21578/)

### Wikitext-103 is a version of WikiText dataset, which includes about 28500 articles from Good and Featured section on Wikipedia. [pdf](https://arxiv.org/abs/1609.07843)

### IMDb movie reviews have 50000 movie reviews for analytics. Each review in the corpus is connected with a sentiment label, which we use as the external variable for our topic model. [pdf](https://aclanthology.org/P11-1015.pdf)

### Twitter [pdf](https://dl.acm.org/doi/abs/10.1145/3485447.3512007)

### 




