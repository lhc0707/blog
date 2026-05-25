---
title: 分部求和 & 排序不等式
date: 2026-04-26 12:03:10
tags: 初等不等式
categories:
    - 数学 
    - 数学竞赛
hidden: true
mathajax: true
description: 不等式中和式的处理
---

### Abel 变换（分布求和公式）

$$\sum_{i=1}^na_ib_i=\sum_{i=1}^{n-1}S_i(b_k-b_{k+1})+S_nb_n$$

其中 $S_i=\sum_{k=1}^ia_k$。如果记 $\Delta S_k=S_k-S_{k-1}$，$\Delta b_k=b_{k+1}-b_k$，那么上述公式可以写成

$$\sum_{k=1}b_k\Delta S_k=S_nb_n-\sum_{k=1}^nS_k\Delta b_k$$

这与分部积分公式相近，成为分部求和公式。

---

### Abel 不等式

设 $a_1,\dots,a_n,b_1,\dots,b_n\in \mathbb{R}$，且 $b_1\geq b_2\geq \dots\geq b_n\geq 0$，记 $S_k=\sum_{i=1}^na_i,k=1,2,\dots,n$，且

$$M=\max_{i=1}^n\{S_i\},m=\min_{i=1}^n\{S_i\}$$

证明 Abel 不等式

$$mb_1\leq \sum_{k=1}^na_kb_k\leq Mb_1$$

$\text{proof.}$

$$\sum_{k=1}^na_ib_i=\sum_{k=1}^nS_k(b_k-b_{k-1})\$$

$$m\leq S_k\leq M$$

$\text{Q.E.D.}$

---

例题：设 $a_1,\dots,a_n>0,b_1\geq b_2\geq \dots\geq b_n>0$，且 $a_1a_2\dots a_k\geq b_1b_2\dots b_k$ 对 $k=1,2,\dots,n$ 都成立，证明：

$$\sum a_i\geq sum b_i$$

$\text{proof.}$

$$\sum^k\frac{a_i}{b_i}\geq k\sqrt[k]{\prod^k \frac{a_i}{b_i}}\geq k$$

$$\sum^k (\frac{a_i}{b_i}-1)\geq 0$$

$$\sum b_i(\frac{a_i}{b_i}-1)=\sum_k\sum_{i=1}^k(\frac{a_i}{b_i}-1)(b_k-b_{k+1})\geq 0$$

---

**钟开莱不等式**：设 $a_1\geq a_2\geq\dots\geq a_n>0$ 且 $\sum_{i=1}^ka_i\leq \sum_{i=1}^kb_i$，证明

1. $$\sum a_i^2\leq \sum b_i^2$$

2. $$\sum a_i^3\leq \sum a_ib_i^2$$

$\text{proof.}$

设 $A_k=\sum_{i=1}^ka_i$，$B_k=\sum_{i=1}^kb_i$，则

$$\sum a_i^2=\sum A_k(a_k-a_{k+1})\leq \sum B_k(a_k-a_{k+1})=\sum a_ib_i$$

再由柯西不等式，$\sum a_i^2\geq \dfrac{(\sum a_ib_i)^2}{\sum b_i^2}$，得 $\sum a_ib_i\leq \sum b_i^2$

故 $$\sum a_i^2\leq \sum b_i^2$$

对第二问，有

$$\sum a_i^3=\sum A_k(a_k^2-a_{k+1}^2)\leq \sum B_k(a_k^2-a_{k+1}^2)=\sum a_i^2b_i$$

由 Cauchy，$\sum a_i^3\geq \dfrac{(\sum a_i^2b_i)^2}{\sum b_i^2a_i}$，有 $\sum a_i^2b_i\leq \sum b_i^2a_i$，故

$$\sum a_i^3\leq \sum b_i^2a_i$$

---

例题：$n\geq 2$，$x_1+\dots+x_n=0$，$|x_1|+|x_2|+\dots+|x_n|=1$，求证

$$|x_1+\frac{x_2}{2}+\frac{x_3}{3}+\dots +\frac{x_n}{n}|\leq \frac{1}{2}-\frac{1}{2n}$$

$\text{proof.}$

我们发现假设左边绝对值里面的东西是正的，那么肯定是负的数越小越往后放左边的值更大，反之取个绝对值也是一样的。这告诉我们什么？

设 $S_k=x_1+x_2+\dots+x_k$，我们来证

$$|S_k|=|x_1+x_2+\dots+x_k|=|x_{k+1}+\dots+x_n|
\\=\frac{1}{2}(|x_1+x_2+\dots+x_k|+|x_{k+1}+\dots+x_n|)
\\\leq \frac{1}{2}(|x_1|+|x_2|+\dots+|x_n|)=\frac{1}{2}
$$

由 abel 变换，

$$LHS=|\sum_{k=1}^{n-1}S_k(\frac{1}{k}-\frac{1}{k+1})+S_n\cdot \frac{1}{n}|\leq \sum_{k=1}^{n-1}|S_k|(\frac{1}{k}-\frac{1}{k+1})\leq \frac{1}{2}-\frac{1}{2n}$$

---

例题：$a_i>0$，$i=1,2,\dots,n$，$\sum_{i=1}^ka_i\leq k$，求证

