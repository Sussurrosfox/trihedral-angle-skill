---
name: trihedral-angle
description: 用纯几何法（三面角/球面三角形方法）求解立体几何中的二面角与线面角。当题目涉及求二面角、线面角，或已知条件中包含两个相交平面、直线与平面所成角，且需要用非坐标法（纯几何法）求解时触发此 skill。核心思路是通过“解三面角”综合运用球面余弦定理、正弦定理与球面高公式。
---

# 立体几何纯几何求解器（解三面角）

## 一、核心公式

设三面角 $O\text{-}ABC$，记：
- **面角（线线角）**：$a=\angle BOC,\; b=\angle AOC,\; c=\angle AOB$
- **二面角（面面角）**：$A=\angle OA,\; B=\angle OB,\; C=\angle OC$（$A$ 为平面 $OAB$ 与 $OAC$ 所成二面角）
- **线面角**：$h_a=\angle A\text{-}BOC$（$OA$ 与平面 $BOC$ 所成角）

上述量恰好对应单位球面上球面三角形 $ABC$ 的边、角与高。

### 1. 球面边余弦定理（三面角第一余弦定理）
已知三个面角求二面角：
$$\cos A=\frac{\cos a-\cos b\cos c}{\sin b\sin c}$$
（轮换 $A,B,C$ 与 $a,b,c$ 可得另外两式）

三面角形式：
$$\cos\angle OA=\frac{\cos\angle BOC-\cos\angle AOB\cdot\cos\angle AOC}{\sin\angle AOB\cdot\sin\angle AOC}$$

### 2. 球面角余弦定理（三面角第二余弦定理）
已知三个二面角求面角：
$$\cos a=\frac{\cos A+\cos B\cos C}{\sin B\sin C}$$
（轮换可得另外两式）

三面角形式：
$$\cos\angle BOC=\frac{\cos\angle OA+\cos\angle OB\cdot\cos\angle OC}{\sin\angle OB\cdot\sin\angle OC}$$

### 3. 球面正弦定理（三面角正弦定理）
$$\frac{\sin a}{\sin A}=\frac{\sin b}{\sin B}=\frac{\sin c}{\sin C}$$

三面角形式：
$$\frac{\sin\angle BOC}{\sin\angle OA}=\frac{\sin\angle COA}{\sin\angle OB}=\frac{\sin\angle AOB}{\sin\angle OC}$$

### 4. 球面高公式（三正弦定理）
求线面角：
$$\sin h_a=\sin B\sin c=\sin C\sin b$$

三面角形式：
$$\sin\angle A=\sin\angle OC\cdot\sin\angle AOC=\sin\angle OB\cdot\sin\angle AOB$$

---

## 二、解题流程：解三面角

### 步骤 1：定位三面角
识别目标二面角或线面角所在的三面角 $O\text{-}ABC$。通常：
- **二面角**：找到两平面的交线（如 $OA$），则该二面角为 $\angle OA$；第三个平面与这两个平面相交形成三面角。
- **线面角**：找到直线与平面的交点（如 $O$），在平面内取两条过 $O$ 的直线构成三面角，待求线面角即为该直线与平面所成角。

### 步骤 2：清点已知参数
在三面角 $O\text{-}ABC$ 中，检查已知量：

- **若题目直接给出了一个二面角**（如已知 $\angle OA$）：
  - 再设法计算**两个线线角**（如 $\angle AOB$ 与 $\angle AOC$）。
  - 此时三面角有 3 个已知参数：1 个二面角 + 2 个线线角。

- **若题目未直接给出二面角**：
  - 设法计算**三个线线角**（$\angle AOB,\;\angle BOC,\;\angle AOC$）。
  - 此时三面角有 3 个已知参数：3 个线线角。

> 常见技巧：通过平移、构造相似/全等、利用题目给出的垂直关系或已知角度，把空间中的线线角转化为可计算的平面角。

### 步骤 3：求解未知二面角
根据已知的三种参数组合，选用适当公式：

| 已知参数 | 求解策略 |
|---|---|
| 三个面角 $a,b,c$ | 直接用**球面边余弦定理**求二面角 |
| 两个面角 $b,c$ + 一个二面角 $A$ | 先用**球面边余弦定理** $\cos a=\cos b\cos c+\sin b\sin c\cos A$ 求第三面角 $a$，再用**球面正弦定理**求其余二面角 |
| 其他组合 | 灵活联立**球面正弦定理**与**球面余弦定理**求解 |

### 步骤 4：求解线面角（如需要）
若目标是**线面角**（如 $h_a=\angle A\text{-}BOC$），必须在**完全确定**该三面角的三个面角 $a,b,c$ 及对应二面角 $A,B,C$ 之后，调用**球面高公式**：
$$\sin h_a=\sin B\sin c=\sin C\sin b$$

---

## 三、注意事项

1. **解三面角只需三个独立参数**。在步骤 2 中务必确认已找出恰好三个参数（1 个二面角 + 2 个线线角，或 3 个线线角）。
2. 若题目给出的几何体具有对称性，优先利用对称性简化参数计算。
3. 所有角度均在 $(0,\pi)$ 内，正弦值恒正，余弦值符号决定角为锐角或钝角。
4. 当三面角有一个二面角为直角（如 $A=\pi/2$）时，球面边余弦定理退化为**三余弦定理**：$\cos a=\cos b\cos c$。
