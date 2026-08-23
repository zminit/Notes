# NCL 神经复杂光源

| 方法                |                 示例显存 |  100万次查询的主要工作量 | 特点              |
| ----------------- | -------------------: | -------------: | --------------- |
| IES / 方向图         |             0.125 MB |             极低 | 只表示远场           |
| 512² Cubemap      |                 9 MB |             极低 | 只表示 (L(\omega)) |
| 8阶 SH 光场          |                30 MB |    2.4亿 MAC 左右 | 快、低频            |
| 16阶 SH 光场         |               108 MB |       8.7亿 MAC | 中等              |
| **25阶 SH 光场**     |           **254 MB** |    **20亿 MAC** | 快但显存较高          |
| Dense 4D LUT      |           **1.5 GB** |     约1600万插值邻点 | 最直接但内存爆炸        |
| Wavelet，假设保留5%    |           ~80–130 MB |        数十次系数查询 | 稀疏高频友好          |
| PlenOctree 示例     |            ~10–30 MB |  八叉树遍历 + 少量 SH | 很快，显存中等         |
| 小 MLP 5×128       |         **~0.13 MB** |   **667亿 MAC** | 极省内存，计算贵        |
| MLP 5×512         | **~2 MB + encoding** |   **约1万亿 MAC** | 表达力强，计算很贵       |
| 完整灯具 Path Tracing |             几十 MB～更多 | 数百万～数十亿额外 rays | 最准确，收敛可能极慢      |


NeRF/MLP -> PlenOctree+SH

大MLP -> 小MLP 蒸馏

**IES与CubeMap**

<center><img alt=图 0 src=../images/AIRendering1787200157405.png></center>

- IES只输出光强 , $最终光照 = I \times LightColor$
- IES能利用灯光对称性进行压缩
- IES可以在光线较强的区域密集采样，较少的区域稀疏采样
- IES计算的I是根据角度插值得到

学习光追重要性采样

直接进行推理得到光照

方案一：cubemap直接存

方案二：NeRF，蒸馏成PlenOctree

方案三：MLP+实时推理

<center><img alt=图 1 src=../images/AIRendering1787202817580.png></center>


# NM 神经材质

# NA 神经代数

# 神经聚合

# DiffusionRender

Reir蓄水池采样