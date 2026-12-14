# 概率论笔记

## 1 概率论独立性

1. **独立性定义**

   

    - 事件独立性：若事件 $A,B$ 满足 $P(AB)=P(A)\cdot P(B)$，则 $A,B$ 独立。
    - 随机变量独立性：若对 $R$ 上的可测集 $C,D$，都有 $P(X\in C,Y\in D)=P(X\in C)P(Y\in D)$，则随机变量 $X,Y$ 独立。

   

2. **σ - field（σ 域）间的独立性**

    若 $\forall A\in F,B\in G$，事件 $A,B$ 独立，则称 $\sigma$ 域 $F,G$ 独立。

   

3. **定理 1.1**

    若随机变量 $X,Y$ 独立，则对 $\sigma(X)$ 中任意集合 $A$（可表示为 $A=\{X\in C\}$，$C$ 为 $R$ 上可测集）、$\sigma(Y)$ 中任意集合 $B$（可类似表示为 $B=\{Y\in D\}$，$D$ 为 $R$ 上可测集），有 $P(AB)=P(X\in C,Y\in D)=P(X\in C)P(Y\in D)$。

    若 $F,G$ 为两个 $\sigma$ 域，且 $X$ 关于 $F$ 可测（即 $\forall C\in R,\{X\in C\}\in F$）、$Y$ 关于 $G$ 可测，则 $P(X\in C,Y\in D)=P(X\in C)P(Y\in D)$。

   

4. **定理 1.2**

   

    - (i) 若 A,B 独立，则 $A^c$,B 独立；同理，$A,B^c$、$A^c,B^c$也独立。

     

        （测度性质验证：$P(A^c B)=P(B)-P(AB)=P(B)-P(A)P(B)=P(A^c)P(B)$）

    - (ii) 对 $\forall C,D\in R$，若 $X\in C$ 的可能结果为 $\{\phi,A,A^c,\Omega\}$，$Y\in D$ 的可能结果为 $\{\phi,B,B^c,\Omega\}$，则 $\sigma(X),\sigma(Y)$ 一定独立；特别地，指示函数 $X=I_A,Y=I_B$ 独立。

   

5. **定理 1.3（多个随机变量独立）**

    若多个事件 $A_1,A_2,\cdots,A_n$ 独立，则 $P(⋂_{i=1}^nA_i)=\Pi_{i=1}^nP(A_i)$。

   

6. **定理 1.4**

    Dynkin's π - λ 定理（待证明）。

   

7. **定理 1.5（集族的独立性）**

    若集族 $A_1,A_2,\cdots,A_n$ 满足：对任意 $I\subset\{1,2,\cdots,n\}$ 及 $A_i\in A_i$，都有 $P(\bigcap_{i\in I}A_i)=\prod_{i\in I}P(A_i)$，则称集族独立。

    特别地，当每个 $A_i$ 都包含全集 $\Omega$ 时，集族独立性等价于 $P(\bigcap_{i=1}^{n}A_i)=\prod_{i=1}^{n}P(A_i)$。

### 随机变量独立性

#### 1.1 随机变量独立性

##### 1.1.1 独立的充分条件

涉及 **$\pi$-system（$\pi$ 系）** 与 **$\lambda$-system（$\lambda$ 系）**：

- $\pi$-system：对 “交运算” 封闭（即若 $A,B$ 属于该系，则 $A\cap B$ 也属于该系）。

- $\lambda$-system：满足以下三条：

    1）全集 $\Omega\in\lambda$；

    2）对 “差运算” 封闭（即若 $A\subset B$ 且 $A,B\in\lambda$，则 $B\setminus A\in\lambda$）；

    3）对 “单调增收敛” 封闭（即若 $A_n\in\lambda$ 且 $A_n\uparrow A$，则 $A\in\lambda$）。

根据 **$\pi$-$\lambda$ 定理**：若 $\lambda$ 是 $\lambda$-system，且包含某个 $\pi$-system，则该 $\pi$ 系（即由该 $\pi$-系生成的 $\sigma$ 域含于 $\lambda$-系）。

