---
layout: post
title: "读论文｜评估看不见的能力：LLM 掌握多少定理？"
author: 张梓源
tags:
- 读论文
date: 2026-12-30 12:00 -0500
toc: true
math: true
---

> **写在文章前**
>
> 十二月嘛，忙着期末考试，忙着放假，忙着玩，所以这篇帖子写得比较晚，又双叒叕是一篇写在月底的帖子。其实这个月想分享的内容挺多的，有几篇文章也都看了个大概，嗯，也就只是看了个大概，没有一篇整理成了笔记。鉴于我又是月底才开始动笔，本月产出估计也不会太多了。没关系，写一篇算一篇！

这个月看的是李翔老师和苏炜杰老师他们一起写的一篇文章，叫 *Evaluating the Unseen Capabilities: How Many Theorems Do LLMs Know?*，现在在 PNAS 的 revise and resubmit 阶段。这篇文章的 idea 我觉得非常有意思。

最早知道这个工作，是八月份去参加 JSM，李翔老师在会上讲了这篇文章，slides 做得也非常好。论文和 slides 的链接我都放在这里：

- 论文：Xiang Li, Jiayi Xin, Qi Long, Weijie J. Su. [arXiv:2506.02058](https://arxiv.org/abs/2506.02058)
- JSM 2026 的 [slides](https://lx10077.github.io/assets/pdf/slides/2026JSM_UnseenCapabilities.pdf)

## 1. 为什么想聊这篇：一张卷子考不出全部

先说说它吸引我的地方。

我们天天高强度地跟大模型聊天，都知道 AI 的回答非常受 prompt 影响。最近听报告、看 paper，我发现做统计的人会习惯性地把这件事表示成一个条件概率：如果 prompt 是 $$X$$，output 是 $$Y$$，那么大模型的回答就来自一个条件分布 $$P(Y\mid X)$$。毕竟同样一个 prompt，大模型每次给的回答也不见得一样嘛，所以说它是一个概率模型，是可以这么说的。

从神经网络的角度看也是这样。前面的 hidden layer 学到了各种内容，到最后一层，会转成对下一个 token 的概率预测。当然，现在 AI、agent 都发展得非常快，实话实说，我确实不知道现在的旗舰模型内部是怎么操作的，这些年它们的表现越来越好，架构应该也越来越复杂。不过起码从 GPT-3 这一代的 Transformer，还有千问这些公开的模型来看，我之前读代码的时候，最后一层还是在做概率预测：基于你的上下文，给出下一个 token 的分布，再从里面选一个或者抽一个出来。所以说它是一个条件概率，应该没有什么问题。

那问题就来了：如果每次回答都只是一次抽样，我们看到的这几次回答，真的能代表模型的能力吗？

这篇文章认为不见得。打个比方，上学的时候老师出一张卷子，一百道题，你做对了百分之七十，这可能并不代表你就掌握了百分之七十的知识。因为这张卷子不可能包含每一个知识点，它只是知识点的一个抽样嘛，对吧？

对大模型的评估也是类似的。我们上学的时候就知道，卷子出得好不好，很影响最后的分数能反映多少东西，而现在很多大模型的测试集，也许本身就不够好。有些模型跑分跑得很高，真拿来做数学题、写代码，体感却不怎么样。李翔老师的 slides 里就有一个例子：在 MMLU 这个常用的测试集上，PaLM 是 69.6%，GPT-3.5 是 65%，但是论写代码和做数学，GPT-3.5 要强得多。而且这个分数本身也不太稳，换一下选项的顺序、改一改 prompt，分数就会变；更不用说测试题还可能混进了训练数据，那就相当于考前已经看过卷子了。

当然，evaluation 肯定是一个很重要的工作。你要检验一个学生学得好不好，不去考他，不让他做卷子，你怎么知道呢？但是又回到刚刚的问题，如果这个卷子不够好，做了卷子也考不出他的能力啊。所以卷子的好坏很重要，怎么设计一套比较好的考察方式也很重要。

这篇文章的想法就很有意思：我们先不去调整卷子，有没有办法通过现在已有的这些答卷，更好地考察大模型本身的能力？

文章里举的例子就是数学定理。你让模型列举它知道的定理，它列出来的主要是常见的那些；罕见的定理，哪怕就在它的知识库里，可能问了几百次也不会出现。那直接问它"你知道多少个定理"行不行？也不行，文章里说，这种回答往往前后不一致，或者夸大其词。

所以这个题目起得也非常好。一方面，*How Many Theorems Do LLMs Know?* 这个问法本身就非常吸引人；另一方面，*Evaluating the Unseen Capabilities*，评估看不见的能力，看不见的东西要怎么评估？这个问题让人既好奇，又有点想去探索一下。反正我是看见这个题目，就想点进去看一眼它到底在做什么。

## 2. 论文怎么做的：把没说出来的估计出来

那我们怎么用统计的思想，去解决"没看见的东西要怎么数"这个问题呢？在其他的场景里，统计学家其实解决过很类似的问题。

比如说，一个生态学家在林子里抓蝴蝶，抓了一个月，他比较好奇：这个林子里还有多少种蝴蝶，是我没有抓到、没有观测到的呢？想回答这个问题，可以去看那些只被抓到过一次的蝴蝶种类。如果只出现过一次的种类非常多，那可能还有很多种蝴蝶我们并没有碰到；但如果每一种蝴蝶都被抓到过几十次了，那大概率也没剩什么新的种类了。

这篇文章的思路是很类似的：如果我们把大模型的输出看成一个抽样过程，那么根据已经观察到的知识出现了多少次，就可以去推断那些没有表达出来的知识。

我觉得光是这个洞察，还有这个问题转化的思路，就很值得学习。我们平常可能也会想，大模型的输出到底能不能反映它真实的能力？但是怎么把它抽象成一个统计问题，有时候是很难的。这篇文章在这一步做得非常漂亮，是真的用我们统计的方法，把这样一个问题给解决了。

作者把这个框架叫做 KnowSum，一共五步：生成、验证、聚类、统计频次、估计没看见的部分。论文里的 Figure 3 画得很清楚，我直接引用过来：

<figure style="text-align:center;margin:1.6em auto;"><img src="{{ site.baseurl }}/assets/img/2026-12/knowsum-figure3.png" alt="KnowSum 的五个步骤" style="width:1000px;max-width:100%;"><figcaption style="font-size:0.85em;color:#888;margin-top:0.4em;">KnowSum 的五个步骤。图片引自 Li, Xin, Long, Su, <a href="https://arxiv.org/abs/2506.02058">arXiv:2506.02058</a>, Figure 3</figcaption></figure>

简单来说，就是先把同一个问题问模型很多很多遍，借助外部数据库把编造的、错误的回答去掉，再把说法不同但其实是同一个定理的合并起来，然后数一数每个定理出现了几次。前面这些都是在整理数据，真正的统计推断在最后一步，核心工具是平滑 Good–Turing 估计量（Smoothed Good–Turing，SGT）。

先定义

$$
n_s=\text{恰好出现了 } s \text{ 次的不同知识条目数量}.
$$

比如 $$n_1$$ 是只出现过一次的定理数量，$$n_2$$ 是恰好出现两次的数量，以此类推。已经看到的定理总数就是 $$N_{\text{seen}}=\sum_{s\ge1}n_s$$。

假设已经问了 $$n$$ 次，现在想知道：如果再问 $$t\cdot n$$ 次，会冒出多少个之前没见过的定理？这里的 $$t$$ 就是额外采样量相对于原始采样量的倍数。

**第一步，写出想估计的量。** 假设第 $$i$$ 个定理在前 $$n$$ 次提问中出现的次数服从 $$\text{Poisson}(\lambda_i)$$。它"之前没出现、之后出现了"的概率，是 $$e^{-\lambda_i}(1-e^{-\lambda_i t})$$。对所有定理求和，新定理的期望数量就是

$$
U(t)=\sum_i e^{-\lambda_i}\left(1-e^{-\lambda_i t}\right).
$$

麻烦在于，$$\lambda_i$$ 我们一个都不知道。

**第二步，换成看得见的量。** 把 $$1-e^{-\lambda_i t}$$ 做泰勒展开：

$$
U(t)=-\sum_{s\ge1}(-t)^s\sum_i e^{-\lambda_i}\frac{\lambda_i^s}{s!}
=-\sum_{s\ge1}(-t)^s\,\mathbb{E}[n_s].
$$

最后一个等号是关键：$$e^{-\lambda_i}\lambda_i^s/s!$$ 正好是第 $$i$$ 个定理出现 $$s$$ 次的概率，加起来就是 $$\mathbb{E}[n_s]$$。未知的 $$\lambda_i$$ 就这样消失了，剩下的全是可以直接数出来的东西。把期望换成观测值，就得到经典的 Good–Turing 估计量：

$$
\widehat N^{\text{GT}}_{\text{unseen}}(t)=n_1t-n_2t^2+n_3t^3-\cdots
$$

$$t=1$$ 的时候就是 $$n_1-n_2+n_3-\cdots$$，打头的正是"只见过一次"的数量，和前面抓蝴蝶的直觉对上了。

**第三步，让它稳定下来。** 这个估计量是无偏的，但方差很大。$$t>1$$ 时系数 $$t^s$$ 会爆炸：取 $$t=100$$，$$n_6$$ 前面的系数是 $$10^{12}$$，$$n_6$$ 稍微差一个，结果就面目全非。平滑 Good–Turing 估计量（Smoothed Good–Turing，SGT）的办法是给高阶项打折：

$$
\widehat N_{\text{unseen}}(t)=\sum_{s=1}^{k}h_s n_s,\qquad
h_s=-(-t)^s\,\mathbb{P}\!\left(\text{Bin}\Big(k,\tfrac{1}{t+1}\Big)\ge s\right).
$$

前半部分 $$-(-t)^s$$ 就是原来的系数，后面的二项分布尾概率是折扣，$$s$$ 越大折得越狠。还是 $$t=100$$，取 $$k=8$$，$$n_6$$ 的系数就从 $$10^{12}$$ 量级压到了 26 左右。代价是引入一点偏差，换来方差大幅下降，学统计的人对这种取舍应该都很熟悉了。

把看见的和估计出来的加在一起，就是估计的知识总量 $$\widehat N_{\text{total}}=N_{\text{seen}}+\widehat N_{\text{unseen}}(t)$$。作者还顺着定义了一个指标，叫已观测知识比例（Seen Knowledge Ratio）：

$$
\mathrm{SKR}=\frac{N_{\text{seen}}}{\widehat N_{\text{total}}}.
$$

SKR = 0.9，意味着估计的知识量里已经有 90% 被观察到了；SKR = 0.4，意味着还有约 60% 没有被观察到。放回考试的比喻里，它说的就是这张卷子到底覆盖了多少。

**结果怎么样呢？** 论文做了三类应用，分别是估计知识量、文献检索和回答的多样性，这里只看定理。每个模型问 30,000 次，每次让它列 20 个定理，下面是其中五个模型的结果：

| 模型 | 看到的 | 估计总数 | SKR |
|---|---:|---:|---:|
| LLaMA-V3-70B | 1432 | 1706 | 0.84 |
| ChatGPT-3.5-turbo | 868 | 1064 | 0.82 |
| Mistral-7B | 753 | 1194 | 0.63 |
| ChatGPT-4o | 702 | 1189 | 0.59 |
| Qwen2.5-7B | 444 | 1162 | 0.38 |

最有意思的是 ChatGPT-3.5 和 ChatGPT-4o。只看说出来的，3.5 比 4o 还多，在这五个里排第二；把没说出来的也算上，3.5 反而掉到了最后。原因在于 4o 说出来的定理虽然少，但罕见的占比更高，说明后面可能还藏着更多。

不过这个估计总数，我觉得当成一个有依据的参考就好，不用当成精确的个数。论文里取的是 $$t=100$$，相当于预测再问一百倍会看到什么，而作者拿留出数据验证的时候只做到了 $$t=3$$；到了 JSM 的 slides 里，$$t$$ 已经改成 10 了，部分模型也更新过，所以两边的数字不完全一样。另外作者自己也说，知道一个定理的名字，不等于真的理解它。"理解"要怎么数，那就是另一个更难的问题了。

---

**参考**

1. Li, Xin, Long, Su. *Evaluating the Unseen Capabilities: How Many Theorems Do LLMs Know?* [arXiv:2506.02058](https://arxiv.org/abs/2506.02058), 2025.
2. Xiang Li. *Evaluating the Unseen Capabilities: How Much Do LLMs Actually Know?* JSM 2026 报告，2026 年 8 月 4 日。[slides](https://lx10077.github.io/assets/pdf/slides/2026JSM_UnseenCapabilities.pdf)
3. Good. *The population frequencies of species and the estimation of population parameters*. Biometrika, 1953.
4. Efron, Thisted. *Estimating the number of unseen species: How many words did Shakespeare know?* Biometrika, 1976.
5. Orlitsky, Suresh, Wu. *Optimal prediction of the number of unseen species*. PNAS, 2016.
6. *UCS: Estimating Unseen Coverage for Improved In-Context Learning*. [arXiv:2604.12015](https://arxiv.org/abs/2604.12015), 2026.

*如有错漏，欢迎指出。*
