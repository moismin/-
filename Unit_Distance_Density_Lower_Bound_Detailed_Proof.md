# Realizable Sizes in the Unit-Distance Construction: Upper-Density Lower Bound

## Abstract

A theorem of Will Sawin gives a fixed exponent \\(\\alpha=1.014114\\) and a constant \\(C_0>0\\) such that, for arbitrarily large integers \\(m\\), a planar \\(m\\)-point set has at least \\(m^\\alpha/C_0\\) unit distances. We prove that for every fixed \\(C>C_0\\), the set
\\[
S_C=\\{n\\ge1:u(n)\\ge n^\\alpha/C\\}
\\]
has upper density at least
\\[
\\overline d(S_C)\\ge 1-(C_0/C)^{1/\\alpha}.
\\]
In particular, for \\(C_1=2^\\alpha C_0\\), we get \\(\\overline d(S_{C_1})\\ge1/2\\). This does not establish existence of natural density or positive lower density.

## Definitions and input theorem

For a finite planar point set \\(P\\), let \\(u(P)\\) be the number of unordered pairs at Euclidean distance exactly one. Define
\\[
u(n)=\\max_{|P|=n} u(P).
\\]
This maximum is attained: the set of possible edge counts is a nonempty subset of the finite set \\(\\{0,\\ldots,{n\\choose2}\\}\\). Fix \\(\\alpha=1.014114\\), and for each fixed constant \\(C>0\\), set
\\[
S_C=\\{n\\in\\mathbb Z_{>0}:u(n)\\ge n^\\alpha/C\\},\\quad
\\overline d(S_C)=\\limsup_{N\\to\\infty}\\frac{|S_C\\cap[1,N]|}{N}.
\\]
The constant \\(C\\) is fixed in advance, not allowed to vary with \\(n\\).

Sawin's theorem states that there is an absolute constant \\(C_0>0\\) and an unbounded sequence \\(m_j\\) with
\\[
u(m_j)\\ge m_j^\\alpha/C_0.
\\]
Source: Will Sawin, [*An explicit lower bound for the unit distance problem*, arXiv:2605.20579](https://arxiv.org/abs/2605.20579). If the source counts ordered pairs and this note counts unordered pairs, the factor of two is absorbed into \\(C_0\\).

## Lemma: monotonicity

If \\(m\\le n\\), then \\(u(m)\\le u(n)\\). Indeed, take an \\(m\\)-point set attaining \\(u(m)\\), and add \\(n-m\\) distinct points. The old unit-distance pairs remain, so the resulting \\(n\\)-point set has at least \\(u(m)\\) such pairs.

## Theorem

**Theorem.** For every fixed \\(C>C_0\\),
\\[
\\overline d(S_C)\\ge 1-(C_0/C)^{1/\\alpha}.
\\]

**Proof.** Put
\\[
\\lambda=(C/C_0)^{1/\\alpha}>1.
\\]
For any good scale \\(m=m_j\\), and any integer \\(n\\) such that \\(m\\le n\\le\\lfloor\\lambda m\\rfloor\\),
\\[
\\frac{n^\\alpha}{C}\\le\\frac{(\\lambda m)^\\alpha}{C}
=\\frac{\\lambda^\\alpha m^\\alpha}{C}
=\\frac{m^\\alpha}{C_0}.
\\]
By the input theorem and monotonicity,
\\[
u(n)\\ge u(m)\\ge\\frac{m^\\alpha}{C_0}\\ge\\frac{n^\\alpha}{C}.
\\]
Hence the entire integer interval \\([m,\\lfloor\\lambda m\\rfloor]\\) lies in \\(S_C\\).

Take \\(N_j=\\lfloor\\lambda m_j\\rfloor\\). This interval contains \\(N_j-m_j+1\\) integers, so
\\[
\\frac{|S_C\\cap[1,N_j]|}{N_j}\\ge\\frac{N_j-m_j+1}{N_j}\\longrightarrow 1-\\frac1\\lambda
=1-(C_0/C)^{1/\\alpha}.
\\]
Since upper density is a limsup over all cutoffs, the subsequence \\(N_j\\) proves the claimed bound. \\(\\square\\)

## Corollary and interpretation

For \\(C_1=2^\\alpha C_0\\), the theorem gives upper density at least \\(1/2\\). More generally, for every \\(0<\\delta<1\\), choosing a fixed \\(C\\ge C_0(1-\\delta)^{-\\alpha}\\) gives \\(\\overline d(S_C)\\ge\\delta\\). Different \\(\\delta\\) may use different fixed sets \\(S_C\\).

This is an upper-density result: it gives infinitely many cutoffs with a large proportion of qualifying integers. It does not show that the natural density exists or that the lower density is positive. The input theorem provides unbounded good scales, but no bound on the gaps between them.

This is a direct corollary of Sawin's published theorem, not a claim of a novel optimal result or a full solution to the density problem.

## References

- Will Sawin, [*An explicit lower bound for the unit distance problem*, arXiv:2605.20579](https://arxiv.org/abs/2605.20579).
- OpenAI, [*An OpenAI model has disproved a central conjecture in discrete geometry*](https://openai.com/index/model-disproves-discrete-geometry-conjecture/).
