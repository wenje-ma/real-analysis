# week10

## 4

设 $\nu$ 是 $\left(X,\mathcal{M}\right)$ 上的符号测度, $E\in\mathcal{M}$.

(a) $\nu^{+}\left(E\right)=\sup\left\{\nu\left(F\right):F\in\mathcal{M},F\subset{}E\right\}$, 且 $\nu^{-}\left(E\right)=-\inf\left\{\nu\left(F\right):F\in\mathcal{M},F\subset{}E\right\}$;

(b) $\left|\nu\right|\left(E\right)=\sup\left\{\sum_{i}\left|\nu\left(E_{i}\right)\right|:n\in\mathbb{N},E_{1},\dots,E_{n}\text{~两两不交},\bigcup_{i=1}^{n}E_{i}=E\right\}$.

## 5

设 $\left\{\nu_{j}\right\}$ 是一列正测度. 若 $\nu_{j}\perp\mu$ 对一切 $j$, 则 $\sum_{j}\nu_{j}\perp\mu$; 若 $\nu_{j}\ll\mu$ 对一切 $j$, 则 $\sum_{j}\nu_{j}\ll\mu$.

## 6

设 $\mu$ 是正测度. 一族函数 $\left\{f_{\alpha}\right\}_{\alpha\in{}A}\subset{}L^{1}\left(\mu\right)$ 称为一致可积的, 若对任意 $\varepsilon>0$ 存在 $\delta>0$ 使得 $\left|\int_{E}f_{\alpha}\,\mathrm{d}\mu\right|<\varepsilon$ 对所有 $\alpha\in{}A$ 成立, 只要 $\mu\left(E\right)<\delta$.

(a) $L^{1}\left(\mu\right)$ 的任意有限子集是一致可积的;

(b) 若 $\left\{f_{n}\right\}$ 是 $L^{1}\left(\mu\right)$ 中的序列且在 $L^{1}$ 度量下收敛于 $f\in{}L^{1}\left(\mu\right)$, 则 $\left\{f_{n}\right\}$ 是一致可积的.

## 1

对 $j=1,2$, 设 $\mu_{j},\nu_{j}$ 是 $\left(X_{j},\mathcal{M}_{j}\right)$ 上的 $\sigma$-有限测度且 $\nu_{j}\ll\mu_{j}$. 则 $\nu_{1}\times\nu_{2}\ll\mu_{1}\times\mu_{2}$, 且

$$
\frac{\mathrm{d}\left(\nu_{1}\times\nu_{2}\right)}{\mathrm{d}\left(\mu_{1}\times\mu_{2}\right)}\left(x_{1},x_{2}\right)=\frac{\mathrm{d}\nu_{1}}{\mathrm{d}\mu_{1}}\left(x_{1}\right)\cdot\frac{\mathrm{d}\nu_{2}}{\mathrm{d}\mu_{2}}\left(x_{2}\right).
$$

## 2

设 $\mu,\nu$ 是 $\left(X,\mathcal{M}\right)$ 上的测度且 $\nu\ll\mu$, 令 $\lambda=\mu+\nu$. 若 $f=\frac{\mathrm{d}\nu}{\mathrm{d}\lambda}$, 则 $0\le{}f<1$ $\mu$-几乎处处, 且 $\frac{\mathrm{d}\nu}{\mathrm{d}\mu}=\frac{f}{1-f}$.
