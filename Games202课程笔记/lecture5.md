# 1. PRT(Precomputed Radiance Transfer)

## 1.1 球谐函数

<center><img alt=图 0 src=../images/lecture51783946463259.png width=500></center>

- $l$ 频率，$m$ 编号。
- 蓝色代表负值，黄色代表正值。
- 这里的所有球谐函数都两两正交，且系数独立。

$$f(x) = \sum_i c_i \cdot B_i(x)$$
>使用球谐函数作为基函数对函数 $f$ 进行变换
$$c_i = \int_{\Omega} f(\omega) \cdot B_i(\omega) \, \mathrm{d}\omega$$
>球谐函数系数计算
$$\hat{f}_L(\theta, \phi) = \sum_{l=0}^L \sum_{m=-l}^l c_{lm} \cdot B_{lm}(\theta, \phi)$$

>球谐函数近似的离散形态

<center><img alt=图 1 src=../images/lecture51783948366676.png></center>

>由图可以看出球谐函数可以保留大尺度的低频信息

## 1.2 光线贴图预计算

**计算Diffuse时使用前3阶球谐函数表示BRDF和光线贴图，然后根据方向进行采样后相乘。**

<center><img alt=图 2 src=../images/lecture51783948776394.png width=500></center>

- 场景静态时，可以将lighting、visibility、BRDF先点乘后再一起使用球谐函数表示。

<center><img alt=图 3 src=../images/lecture51783949677748.png width=500></center>

>使用不同阶球谐函数的表示情况

$$L_o(p, \omega_o) = \int_{\Omega^+} \underbrace{L_i(p, \omega_i)}_{Lighting} \underbrace{f_r(p ,\omega_i, \omega_o) \cos \theta_i V(p, \omega_i)}_{Light Transport} \, \mathrm{d} \omega_i$$

$$L_o(p, \omega_o) = \sum_p \sum_q c_p c_q \int_{\Omega^+} B_p(\omega_i) B_q(\omega_i) \, \mathrm{d} \omega_i$$

$$\sum_{i=1}^n [c_1^2,c_2^2,\dots ,c_n^2] \cdot \begin{bmatrix} B_1(\omega_i)^2 & 0 & \dots & 0 \\ 0 & B_2(\omega_i)^2 & \dots & 0  \\ \vdots & \vdots &\ddots & 0\\
0 & 0 & \ldots & B_n(\omega_i)^2 & \end{bmatrix}$$

>这里 $p \neq q$ 时，$B_p(\omega_i)B_q(\omega_i) = 0$

diffuse的物体不同 $\omega_o$ 都相同，只需要计算一次 $L_o(p, \omega_o)$ 即可。结果是一个 $n$ 维向量 $[c_1^2,c_2^2,\dots ,c_n^2]$。

glossy的物体不同 $\omega_o$ 都不同，需要计算 $L_o(p, \omega_o)$ 多次。因此结果是一个 $m\times n$ 的矩阵，$n$ 是球谐函数的阶，$m$ 是 $\omega_o$ 的方向数。

$$\begin{bmatrix} c_{1,1}^2 & \dots & c_{1,n}^2 \\ \vdots & \ddots & \vdots \\ c_{m,n}^2 & \dots & c_{m,n}^2 \end{bmatrix}$$

>Lighting部分不仅可以预计算单次弹射，还可以计算多次弹射。

## 1.3 贴图小波变换

<center><img alt=图 5 src=../images/lecture51785862326279.png ></center>

>使用小波变换对BRDF和光线贴图进行压缩。

<center><img alt=图 4 src=../images/lecture51785862312682.png ></center>

>SH压缩和小波变换压缩渲染效果对比

# 2. 实时GI

## 2.1 RSM

>Reflective Shadow Maps

<center><img alt=图 7 src=../images/lecture51787211529605.png width=400></center>

- 光源Shadowmap中的一个像素对应场景中的一片区域就可以作为一个次光源，进行一次弹射计算

$$d\omega = \frac{dA \cos \theta^\prime}{\| x - x^\prime \|^2}$$

$$\begin{align}
    L_o(p, \omega_o) &= \int_{\Omega_{\text{patch}}} L_i(p, \omega_i) V(p, \omega_i) f_r(p ,\omega_i, \omega_o) \cos \theta_i  \, \mathrm{d} \omega_i \\
    & = \int_{A_{\text{patch}}}L_i(x^\prime \to x) V(x, \omega_i) f_r(x, x^\prime \to x, \omega_o) \frac{\cos \theta^\prime \cos \theta}{\| x - x^\prime \|^2} \, \mathrm{d} A
\end{align}$$

- **假设次发光源是diffuse的**

    $$L_i = f_r\cdot \frac{\Phi}{\mathrm{d} A} = \frac{\rho}{\pi} \cdot \frac{\Phi}{\mathrm{d} A}$$
  - $\Phi$ 为shadowmap一个像素接收的辐射功率
  - 这里的 $V(p, \omega_i)$ 不好算，一般就不算了

- 对每个片元，每个光源，渲染时在shadowmap中就近采样

<center><img alt=图 8 src=../images/lecture51787213299680.png></center>

>现在shadowmap需要存 depth, worldpos( $x^\prime$), normal( $n^\prime$), flux( $\Phi$ ) .

**优点**

- 易于实现

**缺点**

- 性能消耗线性增加（有多少个直接光源，就需要计算多少次shadowmap）
- 不真实
- 很多假设（次光源diffuse），将depth纹理中的相邻性作为世界空间相邻性，...
- 采样率和质量取舍

## 2.2 LPV

>Light Propagation Volumes

<center><img alt=图 9 src=../images/lecture51787216642321.png></center>

