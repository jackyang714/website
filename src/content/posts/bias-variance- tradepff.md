---
title: 关于偏差与方差的tradeoff
published: 2026-11-17
description: 关于偏差与方差的tradeoff
tags: [cs229]
category: ml
draft: false
---

## 概念
模型的偏差指的是多次平均试验后的训练模型y与$\hat{y}$直接的绝对值差值
方差则是单次特定数据集下模型与平均模型表现之间的方差
也就是说单纯看一个模型某个测试集与真实结果的方差偏差是不能判断过欠拟合的
判断方法是比较训练集与验证集/测试集之间随着模型复杂度变化方差偏差的变化 根据直觉就能判断
## 证明
对于数据集S={$x^i,y^i$},假设$y^i=h(x^i)+\xi^i$,且$\xi^i\in N(0,\sigma^2)$ 使用这个数据S训练了模型$\hat h_S(x)$,则MSE(x)=$\mathbb{E}((\hat h_S(x)-h(x)-\xi)^2)$ 把式子看作两部分 $(\hat h_S(x)-h(x))与\xi$之间统计学无关 则MSE(x)=$\sigma^2+\mathbb E((\hat h_S(x)-h(x)^2)$现在定义一个$h_{avg}(x)$是通过符合$y^i=h(x^i)+\xi^i$的数据训练的模型的平均模型 $h_{avg}(x)=\mathbb{E}_S(\hat h_S(x))$ 显然 $h_{avg}(x)$与S无关,MSE(x)=$\sigma^2+\mathbb{E}((\hat h_S-h_{avg})+(h_{avg}-h(x)))^2)$显然$(\hat h_S-h_{avg})与(h_{avg}-h(x))$也是统计学无关的
MSE(x)=$\sigma^2+\mathbb{E}((\hat h_S-h_{avg})^2)+\mathbb E((h_{avg}-h(x))^2)$第三项定义成偏差的平方 即平均模型表现与真实世界模型表现之差的平方 第二项定义成方差 即单个特定数据集与平均模型表现的方差 可以理解为方差越大 数据集改变一小点两次拟合模型之间的差距变化很大