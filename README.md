# LaTeX Circuitikz 电路图绘制 Skill

使用 LaTeX 的 `circuitikz` 包绘制专业电路图，适合国内教材、学术论文、技术文档。

## 特性

- ✅ 欧式风格（方块电阻）- 符合国内教材习惯
- ✅ 支持各类电子元件
- ✅ 中文标注支持
- ✅ 矢量输出，可无限缩放
- ✅ 代码可复用、版本控制

## 快速开始

### 1. 安装 TeX Live

```bash
# macOS
brew install --cask mactex

# Ubuntu/Debian
sudo apt install texlive-full
```

### 2. 最小示例

```latex
\documentclass[border=15pt]{standalone}
\usepackage[siunitx, european]{circuitikz}
\usepackage{ctex}

\begin{document}
\begin{circuitikz}[scale=1.3, transform shape]
    \draw (0,2) to[battery1, l=$V$, l_=\SI{9}{\volt}] (0,0);
    \draw (0,2) to[R, l=$R_1$, l_=\SI{100}{\ohm}] (3,2);
    \draw (3,2) to[R, l=$R_2$, l_=\SI{200}{\ohm}] (6,2);
    \draw (6,2) -- (6,0);
    \draw (0,0) -- (6,0);
    \draw[->, thick, red] (1,2.3) -- (2,2.3) node[midway, above] {$I$};
\end{circuitikz}
\end{document}
```

### 3. 编译

```bash
xelatex -interaction=nonstopmode your-circuit.tex
```

## 文件说明

- `skill-circuitikz.md` - 完整的 Skill 文档
- `example.tex` - 示例电路图源码
- `example.pdf` - 示例电路图 PDF

## 支持的元件

| 元件 | 语法 |
|------|------|
| 电阻 | `to[R, l=$R$]` |
| 电容 | `to[C, l=$C$]` |
| 电感 | `to[L, l=$L$]` |
| 电池 | `to[battery1, l=$V$]` |
| 二极管 | `to[D, l=$D$]` |
| NPN | `node[npn] {}` |
| PNP | `node[pnp] {}` |
| NMOS | `node[nmos] {}` |
| PMOS | `node[pmos] {}` |
| 运放 | `node[op amp] {}` |
| 开关 | `to[switch, l=$S$]` |

## 电阻样式

```latex
% 欧式（方块）- 国内教材常用
\usepackage[siunitx, european]{circuitikz}

% 美式（锯齿）- 美国教材常用
\usepackage[siunitx, american]{circuitikz}
```

## 示例效果

![电路图示例](example.pdf)

## 许可证

MIT License

## 作者

zhyuh777