##### 独立的证明（若干 π - system 独立 ⇒ 其生成的 σ 域独立）

从 $A_i$（对应 $\pi$-system 中的集合）中选取 $A_i$（$i=2,3,\cdots,n$），令 $F=A_2\cap\cdots\cap A_n$，定义集合类：

```math
L=\{A:P(A\cap F)=P(A)P(F)\}
```

验证 $L$ 是 $\lambda$-system：

1）$\Omega\in L$：因 $P(\Omega\cap F)=P(F)=P(\Omega)P(F)$，故成立。

2）对差运算封闭：若 $A\subset B$，则

```math
P((B\setminus A)\cap F)=P(B\cap F)-P(A\cap F)=P(B)P(F)-P(A)P(F)=P(B\setminus A)P(F),
```

故 $B\setminus A\in L$。

3）对单调增收敛封闭：若 $B_k\in L$ 且 $B_k\uparrow B$，则

```math
P(B\cap F)=\lim_{k\to\infty}P(B_k\cap F)=\lim_{k\to\infty}P(B_k)P(F)=P(B)P(F),
```

故 $B\in L$。

由 $\pi$-$\lambda$ 定理，若 $A_1$ 所在的 $\pi$-system 满足条件，则其生成的 $\sigma(A_1)\subset L$。因此，对 $A_1\in\sigma(A_1)$，有 $P(A_1\cap F)=P(A_1)P(F)$，即

```math
P(A_1\cap A_2\cap\cdots\cap A_n)=P(A_1)P(A_2)\cdots P(A_n),
```

从而证明由 $\pi$-system 生成的 $\sigma$ 域（对应随机变量的 $\sigma$ 域 $\sigma(A_i)$）独立。

1. **从事件独立到 $\sigma$ 域独立的推广**

    若 $A_1,A_2,\cdots,A_n$ 独立，则 $\sigma(A_1),A_2,\cdots,A_n$ 也满足独立关系；依此类推，可进一步得到 $\sigma(A_1),A_2,\cdots,A_m$ 独立（通过对不同事件 /$\sigma$ 域的轮换验证）。

2. **随机变量独立的判定条件**

    对于随机变量 $X_1,X_2,\cdots,X_n$，若对任意 $x_1,x_2,\cdots,x_n\in R$，满足

    ```math
    P(X_1\le x_1,X_2\le x_2,\cdots,X_n\le x_n)=\prod_{i=1}^{n}P(X_i\le x_i),
    ```

    则 $X_1,X_2,\cdots,X_n$ 独立。

    **证明思路**：考虑集合类 $A_i=\{X_i\le x\}$（$x\in R$），易知 $A_i$ 是 **$\pi$-system**（对交运算封闭）。若 $A_1,A_2,\cdots,A_n$ 独立，根据 “$\pi$-system 独立 $\Rightarrow$ 其生成的 $\sigma$ 域 $\sigma(A_i)$ 独立”，可推出 $X_i$ 对应的 $\sigma$ 域 $\sigma(X_i)$ 独立，即 $X_i$ 独立。

3. **更一般的独立情形（多指标随机变量）**

    设对任意 $1\le i\le n$、$1\le j\le m(i)$，随机变量 $X_{i,j}$ 相互独立；构造：

    - $A_i=\{\bigcap_{j\in J}F_{i,j}\}$（$J$ 是 $\{1,2,\cdots,m(i)\}$ 的子集），则 $A_i$ 生成的 $\pi$-system 可用于构造 $G_i=\sigma(\{F_{i,j}\})$，且 $G_i$ 彼此独立；
    - 对可测函数 $f_i:R^{m(i)}\to R$，函数 $f_i(X_{i,1},X_{i,2},\cdots,X_{i,m(i)})$ 独立。

    **$\sigma$ 域等价性验证**：需证明 $\sigma(f_i(X_{i,1},\cdots,X_{i,m(i)}))$ 与由 $\sigma(X_{i,j})$ 生成的 $\sigma$ 域等价。

    任取 $S_i=\{f_i(X_{i,1},\cdots,X_{i,m(i)})\le c\}$（$c\in R$，可测集），存在 $C_1,C_2,\cdots,C_{m(i)}\subset R$，使得 $X_{i,1}\in C_1,X_{i,2}\in C_2,\cdots,X_{i,m(i)}\in C_{m(i)}$ 这些事件都含于 $\sigma(A_i)$，从而建立两类 $\sigma$ 域的包含关系，最终证明等价。

