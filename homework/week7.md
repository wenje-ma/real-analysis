# week7

## 3

设 $\mu(X)<\infty$, $f:X\times[0,1]\to\mathbb{C}$ 满足: 对每个 $y\in[0,1]$, $f(\cdot,y)$ 可测; 对每个 $x\in{}X$, $f(x,\cdot)$ 连续.

(a) 若 $0<\varepsilon,\delta<1$, 则 $E_{\varepsilon,\delta}=\{x:\lvert{}f(x,y)-f(x,0)\rvert\le\varepsilon\text{~对所有~}y<\delta\}$ 是可测集;

(b) 对任意 $\varepsilon>0$ 存在集合 $E\subset{}X$ 使得 $\mu(E)<\varepsilon$ 且 $f(\cdot,y)\to{}f(\cdot,0)$ 在 $E^{c}$ 上一致收敛 ($y\to0$).

## 4

(Luzin 定理) 若 $f:[a,b]\to\mathbb{C}$ 是 Lebesgue 可测的且 $\varepsilon>0$, 则存在紧集 $E\subset[a,b]$ 使得 $\mu(E^{c})<\varepsilon$ 且 $f|_{E}$ 连续.

## 5

设 $\mathcal{E}$ 为所有矩形框的有限不交并全体, 证明 $\mathcal{E}$ 为一个代数. 对于 $E=\bigcup_{i=1}^{n}A_{i}\times{}B_{i}$ (两两不交), 定义 $\pi(E):=\sum_{i=1}^{n}\mu(A_{i})\nu(B_{i})$. 证明 $\pi$ 为 $\mathcal{E}$ 上的准测度, 且由该准测度导出的 $\sigma(\mathcal{E})$ 上的测度与**定理 10.1.4 (乘积测度的存在唯一性)** 中定义的乘积测度一致.

## 6

设 $X=Y=[0,1]$, $\mathcal{M}=\mathcal{N}=\mathcal{B}_{[0,1]}$, $\mu$ 是 Lebesgue 测度, $\nu$ 是计数测度. 若 $D=\{(x,x):x\in[0,1]\}$ 是 $X\times{}Y$ 中的对角线, 则 $\iint\chi_{D}\,\mathrm{d}\mu\,\mathrm{d}\nu$, $\iint\chi_{D}\,\mathrm{d}\nu\,\mathrm{d}\mu$ 与 $\int\chi_{D}\,\mathrm{d}(\mu\times\nu)$ 不全相等.

## 2

设 $(X,\mathcal{M},\mu)$ 是 $\sigma$-有限测度空间且 $f\in{}L^{+}(X)$. 令 $G_{f}=\{(x,y)\in{}X\times[0,\infty]:y\le{}f(x)\}$. 则 $G_{f}$ 是 $\mathcal{M}\otimes\mathcal{B}_{\mathbb{R}}$-可测的且 $\mu\times{}m(G_{f})=\int{}f\,\mathrm{d}\mu$; 若把定义中 $y\le{}f(x)$ 的不等式换成 $y<{}f(x)$, 结论同样成立.