- 将场景体素化，使用球谐函数表示每个体素中所有的次光源光线和
- 迭代：每个体素向周围6个体素传播光线
- 迭代2-4轮后收敛，渲染GI时只需要读取当前体素的球谐函数即可

**缺点**

<center><img alt=图 10 src=../images/lecture51787216895782.png></center>

>空间网格划分大于几何时，格子中非中心区域的光线会被归为中心光源，导致漏光

## 2.3 VXGI

1. 场景体素化（显卡硬件完成）
2. 每个体素计算光源入射光线分布和法线分布

<center><img alt=图 11 src=../images/lecture51787399361970.png></center>

3. 着色时进行cone tracing

<center><img alt=图 12 src=../images/lecture51787462248830.png></center>

>沿着出射方向进行步进采样（等距采样，每个采样点根据距离和角度对体素mipmap进行查询），最后对采样结果积分

**VXGI在很久之前由硬件实现，实时光追之后，就不广泛应用了**

## 2.4 SSAO

<center><img alt=图 14 src=../images/lecture51787471015856.png></center>

>AO（环境光遮蔽）是物体表面相互遮挡造成的阴影效果，计算ao可以看作计算物体白模在白光下的阴影，此时可以假设环境光是常数，模型是diffuse的。

- **假设间接光和BRDF是常数**

$$\begin{align*}
  L_o(p, \omega_o) &= \int_{\Omega^+} L_i(p, \omega_i) f_r(p ,\omega_i, \omega_o) \cos \theta_i V(p, \omega_i) \, \mathrm{d} \omega_i \\
  & \approx \frac{\int_{\Omega^+}V(p, \omega_i) \cos \theta_i \, \mathrm{d} \omega_i}{\int_{\Omega^+}
  \cos \theta_i \, \mathrm{d} \omega_i} \cdot \int_{\Omega^+} L_i(p, \omega_i) f_r(p ,\omega_i, \omega_o) \cos \theta_i \, \mathrm{d} \omega_i \\
  & = \frac{\int_{\Omega^+}V(p, \omega_i) \cos \theta_i \, \mathrm{d} \omega_i}{\pi} \cdot L_i(p)\cdot \frac{\rho}{\pi} \cdot \pi
\end{align*}$$

<center><img alt=图 13 src=../images/lecture51787466146057.png width=400></center>

>这里 $V(p,\omega_i)$ 后带的 $\cos \theta_i$ 是为了将立体角 $\mathrm{d}\omega_i$ 投影到平面圆上

- 只要计算出 $V(p, \omega_i)$ 就可以计算出 AO了

<center><img alt=图 15 src=../images/lecture51787472096118.png width=400></center>

<center><img alt=图 16 src=../images/lecture51787472131636.png></center>

>在屏幕空间，也就是depth图像上，对每个像素中心半径为r的球形空间中采样，并和周围像素的深度值作比较，求未被遮挡的比值作为AO值。能够得到法线后，就只需要求法线方向半球的采样点就行。

- 先粗采样，再滤波

<center><img alt=图 17 src=../images/lecture51787472430891.png></center>

- 缺点：物体距离较远时不应该出现阴影

<center><img alt=图 18 src=../images/lecture51787472491697.png></center>

## 2.5 SSDO

<center><img alt=图 19 src=../images/lecture51789037942196.png></center>

>屏幕空间中直接光照射到的部分也能成为次级光源

<center><img alt=图 20 src=../images/lecture51789040566690.png></center>

- 在点P上半球随机采样，未被遮挡的点用于计算AO，被遮挡的点计算DO
- 计算A, B, D点对P点的影响，需要考虑法线夹角
- 可能会出现图三中所示的情况，错误地将A点的颜色计算上了

<center><img alt=图 21 src=../images/lecture51789040700215.png></center>

- 另一个问题是：视角变化后渲染结果也会变化，被遮挡或者屏幕空间外的点的影响无法计算

## 2.6 SSR

>屏幕空间光线追踪

<center><img alt=图 22 src=../images/lecture51789040937779.png></center>

- 渲染场景
- 根据normal和depth，计算地板片元会反射的屏幕空间片元
- 反射光线与渲染结果叠加，实现地板反射

**屏幕空间光线求交**

<center><img alt=图 25 src=../images/lecture51789041874834.png width=600></center>

>在屏幕空间进行光线步进，先准备深度图的min pooling（这里每次保存相邻深度的最小值，而非平均值）

```python
mid = 0
while(level > -1)
  step through current cell
  if (above Z plane) ++level
  if (below Z plane) --level
```
>主要逻辑伪代码


<center><img alt=图 26 src=../images/lecture51789109238583.png></center>

- 从P点开始，检查光线是否与当前像素相交，若相交，则level--，如果level < 0, 就返回; 步进一个像素
- 检查光线是否与当前像素相交，相交则 level--; 否则level++



# f 附录

## f1 小波变换

**Morlet 小波**

$$\Psi(x) =  \exp(-\frac{x^2}{2}) \cdot \cos(\omega x)$$

<center><img alt=图 0 src=../images/lecture51785854946354.png ></center>

$$\Psi_{a,b}(x) = a \exp(-\frac{(x-b)^2}{2}) \cdot \cos(\omega (x-b))$$

<center><img alt=图 3 src=../images/lecture51785855494130.png ></center>

>a=2,b=2的Morlet小波函数图

<center><img alt=图 1 src=../images/lecture51785855266334.png ></center>

>对一段信号进行Morlet小波变换结果，同时可以看到时域和频域的情况

- 小波变换虽然能同时保留时域和频域信息，但时域和频域精度都有一定损失。频域效果完全比不上傅里叶变换。