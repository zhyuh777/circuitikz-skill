# Skill: LaTeX Circuitikz 电路图绘制

## 概述

使用 LaTeX 的 `circuitikz` 包绘制专业电路图。支持欧式（方块电阻）和美式（锯齿电阻）两种风格，适合国内教材、学术论文、技术文档。

---

## 环境准备

### 1. 安装 TeX Live

```bash
# macOS
brew install --cask mactex

# Ubuntu/Debian
sudo apt install texlive-full

# Windows
# 下载安装 MiKTeX 或 TeX Live
```

### 2. 验证安装

```bash
xelatex --version
```

### 3. 需要的 LaTeX 包

```latex
\usepackage[siunitx, european]{circuitikz}  % 欧式风格（方块电阻）
\usepackage[siunitx, american]{circuitikz}  % 美式风格（锯齿电阻）
\usepackage{ctex}                           % 中文支持
```

---

## 基础语法

### 1. 文档结构

```latex
\documentclass[border=15pt]{standalone}
\usepackage[siunitx, european]{circuitikz}
\usepackage{ctex}

\begin{document}
\begin{circuitikz}[scale=1.0, transform shape]
    % 绘图代码
\end{circuitikz}
\end{document}
```

### 2. 编译命令

```bash
xelatex -interaction=nonstopmode filename.tex
```

---

## 元件绘制

### 1. 电源

```latex
% 电池（有方向，长正短负）
\draw (0,2) to[battery1, l=$V$, l_=\SI{9}{\volt}] (0,0);

% 直流电压源
\draw (0,2) to[V, l=$V_{CC}$, l_=\SI{12}{\volt}] (0,0);

% 交流电压源
\draw (0,2) to[sV, l=$v_{in}$, l_=\SI{10}{\volt}] (0,0);

% 电流源
\draw (0,2) to[I, l=$I$, l_=\SI{1}{\milli\ampere}] (0,0);
```

### 2. 电阻

```latex
% 方块电阻（欧式风格）
\draw (0,2) to[R, l=$R$, l_=\SI{100}{\ohm}] (3,2);

% 带阻值的电阻
\draw (0,2) to[R, l=$R_1$, l^=\SI{10}{\kilo\ohm}] (3,2);

% 多个电阻串联
\draw (0,2) to[R, l=$R_1$] (2,2) to[R, l=$R_2$] (4,2);
```

### 3. 电容

```latex
% 普通电容
\draw (3,2) to[C, l=$C$, l_=\SI{100}{\micro\farad}] (3,0);

% 电解电容（有极性）
\draw (3,2) to[pC, l=$C_1$, l_=\SI{100}{\micro\farad}] (3,0);
```

### 4. 电感

```latex
% 普通电感
\draw (3,2) to[L, l=$L$, l_=\SI{10}{\milli\henry}] (6,2);

% 带铁芯的电感
\draw (3,2) to[cL, l=$L$, l_=\SI{100}{\milli\henry}] (6,2);
```

### 5. 二极管

```latex
% 普通二极管
\draw (3,2) to[D, l=$D$, l_=\SI{1}{\volt}] (6,2);

% LED
\draw (3,2) to[led, l=$LED$] (6,2);

% 稳压二极管
\draw (3,2) to[D*, l=$D_Z$] (6,2);
```

### 6. 晶体管

```latex
% NPN晶体管
\draw (4,2) node[npn, n=Q1] {};
\draw (4,2) node[npn, l=$Q_1$] {};

% PNP晶体管
\draw (4,2) node[pnp, l=$Q_1$] {};

% N-MOS
\draw (4,2) node[nmos, l=$M_1$] {};

% P-MOS
\draw (4,2) node[pmos, l=$M_1$] {};
```

### 7. 运算放大器

```latex
% 运算放大器
\draw (0,0) node[op amp, n=op1] {};

% 引用引脚
\draw (op1.-)  % 反相输入
\draw (op1.+)  % 同相输入
\draw (op1.out) % 输出
```

### 8. 开关

