# Research 1 - 从机器学习到深度学习

> [!NOTE]
> 预计耗时：120 天

## 学习目的

如果你选择偏科研方向，意味着你未来可能想做科研、进实验室、争取保研，或者只是单纯对人工智能底层原理感兴趣。

在前三轮学习中，你已经掌握了 Python 编程基础、爬虫以及基本的数据分析。

人工智能领域主要分为两大方向：计算机视觉和自然语言处理。

无论是 CV、NLP 还是其他方向，模型训练都离不开共同的核心理论基础：反向传播算法。

诚然，使用 PyTorch 等现代的深度学习框架可以有效简化实现过程；但对科研而言，理解底层依然是必要的。

学完 Research 1 后，恭喜你，你已经具备复现顶会论文的基础能力。

从功利的角度出发，你已经可以去其他实验室面试了。

> [!TIP]
> 西二在线的负责老师可以作为保底。

$\color{red}{\text{如果你觉得 Research 1 入手晦涩难懂，这很正常。}}$

$\color{red}{\text{但是这是进实验室最基本的要求，大家都是这么学过来的。}}$

## 学习内容

从经典机器学习到深度学习。

- 经典机器学习：逻辑回归、决策树、SVM、Random Forest、XGBoost（理解原理 / 会调库）；KNN、Softmax Classifier（需动手实现）
- 训练与泛化基本功：过拟合与欠拟合、L1 / L2 正则化、SGD / Momentum / Adam / AdamW、学习率调度、梯度裁剪、权重初始化（Xavier / He）、BatchNorm / LayerNorm / Dropout
- 架构与表示：CNN、ResNet（残差连接）、RNN、LSTM、GAN（理解原理）、Transformer / ViT、位置编码 / RoPE
- 前沿与多模态：自监督学习、DDPM、CLIP、DINO
- 任务与方向认知（了解即可）：CV 下游任务（目标检测、语义/实例分割）；NLP 现代基础（BPE 分词、BERT vs GPT、KV Cache、LoRA / PEFT）
- 评价指标与实验方法：Precision / Recall / F1 / ROC-AUC / IoU / mAP、交叉验证、消融实验、固定随机种子复现、TensorBoard / WandB / SwanLab

## 学习要求

本轮学习内容对新手而言挑战较大，尤其是首次接触全英文课程的同学。这正是我们希望你优先克服的难题。在人工智能领域，英文阅读能力不是加分项，而是必备技能，因为绝大多数前沿论文、官方文档和高质量社区讨论都以英文为载体。我们鼓励你勇敢面对这一挑战，并善用工具辅助学习。

此外，本轮需要一些前置知识：线性代数、微积分、NumPy 以及 Python 编程。

后两者已经在前几轮涉及；若前两者在学校课程中尚未开设（例如大一同学通常会在高数下学期接触偏导数），可以参考下一节的推荐教程。

对于与深度学习思想差异较大的传统机器学习算法，只需要理解其原理和使用场景即可，无需从零实现。

## 推荐教程与参考资料

### Sklearn

