# week5

## 4

设 $(X,\cal{M})$ 是可测空间, $\{f_{n}\}$ 是一列可测函数. 证明: 若 $\{f_{n}\}$ 是 $X$ 上的一列可测函数, 则 $\{x:\lim_{n\to\infty}f_{n}(x)\text{~存在}\}$ 是可测集.

## 5

证明: $X$ 上不可数个可测实值函数的上确界可以不是可测函数 (除非 $\sigma$-代数 $\cal{M}$ 十分特殊).

## 6

设 $f$ 是 $\bb{R}\times\bb{R}^{k}$ 上的函数, 使得对每个 $x\in\bb{R}$, $f(x,\cdot)$ 是 Borel 可测的, 且对每个 $y\in\bb{R}^{k}$, $f(\cdot,y)$ 是连续的. 对 $n\in\bb{N}$, 令 $a_{i}=i/n$, 定义: 当 $a_{i}\le{}x\le{}a_{i+1}$ 时,

$$
f_{n}(x,y)=\fr{f(a_{i+1},y)(x-a_{i})-f(a_{i},y)(x-a_{i+1})}{a_{i+1}-a_{i}}.
$$

证明 $f_{n}$ 在 $\bb{R}\times\bb{R}^{k}$ 上 Borel 可测且 $f_{n}\to{}f$ 点点收敛, 从而 $f$ 在 $\bb{R}\times\bb{R}^{k}$ 上 Borel 可测. 并由此归纳证明: $\bb{R}^{n}$ 上每个逐变量连续的函数都是 Borel 可测的.

## 2

设 $f,g$ 是可积函数, $a,b\in\bb{R}$, 证明:

1. 线性性: $\int_{X}(af+bg)\rm{d}\mu=a\int_{X}f\,\rm{d}\mu+b\int_{X}g\,\rm{d}\mu$;

2. 单调性: 若 $f\le{}g$ 几乎处处, 则 $\int_{X}f\,\rm{d}\mu\le\int_{X}g\,\rm{d}\mu$;

3. 三角不等式: $\lv\int_{X}f\,\rm{d}\mu\rv\le\int_{X}\lv{}f\rv\rm{d}\mu$;

4. 若 $f=g$ 几乎处处, 则 $\int_{X}f\,\rm{d}\mu=\int_{X}g\,\rm{d}\mu$.
