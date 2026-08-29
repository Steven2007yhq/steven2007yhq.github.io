---
title: "从薛定谔方程到一维量子谐振子：推导与知识点"
date: 2026-08-29
lastmod: 2026-08-29
draft: false
author: "袁华卿 (Steve)"
description: "从势能、概率幅和拉普拉斯算符讲起，用分离变量法得到定态薛定谔方程，并依次推导无限深势阱与一维量子谐振子的波函数和能级。"
tags: ["量子力学", "薛定谔方程", "一维谐振子", "无限深势阱", "学习笔记"]
categories: ["学习笔记"]
math: true
---

初看薛定谔方程，它把复数、概率、偏微分和能量算符都压进了同一个式子：

\[
i\hbar\frac{\partial \Psi(\mathbf r,t)}{\partial t}
{}={}
\left[-\frac{\hbar^2}{2m}\nabla^2+V(\mathbf r,t)\right]
\Psi(\mathbf r,t).
\]

但它的核心意思并不复杂：**当前的量子态和系统的能量规则，共同决定下一时刻的量子态。** 本文从各个符号的含义开始，沿着下面这条路线逐步推导：

> 含时薛定谔方程 → 定态薛定谔方程 → 无限深势阱 → 一维量子谐振子

## 1. 薛定谔方程中的每一项

把哈密顿算符记作 \(\hat H\)，含时薛定谔方程可以简写成

\[
i\hbar\frac{\partial\Psi}{\partial t}=\hat H\Psi,
\qquad
\hat H=-\frac{\hbar^2}{2m}\nabla^2+V.
\]

其中：

- \(\Psi(\mathbf r,t)\) 是波函数，描述系统的量子态；
- \(i\) 是虚数单位；
- \(\hbar=h/(2\pi)\) 是约化普朗克常数；
- \(-\hbar^2\nabla^2/(2m)\) 是动能算符；
- \(V(\mathbf r,t)\) 是势能；
- \(\hat H\) 是总能量算符，即哈密顿算符。

### 1.1 势能 \(V\) 的含义

\(V(\mathbf r,t)\) 表示粒子位于 \(\mathbf r\)、时刻为 \(t\) 时所具有的势能，单位是能量。它不是波函数，而是外部环境对粒子作用方式的数学描述。

例如：

\[
\begin{aligned}
\text{自由粒子：}&\quad V=0,\\
\text{谐振子：}&\quad V(x)=\frac12m\omega^2x^2,\\
\text{库仑势：}&\quad V(r)=-\frac{e^2}{4\pi\varepsilon_0r}.
\end{aligned}
\]

如果 \(\phi\) 是电势，则电荷 \(q\) 的电势能为 \(V=q\phi\)。经典力学中的力与势能满足 \(\mathbf F=-\nabla V\)，因此真正改变运动状态的是势能在空间中的变化。

### 1.2 概率幅与概率

波函数给出的是**概率幅**，它通常是复数，并不等于概率。实际概率由模平方得到：

\[
\rho(x,t)=|\Psi(x,t)|^2.
\]

粒子出现在区间 \([a,b]\) 内的概率为

\[
P(a\le x\le b)=\int_a^b|\Psi(x,t)|^2\,dx.
\]

归一化要求粒子出现在整个空间中的总概率为 1：

\[
\int_{-\infty}^{\infty}|\Psi(x,t)|^2\,dx=1.
\]

概率幅还包含相位。因此有两条可能路径时，应当先把概率幅相加，再取模平方：

\[
P=|A_1+A_2|^2,
\]

而不是直接计算 \(|A_1|^2+|A_2|^2\)。两条路径的相位可以相互增强或抵消，这就是量子干涉的来源。

### 1.3 倒三角 \(\nabla\) 与 \(\nabla^2\)

符号 \(\nabla\) 读作 Nabla。薛定谔方程中出现的是它的“平方” \(\nabla^2\)，称为**拉普拉斯算符**。

三维直角坐标下：

\[
\nabla^2
{}={}
\frac{\partial^2}{\partial x^2}
+\frac{\partial^2}{\partial y^2}
+\frac{\partial^2}{\partial z^2}.
\]

在一维问题中，它退化为

