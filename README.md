# Spot Library

Spot 是一个使用 C++17 编写的模型检查工具包，主要用于处理线性时序逻辑（LTL）和 ω-自动机。它提供了用于检查时序逻辑公式和自动机的命令行工具，同时也支持 Python 接口。

本库支持多种模型检查操作，并提供多种功能来分析 LTL 到 ω-自动机（TGBA）的转换。

---

## 安装与配置

### 1. 安装要求

- 必须安装 C++17 编译器和相关构建工具。
- 需要安装 Python（3.8+）以支持 Python 接口。

### 2. 安装步骤

#### 获取源代码

```bash
git clone https://github.com/KaileZhu/Spot.git
cd Spot
```

#### 配置与构建

```bash
autoreconf -vfi
./configure --prefix=~/.local --enable-python
make -j$(nproc)
make install
```

#### 设置 Python 路径

如果安装到 `~/.local`，Python 通常能自动找到。否则需设置 `PYTHONPATH`：

```bash
export PYTHONPATH=$PYTHONPATH:~/.local/lib/python3.X/site-packages
```

### 3. 确认安装

#### A. 命令行工具 (CLI)

```bash
ltl2tgba -f "GFa & GFb"  # 生成对应的 TGBA 图
```

#### B. Python 接口（推荐）

```python
import spot

print(f"Spot version: {spot.version()}")  # 打印 Spot 版本

formula = "GFa & GFb"  # 输入公式
aut = spot.translate(formula)  # 转换公式为自动机
print(aut.to_str("dot"))  # 打印自动机的 DOT 表示
```

#### C. C++ 库开发

```cpp
#include <iostream>
#include <spot/twaalgos/translate.hh>

int main() {
    spot::twa_graph_ptr aut = spot::translate("GFa & GFb");
    std::cout << "Automaton has " << aut->num_states() << " states." << std::endl;
    return 0;
}
```

编译命令：

```bash
g++ -std=c++17 test.cc -lspot -o test_app
```

---

## Python 使用示例

### 解析 LTL 公式

```python
import spot

f = spot.formula("G(a -> Fb)")
print(f)                # G(a -> Fb)
print(f.to_str("spin")) # Spin 语法
print(f.to_str("utf8")) # UTF-8 美化输出
```

### LTL 转自动机

```python
# 默认 TGBA
aut = spot.translate("GFa & GFb")
print(aut.num_states())
print(aut.to_str("hoa"))

# 不同接受条件
ba   = spot.translate("GFa & GFb", "Buchi")
par  = spot.translate("GFa & Fb", "parity max even")
comp = spot.translate("GFa", "Complete")
det  = spot.translate("GFa", "Deterministic")
```

### 公式操作

```python
f = spot.formula("G(a -> (b U c))")
simp = spot.simplify(f)
print(spot.are_equivalent(f, simp))  # True
```

### 自动机操作

```python
aut = spot.automaton("file.hoa")    # 从文件读取
aut2 = spot.simplify_acceptance(aut) # 简化
print(aut.is_empty())                # 空性检查
```

### 可视化

```python
# Jupyter 中显示
spot.setup()
aut = spot.translate("GFa & GFb")
aut.show()

# 输出 DOT（配合 GraphViz）
print(aut.to_str("dot"))
```

---

## 命令行工具

| 工具 | 功能 |
|------|------|
| `ltl2tgba` | LTL 公式 → 自动机 |
| `ltlfilt` | LTL 公式过滤 / 变换 |
| `autfilt` | 自动机过滤 / 变换 |
| `ltlcross` | LTL→自动机转换工具交叉对比 |
| `ltldo` | 调用外部 LTL 工具 |
| `ltlsynt` | LTL 反应式综合 |
| `genltl` | 生成常见 LTL 公式模式 |
| `randltl` | 生成随机 LTL 公式 |
| `randaut` | 生成随机自动机 |

---

## 常见问题

### 安装时缺少工具

```bash
sudo apt-get install flex bison automake libtool
```

### Python 环境问题

确保正确设置 `PYTHONPATH`：

```bash
export PYTHONPATH=$PYTHONPATH:~/.local/lib/python3.X/site-packages
```

---

## 参考链接

- 官网：[https://spot.lre.epita.fr/](https://spot.lre.epita.fr/)
- 在线教程：[https://spot.lre.epita.fr/tut.html](https://spot.lre.epita.fr/tut.html)
- 原始仓库：[https://gitlab.lre.epita.fr/spot/spot](https://gitlab.lre.epita.fr/spot/spot)

## 许可证

GNU General Public License v3.0 or later. 详见 [COPYING](COPYING)。