$$\sum_{i=1}^n \frac{a_i}{i}\leq 1+\frac{1}{2}+\dots+\frac{1}{n}$$

$\text{proof.}$

$$(a_1-1)+\frac{1}{2}(a_2-1)+\dots+\frac{1}{n}(a_n-1)\leq 0$$

由 abel 变换，

$$LHS\leq \sum_{k=1}^{n-1}(\sum_{i=1}^ka_i-k)(\frac{1}{k}-\frac{1}{k-1})+(\sum_{i=1}^na_i-n)\cdot\frac{1}{n}\leq 0$$

---

例题：$a_i>0$，$i=1,2,\dots,n$，$a_{i+j}\leq a_i+a_j$，求证

$$a_1+\frac{a_2}{2}+\dots+\frac{a_n}{n}\geq a_n$$

$\text{proof.}$

考虑数学归纳法，如果

$$a_1+\frac{a_2}{2}+\dots+\frac{a_{n-1}}{n-1}\geq a_{n-1}$$

那么 

$$a_1+\frac{a_2}{2}+\dots+\frac{a_n}{n}\geq a_n$$ 

就等价于 

$$na_{n-1}\geq (n-1)a_n$$

哎不对怎么放过了。考虑换第二类数学归纳法。

$$a_1\geq a_1$$

$$a_1+\frac{a_2}{2}\geq a_2$$

$$a_1+\frac{a_2}{2}+\frac{a_3}{3}\geq a_3$$

$$\dots$$

$$a_1+\frac{a_2}{2}+\frac{a_3}{3}\dotsb+\frac{a_{n-1}}{n-1}\geq a_{n-1}$$


上面的式子相加，有

$$(n-1)a_1+(\frac{n}{2}-1)a_2+(\frac{n}{3}-1)a_3+\dots+(\frac{n}{n-1}-1)a_{n-1}\geq a_1+\dotsb+a_n
\\ \iff n(a_1+\frac{a_2}{2}+\frac{a_3}{3}+\dots+\frac{a_{n-1}}{n-1})\geq 2(a_1+\dotsb+a_{n-1})
\\ \iff n(a_1+\frac{a_2}{2}+\frac{a_3}{3}+\dotsb+\frac{a_n}{n})\geq 2(a_1+\dotsb+a_{n-1})+a_n
$$

要证明 

$$(n-1)(a_1+\frac{a_2}{2}+\dots+\frac{a_n}{n})\geq 2(a_1+\dots+a_n)
\\=(a_1+a_{n-1})+(a_2+a_{n-2})+\dotsb+(a_{n-1}+a_1)\geq (n-1)a_n$$

所以

$$a_1+\dots+\frac{1}{n-1}a_{n-1}+\frac{1}{n}a_n\geq \frac{n-1}{n}a_n+\frac{1}{n}a_n=a_n$$

$$\square$$

### 排序不等式

$$a_1\leq a_2\leq \dots\leq a_n$$

$$b_1\leq b_2\leq \dots\leq b_n$$

$i_1,i_2,\dots,i_n$ 是 $1,2,\dots,n$ 的一个排列，求证

$$a_1b_1+a_2b_2+\dots+a_nb_n\geq a_{i_1}b_{i_1}+\dots+a_{i_n}b_{i_n}$$

$\text{proof.}$

$$a_1(b_1-b_{i_1})+\dots+a_n(b_n-b{i_n})\geq 0$$

$$\sum_{k=1}^n(\sum_{j=1}^k(b_j-b{i_j}))(a_k-a_{k+1})\geq 0$$

$$\sum_{k=1}^n(\sum_{j=1}^kb_j-\sum_{j=1}^kb_{i_j})(a_k-a_{k+1})\geq 0$$

$\text{Q.E.D}$

---

设 $a,b,c,d>0$，$ab+bc+cd+da=1$，求证

$$\sum_{\text{cyc}}\frac{a^3}{b+c+d}\geq \frac{1}{3}$$

$\text{proof.}$

对于分式形式我们能干什么？

权方和不等式。

$$\sum_{\text{cyc}}\frac{a^4}{ab+ac+ad}\geq \dfrac{(a^2+b^2+c^2+d^2)^2}{2(ab+ac+ad+bc+bd+cd)}$$

我们想证

$$3(a^2+b^2+c^2+d^2)^2\geq 2(ab+ac+ad+bc+bd+cd)$$

你发现

$$a^2+b^2+c^2+d^2+2(ab+ac+ad+bc+bd+cd)=(a+b+c+d)^2\leq 4(a^2+b^2+c^2+d^2)$$

所以

$$\dfrac{(a^2+b^2+c^2+d^2)^2}{2(ab+ac+ad+bc+bd+cd)}\geq \dfrac{a^2+b^2+c^2+d^2}{3}\geq \dfrac{ab+bc+cd+da}{3}=\dfrac{1}{3}$$

就完事了。

如果你采用最原始的排序不等式方法，不妨设 $a\geq b\geq c\geq d$，然后某不爱写解析的李老师发现了问题。你发现这样钦定顺序会导致一些 $a,b,c,d$ 的顺序被扔掉，如果你把这些顺序都设出来那么你就不能用排序不等式方法了。不合理的本质在于条件是轮换的而非对称的。