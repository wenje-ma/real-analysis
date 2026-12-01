# week7

## 3

设 $\mu\left(X\right)<\infty$, $f:X\times\left[0,1\right]\to\mathbb{C}$ 满足: 对每个 $y\in\left[0,1\right]$, $f\left(\cdot,y\right)$ 可测; 对每个 $x\in{}X$, $f\left(x,\cdot\right)$ 连续.

(a) 若 $0<\varepsilon,\delta<1$, 则 $E_{\varepsilon,\delta}=\left\{x:\left|f\left(x,y\right)-f\left(x,0\right)\right|\le\varepsilon\text{~对所有~}y<\delta\right\}$ 是可测集;

(b) 对任意 $\varepsilon>0$ 存在集合 $E\subset{}X$ 使得 $\mu\left(E\right)<\varepsilon$ 且 $f\left(\cdot,y\right)\to{}f\left(\cdot,0\right)$ 在 $E^{c}$ 上一致收敛 ($y\to0$).

## 4

(Luzin 定理) 若 $f:\left[a,b\right]\to\mathbb{C}$ 是 Lebesgue 可测的且 $\varepsilon>0$, 则存在紧集 $E\subset\left[a,b\right]$ 使得 $\mu\left(E^{c}\right)<\varepsilon$ 且 $f|_{E}$ 连续.

## 5

设 $\mathcal{E}$ 为所有矩形框的有限不交并全体, 证明 $\mathcal{E}$ 为一个代数. 对于 $E=\bigcup_{i=1}^{n}A_{i}\times{}B_{i}$ (两两不交), 定义 $\pi\left(E\right):=\sum_{i=1}^{n}\mu\left(A_{i}\right)\nu\left(B_{i}\right)$. 证明 $\pi$ 为 $\mathcal{E}$ 上的准测度, 且由该准测度导出的 $\sigma\left(\mathcal{E}\right)$ 上的测度与**定理 10.1.4 (乘积测度的存在唯一性)** 中定义的乘积测度一致.

## 6

设 $X=Y=\left[0,1\right]$, $\mathcal{M}=\mathcal{N}=\mathcal{B}_{\left[0,1\right]}$, $\mu$ 是 Lebesgue 测度, $\nu$ 是计数测度. 若 $D=\left\{\left(x,x\right):x\in\left[0,1\right]\right\}$ 是 $X\times{}Y$ 中的对角线, 则 $\iint\chi_{D}\,\mathrm{d}\mu\,\mathrm{d}\nu$, $\iint\chi_{D}\,\mathrm{d}\nu\,\mathrm{d}\mu$ 与 $\int\chi_{D}\,\mathrm{d}\left(\mu\times\nu\right)$ 不全相等.

## 2

设 $\left(X,\mathcal{M},\mu\right)$ 是 $\sigma$-有限测度空间且 $f\in{}L^{+}\left(X\right)$. 令 $G_{f}=\left\{\left(x,y\right)\in{}X\times\left[0,\infty\right]:y\le{}f\left(x\right)\right\}$. 则 $G_{f}$ 是 $\mathcal{M}\otimes\mathcal{B}_{\mathbb{R}}$-可测的且 $\mu\times{}m\left(G_{f}\right)=\int{}f\,\mathrm{d}\mu$; 若把定义中 $y\le{}f\left(x\right)$ 的不等式换成 $y<{}f\left(x\right)$, 结论同样成立.
