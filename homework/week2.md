# week2

## 6

证明**定理 4.5.3 (截面可测性)**: 设 $(X,\cal{F})$, $(Y,\cal{G})$ 为可测空间. 若 $E\in\cal{F}\otimes\cal{G}$, 则对任意 $x\in{}X$ 和 $y\in{}Y$, 其截面

$$
E_{x}=\{y\in{}Y:(x,y)\in{}E\}\in\cal{G},\quad{}E^{y}=\{x\in{}X:(x,y)\in{}E\}\in\cal{F}.
$$

## 7

证明**定理 4.5.4 (Borel 集的乘积)**: 对 Euclid 空间中的 Borel $\sigma$-代数,

$$
\cal{B}(\bb{R}^{m})\otimes\cal{B}(\bb{R}^{n})=\cal{B}(\bb{R}^{m+n}).
$$

## 1

设 $\{(X_{\alpha},\cal{F}_{\alpha})\}_{\alpha\in{}I}$ 是一族可测空间. 假定 $\cal{F}_{\alpha}=\sigma(\cal{E}_{\alpha})$, 其中 $\cal{E}_{\alpha}$ 为 $X_{\alpha}$ 的子集族. 证明

$$
\bigotimes_{\alpha\in{}I}\cal{F}_{\alpha}=\sigma(\{\pi_{\alpha}^{-1}(\cal{E}_{\alpha}):\alpha\in{}I\}),
$$

其中 $\pi_{\beta}:\prod_{\alpha\in{}I}X_{\alpha}\to{}X_{\beta}$ 为乘积空间到 $X_{\beta}$ 的坐标投影.

(这里 $\bigotimes_{\alpha\in{}I}\cal{F}_{\alpha}$ 按**定义 4.5.7 (任意乘积 $\sigma$-代数)**, 是由所有柱集 $\pi_{\beta}^{-1}(A_{\beta})$, $A_{\beta}\in\cal{F}_{\beta}$, $\beta\in{}I$ 生成的 $\sigma$-代数.)

## 2

证明**定理 5.4.6 (测度完备化定理)**: 任意测度空间 $(X,\cal{F},\mu)$ 都可以完备化. 即存在完备测度空间 $(X,\cal{M},\bar\mu)$ 使得:

(1) $\cal{F}\subset\cal{M}$;

(2) $\bar\mu|_{\cal{F}}=\mu$;

(3) $\cal{M}$ 是包含 $\cal{F}$ 的最小完备 $\sigma$-代数.