\[
\nabla^2\Psi=\frac{\partial^2\Psi}{\partial x^2}.
\]

直观上，二阶导数衡量波函数的弯曲程度。波函数在空间中变化得越快，通常对应越大的动量和动能。

## 2. 为什么会得到这样的方程

非相对论经典力学中的总能量为

\[
E=\frac{p^2}{2m}+V.
\]

量子力学把能量和动量替换为算符：

\[
E\longrightarrow i\hbar\frac{\partial}{\partial t},
\qquad
p\longrightarrow -i\hbar\nabla.
\]

由于动能中含有 \(p^2\)，动量算符平方后便产生二阶空间导数：

\[
\frac{\hat p^2}{2m}
{}={}
-\frac{\hbar^2}{2m}\nabla^2.
\]

把这些对应关系代入经典能量表达式，就得到薛定谔方程的形式。严格来说，薛定谔方程是非相对论量子力学的基本公设；上述过程说明它为什么具有这种结构，而不是从经典力学严格证明量子力学。

## 3. 从含时方程得到定态方程

现在假设势能不随时间变化，即 \(V=V(\mathbf r)\)。含时方程为

\[
i\hbar\frac{\partial\Psi(\mathbf r,t)}{\partial t}
{}={}
\left[-\frac{\hbar^2}{2m}\nabla^2+V(\mathbf r)\right]
\Psi(\mathbf r,t).
\]

使用分离变量法，假设

\[
\Psi(\mathbf r,t)=\psi(\mathbf r)T(t).
\]

代回原方程并除以 \(\psi T\)：

\[
i\hbar\frac{1}{T}\frac{dT}{dt}
{}={}
\frac{1}{\psi}
\left[-\frac{\hbar^2}{2m}\nabla^2+V(\mathbf r)\right]\psi.
\]

左边只依赖时间，右边只依赖位置。要使它们对任意位置和时刻都相等，两边必须等于同一个常数，把它记为能量 \(E\)。空间部分于是满足

\[
\boxed{
\left[-\frac{\hbar^2}{2m}\nabla^2+V(\mathbf r)\right]\psi(\mathbf r)
=E\psi(\mathbf r)
}.
\]

这就是**定态薛定谔方程**，也可以写作哈密顿算符的本征值方程：

\[
\hat H\psi=E\psi.
\]

时间部分满足

\[
i\hbar\frac{dT}{dt}=ET,
\]

解为

\[
T(t)=e^{-iEt/\hbar}.
\]

因此完整波函数为

\[
\Psi(\mathbf r,t)=\psi(\mathbf r)e^{-iEt/\hbar}.
\]

因为 \(|e^{-iEt/\hbar}|^2=1\)，所以

\[
|\Psi(\mathbf r,t)|^2=|\psi(\mathbf r)|^2.
\]

“定态”并不意味着波函数完全不变，而是它随时间只增加一个整体相位，概率密度保持不变。

## 4. 示例一：一维无限深方势阱

设势阱宽度为 \(L\)：

\[
V(x)=
\begin{cases}
0,&0\lt x\lt L,\\
\infty,&x\le0\text{ 或 }x\ge L.
\end{cases}
\]

势阱外势能无穷大，粒子不可能出现在那里，因此阱外 \(\psi=0\)，边界条件为

\[
\psi(0)=0,
\qquad
\psi(L)=0.
\]

### 4.1 势阱内求解

阱内 \(V=0\)，定态方程变成

\[
-\frac{\hbar^2}{2m}\frac{d^2\psi}{dx^2}=E\psi.
\]

定义

\[
k^2=\frac{2mE}{\hbar^2},
\]

则有

\[
\frac{d^2\psi}{dx^2}+k^2\psi=0.
\]

通解为

\[
\psi(x)=A\sin(kx)+B\cos(kx).
\]

由 \(\psi(0)=0\) 得到 \(B=0\)，再由 \(\psi(L)=0\) 得到

\[
\sin(kL)=0
\quad\Longrightarrow\quad
kL=n\pi,
\qquad n=1,2,3,\ldots
\]

因此

\[
k_n=\frac{n\pi}{L}.
\]

