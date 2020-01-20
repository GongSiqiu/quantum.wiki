本页为Quantum Computation and Quantum Information读书笔记

书籍结构如下

![structure](./image/structure.png)

# 基本概念

## 概论

### Bloch球

单量子比特可以使用Bloch球表示

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}&space;|\psi\rangle=\cos&space;\frac{\theta}{2}|0\rangle&plus;&space;e^{i&space;\varphi}&space;\sin&space;\frac{\theta}&space;{2}|1\rangle" title="|\psi\rangle=\cos \frac{\theta}{2}|0\rangle+ e^{i \varphi} \sin \frac{\theta} {2}|1\rangle" />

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

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}&space;z(|v\rangle \otimes|w\rangle)=(z|v\rangle) \otimes|w\rangle=|v\rangle \otimes(z|w\rangle)" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}&space;\left(\left|v_{1}\right\rangle+\left|v_{2}\right\rangle\right) \otimes|w\rangle=\left|v_{1}\right\rangle \otimes|w\rangle+\left|v_{2}\right\rangle \otimes|w\rangle" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}|v\rangle \otimes\left(\left|w_{1}\right\rangle+\left|w_{2}\right\rangle\right)=|v\rangle \otimes\left|w_{1}\right\rangle+|v\rangle \otimes\left|w_{2}\right\rangle" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}(A \otimes B)(|v\rangle \otimes|w\rangle) \equiv A|v\rangle \otimes B|w\rangle" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}(A \otimes B)\left(\sum_{i} a_{i}\left|v_{i}\right\rangle \otimes\left|w_{i}\right\rangle\right) \equiv \sum_{i} a_{i} A\left|v_{i}\right\rangle \otimes B\left|w_{i}\right\rangle" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}C=\sum_{i} c_{i} A_{i} \otimes B_{i}" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}\left(\sum_{i} c_{i} A_{i} \otimes B_{i}\right)|v\rangle \otimes|w\rangle \equiv \sum_{i} c_{i} A_{i}|v\rangle \otimes B_{i}|w\rangle" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}\left(\sum_{i} a_{i}\left|v_{i}\right\rangle \otimes\left|w_{i}\right\rangle, \sum_{j} b_{j}\left|v_{j}^{\prime}\right\rangle \otimes\left|w_{j}^{\prime}\right\rangle\right) \equiv \sum_{i j} a_{i}^{*} b_{j}\left\langle v_{i} | v_{j}^{\prime}\right\rangle\left\langle w_{i} | w_{j}^{\prime}\right\rangle" />

<img src="https://latex.codecogs.com/gif.latex?\dpi{300}\left.A \otimes B \equiv\left[\begin{array}{cccc}{A_{11} B} & {A_{12} B} & {\ldots} & {A_{1 n} B} \\ {A_{21} B} & {A_{22} B} & {\ldots} & {A_{2 n} B} \\ {\vdots} & {\vdots} & {\vdots} & {\vdots} \\ {A_{m 1} B} & {A_{m 2} B} & {\ldots} & {A_{m n} B}\end{array}\right]\right\} m p" />



