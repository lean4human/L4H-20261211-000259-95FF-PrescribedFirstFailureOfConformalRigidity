# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Can graphs have any prescribed first failure of conformal rigidity?

## Original statement

    For every positive integer $C$, does there exist a finite simple connected undirected graph $G$ with at least one edge and $n$ vertices, where $C+1\le n-1$, such that $G$ is $k$-conformally rigid for every integer $1\le k\le C$, and $G$ fails to be $(C+1)$-conformally rigid?

## Source or original work

    Henrique Assumpção, Gabriel Coutinho, and Chris Godsil. Total Conformal Rigidity in Graphs. arXiv 2605.08508v2, 24 July 2026. Section 9, printed page 20, first question in the opening paragraph. Equation 1 on page 1 and Definition 1.2 on pages 2–3 give the Laplacian and rigidity conditions.

## Definitions and assumptions

    For $G=(V,E)$, with $n=|V|$, the admissible weights form the closed simplex
    $$
    \Delta_E=\left\{w\in\mathbb R^E : w_e\ge 0\ \text{for all }e\in E,\quad \sum_{e\in E}w_e=|E|\right\}.
    $$
    With each undirected edge counted once, let
    $$
    L(w)=\sum_{\{a,b\}\in E}w_{\{a,b\}}(\mathbf e_a-\mathbf e_b)(\mathbf e_a-\mathbf e_b)^{\mathsf T},
    $$
    where $\mathbf e_a$ is the coordinate vector of vertex $a$. Order the eigenvalues with multiplicity as $0=\lambda_1(w)\le\lambda_2(w)\le\cdots\le\lambda_n(w)$. The nontrivial list begins at $\lambda_2(w)$ and retains every additional zero.
    
    For an integer $1\le k\le n-1$, set
    $$
    s_k(w)=\sum_{i=2}^{k+1}\lambda_i(w),\qquad S_k(w)=\sum_{i=n-k+1}^{n}\lambda_i(w).
    $$
    The graph is $k$-conformally rigid if the all-ones weighting $\mathbf 1$ satisfies
    $$
    s_k(w)\le s_k(\mathbf 1)\qquad\text{and}\qquad S_k(\mathbf 1)\le S_k(w')
    \quad\text{for every }w,w'\in\Delta_E.
    $$
    Failure of rigidity at a valid index means that an admissible weighting strictly violates at least one of these inequalities.
