# week12

## 1

设 $F\left(x\right)=x^{2}\sin\left(x^{-1}\right)$, $G\left(x\right)=x^{2}\sin\left(x^{-2}\right)$ 对 $x\ne0$, 且 $F\left(0\right)=G\left(0\right)=0$.

(a) $F$ 与 $G$ 处处可微 (包括 $x=0$);

(b) $F\in{}BV\left(\left[-1,1\right]\right)$, 但 $G\notin{}BV\left(\left[-1,1\right]\right)$.

## 2

若 $F_{1},F_{2},\dots,F\in{}NBV$ 且 $F_{j}\to{}F$ 逐点收敛, 则 $T_{F}\le\liminf_{j\to\infty}T_{F_{j}}$.

## 3

设 $f:\left[a,b\right]\to\mathbb{R}$, 把 $f$ 的图像看作 $\mathbb{C}$ 的子集 $\left\{t+if\left(t\right):t\in\left[a,b\right]\right\}$. 该图像的长度 $L$ 定义为所有内接多边形长度之和的上确界. (内接多边形是连接 $t_{j-1}+if\left(t_{j-1}\right)$ 与 $t_{j}+if\left(t_{j}\right)$ 的线段之并, $1\le{}j\le{}n$, 其中 $a=t_{0}<\cdots<{}t_{n}=b$.)

(a) 令 $F\left(t\right)=t+if\left(t\right)$, 则 $L$ 是 $F$ 在 $\left[a,b\right]$ 上的全变差;

(b) 若 $f$ 绝对连续, 则 $L=\int_{a}^{b}\left[1+\left(f'\left(t\right)\right)^{2}\right]^{1/2}\mathrm{d}t$.

## 4

若 $\left\{F_{j}\right\}$ 是 $\left[a,b\right]$ 上的一列非负递增函数, 且 $F:=\sum_{j}F_{j}$ 满足 $F\left(x\right)<\infty$ 对所有 $x\in\left[a,b\right]$ 成立, 则 $F'\left(x\right)=\sum_{j}F_{j}'\left(x\right)$ 对几乎所有 $x\in\left[a,b\right]$ 成立.

## 5

函数 $F:\left(a,b\right)\to\mathbb{R}$ ($-\infty\le{}a<{}b\le\infty$) 称为凸的, 若 $F\left(\lambda{}s+\left(1-\lambda\right)t\right)\le\lambda{}F\left(s\right)+\left(1-\lambda\right)F\left(t\right)$ 对所有 $s,t\in\left(a,b\right)$ 和 $\lambda\in\left(0,1\right)$ 成立.

(a) $F$ 凸当且仅当对所有 $s,t,s',t'\in\left(a,b\right)$ 满足 $s\le{}s'<{}t'$, $s<{}t\le{}t'$: $\frac{F\left(t\right)-F\left(s\right)}{t-s}\le\frac{F\left(t'\right)-F\left(s'\right)}{t'-s'}$;

(b) $F$ 凸当且仅当 $F$ 在 $\left(a,b\right)$ 的每个紧子区间上绝对连续且 $F'$ 递增 (在其定义处);

(c) 若 $F$ 凸且 $t_{0}\in\left(a,b\right)$, 则存在 $\beta\in\mathbb{R}$ 使 $F\left(t\right)-F\left(t_{0}\right)\ge\beta\left(t-t_{0}\right)$ 对所有 $t\in\left(a,b\right)$ 成立;

(d) (Jensen 不等式) 若 $\left(X,\mathcal{M},\mu\right)$ 是测度空间且 $\mu\left(X\right)=1$, $g:X\to\left(a,b\right)\in{}L^{1}\left(\mu\right)$, $F$ 在 $\left(a,b\right)$ 上凸, 则 $F\left(\int{}g\,\mathrm{d}\mu\right)\le\int{}F\circ{}g\,\mathrm{d}\mu$.