1. **可测函数与 $\sigma$ 域的关系**

    若函数 $f(X_{i_1},X_{i_2},\cdots,X_{i,m(i)})$ 是可测函数（对 $R$ 上的 Borel 可测集 $C$，$f^{-1}(C)$ 是可测集），则 $f(X_{i_1},\cdots,X_{i,m(i)})\in\sigma(\bigcup_j F_{i,j})$（即函数生成的可测集含于由 $F_{i,j}$ 生成的 $\sigma$ 域内）。

2. **独立随机变量的联合分布（Theorem 2.1）**

    若 $X_1,X_2,\cdots,X_n$ 相互独立，且 $X_i$ 服从分布 $\mu_i$，则随机向量 $(X_1,X_2,\cdots,X_n)$ 具有**乘积分布** $\mu_1\times\mu_2\times\cdots\times\mu_n$。

    **证明思路**：

    选取 “矩形集合” $A_1\times A_2\times\cdots\times A_n$（这类矩形集合构成 **$\pi$-system**），则

    ```math
    P((X_1,\cdots,X_n)\in A_1\times\cdots\times A_n)=\prod_{i=1}^{n}P(X_i\in A_i)=\prod_{i=1}^{n}\mu_i(A_i)=(\mu_1\times\mu_2\times\cdots\times\mu_n)(A_1\times\cdots\times A_n).
    ```

    再通过 **$\pi$-$\lambda$ 定理**，可将此结论推广到由矩形集合生成的 $\sigma$ 系统（即 Borel $\sigma$ 域），从而证明联合分布为乘积分布。

3. **二元函数的期望（2.1.12）**

    若 $(X,Y)$ 的分布对应测度 $\mu(dx)\nu(dy)$，则对函数 $h(x,y)$，有

    ```math
    E[h(X,Y)]=\iint h(x,y)\,\mu(dx)\,\nu(dy).
    ```

    特别地，若 $h(x,y)=f(x)\cdot g(y)$（即函数可分离为关于 $x$ 和 $y$ 的乘积），则

    ```math
    E[f(X)g(Y)]=\iint f(x)g(y)\,\mu(dx)\,\nu(dy)=\int g(y)\left(\int f(x)\,\mu(dx)\right)\nu(dy)
    ```

    （体现了独立随机变量函数期望的 “分离性”，即乘积的期望等于期望的乘积）。

4. **和的分布示例**

    涉及随机变量和的概率 $P(X+Y\le z)$（需结合联合分布进一步分析，如利用卷积公式等）。

伯恩涅斯坦多项式：

```math
E\left[f(S_n/n)\right]=\sum_{m=0}^{n}f(m/n)\cdot P(S_n=m)=\sum_{m=0}^{n}f(m/n)\binom{n}{m}p^{m}(1-p)^{n-m}=f_n(p)
```

1. **设置参数**：

    - 令 $M=\sup_{x\in[0,1]}|f(x)|$（有界性，因为闭区间上的连续函数必有界）。
    - 任取 $\epsilon>0$。
    - 由于 $f$ 在闭区间上连续，所以它**一致连续**。这意味着我们可以找到一个 $\delta>0$，使得当任意两点距离 $|x-y|<\delta$ 时，函数值的差 $|f(x)-f(y)|<\epsilon$。

2. **分解误差**：

    ```math
    \left|E[f(S_n/n)]-f(p)\right|\le E\left|f(S_n/n)-f(p)\right|
    ```

    这里用到了 Jensen 不等式（定理 1.6.2），将期望移到绝对值外面会放大误差。

