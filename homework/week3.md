# week3

## 3

设 $(X,\mathcal{M},\mu)$ 是测度空间, $\{E_{j}\}_{j=1}^{\infty}\subset\mathcal{M}$. 证明 $\mu(\liminf_{j\to\infty}E_{j})\le\liminf_{j\to\infty}\mu(E_{j})$. 又若 $\mu(\bigcup_{j=1}^{\infty}E_{j})<\infty$, 则 $\mu(\limsup_{j\to\infty}E_{j})\ge\limsup_{j\to\infty}\mu(E_{j})$.

## 4

设 $(X,\mathcal{M},\mu)$ 是测度空间, $E,F\in\mathcal{M}$. 证明 $\mu(E)+\mu(F)=\mu(E\cup{}F)+\mu(E\cap{}F)$.

## 5

给定测度空间 $(X,\mathcal{M},\mu)$ 与 $E\in\mathcal{M}$, 对 $A\in\mathcal{M}$ 定义 $\mu_{E}(A):=\mu(A\cap{}E)$. 证明 $\mu_{E}$ 是一个测度.

## 2

证明**定理 6.3.3 (Carathéodory 定理)** 第 (3) 条的唯一性, 并证明习题 17, 24.

(1) 设 $\mathcal{E}\subset\mathcal{P}(X)$ 是代数, $\mu_{0}$ 是 $\mathcal{E}$ 上 $\sigma$-有限的准测度, $\mu^{*}$ 是由 $\mu_{0}$ 生成的外测度, $\mathcal{M}$ 是 $\mu^{*}$-可测集全体. 证明 $\mu^{*}\vert_{\mathcal{M}}$ 是 $\mu_{0}$ 到 $\mathcal{M}$ 的唯一延拓.

17. 设 $\mu^{*}$ 是 $X$ 上的外测度, $\{A_{j}\}_{j=1}^{\infty}$ 是一列两两不交的 $\mu^{*}$-可测集. 证明对任意 $E\subset{}X$, 有

$$
\mu^{*}(E\cap\bigcup_{j=1}^{\infty}A_{j})=\sum_{j=1}^{\infty}\mu^{*}(E\cap{}A_{j}).
$$

24. 设 $\mu$ 是 $(X,\mathcal{M})$ 上的有限测度, $\mu^{*}$ 是由 $\mu$ 诱导的外测度. 设 $E\subset{}X$ 满足 $\mu^{*}(E)=\mu^{*}(X)$ (但 $E$ 未必属于 $\mathcal{M}$).

(a) 若 $A,B\in\mathcal{M}$ 且 $A\cap{}E=B\cap{}E$, 则 $\mu(A)=\mu(B)$.

(b) 记 $\mathcal{M}_{E}=\{A\cap{}E:A\in\mathcal{M}\}$, 在 $\mathcal{M}_{E}$ 上定义 $\nu(A\cap{}E)=\mu(A)$ (由 (a) 良定义). 证明 $\mathcal{M}_{E}$ 是 $E$ 上的 $\sigma$-代数, 且 $\nu$ 是 $\mathcal{M}_{E}$ 上的测度.
