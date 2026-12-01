# week2

## 6

证明**定理 4.5.3 (截面可测性)**: 设 $\left(X,\mathcal{F}\right)$, $\left(Y,\mathcal{G}\right)$ 为可测空间. 若 $E\in\mathcal{F}\otimes\mathcal{G}$, 则对任意 $x\in{}X$ 和 $y\in{}Y$, 其截面

$$
E_{x}=\left\{y\in{}Y:\left(x,y\right)\in{}E\right\}\in\mathcal{G},\quad{}E^{y}=\left\{x\in{}X:\left(x,y\right)\in{}E\right\}\in\mathcal{F}.
$$

## 7

证明**定理 4.5.4 (Borel 集的乘积)**: 对 Euclid 空间中的 Borel $\sigma$-代数,

$$
\mathcal{B}\left(\mathbb{R}^{m}\right)\otimes\mathcal{B}\left(\mathbb{R}^{n}\right)=\mathcal{B}\left(\mathbb{R}^{m+n}\right).
$$

## 1

设 $\left\{\left(X_{\alpha},\mathcal{F}_{\alpha}\right)\right\}_{\alpha\in{}I}$ 是一族可测空间. 假定 $\mathcal{F}_{\alpha}=\sigma\left(\mathcal{E}_{\alpha}\right)$, 其中 $\mathcal{E}_{\alpha}$ 为 $X_{\alpha}$ 的子集族. 证明

$$
\bigotimes_{\alpha\in{}I}\mathcal{F}_{\alpha}=\sigma\left(\left\{\pi_{\alpha}^{-1}\left(\mathcal{E}_{\alpha}\right):\alpha\in{}I\right\}\right),
$$

其中 $\pi_{\beta}:\prod_{\alpha\in{}I}X_{\alpha}\to{}X_{\beta}$ 为乘积空间到 $X_{\beta}$ 的坐标投影.

(这里 $\bigotimes_{\alpha\in{}I}\mathcal{F}_{\alpha}$ 按**定义 4.5.7 (任意乘积 $\sigma$-代数)**, 是由所有柱集 $\pi_{\beta}^{-1}\left(A_{\beta}\right)$, $A_{\beta}\in\mathcal{F}_{\beta}$, $\beta\in{}I$ 生成的 $\sigma$-代数.)

## 2

证明**定理 5.4.6 (测度完备化定理)**: 任意测度空间 $\left(X,\mathcal{F},\mu\right)$ 都可以完备化. 即存在完备测度空间 $\left(X,\mathcal{M},\overline\mu\right)$ 使得:

(1) $\mathcal{F}\subset\mathcal{M}$;

(2) $\overline\mu|_{\mathcal{F}}=\mu$;

(3) $\mathcal{M}$ 是包含 $\mathcal{F}$ 的最小完备 $\sigma$-代数.
