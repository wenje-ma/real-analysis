# week8

## 3

若 $f\in{}L^{1}(m)$ 且 $\varepsilon>0$, 则存在一个简单函数 $\varphi=\sum{}a_{j}\chi_{R_{j}}$, 其中每个 $R_{j}$ 是区间之积, 使得 $\int\lvert{}f-\varphi\rvert<\varepsilon$; 且存在一个在有界集外为零的连续函数 $g$, 使得 $\int\lvert{}f-g\rvert<\varepsilon$.

## 4

(线性变量替换公式) 假设 $T\in{}GL(n,\mathbb{R})$.

(a) 如果 $f$ 是 $\mathbb{R}^{n}$ 上的 Lebesgue 可测函数, 则 $f\circ{}T$ 也是. 如果 $f\ge0$ 或 $f\in{}L^{1}(m)$, 那么 $\int{}f(x)\mathrm{d}x=\lvert\det{}T\rvert\int{}f\circ{}T(x)\mathrm{d}x$.

(b) 如果 $E\in\mathcal{L}^{n}$, 则 $T(E)\in\mathcal{L}^{n}$ 且 $m(T(E))=\lvert\det{}T\rvert{}m(E)$.

## 5

设 $E=[0,1]\times[0,1]$. 研究 $\int_{E}f\,\mathrm{d}m^{2}$, $\int_{0}^{1}\int_{0}^{1}f(x,y)\mathrm{d}x\,\mathrm{d}y$ 与 $\int_{0}^{1}\int_{0}^{1}f(x,y)\mathrm{d}y\,\mathrm{d}x$ 的存在性和相等性, 对下列 $f$.

(a) $f(x,y)=(x^{2}-y^{2})(x^{2}+y^{2})^{-2}$;

(b) $f(x,y)=(1-xy)^{-a}$ ($a>0$);

(c) $f(x,y)=(x-y)^{-3}$, 若 $0<{}y<{}x<1$, 否则为 $0$.

## 1

如果 $f$ 在 $(0,a)$ 上 Lebesgue 可积, 且 $g(x)=\int_{x}^{a}t^{-1}f(t)\mathrm{d}t$, 则 $g$ 在 $(0,a)$ 上可积且 $\int_{0}^{a}g(x)\mathrm{d}x=\int_{0}^{a}f(x)\mathrm{d}x$.

## 2

设 $f(x)=x^{-1}\sin{}x$.

(a) 证明 $\int_{0}^{\infty}\lvert{}f(x)\rvert\mathrm{d}x=\infty$.

(b) 证明 $\lim_{b\to\infty}\int_{0}^{b}f(x)\mathrm{d}x=\frac{1}{2}\pi$, 通过积分 $e^{-xy}\sin{}x$ 关于 $x$ 和 $y$.