[scikit-learn](https://scikit-learn.org/stable/)

### CS231n

学习机器学习需要有一定的数学知识作为基础。

#### 注意事项

求求了，好好看文档，不要再俺寻思然后从零手搓了😃

作业有官方提供的框架，直接在给好的框架上写就好了。

#### 前置知识

1. 前三轮知识：尤其是 NumPy、Pandas 和 Matplotlib。Python 基础不必多说；学习爬虫的作用主要是让你在未来进行人工智能研究时，具备补全数据或爬取所需数据的能力。
2. 多元函数复合求导（求偏导）：具体内容在高等数学 B 下学期讲授，可参考[宋浩高等数学](https://www.bilibili.com/video/BV1Eb411u7Fw?spm_id_from=333.788.videopod.episodes&vd_source=0272bb7dd0d8d9302c55fc082442b9e3&p=96)，直到能够完成一些简单的求偏导计算。
3. 线性代数：计算机专业的同学大一上已经开设线性代数课程。无论对于已学或未学的同学，都可以参考[线性代数的本质](https://www.bilibili.com/video/BV1Ys411k7yQ/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)系列视频加深对线性代数的理解；如果希望更成体系，可以配合 [MIT 18.06](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/) 学习。
4. NumPy：作业将大量使用 NumPy 进行向量化（Vectorization）计算。请务必完成 [CS231n 官方 NumPy 教程](https://cs231n.github.io/python-numpy-tutorial/)。对于不熟悉的 API，学会使用搜索引擎和大语言模型工具进行查询。
5. 矩阵求导：这是理解反向传播数学原理的关键。不必畏惧，你只需掌握基础的求偏导知识即可入门。推荐通过以下资源学习：
   - [B 站视频教程](https://www.bilibili.com/video/BV1av4y1b7MM/)
   - [知乎文章讲解](https://zhuanlan.zhihu.com/p/273729929)
   - [Matrix Calculus for Deep Learning](https://explained.ai/matrix-calculus/)：从标量一路推到矩阵，比单篇科普文章系统
   - [The Matrix Cookbook](https://www.math.uwaterloo.ca/~hwolkowi/matrixcookbook.pdf)：查表用，不必通读

需要注意，关于 torch 的知识并不需要你提前掌握，assignment 2 的最后一个 lab 应该会有给出教程。

但是以防万一，这里还是给出一些补充材料：

- [PyTorch 60 分钟入门](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html)：官方教程，比速成材料更成体系
- [PyTorch Autograd 机制](https://pytorch.org/docs/stable/notes/autograd.html)：理解自动求导，也正好回答作业 2 里「为什么需要 PyTorch」那个思考题
- [CS224n PyTorch 速成](https://colab.research.google.com/drive/1Pz8b_h-W9zIBk1p2e6v-YFYThG1NkYeS?usp=sharing)

#### CS231n 课程相关链接

Stanford CS231n: Convolutional Neural Networks for Visual Recognition

- [CS231n 2026 课程主页](https://cs231n.stanford.edu/)
- [CS231n 2026 作业页面](https://cs231n.stanford.edu/assignments.html)
- [CS231n 2026 课程笔记](https://cs231n.github.io/)
- [CS231n 2026 Assignment 1](https://cs231n.github.io/assignments2026/assignment1/)
- [CS231n 2026 Assignment 2](https://cs231n.github.io/assignments2026/assignment2/)
- [CS231n 2026 Assignment 3](https://cs231n.github.io/assignments2026/assignment3/)
- [课程中文翻译](https://zhuanlan.zhihu.com/p/21930884)（采用 Python 2.7 版本，已过时，可作为辅助理解材料）

> [!TIP]
> CS231n 的课程主页与作业页面每年更新，往年的存档页面（如 `2024/assignments.html`、`2025/assignments.html`）以及对应的 starter code 下载链接均已下线，目前只有 2026 版可以完整获取。
>
> 因此请统一使用 2026 版完成作业。往年版本的作业说明仍可在 [cs231n.github.io](https://cs231n.github.io/) 的 `assignments2024`、`assignments2025` 路径下查看，但页面里的 starter code 链接指向的是 2026 版压缩包，两者结构并不一致，不建议混用。
>
> 另外，课程笔记页面是单独维护的静态页面，无法通过修改链接查看往年笔记，当前版本即 2026 版。

#### CS231n 课程视频

1. CS231n 的 [课程视频](https://www.bilibili.com/video/BV1b1agz5ERC/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)
2. 如果觉得 CS231n 的数学推导过多，建议观看[李宏毅老师的机器学习课程](https://www.bilibili.com/video/BV1Wv411h7kN/)，该课程更侧重于从直观角度理解模型原理
3. [吴恩达老师的机器学习视频](https://www.bilibili.com/video/BV1owrpYKEtP/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)

#### 可视化与直觉

如果对卷积、注意力这些结构缺乏直观感受，可以先玩下面这几个交互式工具，比读文字快得多：

- [CNN Explainer](https://poloclub.github.io/cnn-explainer/)：逐层观察卷积核在图像上提取到了什么
- [Transformer Explainer](https://poloclub.github.io/transformer-explainer/)：实时查看注意力权重如何分配
- [TensorFlow Playground](https://playground.tensorflow.org/)：在浏览器里训练一个两层网络，直观感受分类边界的变化
- [3Blue1Brown 神经网络系列](https://www.3blue1brown.com/topics/neural-networks)：反向传播的几何直觉，B 站有[官方账号](https://space.bilibili.com/88461692)

#### 手写实现

- [Karpathy: Neural Networks Zero to Hero](https://karpathy.ai/zero-to-hero.html)：从 `micrograd` 手写反向传播，一路做到 GPT，与作业 1 的两层网络直接互补
- [CS231n 官方笔记 optimization-1](https://cs231n.github.io/optimization-1/)：反向传播的解析推导，做作业 1 之前建议先读一遍

#### 序列模型与 Transformer 相关链接

> [!TIP]
> 2026 版 CS231n 的 Assignment 3 已经改为 Transformer、自监督学习、扩散模型与 CLIP，不再包含 RNN 与 GAN。
>
> 下面这些视频用于补齐 RNN、LSTM 与 GAN 的部分，配合前面作业 3 的说明一起看。

1. [跟李沐学 AI 54 循环神经网络 RNN【动手学深度学习 v2】](https://www.bilibili.com/video/BV1D64y1z7CA/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)

2. [跟李沐学 AI 57 长短期记忆网络（LSTM）【动手学深度学习 v2】](https://www.bilibili.com/video/BV1JU4y1H7PC?spm_id_from=333.788.recommend_more_video.4&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)

3. [跟李沐学 AI GAN 论文逐段精读【论文精读】](https://www.bilibili.com/video/BV1rb4y187vD/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)

4. [跟着李沐学 AI Transformer 论文逐段精读【论文精读】](https://www.bilibili.com/video/BV1pu411o7BE/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)

5. [自监督式学习](https://www.bilibili.com/video/BV1m3411p7wD?spm_id_from=333.788.videopod.episodes&vd_source=0272bb7dd0d8d9302c55fc082442b9e3&p=46)

6. [Transformer 其实是个简单到令人困惑的模型【白话 DeepSeek-06】](https://www.bilibili.com/video/BV1C3dqYxE3q/?share_source=copy_web&vd_source=3fbbb3c2ad24817002f9c39fad247a3b)

7. [68 Transformer【动手学深度学习 v2】](https://www.bilibili.com/video/BV1Kq4y1H7FL/?p=2&share_source=copy_web&vd_source=3fbbb3c2ad24817002f9c39fad247a3b)

#### 配环境 - CS231n

学习 CS231n 需要配置环境，这里主要推荐两条路线。

- 使用 Colab

  如果你的电脑配置较低（没有 GPU），建议使用 Google Colab。

  CS231n 官方和 Google 有合作，只要你有 Google 账号，就可以直接使用 Colab 环境完成作业。

  打开 CS231n [26 Spring Assignment 1](https://cs231n.github.io/assignments2026/assignment1/) 页面，然后观看 Setup 这个视频，按照视频中的步骤操作即可。

  这里直接给出这个视频的链接：[CS231N Google Colab Assignment Workflow Tutorial](https://www.youtube.com/watch?v=DsGd2e9JNH4&source_ve_path=MjM4NTE&embeds_referring_euri=https%3A%2F%2Fcs231n.github.io%2F)

- 本地配置环境

  本地配置环境的推荐前提是有一台性能较好的电脑，最好有 NVIDIA 显卡（支持 CUDA）。

  如果你是 Linux 或 Mac 用户，推荐直接使用系统自带的终端进行配置。

  如果你是 Windows 用户，可以考虑使用 Windows Subsystem for Linux（WSL2），不推荐直接在 Windows 系统下进行环境配置。

  不推荐使用 Linux 虚拟机，因为虚拟机的性能通常较差，可能无法满足深度学习的需求。

  如果你执意要直接使用 Windows，可以参考 [柠檬味氨水 CS231n 2025 spring 的环境配置](https://github.com/weijianxian/cs231n-25)，该方法使用 uv，也可以使用传统的 venv。

  如果你想采用 Windows + conda 的方式进行配置，可以参考 [rechenz CS231n 2025 spring 的环境配置](https://github.com/rechenz/SetupLocal-for-cs231n-25)。

  个人推荐使用 WSL2，微软官方有详细的[安装教程](https://learn.microsoft.com/zh-cn/windows/wsl/install)。

  这里贴出来几个下载 WSL2 碰到的常见的问题以及解决方案，如果你是 Linux 或者 Mac 用户，可以跳过这部分。

- 关于跨系统文件访问

  跨系统文件访问很慢，如果你的程序需要大量 I/O 操作，请将项目复制到 Linux 文件目录下执行。

  例如你如果直接在桌面上打开 WSL2，你可能的路径是这样的：

  ```bash
  /mnt/d/desktop/github/learn-AI
  ```

  这时候你需要将项目复制到 Linux 文件目录下，例如：

  ```bash
  cp -r /mnt/d/desktop/github/learn-AI ~/
  cd ~/learn-AI
  ```

  这样就可以在 Linux 文件目录下执行了。

- 我配完 WSL2 后，手机模拟器（例如 mumu 模拟器）非常卡顿，怎么办？

  因为市面上大多数的手机模拟器的实现技术和 WSL2 是冲突的。

  具体而言，WSL2 是基于 Hyper-V 的虚拟化技术，而大多数手机模拟器是基于 VirtualBox 或者其他虚拟化技术实现的，这两种虚拟化技术是冲突的，所以会导致手机模拟器非常卡顿。

  解决方法有两种：一种是使用蓝叠模拟器或谷歌模拟器（Beta 开发中）等支持 Hyper-V 的模拟器；另一种是按 `Win + R`，输入 `cmd` 后，再按 `Ctrl + Shift + Enter` 进入管理员模式：

  ```bash
  只能使用 wsl 时
  bcdedit /set hypervisorlaunchtype auto
  
  使用 mumu 模拟器时
  bcdedit /set hypervisorlaunchtype off
  ```

  然后重启。

  注意是重启，大部分未经过特别设置的 Windows，关机等同于深度睡眠，并不会修改你的系统设置。

  > [!NOTE]
  > 本节仍在持续补充，如果你在配置环境时遇到其他问题，欢迎在群里反馈。

### CS224n

#### CS224n 相关链接

0. [CS224n PyTorch 速成](https://colab.research.google.com/drive/1Pz8b_h-W9zIBk1p2e6v-YFYThG1NkYeS?usp=sharing)
1. [cs224n](https://www.bilibili.com/video/BV1vQMBz6EvP/?spm_id_from=333.337.search-card.all.click&vd_source=0272bb7dd0d8d9302c55fc082442b9e3)，如果你能理解 PPT 和论文内容，可以不用看视频。
2. [跟李沐学 AI 词向量（word2vec）【动手学深度学习 v2】](https://www.bilibili.com/video/BV1sY4y1572C/)
3. [跟李沐学 AI 注意力机制【动手学深度学习 v2】](https://www.bilibili.com/video/BV1ui4y1j783/)
4. [跟李沐学 AI Transformer 论文逐段精读【论文精读】](https://www.bilibili.com/video/BV1pu411o7BE/)
5. [Transformer 其实是个简单到令人困惑的模型【白话 DeepSeek-06】](https://www.bilibili.com/video/BV1C3dqYxE3q/)
6. [台大李宏毅老师 机器学习 2021（Self-Attention 和 Transformer 部分）](https://www.bilibili.com/video/BV1JA411X76s?p=65)

#### 配环境 - CS224n

CS224n 的环境默认是本地配置，当然你也可以选择使用 Colab。

如果你选择使用 Colab，可以参考 [ShaddockNH3/CS224N-Nyan-Book](https://github.com/ShaddockNH3/CS224N-Nyan-Book)。

如果你选择使用本地配置，官方文档会提供帮助。

### 学习路径建议

1. 适应英文环境：积极适应全英文的学习材料。建议不要使用浏览器的全文自动翻译，可以安装划词翻译插件，强制自己阅读原文，只在遇到生词时进行查询。
2. 研读课程笔记（Notes）：CS231n 的课程 Notes 是完成作业的重要学习资源，内容详实且深入。请务必花费时间仔细阅读，这是理解所有模型原理的基础。
3. 攻克数学难点：遇到矩阵求导等数学难题时，不要直接跳过。利用推荐的视频和文章，认真推导一两个简单的例子，你会发现它并没有想象中那么困难。
4. 建立交流社区：我们希望将考核群打造成一个高效的学习社区。请积极在群里讨论问题，尤其是数学和理论方面的内容。交流能极大地提高学习效率。但严禁直接分享或抄袭代码。

## 作业

对于本次作业，我们希望你能把每一部分整理成文档，方便自己梳理思路。

不过按照[作业提交说明](../../commit/work-commit.md)，答辩时至少要做一份 PPT（推荐）或者写一份文档，讲 10 - 15 分钟，文档并不是硬性要求。

需要注意的是，公开课的内容并不完善，你需要额外阅读我们提供的其他资料来掌握所有需要学习的内容，最后做 PPT 的时候可以按照“学习内容”来校验自己有没有完整的掌握所有的知识点。做实验时尽量养成基本科研习惯：固定随机种子、保留对比/消融结果，学会看 Precision / Recall / F1 / ROC-AUC 等指标（也推荐用 TensorBoard / WandB / SwanLab 记录曲线）。

### 作业 1 - 传统机器学习与神经网络

- 逻辑回归、决策树、KNN、SVM、Softmax、XGBoost、Random Forest
- 理解逻辑回归、k-NN、SVM、Softmax 的决策方式，以及随机森林与 XGBoost 的集成思想，并做**区分**
- 理解传统机器学习与神经网络在利用特征上的区别
- 补充理解过拟合 / 欠拟合、L1 / L2 正则化、交叉验证、常用优化器（SGD / Momentum / RMSProp / Adam / AdamW）与分类评价指标（Precision / Recall / F1 / ROC-AUC）
- 完成 [CS231n Assignment 1](https://cs231n.github.io/assignments2026/assignment1/) 的五道题：k-NN 分类器、Softmax 分类器、两层神经网络、图像特征表示、全连接网络训练

逻辑回归可以看作单个神经元的原型，先看 [scikit-learn 的线性模型](https://scikit-learn.org/stable/modules/linear_model.html) 里对应的部分，理解 sigmoid 和交叉熵是怎么来的。

决策树是随机森林与 XGBoost 的地基，[scikit-learn 的决策树](https://scikit-learn.org/stable/modules/tree.html) 一节讲得比较直观，分裂准则和剪枝都有覆盖。

随机森林与 XGBoost 只需要了解原理并会用 [scikit-learn 的集成方法](https://scikit-learn.org/stable/modules/ensemble.html)，不必从零实现。

然后，阅读 [CS231n 图像分类](https://cs231n.github.io/classification/)与[线性分类](https://cs231n.github.io/linear-classify/)两节，完成 k-NN 与 Softmax 部分，理解损失函数的形式和梯度是怎么来的。

SVM 在 2026 版作业里已经被移除，可以阅读 [scikit-learn 的支持向量机](https://scikit-learn.org/stable/modules/svm.html)。

再读[优化 -1](https://cs231n.github.io/optimization-1/)与[优化 -2](https://cs231n.github.io/optimization-2/)，完成两层网络的实现，理解反向传播如何逐层传递梯度。

神经网络的结构与激活函数可以参考[神经网络 -1](https://cs231n.github.io/neural-networks-1/)。

> [!NOTE]
> 这里简要解释传统机器学习与深度学习的区别。二者最核心的区别在于如何学习和利用数据的「特征」。
>
> 例如，决策树和随机森林基于预先定义的特征（如气象状态、温度范围等），通过一系列逻辑判断逐步推理出结论，整个决策过程直观且可解释。
>
> 而支持向量机则更为抽象，它试图在数据之间找到一个最优的分界超平面。这种通过数学优化寻找复杂边界的思想，与神经网络通过调整权重来划分数据的逻辑具有相似性。
>
> 深度学习最根本的优势在于其强大的「自动特征提取」能力。我们不再需要手动设计特征，深度神经网络能够从原始数据中逐层抽象和学习出解决问题所需的高效特征表示，这正是它与传统机器学习算法最关键的区别。
>
> 对于基于树的复杂集成算法（如随机森林、XGBoost、决策树），由于其实现逻辑与神经网络差异较大，只需要了解原理并掌握 [scikit-learn](https://scikit-learn.org/stable/) 即可，无需从零实现。
>
> 但对于线性分类器（k-NN, SVM, Softmax），它们是理解神经网络损失函数和梯度下降的基石。其中 k-NN 与 Softmax 需要在本作业中从零实现；SVM 在 2026 版作业里已经被移除，理解原理和损失函数形式即可。

### 作业 2 - CNN 与训练技巧

- CNN
- 完成 [CS231n Assignment 2](https://cs231n.github.io/assignments2026/assignment2/) 的前四道题：批量归一化、Dropout、卷积神经网络、PyTorch 图像分类
- 理解卷积与池化的计算方式，以及批量归一化和 Dropout 的作用
- 补充理解 ResNet 残差连接、BatchNorm 与 LayerNorm 的区别、权重初始化（Xavier / He）、学习率调度与梯度裁剪

先读[神经网络 -2](https://cs231n.github.io/neural-networks-2/)，完成批量归一化与 Dropout，理解两者的前向计算与反向传播，以及 Dropout 在训练和测试时的差异。

再读[卷积网络](https://cs231n.github.io/convolutional-networks/)，完成卷积网络的实现，理解感受野与输出尺寸的计算方式。

PyTorch 可以参考[神经网络 -3](https://cs231n.github.io/neural-networks-3/)。

作业包里的最后一题是 RNN 图像描述，留到作业 3 再做。

> [!TIP]
> 作业 1 实现了一个简单的二层神经网络，并在 CIFAR-10 数据集上进行了训练。
>
> 然而，现实世界中的神经网络远比两层神经网络复杂得多。为了应对更复杂的任务，我们需要引入更多的层次、更复杂的结构，以及更高效的训练方法。
>
> CNN 是深度学习中最重要的网络结构之一，广泛应用于计算机视觉任务中。通过卷积操作，CNN 能够有效地捕捉图像中的空间特征，从而大幅提升图像分类、目标检测等任务的性能。
>
> 因此，作业 2 将聚焦 CNN，进一步探索现代深度学习框架（如 PyTorch）的使用方法。
>
> 完成这次作业后请思考，我们为什么需要 PyTorch 这样的框架？

### 作业 3 - CV / NLP

> [!TIP]
> 人工智能的研究方向主要分为计算机视觉和自然语言处理，当然也包括其他更多方向。
>
> 鉴于每个人的时间和精力有限，作业 3 的 CV 与 NLP 两条路线只需要选一个完成。福大比较强的实验室基本都是 CV 的，所以更推荐你选择 CV。
>
> 建议选择 NLP 路线的同学先把 CS224n 的 Assignment 1 - 4 按课程进度做完，再视时间补做 CS231n Assignment 3 部分，毕竟前两个作业都写过，有些东西是通用的。

#### 作业 3 - CV

- RNN、LSTM、GAN、Transformer、自监督学习、DDPM、CLIP、DINO
- 完成 [CS231n Assignment 2](https://cs231n.github.io/assignments2026/assignment2/) 的最后一题：用 RNN 做图像描述
- 完成 [CS231n Assignment 3](https://cs231n.github.io/assignments2026/assignment3/) 的四个 notebook
- 理解 LSTM 的门控机制和 GAN 的对抗训练
- 了解 ViT（Vision Transformer）以及 CV 常见下游任务与指标（目标检测 Faster R-CNN / YOLO / DETR、分割 U-Net / Mask R-CNN / SAM、IoU / mAP，理解即可不用手搓）

可以先看 CS231n 笔记的[循环神经网络](https://cs231n.github.io/rnn/)一节，把 RNN 的结构和沿时间反向传播弄清楚，再做图像描述那题。

LSTM 的推导也在这一节里，代码实现可以跑 [d2l 第 9.2 节](https://zh.d2l.ai/chapter_recurrent-modern/lstm.html)。

Assignment 3 包含 Transformer 图像描述、自监督学习、扩散模型、CLIP 与 DINO 四个 notebook，先读 [d2l 第 10 章](https://zh.d2l.ai/chapter_attention-mechanisms/index.html)再动手，重点是理解自注意力的计算过程。

扩散模型、CLIP 与 DINO 目前没有合适的中文教材，直接看作业包里的说明和原始论文。

GAN 在 2026 版作业里已经移除，可以参考 [d2l 英文版第 20 章](https://d2l.ai/chapter_generative-adversarial-networks/index.html)，或者参考资料里的李沐 GAN 论文精读。

LSTM 和 GAN 都不要求从零实现，理解门控和对抗训练即可。

#### 作业 3 - NLP

- 词向量、注意力机制与 Transformer
- 了解 BPE / Subword 分词、Encoder-only（BERT）与 Decoder-only（GPT）的区别、RoPE / LayerNorm、KV Cache 以及 LoRA / PEFT 的基本概念
- 完成 [CS224n](https://web.stanford.edu/class/cs224n/) 的 Assignment 1 - 4（具体主题以当年官网为准，通常覆盖词向量、神经网络基础与依存句法分析、自注意力与 Transformer，以及预训练 / LLM 评测）

选这条路的话，先读 [d2l 第 14 章](https://zh.d2l.ai/chapter_natural-language-processing-pretraining/index.html)补词向量。

再对照 [d2l 第 10 章](https://zh.d2l.ai/chapter_attention-mechanisms/index.html)学自注意力。

讲义和作业说明见 [CS224n 课程页面](https://web.stanford.edu/class/cs224n/)。