```latex
% 普通开关
\draw (0,2) to[switch, l=$S$] (2,2);

% 按钮开关
\draw (0,2) to[nos, l=$S_1$] (2,2);
```

---

## 连线与节点

### 1. 基本连线

```latex
% 直线
\draw (0,0) -- (5,0);

% 折线
\draw (0,0) -- (2,0) -- (2,2) -- (0,2);
```

### 2. 节点标记

```latex
% 实心节点
\draw (2,2) node[circ] {};

% 空心节点
\draw (2,2) node[ocirc] {};

% 大节点
\draw (2,2) node[bigcirc] {};
```

### 3. 接地符号

```latex
% 接地
\node[ground] at (0,0) {};

% 机壳接地
\node[ chassis] at (0,0) {};
```

---

## 标注与样式

### 1. 元件标注

```latex
% 标签位置
to[R, l=$R_1$]      % 默认位置
to[R, l_=$R_1$]     % 下方
to[R, l^=$R_1$]     % 上方
to[R, l<$R_1$>]     % 左侧
to[R, l>$R_1$>]     % 右侧

% 双标签
to[R, l=$R_1$, l^=\SI{10}{\kilo\ohm}]
```

### 2. 电压标注

```latex
% 电压箭头
\draw[<->] (5,2) -- (5,0) node[midway, right] {$V_{out}$};

% 电压降标注
\draw (3,2) to[vR, v=$V_R$] (3,0);
```

### 3. 电流标注

```latex
% 电流方向箭头
\draw[->, thick, red] (1,2.3) -- (2,2.3) node[midway, above] {$I$};

% 电流标注
\draw (3,2) to[iR, i=$I_R$] (3,0);
```

### 4. 颜色设置

```latex
% 线条颜色
\draw[red] (0,0) -- (2,0);
\draw[blue] (0,0) -- (2,0);
\draw[green!60!black] (0,0) -- (2,0);

% 填充颜色
\draw[fill=red!20] (0,0) rectangle (2,2);
```

---

## 完整示例

### 示例1：简单串联电路

```latex
\documentclass[border=15pt]{standalone}
\usepackage[siunitx, european]{circuitikz}
\usepackage{ctex}

\begin{document}
\begin{circuitikz}[scale=1.3, transform shape]
    % 电源
    \draw (0,2) to[battery1, l=$V$, l_=\SI{9}{\volt}] (0,0);
    
    % 电阻串联
    \draw (0,2) to[R, l=$R_1$, l_=\SI{100}{\ohm}] (3,2);
    \draw (3,2) to[R, l=$R_2$, l_=\SI{200}{\ohm}] (6,2);
    
    % 回路
    \draw (6,2) -- (6,0);
    \draw (0,0) -- (6,0);
    
    % 标注电流方向
    \draw[->, thick, red] (1,2.3) -- (2,2.3) node[midway, above] {$I$};
\end{circuitikz}
\end{document}
```

### 示例2：RC充电电路

```latex
\documentclass[border=15pt]{standalone}
\usepackage[siunitx, european]{circuitikz}
\usepackage{ctex}

\begin{document}
\begin{circuitikz}[scale=1.3, transform shape]
    % 开关
    \draw (0,2) to[switch, l=$S$] (2,2);
    
    % 电源
    \draw (0,2) -- (0,0) to[battery1, l=$V$, l_=\SI{5}{\volt}] (0,2);
    
    % 电阻
    \draw (2,2) to[R, l=$R$, l_=\SI{1}{\kilo\ohm}] (5,2);
    
    % 电容
    \draw (5,2) to[C, l=$C$, l_=\SI{100}{\micro\farad}] (5,0);
    
    % 回路
    \draw (0,0) -- (5,0);
    
    % 充电电流方向
    \draw[->, thick, red] (3,2.3) -- (4,2.3) node[midway, above] {$i_C$};
    
    % 电压标注
    \draw[<->] (5.5,2) -- (5.5,0) node[midway, right] {$v_C$};
\end{circuitikz}
\end{document}
```

### 示例3：RLC串联电路

