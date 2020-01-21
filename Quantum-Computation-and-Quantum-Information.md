本页为Quantum Computation and Quantum Information读书笔记

书籍结构如下

![structure](./image/structure.png)

# 基本概念

## 概论

### Bloch球

单量子比特可以使用Bloch球表示

$$
|\psi\rangle=\cos \frac{\theta}{2}|0\rangle+ e^{i \varphi} \sin \frac{\theta}{2}|1\rangle
$$
![bloch](./image/bloch.png)

### 计算复杂度

![complexity](./image/complexity.png)

P:可以用经典计算机快速解决的问题

NP:可以用经典计算机快速验证的问题

BPP:可以利用随机算法在一定误差概率限制下快速解决的问题

BQP:可以利用量子计算机在一定误差概率限制下快速解决的问题

PSPACE:可以利用较少的空间资源解决的问题，对时间资源不做要求

（快速指可以在多项式时间内解决）

### 量子信息的几个基本目标

1. 辨别量子力学中静态资源的基本类别
2. 辨别量子力学中动态过程的基本类别
3. 量化进行动态处理引起的资源交换

## 量子力学简介

### 线性代数

#### 张量积

$$
z(|v\rangle \otimes|w\rangle)=(z|v\rangle) \otimes|w\rangle=|v\rangle \otimes(z|w\rangle)
$$



$$
\left(\left|v_{1}\right\rangle+\left|v_{2}\right\rangle\right) \otimes|w\rangle=\left|v_{1}\right\rangle \otimes|w\rangle+\left|v_{2}\right\rangle \otimes|w\rangle
$$


$$
|v\rangle \otimes\left(\left|w_{1}\right\rangle+\left|w_{2}\right\rangle\right)=|v\rangle \otimes\left|w_{1}\right\rangle+|v\rangle \otimes\left|w_{2}\right\rangle
$$


$$
(A \otimes B)(|v\rangle \otimes|w\rangle) \equiv A|v\rangle \otimes B|w\rangle
$$


$$
(A \otimes B)\left(\sum_{i} a_{i}\left|v_{i}\right\rangle \otimes\left|w_{i}\right\rangle\right) \equiv \sum_{i} a_{i} A\left|v_{i}\right\rangle\left|w_{i}\right\rangle
$$


$$
C=\sum_{i} c_{i} A_{i} \otimes B_{i}
$$

$$
\left(\sum_{i} c_{i} A_{i} \otimes B_{i}\right)|v\rangle \otimes|w\rangle \equiv \sum_{i} c_{i} A_{i}|v\rangle_{i}|w\rangle
$$

$$
\left(\sum_{i} a_{i}\left|v_{i}\right\rangle \otimes\left|w_{i}\right\rangle, \sum_{j} b_{j}\left|v_{j}^{\prime}\right\rangle \otimes\left|w_{j}^{\prime}\right\rangle\right) \equiv \sum_{i j} a_{i}^{*} b_{j}\left\langle v_{i} | v_{j}^{\prime}\right\rangle_{i}\left|w_{j}^{\prime}\right\rangle
$$


$$
A\otimes B \equiv\left\.\left[\begin{array}{cccc}{A_{11} B} & {A_{12} B} & {\dots} & {A_{1 n} B} \\\\ {A_{21} B} & {A_{22} B} & {\dots} & {A_{2 n} B} \\\\ {\vdots} & {\vdots} & {\vdots} & {\vdots} \\\\ {A_{m 1} B} & {A_{m 2} B} & {\dots} & {A_{m n} B}\end{array} \right] \right\} m p
$$

$$
\left\{
\begin{array}{l}
{d^2x \over dt^2}
     + ( {{A+B} \over r^2} + {C \over r''^2} ) x
     + C ( {1 \over r'^2} - {1 \over r''^2} ) x' = 0,\\
{d^2y \over dt^2}
     + ( {{A+B} \over r^2} + {C \over r''^2} ) y
     + C ( {1 \over r'^2} - {1 \over r''^2} ) y' = 0,\\
{d^2z \over dt^2}
     + ( {{A+B} \over r^2} + {C \over r''^2} ) z
     + C ( {1 \over r'^2} - {1 \over r''^2} ) z' = 0;
\end{array}
\right.
$$

### 量子力学

态矢量表述

1. 对于任意一个孤立的物理体系而言，都有一个与之对应，可以定义内积的矢量空间，即Hilbert空间。该空间被称为这个系统的态空间。这个体系可以被态空间中的单位矢量，态矢量完全描述。
2. 封闭量子体系的演化用酉变换描述。

