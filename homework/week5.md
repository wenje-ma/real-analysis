# week5

## 4

设 $\left(X,\mathcal{M}\right)$ 是可测空间, $\left\{f_{n}\right\}$ 是一列可测函数. 证明: 若 $\left\{f_{n}\right\}$ 是 $X$ 上的一列可测函数, 则 $\left\{x:\lim_{n\to\infty}f_{n}\left(x\right)\text{~存在}\right\}$ 是可测集.

## 5

证明: $X$ 上不可数个可测实值函数的上确界可以不是可测函数 (除非 $\sigma$-代数 $\mathcal{M}$ 十分特殊).

## 6

设 $f$ 是 $\mathbb{R}\times\mathbb{R}^{k}$ 上的函数, 使得对每个 $x\in\mathbb{R}$, $f\left(x,\cdot\right)$ 是 Borel 可测的, 且对每个 $y\in\mathbb{R}^{k}$, $f\left(\cdot,y\right)$ 是连续的. 对 $n\in\mathbb{N}$, 令 $a_{i}=i/n$, 定义: 当 $a_{i}\le{}x\le{}a_{i+1}$ 时,

$$
f_{n}\left(x,y\right)=\frac{f\left(a_{i+1},y\right)\left(x-a_{i}\right)-f\left(a_{i},y\right)\left(x-a_{i+1}\right)}{a_{i+1}-a_{i}}.
$$

证明 $f_{n}$ 在 $\mathbb{R}\times\mathbb{R}^{k}$ 上 Borel 可测且 $f_{n}\to{}f$ 点点收敛, 从而 $f$ 在 $\mathbb{R}\times\mathbb{R}^{k}$ 上 Borel 可测. 并由此归纳证明: $\mathbb{R}^{n}$ 上每个逐变量连续的函数都是 Borel 可测的.

## 2

设 $f,g$ 是可积函数, $a,b\in\mathbb{R}$, 证明:

1. 线性性: $\int_{X}\left(af+bg\right)\mathrm{d}\mu=a\int_{X}f\,\mathrm{d}\mu+b\int_{X}g\,\mathrm{d}\mu$;

2. 单调性: 若 $f\le{}g$ 几乎处处, 则 $\int_{X}f\,\mathrm{d}\mu\le\int_{X}g\,\mathrm{d}\mu$;

3. 三角不等式: $\left|\int_{X}f\,\mathrm{d}\mu\right|\le\int_{X}\left|f\right|\mathrm{d}\mu$;

4. 若 $f=g$ 几乎处处, 则 $\int_{X}f\,\mathrm{d}\mu=\int_{X}g\,\mathrm{d}\mu$.
