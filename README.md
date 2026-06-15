# Spot — Python 使用指南

[Spot](https://spot.lre.epita.fr/) 是一个 LTL（线性时序逻辑）与 ω-自动机模型检测工具包，提供简洁的 Python 接口。

---

## 安装

```bash
pip install spot
```

验证：

```python
import spot
print(spot.version())
```

---

## 快速入门

### 解析 LTL 公式

```python
import spot

f = spot.formula("G(a -> Fb)")
print(f)              # G(a -> Fb)
print(f.kind())       # 公式类型，如 "G"
print(f.to_str("utf8"))  # UTF-8 美化输出
print(f.to_str("spin"))  # Spin 语法
```

### LTL 转自动机

```python
# 默认：TGBA（Transition-based Generalized Büchi Automaton）
aut = spot.translate("GFa & GFb")

print(aut.num_states())    # 状态数
print(aut.num_edges())     # 边数
print(aut.to_str("hoa"))   # HOA 格式
```

### 转换选项

```python
# 确定性偏好
det = spot.translate("GFa", "Deterministic")

# Büchi 接受条件
ba = spot.translate("GFa & GFb", "Buchi")

# Parity 自动机
parity = spot.translate("GFa & Fb", "parity max even")

# 完全自动机
complete = spot.translate("GFa", "Complete")

# 优化等级：Low / Medium / High（默认）
aut = spot.translate("GFa & GFb", "Small", "High")
```

### 可视化

```python
# 在 Jupyter 中显示
spot.setup()
aut = spot.translate("GFa & GFb")
aut.show()

# 并排显示多个
spot.display_inline(aut1, aut2, aut3, per_row=3)

# 输出 DOT 格式（配合 GraphViz 使用）
print(aut.to_str("dot"))
```

保存为图片：

```bash
ltl2tgba "GFa & GFb" | dot -Tsvg > aut.svg
```

### 公式操作

```python
f = spot.formula("G(a -> (b U c))")

# 简化
simp = spot.simplify(f)

# 等价性检查
print(spot.are_equivalent(f, simp))  # True

# 判断公式特性
print(f.is_syntactic_safety())
print(f.is_syntactic_guarantee())

# 语法树
f.show_ast()  # Jupyter 中显示
```

### 自动机操作

```python
# 读取 HOA 文件
aut = spot.automaton("file.hoa")

# 简化
aut2 = spot.postprocess(aut, "Small", "Buchi")

# 空性检查
print(aut.is_empty())

# 接受条件简化
aut3 = spot.simplify_acceptance(aut)
```

### 随机生成

```python
# 随机 LTL 公式
f = spot.randltl(method="random", n=1, length=10, ap=["a", "b", "c"])

# 常见公式模式
from subprocess import run
run(["genltl", "--and-f=1..3"])
```

---

## Jupyter 中使用

```python
import spot

# 必须最先调用
spot.setup()

f = spot.formula("G(a U b)")
f.show_ast()         # 语法树

aut = spot.translate(f)
aut.show()           # 自动机 SVG
```

---

## 命令行工具（安装后可用）

| 工具 | 功能 |
|------|------|
| `ltl2tgba` | LTL → 自动机 |
| `ltlfilt` | 公式过滤 / 变换 |
| `autfilt` | 自动机过滤 / 变换 |
| `ltlcross` | 多工具交叉对比 |
| `ltlsynt` | LTL 反应式综合 |
| `genltl` | 生成常用公式模式 |
| `randltl` | 随机 LTL 公式 |
| `randaut` | 随机自动机 |

---

## 参考

- 官网 & 教程：[https://spot.lre.epita.fr/](https://spot.lre.epita.fr/)
- PyPI：[https://pypi.org/project/spot/](https://pypi.org/project/spot/)
- 原始仓库：[https://gitlab.lre.epita.fr/spot/spot](https://gitlab.lre.epita.fr/spot/spot)
