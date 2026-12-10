# 射线求交

$$\mathbf{r} = \mathbf{o} + t\mathbf{d}, t\geq 0$$

**平面**

$$\begin{matrix}
    (\mathbf{x} - \mathbf{p}) \cdot \mathbf{n} = 0 \\ \\
    (\mathbf{o} + t\mathbf{d} - \mathbf{p}) \cdot \mathbf{n} = 0 \\ \\
    t = -\Large\frac{(\mathbf{p} - \mathbf{o}) \cdot \mathbf{n}}{\mathbf{d} \cdot \mathbf{n}} \\ \\
    如果 | \mathbf{d} \cdot \mathbf{n} | \approx 0，则射线与平面平行，不存在交点。
\end{matrix}$$

**球**

$$ |\mathbf{x} - \mathbf{p}|^2 = R^2 $$
$$ |\mathbf{o} + t\mathbf{d} - \mathbf{p}|^2 = R^2 $$
$$At^2 + Bt + C = 0$$
$$\begin{matrix}
    A = \mathbf{d}^2 \\
    B = 2\mathbf{d}\cdot (\mathbf{o} - \mathbf{c}) \\
    C = (\mathbf{o} - \mathbf{c})^2 - R^2
\end{matrix}
$$
$$ 判别式 \Delta = B^2 - 4AC $$

$$\Delta \geq 0 有两个交点，\Delta < 0 无交点，\Delta = 0 有一个交点$$

$$t = \frac{-B \pm \sqrt{\Delta}} {2A}$$

**三角形**

三角形三个顶点：

$$\mathbf{v}_1,\mathbf{v}_2,\mathbf{v}_3$$

$$\Large\begin{matrix}
    \mathbf{e}_1 = \mathbf{v}_1 - \mathbf{v}_0 \\
    \mathbf{e}_2 = \mathbf{v}_2 - \mathbf{v}_0 \\
    \mathbf{o} + t\mathbf{d} = \mathbf{v}_0 + u\mathbf{e}_1 + v\mathbf{e}_2 \\
    0 \leq u,v ,u+v\leq 1 \\
    \mathbf{p} = \mathbf{d} \times \mathbf{e}_2 \\
    \text{det} = \mathbf{p} \cdot \mathbf{e}_1 \\
    \mathbf{s} = \mathbf{o} - \mathbf{v}_0 \\
    \mathbf{q} = \mathbf{s} \times \mathbf{e}_1 \\ \\
     u = \frac{\mathbf{s} \cdot \mathbf{p}}{\text{det}} \\ \\
    v = \frac{\mathbf{d} \cdot \mathbf{q}}{\text{det}} \\ \\
    t = \frac{\mathbf{q} \cdot \mathbf{e}_2}{\text{det}} , t \geq 0
\end{matrix}$$

**AABB**

$$\Large\begin{matrix}
    t_{x1} = \frac{x_{\min}}{\mathbf{d}_x} \, t_{x2} = \frac{x_{\max}}{\mathbf{d}_x} \\ \\
    t_{y1} = \frac{y_{\min}}{\mathbf{d}_y} \, t_{y2} = \frac{y_{\max}}{\mathbf{d}_y} \\ \\
    t_{z1} = \frac{z_{\min}}{\mathbf{d}_z} \, t_{z2} = \frac{z_{\max}}{\mathbf{d}_z} \\ \\
    t_{\text{enter}} = \max(t_{x1},t_{y1},t_{z1}) \\ \\
    t_{\text{exit}} = \min(t_{x2},t_{y2},t_{z2}) \\ \\
    \normalsize 如果 t_{\text{enter}} \leq t_{\text{exit}}，则射线与AABB相交。
\end{matrix}$$

**OBB**

$$\begin{matrix}
    \mathbf{o}^\prime = M^{-1} \mathbf{o} \\ \\
    \mathbf{d}^\prime = M_{3\times 3}^{-1} \mathbf{d} \\ \\
    然后同AABB
\end{matrix}$$

**隐式曲面**

$$\begin{matrix}
    F(x,y,z) = 0 \\\\
    F(\mathbf{o} + t\mathbf{d}) = 0
\end{matrix}$$