3. **分情况处理**：
    根据 $S_n/n$ 是否在 $p$ 的 $\delta$ 邻域内，将期望分成两部分：

    - **好情况**：$|S_n/n-p|<\delta$。
        此时，由一致连续性，$|f(S_n/n)-f(p)|<\epsilon$。这部分贡献小于 $\epsilon\cdot 1=\epsilon$。
    - **坏情况**：$|S_n/n-p|\ge\delta$。
        此时，虽然函数差值可能很大，但最大不会超过 $2M$。这部分发生的概率由切比雪夫不等式控制。

    综合起来：

    ```math
    E\left|f(S_n/n)-f(p)\right|\le\epsilon\cdot 1+2M\cdot P(|S_n/n-p|\ge\delta)
    ```

4. **代入概率上界**：
    将第 2 步得到的概率上界代入：

    ```math
    E\left|f(S_n/n)-f(p)\right|\le\epsilon+2M\cdot\frac{1}{4n\delta^{2}}
    ```

5. **取极限**：
    当 $n\to\infty$ 时，第二项 $\frac{2M}{4n\delta^{2}}\to 0$。因此：

    ```math
    \limsup_{n\to\infty}\left|E[f(S_n/n)]-f(p)\right|\le\epsilon
    ```

6. **最终结论**：
    由于 $\epsilon$ 是任意小的正数，这个上极限必须为 0，即：

    ```math
    \lim_{n\to\infty}\left|E[f(S_n/n)]-f(p)\right|=0
    ```

    而 $E[f(S_n/n)]=f_n(p)$，所以 $f_n(p)\to f(p)$。

7. **从逐点收敛到一致收敛**：
    上述证明中，$\delta$ 的选取只依赖于 $\epsilon$ 和函数 $f$ 本身，与具体的 $p$ 值无关。切比雪夫不等式的上界 $\frac{1}{4n\delta^{2}}$ 也与 $p$ 无关。因此，收敛速度对所有 $p\in[0,1]$ 是一致的。这就意味着：

    ```math
    \sup_{x\in[0,1]}|f_n(x)-f(x)|\to 0
    ```

---

## 2 强大数定律

> **待补充内容：**
> - [ ] Borel-Cantelli 引理的详细证明
> - [ ] 弱大数定律
> - [ ] 经典例子：彩票兑奖问题

### 2.1 强大数定律的陈述

若随机变量序列 $X_1, X_2, \ldots$ 独立同分布，且 $E|X_1| < \infty$，记 $\mu = EX_1$，部分和 $S_n = \sum_{i=1}^n X_i$，则：

$$\frac{S_n}{n} \to \mu \quad \text{几乎必然（a.s.）}$$

### 2.2 截断技巧与 Borel-Cantelli 引理

构造截断随机变量：

$$Y_k = X_k \cdot \mathbf{1}_{\{|X_k| \leq k\}}$$

（即当 $|X_k| \leq k$ 时 $Y_k = X_k$，否则 $Y_k = 0$）。

由期望的非负性与积分性质，对 $P(|Y_k| > k) = P(|X_k| > k)$，有：

$$\sum_{k=1}^{\infty} P(|Y_k| > k) = \sum_{k=1}^{\infty} P(|X_k| > k) \leq E|X_1| < \infty$$

根据 **Borel-Cantelli 引理**，得 $P(X_k \neq Y_k \text{ i.o.}) = 0$，即 "$X_k$ 与 $Y_k$ 几乎必然只有有限次不同"。

### 2.3 方差与积分的估计

对截断变量 $Y_k$，计算方差：

$$\text{Var}(Y_k) \leq E(Y_k^2)$$

进一步，通过积分变换（将求和转化为积分）估计 $\sum_{k=1}^{\infty} \frac{E(Y_k^2)}{k^2}$：

$$\sum_{k=1}^{\infty} \frac{E(Y_k^2)}{k^2} \leq \int_0^{\infty} \sum_{k \geq y} \frac{1}{k^2} \cdot 2y P(X_1 > y) dy$$