这里不能取 \(n=0\)，否则波函数处处为零，无法表示一个粒子。

### 4.2 归一化与能级

归一化条件为

\[
\int_0^L|\psi_n(x)|^2\,dx=1.
\]

利用

\[
\int_0^L\sin^2\left(\frac{n\pi x}{L}\right)dx=\frac{L}{2},
\]

得到归一化常数 \(A=\sqrt{2/L}\)。所以

\[
\boxed{
\psi_n(x)=
\sqrt{\frac{2}{L}}
\sin\left(\frac{n\pi x}{L}\right)
},
\qquad 0\lt x\lt L.
\]

允许的能量为

\[
\boxed{
E_n=\frac{n^2\pi^2\hbar^2}{2mL^2}
=\frac{n^2h^2}{8mL^2}
}.
\]

基态对应 \(n=1\)：

\[
\boxed{
\psi_1(x)=\sqrt{\frac{2}{L}}
\sin\left(\frac{\pi x}{L}\right)
},
\qquad
\boxed{E_1=\frac{h^2}{8mL^2}}.
\]

这说明受限粒子的能量不是连续的，而只能取一系列离散值。势阱越窄，能级间隔越大。

## 5. 示例二：一维量子谐振子

经典简谐振子的恢复力为 \(F=-m\omega^2x\)，对应的势能为

\[
V(x)=\frac12m\omega^2x^2.
\]

因此哈密顿算符为

\[
\hat H
{}={}
\frac{\hat p^2}{2m}+\frac12m\omega^2\hat x^2,
\qquad
\hat p=-i\hbar\frac{d}{dx}.
\]

直接求解相应的二阶微分方程会引出 Hermite 多项式。升降算符方法能够更清楚地展示能级为什么等间隔。

### 5.1 定义升降算符

定义湮灭算符 \(\hat a\) 和产生算符 \(\hat a^\dagger\)：

\[
\hat a
{}={}
\sqrt{\frac{m\omega}{2\hbar}}\,\hat x
+\frac{i}{\sqrt{2m\hbar\omega}}\,\hat p,
\]

\[
\hat a^\dagger
{}={}
\sqrt{\frac{m\omega}{2\hbar}}\,\hat x
-\frac{i}{\sqrt{2m\hbar\omega}}\,\hat p.
\]

位置和动量满足对易关系

\[
[\hat x,\hat p]=i\hbar.
\]

由此可以得到

\[
[\hat a,\hat a^\dagger]=1.
\]

计算 \(\hat a^\dagger\hat a\)：

\[
\hat a^\dagger\hat a
{}={}
\frac{m\omega}{2\hbar}\hat x^2
+\frac{1}{2m\hbar\omega}\hat p^2
-\frac12.
\]

两边乘以 \(\hbar\omega\)，便得到

\[
\boxed{
\hat H=\hbar\omega
\left(\hat a^\dagger\hat a+\frac12\right)
}.
\]

把 \(\hat N=\hat a^\dagger\hat a\) 称为数算符。它的本征值只能是非负整数 \(n=0,1,2,\ldots\)，所以谐振子的能量为

\[
\boxed{
E_n=\hbar\omega\left(n+\frac12\right)
},
\qquad n=0,1,2,\ldots
\]

相邻能级的间隔恒为

\[
E_{n+1}-E_n=\hbar\omega.
\]

### 5.2 推导基态波函数

基态是最低能量状态。如果再用 \(\hat a\) 降低一次能量，就会得到比最低能量更低的状态，这是不允许的。因此基态必须满足

\[
\hat a\psi_0(x)=0.
\]

把动量算符 \(\hat p=-i\hbar\,d/dx\) 代入 \(\hat a\)：

\[
\left(
\sqrt{\frac{m\omega}{2\hbar}}x
+\sqrt{\frac{\hbar}{2m\omega}}\frac{d}{dx}
\right)\psi_0(x)=0.
\]

整理为

\[
\frac{d\psi_0}{dx}
{}={}
-\frac{m\omega}{\hbar}x\psi_0.
\]

分离变量并积分：

\[
\frac{d\psi_0}{\psi_0}
{}={}
-\frac{m\omega}{\hbar}x\,dx,
\]

