# week8

## 3

若 $f\in{}L^{1}\left(m\right)$ 且 $\varepsilon>0$, 则存在一个简单函数 $\varphi=\sum{}a_{j}\chi_{R_{j}}$, 其中每个 $R_{j}$ 是区间之积, 使得 $\int\left|f-\varphi\right|<\varepsilon$; 且存在一个在有界集外为零的连续函数 $g$, 使得 $\int\left|f-g\right|<\varepsilon$.

## 4

(线性变量替换公式) 假设 $T\in{}GL\left(n,\mathbb{R}\right)$.

(a) 如果 $f$ 是 $\mathbb{R}^{n}$ 上的 Lebesgue 可测函数, 则 $f\circ{}T$ 也是. 如果 $f\ge0$ 或 $f\in{}L^{1}\left(m\right)$, 那么 $\int{}f\left(x\right)\mathrm{d}x=\left|\det{}T\right|\int{}f\circ{}T\left(x\right)\mathrm{d}x$.

(b) 如果 $E\in\mathcal{L}^{n}$, 则 $T\left(E\right)\in\mathcal{L}^{n}$ 且 $m\left(T\left(E\right)\right)=\left|\det{}T\right|m\left(E\right)$.

## 5

设 $E=\left[0,1\right]\times\left[0,1\right]$. 研究 $\int_{E}f\,\mathrm{d}m^{2}$, $\int_{0}^{1}\int_{0}^{1}f\left(x,y\right)\mathrm{d}x\,\mathrm{d}y$ 与 $\int_{0}^{1}\int_{0}^{1}f\left(x,y\right)\mathrm{d}y\,\mathrm{d}x$ 的存在性和相等性, 对下列 $f$.

(a) $f\left(x,y\right)=\left(x^{2}-y^{2}\right)\left(x^{2}+y^{2}\right)^{-2}$;

(b) $f\left(x,y\right)=\left(1-xy\right)^{-a}$ ($a>0$);

(c) $f\left(x,y\right)=\left(x-y\right)^{-3}$, 若 $0<{}y<{}x<1$, 否则为 $0$.

## 1

如果 $f$ 在 $\left(0,a\right)$ 上 Lebesgue 可积, 且 $g\left(x\right)=\int_{x}^{a}t^{-1}f\left(t\right)\mathrm{d}t$, 则 $g$ 在 $\left(0,a\right)$ 上可积且 $\int_{0}^{a}g\left(x\right)\mathrm{d}x=\int_{0}^{a}f\left(x\right)\mathrm{d}x$.

## 2

设 $f\left(x\right)=x^{-1}\sin{}x$.

(a) 证明 $\int_{0}^{\infty}\left|f\left(x\right)\right|\mathrm{d}x=\infty$.

(b) 证明 $\lim_{b\to\infty}\int_{0}^{b}f\left(x\right)\mathrm{d}x=\frac{1}{2}\pi$, 通过积分 $e^{-xy}\sin{}x$ 关于 $x$ 和 $y$.