```latex
\documentclass[border=15pt]{standalone}
\usepackage[siunitx, european]{circuitikz}
\usepackage{ctex}

\begin{document}
\begin{circuitikz}[scale=1.3, transform shape]
    % 电源
    \draw (0,2) to[battery1, l=$V$, l_=\SI{10}{\volt}] (0,0);
    
    % 电阻
    \draw (0,2) to[R, l=$R$, l_=\SI{100}{\ohm}] (2,2);
    
    % 电感
    \draw (2,2) to[L, l=$L$, l_=\SI{10}{\milli\henry}] (4,2);
    
    % 电容
    \draw (4,2) to[C, l=$C$, l_=\SI{10}{\micro\farad}] (6,2);
    
    % 回路
    \draw (6,2) -- (6,0);
    \draw (0,0) -- (6,0);
    
    % 电流方向
    \draw[->, thick, red] (1,2.3) -- (2,2.3) node[midway, above] {$i(t)$};
    
    % 谐振频率标注
    \draw (3,2.5) node[above] {$f_0 = \frac{1}{2\pi\sqrt{LC}}$};
\end{circuitikz}
\end{document}
```

### 示例4：共射放大电路

```latex
\documentclass[border=15pt]{standalone}
\usepackage[siunitx, european]{circuitikz}
\usepackage{ctex}

\begin{document}
\begin{circuitikz}[scale=1.2, transform shape]
    % VCC电源
    \draw (0,4) to[battery1, l=$V_{CC}$, l_=\SI{12}{\volt}] (0,0);
    
    % 集电极电阻
    \draw (0,4) to[R, l=$R_C$, l_=\SI{4.7}{\kilo\ohm}] (4,4);
    
    % 晶体管
    \draw (4,4) -- (4,3);
    \draw (4,3) node[npn] {};
    \draw (4,1) -- (4,0);
    
    % 基极偏置电阻
    \draw (0,4) to[R, l=$R_B$, l_=\SI{100}{\kilo\ohm}] (4,2.5);
    
    % 输入信号
    \draw (-2,2.5) to[battery1, l=$V_{in}$, l_=\SI{1}{\volt}] (-2,0);
    \draw (-2,2.5) to[C, l=$C_{in}$, l_=\SI{10}{\micro\farad}] (0,2.5);
    
    % 输出
    \draw (4,4) -- (6,4) node[right] {$V_{out}$};
    
    % 回路
    \draw (0,0) -- (6,0);
    \draw (-2,0) -- (6,0);
\end{circuitikz}
\end{document}
```

---

## 常见问题

### 1. 中文显示问题

```latex
\usepackage{ctex}
% 或者
\usepackage[UTF8]{ctex}
```

### 2. 电阻样式切换

```latex
% 欧式（方块）- 国内教材常用
\usepackage[siunitx, european]{circuitikz}

% 美式（锯齿）- 美国教材常用
\usepackage[siunitx, american]{circuitikz}
```

### 3. 元件重叠问题

- 增加 `scale` 参数：`[scale=1.2]`
- 调整坐标间距
- 使用 `transform shape` 保持比例

### 4. 编译错误处理

```bash
# 忽略错误继续编译
xelatex -interaction=nonstopmode filename.tex

# 查看详细日志
cat filename.log
```

---

## 最佳实践

1. **坐标规划**：先画草图，确定各元件坐标
2. **模块化**：复杂电路分模块绘制
3. **注释**：添加必要的文字说明
4. **测试**：先画简单电路，验证语法正确
5. **版本控制**：保存 .tex 源文件

---

## 参考资源

- [Circuitikz 官方文档](https://ctan.org/pkg/circuitikz)
- [TikZ 绘图教程](https://tikz.dev/)
- [LaTeX 电路图示例](https://circuitikz.github.io/)

---

## 文件输出

绘制完成后，使用以下命令生成 PDF：

```bash
xelatex -interaction=nonstopmode your-circuit.tex
```

生成的 PDF 文件可直接用于：
- 学术论文
- 技术文档
- 教材插图
- 演示文稿