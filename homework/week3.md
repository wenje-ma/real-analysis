# week3

## 3

设 $\left(X,\mathcal{M},\mu\right)$ 是测度空间, $\left\{E_{j}\right\}_{j=1}^{\infty}\subset\mathcal{M}$. 证明 $\mu\left(\liminf_{j\to\infty}E_{j}\right)\le\liminf_{j\to\infty}\mu\left(E_{j}\right)$. 又若 $\mu\left(\bigcup_{j=1}^{\infty}E_{j}\right)<\infty$, 则 $\mu\left(\limsup_{j\to\infty}E_{j}\right)\ge\limsup_{j\to\infty}\mu\left(E_{j}\right)$.

## 4

设 $\left(X,\mathcal{M},\mu\right)$ 是测度空间, $E,F\in\mathcal{M}$. 证明 $\mu\left(E\right)+\mu\left(F\right)=\mu\left(E\cup{}F\right)+\mu\left(E\cap{}F\right)$.

## 5

给定测度空间 $\left(X,\mathcal{M},\mu\right)$ 与 $E\in\mathcal{M}$, 对 $A\in\mathcal{M}$ 定义 $\mu_{E}\left(A\right):=\mu\left(A\cap{}E\right)$. 证明 $\mu_{E}$ 是一个测度.

## 2

证明**定理 6.3.3 (Carathéodory 定理)** 第 (3) 条的唯一性, 并证明习题 17, 24.

(1) 设 $\mathcal{E}\subset\mathcal{P}\left(X\right)$ 是代数, $\mu_{0}$ 是 $\mathcal{E}$ 上 $\sigma$-有限的准测度, $\mu^{*}$ 是由 $\mu_{0}$ 生成的外测度, $\mathcal{M}$ 是 $\mu^{*}$-可测集全体. 证明 $\mu^{*}|_{\mathcal{M}}$ 是 $\mu_{0}$ 到 $\mathcal{M}$ 的唯一延拓.

17. 设 $\mu^{*}$ 是 $X$ 上的外测度, $\left\{A_{j}\right\}_{j=1}^{\infty}$ 是一列两两不交的 $\mu^{*}$-可测集. 证明对任意 $E\subset{}X$, 有

$$
\mu^{*}\left(E\cap\bigcup_{j=1}^{\infty}A_{j}\right)=\sum_{j=1}^{\infty}\mu^{*}\left(E\cap{}A_{j}\right).
$$

24. 设 $\mu$ 是 $\left(X,\mathcal{M}\right)$ 上的有限测度, $\mu^{*}$ 是由 $\mu$ 诱导的外测度. 设 $E\subset{}X$ 满足 $\mu^{*}\left(E\right)=\mu^{*}\left(X\right)$ (但 $E$ 未必属于 $\mathcal{M}$).

(a) 若 $A,B\in\mathcal{M}$ 且 $A\cap{}E=B\cap{}E$, 则 $\mu\left(A\right)=\mu\left(B\right)$.

(b) 记 $\mathcal{M}_{E}=\left\{A\cap{}E:A\in\mathcal{M}\right\}$, 在 $\mathcal{M}_{E}$ 上定义 $\nu\left(A\cap{}E\right)=\mu\left(A\right)$ (由 (a) 良定义). 证明 $\mathcal{M}_{E}$ 是 $E$ 上的 $\sigma$-代数, 且 $\nu$ 是 $\mathcal{M}_{E}$ 上的测度.
