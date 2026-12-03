# week12

## 1

设 $F(x)=x^{2}\sin(x^{-1})$, $G(x)=x^{2}\sin(x^{-2})$ 对 $x\ne0$, 且 $F(0)=G(0)=0$.

(a) $F$ 与 $G$ 处处可微 (包括 $x=0$);

(b) $F\in{}BV([-1,1])$, 但 $G\notin{}BV([-1,1])$.

## 2

若 $F_{1},F_{2},\dots,F\in{}NBV$ 且 $F_{j}\to{}F$ 逐点收敛, 则 $T_{F}\le\liminf_{j\to\infty}T_{F_{j}}$.

## 3

设 $f:[a,b]\to\mathbb{R}$, 把 $f$ 的图像看作 $\mathbb{C}$ 的子集 $\{t+if(t):t\in[a,b]\}$. 该图像的长度 $L$ 定义为所有内接多边形长度之和的上确界. (内接多边形是连接 $t_{j-1}+if(t_{j-1})$ 与 $t_{j}+if(t_{j})$ 的线段之并, $1\le{}j\le{}n$, 其中 $a=t_{0}<\cdots<{}t_{n}=b$.)

(a) 令 $F(t)=t+if(t)$, 则 $L$ 是 $F$ 在 $[a,b]$ 上的全变差;

(b) 若 $f$ 绝对连续, 则 $L=\int_{a}^{b}[1+(f'(t))^{2}]^{1/2}\mathrm{d}t$.

## 4

若 $\{F_{j}\}$ 是 $[a,b]$ 上的一列非负递增函数, 且 $F:=\sum_{j}F_{j}$ 满足 $F(x)<\infty$ 对所有 $x\in[a,b]$ 成立, 则 $F'(x)=\sum_{j}F_{j}'(x)$ 对几乎所有 $x\in[a,b]$ 成立.

## 5

函数 $F:(a,b)\to\mathbb{R}$ ($-\infty\le{}a<{}b\le\infty$) 称为凸的, 若 $F(\lambda{}s+(1-\lambda)t)\le\lambda{}F(s)+(1-\lambda)F(t)$ 对所有 $s,t\in(a,b)$ 和 $\lambda\in(0,1)$ 成立.

(a) $F$ 凸当且仅当对所有 $s,t,s',t'\in(a,b)$ 满足 $s\le{}s'<{}t'$, $s<{}t\le{}t'$: $\frac{F(t)-F(s)}{t-s}\le\frac{F(t')-F(s')}{t'-s'}$;

(b) $F$ 凸当且仅当 $F$ 在 $(a,b)$ 的每个紧子区间上绝对连续且 $F'$ 递增 (在其定义处);

(c) 若 $F$ 凸且 $t_{0}\in(a,b)$, 则存在 $\beta\in\mathbb{R}$ 使 $F(t)-F(t_{0})\ge\beta(t-t_{0})$ 对所有 $t\in(a,b)$ 成立;

(d) (Jensen 不等式) 若 $(X,\mathcal{M},\mu)$ 是测度空间且 $\mu(X)=1$, $g:X\to(a,b)\in{}L^{1}(\mu)$, $F$ 在 $(a,b)$ 上凸, 则 $F(\int{}g\,\mathrm{d}\mu)\le\int{}F\circ{}g\,\mathrm{d}\mu$.