\[
\ln\psi_0
{}={}
-\frac{m\omega}{2\hbar}x^2+C.
\]

所以基态波函数具有高斯形式：

\[
\psi_0(x)=A
\exp\left(-\frac{m\omega x^2}{2\hbar}\right).
\]

利用归一化条件

\[
\int_{-\infty}^{\infty}|\psi_0(x)|^2\,dx=1
\]

以及高斯积分

\[
\int_{-\infty}^{\infty}e^{-\alpha x^2}\,dx
=\sqrt{\frac{\pi}{\alpha}},
\]

可得

\[
A=\left(\frac{m\omega}{\pi\hbar}\right)^{1/4}.
\]

因此

\[
\boxed{
\psi_0(x)
{}={}
\left(\frac{m\omega}{\pi\hbar}\right)^{1/4}
\exp\left(-\frac{m\omega x^2}{2\hbar}\right)
}.
\]

基态能量不是零，而是

\[
\boxed{E_0=\frac12\hbar\omega}.
\]

这称为**零点能**。如果基态能量为零，粒子的位置和动量都必须完全确定为零，这会违反海森堡不确定性关系。因此即使处于最低能量状态，量子谐振子也仍然存在不可消除的涨落。

### 5.3 激发态波函数

反复使用产生算符可以从基态得到全部激发态：

\[
|n\rangle
{}={}
\frac{(\hat a^\dagger)^n}{\sqrt{n!}}|0\rangle.
\]

在位置表象中，归一化波函数为

\[
\boxed{
\psi_n(x)
{}={}
\frac{1}{\sqrt{2^n n!}}
\left(\frac{m\omega}{\pi\hbar}\right)^{1/4}
H_n\left(\sqrt{\frac{m\omega}{\hbar}}x\right)
\exp\left(-\frac{m\omega x^2}{2\hbar}\right)
},
\]

其中 \(H_n\) 是第 \(n\) 阶 Hermite 多项式。完整的含时定态为

\[
\Psi_n(x,t)=\psi_n(x)e^{-iE_nt/\hbar}.
\]

第 \(n\) 个波函数具有 \(n\) 个节点，并满足奇偶性

\[
\psi_n(-x)=(-1)^n\psi_n(x).
\]

## 6. 无限深势阱与谐振子的比较

| 特征 | 无限深势阱 | 一维谐振子 |
| --- | --- | --- |
| 势能 | 阱内为零，边界处无穷大 | \(V(x)=m\omega^2x^2/2\) |
| 量子数 | \(n=1,2,3,\ldots\) | \(n=0,1,2,\ldots\) |
| 能级 | \(E_n\propto n^2\) | \(E_n=\hbar\omega(n+1/2)\) |
| 能级间隔 | 随 \(n\) 增大 | 恒为 \(\hbar\omega\) |
| 基态形状 | 半个正弦波 | 高斯函数 |
| 基态能量 | \(h^2/(8mL^2)\) | \(\hbar\omega/2\) |

两种体系虽然势能完全不同，却揭示了同一个核心事实：**边界条件和可归一化条件会筛选出允许的波函数，从而使能量量子化。**

## 7. 核心知识点总结

1. 波函数是概率幅，\(|\Psi|^2\) 才是概率密度。
2. \(V\) 是势能函数；不同的势能对应不同的量子体系。
3. \(\nabla^2\) 是拉普拉斯算符，在一维中就是对 \(x\) 求二阶导数。
4. 当势能不随时间变化时，可以用分离变量法得到 \(\hat H\psi=E\psi\)。
5. 定态的概率密度不随时间变化，但波函数仍带有相位因子 \(e^{-iEt/\hbar}\)。
6. 无限深势阱的边界条件给出正弦波本征态和 \(E_n\propto n^2\) 的离散能级。
7. 一维谐振子的升降算符给出等间隔能级 \(E_n=\hbar\omega(n+1/2)\)。
8. 谐振子基态是高斯波函数，并具有不可消除的零点能 \(\hbar\omega/2\)。

从数学角度看，求解定态薛定谔方程就是求哈密顿算符的本征函数和本征值；从物理角度看，它是在寻找一个量子体系允许存在的稳定状态及其能量。
