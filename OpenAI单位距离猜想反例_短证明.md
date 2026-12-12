# 用 2026 年 OpenAI 数学结果推出 Erdős 单位距离猜想为假

## 结论与范围

这是一个有意选取的、依赖近期论文主定理的短证明练习。它**不是新的未解问题解答**：所用的核心定理由 OpenAI 模型提出，之后由多位数学家整理并核验；原来的 Erdős 猜想因此已经被推翻。这里完整写出从论文主定理到“猜想为假”的逻辑推论，避免把论文的深层构造误装成本文新证。

## 定义

对有限平面点集 \(P\subset\mathbb R^2\)，令 \(u(P)\) 表示距离恰为 1 的无序点对数。为避免涉及最大值是否取得，只用上界猜想的形式：对任意 \(\eta>0\)，存在常数 \(C_\eta\)，使每个充分大的 N 点集 P 都满足
\[
u(P)\le C_\eta N^{1+\eta}.
\]
这就是 Erdős 的 \(N^{1+o(1)}\) 上界猜想。

经典已知上界是 \(O(N^{4/3})\)，而 Erdős 猜想声称单位距离数实际只需 \(N^{1+o(1)}\) 量级。

## 论文中使用的定理

Alon、Bloom、Gowers、Litt、Sawin、Shankar、Tsimerman、Wang、Wood 的论文《Remarks on the disproof of the unit distance conjecture》陈述并给出人工整理核验后的主定理：存在常数 \(\varepsilon_0>0\) 和一列平面点集 \(P_i\)，满足 \(|P_i|\to\infty\)，且
\[
u(P_i)\ge |P_i|^{1+\varepsilon_0}
\]
对每个 \(i\) 成立。论文说明这是 OpenAI 内部模型产生的反例之人类可读、核验版本。详见 [arXiv:2605.20695](https://arxiv.org/abs/2605.20695)；OpenAI 的介绍和原始证明链接见[官方页面](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)。

## 推论：Erdős 的 \(N^{1+o(1)}\) 上界猜想为假

反设猜想成立。取
\[
\eta=\frac{\varepsilon_0}{2}>0.
\]
由猜想，存在常数 \(C>0\) 和阈值 \(N_0\)，使得所有 \(N\ge N_0\) 均有
\[
U(N)\le C N^{1+\varepsilon_0/2}.
\]
令 \(N_i=|P_i|\)。因为 \(N_i\to\infty\)，充分大的 \(i\) 满足 \(N_i\ge N_0\)。但由定理及 \(U(N_i)\ge u(P_i)\)，
\[
U(N_i)\ge N_i^{1+\varepsilon_0}.
\]
合并两式得
\[
N_i^{1+\varepsilon_0}\le C N_i^{1+\varepsilon_0/2},
\quad\text{即}\quad
N_i^{\varepsilon_0/2}\le C.
\]
这与 \(N_i\to\infty\) 矛盾，因为 \(\varepsilon_0/2>0\)，故 \(N_i^{\varepsilon_0/2}\to\infty\)。因此 Erdős 的上界猜想为假。证毕。

## 证明里“取巧”的地方是什么？

没有重新证明构造点集的深层数论部分。关键捷径是直接采用论文的已核验定理，然后只做一个指数比较：若下界沿无界序列高出线性幂 \(\varepsilon_0\)，便不可能同时满足所有 \(\eta>0\) 的上界；取 \(\eta=\varepsilon_0/2\) 即产生矛盾。

这证明的是**原猜想被反例否定**，不是求得最大可能指数，也没有给出论文中 \(\varepsilon_0\) 的最佳值。论文的完整证明依赖代数数论、Golod–Shafarevich 型数域塔等；短推论不能替代那部分工作。

## 关于“今年公开成果”的核实

- OpenAI 于 2026-05-20 发布了离散几何反例及证明链接：[官方研究页面](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)。
- 九位数学家发表了人类整理和核验版，主定理明确给出 \(u(P_i)\ge |P_i|^{1+\varepsilon_0}\)：[arXiv 论文](https://arxiv.org/html/2605.20695v1)。
- Anthropic 于 2026 年发布的黎曼 ζ 函数研究，改进的是“位于临界线上的零点比例”下界（页面记载从 41.6% 提高到 67.2%），并未证明黎曼猜想；因此不适合把它宣传成解开黎曼猜想的捷径：[Anthropic 研究说明](https://www.anthropic.com/research/riemann-zeta)。

## 诚实的贡献边界

上面的矛盾证明是对论文定理的直接推论，逻辑完整但数学上并非新发现；新结果是论文中构造并证明该点集序列的主定理。之所以仍写出这份短证明，是因为它展示了你提出的“利用今年公开论文结论，解决一个未解猜想”的确切做法：先使用公开且经数学家核验的强定理，再把它严谨地转化为猜想的否定结论。严格说，截止该论文后这道猜想已不再未解。