利用级数和 $\sum_{k \geq y} \frac{1}{k^2} \leq \int_{y-1}^{\infty} \frac{1}{t^2} dt \leq \frac{1}{y-1}$（$y \geq 1$），可证上述积分小于 $4E|X_1|$，即级数 $\sum \frac{\text{Var}(Y_k)}{k^2}$ 收敛。

### 2.4 子序列的几乎必然收敛

对指数增长的子序列 $k_n = \lfloor \alpha^n \rfloor$（$\alpha > 1$），考虑部分和 $T_{k_n} = X_1 + X_2 + \cdots + X_{k_n}$，利用切比雪夫不等式：

$$P\left(\left|\frac{T_{k_n}}{k_n} - \frac{ET_{k_n}}{k_n}\right| > \varepsilon\right) \leq \frac{\text{Var}(T_{k_n})}{\varepsilon^2 k_n^2}$$

若 $\sum_{n=1}^{\infty} \frac{\text{Var}(T_{k_n})}{k_n^2} < \infty$，由 Borel-Cantelli 引理得：

$$\frac{T_{k_n}}{k_n} - \frac{ET_{k_n}}{k_n} \to 0 \quad \text{几乎必然（a.s.）}$$

### 2.5 单调性与全序列的收敛

通过单调性将子序列的收敛推广到整个序列 $\{n\}$：对任意 $n$，存在 $k_n, k_{n+1}$ 使得 $k_n \leq n < k_{n+1}$，故

$$\frac{1}{\alpha} \cdot \frac{T_{k_n}}{k_{n+1}} \leq \frac{T_n}{n} \leq \frac{T_{k_{n+1}}}{k_n} \leq 2\alpha\mu$$

令 $\alpha \to 1$，结合子序列的收敛性，可推导 $\frac{T_n}{n}$ 的极限行为（需补充 $ET_{k_n}/k_n \to \mu$ 等条件）。

### 2.6 期望存在性的截断分析

当 $EX_i^+ = \infty$（正部期望无穷）且 $EX_i^- < \infty$（负部期望有限）时，截断技巧（令 $X_i^M = X_i \cdot \mathbf{1}_{\{|X_i| \leq M\}}$）面临困境：

- 截断后 $S_n^M/n \to EX_i^M$（强大数定律对截断变量成立）；
- 但 $\liminf_{n \to \infty} \frac{S_n}{n} \geq EX_i^M$，且当 $M \to \infty$ 时，$E(X_i^M)^+ \to EX_i^+ = \infty$；
- 故 $\liminf_{n \to \infty} \frac{S_n}{n} = \infty$（正部主导导致和无界增长）。

---

## 3. KL 散度：比较概率分布的信息代价

设概率分布 $P,Q$ 分别有密度 $p,q$。KL 散度定义为

```math
D_{\mathrm{KL}}(P\|Q)
=\int p(x)\log\frac{p(x)}{q(x)}\,dx.
```

它不是范数或对称距离，而是“用 $Q$ 描述来自 $P$ 的数据时增加了多少对数损失”。因此

```math
D_{\mathrm{KL}}(P\|Q)\ge0,
\qquad
D_{\mathrm{KL}}(P\|Q)=0
\Longleftrightarrow P=Q\quad\text{几乎处处},
```

但通常

```math
D_{\mathrm{KL}}(P\|Q)\ne D_{\mathrm{KL}}(Q\|P).
```

如果 $p(x)>0$ 而 $q(x)=0$，则 $D_{\mathrm{KL}}(P\|Q)=+\infty$。这反映了模型把真实可能事件判为不可能会付出无限的信息代价。

KL 与最大似然的关系来自

```math
D_{\mathrm{KL}}(P_{\mathrm{data}}\|Q_\theta)
=\mathbb E_{P_{\mathrm{data}}}[\log p_{\mathrm{data}}]
-\mathbb E_{P_{\mathrm{data}}}[\log q_\theta].
```

第一项与参数 $\theta$ 无关，所以最小化 KL 等价于最大化期望对数似然。若关心几何距离、弱收敛或样本可区分性，则可能更适合使用 total variation、Wasserstein、Hellinger 或 MMD；不同量回答的问题不同。
