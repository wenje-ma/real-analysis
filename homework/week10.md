# week10

## 4

设 $\nu$ 是 $(X,\cal{M})$ 上的符号测度, $E\in\cal{M}$.

(a) $\nu^{+}(E)=\sup\{\nu(F):F\in\cal{M},F\subset{}E\}$, 且 $\nu^{-}(E)=-\inf\{\nu(F):F\in\cal{M},F\subset{}E\}$;

(b) $\lv\nu\rv(E)=\sup\{\sum_{i}\lv\nu(E_{i})\rv:n\in\bb{N},E_{1},\dots,E_{n}\text{~两两不交},\bigcup_{i=1}^{n}E_{i}=E\}$.

## 5

设 $\{\nu_{j}\}$ 是一列正测度. 若 $\nu_{j}\perp\mu$ 对一切 $j$, 则 $\sum_{j}\nu_{j}\perp\mu$; 若 $\nu_{j}\ll\mu$ 对一切 $j$, 则 $\sum_{j}\nu_{j}\ll\mu$.

## 6

设 $\mu$ 是正测度. 一族函数 $\{f_{\alpha}\}_{\alpha\in{}A}\subset{}L^{1}(\mu)$ 称为一致可积的, 若对任意 $\ep>0$ 存在 $\delta>0$ 使得 $\lv\int_{E}f_{\alpha}\,\rm{d}\mu\rv<\ep$ 对所有 $\alpha\in{}A$ 成立, 只要 $\mu(E)<\delta$.

(a) $L^{1}(\mu)$ 的任意有限子集是一致可积的;

(b) 若 $\{f_{n}\}$ 是 $L^{1}(\mu)$ 中的序列且在 $L^{1}$ 度量下收敛于 $f\in{}L^{1}(\mu)$, 则 $\{f_{n}\}$ 是一致可积的.

## 1

对 $j=1,2$, 设 $\mu_{j},\nu_{j}$ 是 $(X_{j},\cal{M}_{j})$ 上的 $\sigma$-有限测度且 $\nu_{j}\ll\mu_{j}$. 则 $\nu_{1}\times\nu_{2}\ll\mu_{1}\times\mu_{2}$, 且

$$
\fr{\rm{d}(\nu_{1}\times\nu_{2})}{\rm{d}(\mu_{1}\times\mu_{2})}(x_{1},x_{2})=\fr{\rm{d}\nu_{1}}{\rm{d}\mu_{1}}(x_{1})\cdot\fr{\rm{d}\nu_{2}}{\rm{d}\mu_{2}}(x_{2}).
$$

## 2

设 $\mu,\nu$ 是 $(X,\cal{M})$ 上的测度且 $\nu\ll\mu$, 令 $\lambda=\mu+\nu$. 若 $f=\fr{\rm{d}\nu}{\rm{d}\lambda}$, 则 $0\le{}f<1$ $\mu$-几乎处处, 且 $\fr{\rm{d}\nu}{\rm{d}\mu}=\fr{f}{1-f}$.
