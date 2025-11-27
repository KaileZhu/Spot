# Spot Library

Spot 是一个使用 C++17 编写的模型检查工具包，主要用于处理线性时序逻辑（LTL）和 $\omega$-自动机。它提供了一个用于检查时序逻辑公式和自动机的命令行工具，同时也支持 Python 接口。

本库支持多种模型检查操作，并提供多种功能来分析 LTL 到 $\omega$-自动机（TGBA）的转换。

## 安装与配置

### 1. 安装要求

- 必须安装 C++17 编译器和相关构建工具。
- 需要安装 Python 以支持 Python 接口（可选）。

### 2. 安装步骤

#### 1. 获取源代码

首先克隆仓库到本地：

```bash
git clone https://gitlab.lre.epita.fr/spot/spot.git
cd Spot
````

#### 2. 配置与构建

配置和编译 Spot 库：

```bash
autoreconf -vfi
./configure --prefix=~/.local --enable-python
make -j$(nproc)
make install
```

#### 3. 确认安装

你可以通过以下三种方式确认是否安装成功：

##### A. 命令行工具 (CLI)

Spot 提供了多个命令行工具，位于 `bin/` 目录（如果安装到 `~/.local/bin/`，则路径为 `~/.local/bin/ltl2tgba`）：

```bash
ltl2tgba -f "GFa & GFb"  # 生成对应的 TGBA 图
```

##### B. Python 接口（推荐）

你可以使用 Python 来调用 Spot 库，以下是一个示例：

```python
import spot

print(f"Spot version: {spot.version()}")  # 打印 Spot 版本

formula = "GFa & GFb"  # 输入公式
aut = spot.translate(formula)  # 转换公式为自动机
print(aut.to_str("dot"))  # 打印自动机的 DOT 表示
```

##### C. C++ 库开发

如果你想使用 C++ 接口开发自己的应用，以下是一个简单的例子：

```cpp
#include <iostream>
#include <spot/twoglos/translate.hh>

int main() {
    spot::automaton aut = spot::translate("GFa & GFb");
    std::cout << "Automaton has " << aut.num_states() << " states." << std::endl;
    return 0;
}
```

编译命令：

```bash
g++ -std=c++17 test.cc -lspot -o test_app
```

### 3. 常见问题

#### A. 安装时缺少工具

如果在配置或构建时缺少一些工具（如 `flex`、`bison`、`automake`），你可以通过以下命令进行安装：

```bash
sudo apt-get install flex bison automake libtool
```

#### B. Python 环境问题

如果遇到 Python 环境问题，请确保正确设置 `PYTHONPATH` 环境变量：

```bash
export PYTHONPATH=$PYTHONPATH:~/.local/lib/python3.X/site-packages
```
