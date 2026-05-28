# Jupyter Notebook 入门与数据分析实验

## 1. 实验概述

### 1.1 实验目的

- 掌握 Jupyter Notebook 的安装与启动方法
- 理解 Cell 和 Kernel 的核心概念及操作
- 熟练使用 Notebook 快捷键提高效率
- 通过排序算法巩固 Python 基础语法
- 掌握 Pandas + Matplotlib 数据分析完整流程



---

## 2. Jupyter Notebook 安装与启动


### 2.3 启动 Jupyter Notebook

<img width="1894" height="1086" alt="image" src="https://github.com/user-attachments/assets/da53ba03-bbe7-4e21-b5c1-df264b8e3c5f" />


---

## 3. 创建第一个 Notebook

### 3.1 新建 Notebook

在 Jupyter Notebook 主页右侧，点击 **New** 按钮，从下拉菜单中选择 **Python 3 (ipykernel)**。


<img width="1830" height="462" alt="image" src="https://github.com/user-attachments/assets/c37f1304-5e57-4d60-857d-82a0acea5175" />

### 3.2 认识界面元素

Notebook 界面主要包含以下两个关键元素：

- **Cell**：文本或代码的执行单元
- **Kernel**：后端的计算引擎，负责执行 Cell 中的代码
  <img width="1263" height="138" alt="image" src="https://github.com/user-attachments/assets/b36dfb63-a8a1-4731-b693-83eb38b48ad1" />


---

## 4. Cell 操作实践

### 4.1 代码 Cell 执行

在代码 Cell 中输入代码，按 `Shift + Enter` 执行。观察执行前后 Cell 左侧标签的变化：`In [ ]` → `In [1]`。
<img width="1147" height="196" alt="image" src="https://github.com/user-attachments/assets/faa9dc92-003e-45cf-8838-694ba5959888" />


### 4.2 观察执行状态

输入一段包含延时操作的代码，观察执行过程中 `In [*]` 的状态显示。
<img width="1907" height="762" alt="4b44ccc6c3b21850a270cf352b089a83" src="https://github.com/user-attachments/assets/f0533159-e99f-4c35-a59e-e703241786e8" />



### 4.3 常用快捷键

**命令模式**（按 `Esc` 进入）

| 快捷键 | 功能 |
|--------|------|
| `A` | 上方插入 Cell |
| `B` | 下方插入 Cell |
| `M` | 转为 Markdown Cell |
| `Y` | 转为代码 Cell |
| `D` + `D` | 删除当前 Cell |
| `Z` | 撤销删除 |
| `H` | 显示所有快捷键 |

**编辑模式**（按 `Enter` 进入）

| 快捷键 | 功能 |
|--------|------|
| `Ctrl + Shift + -` | 光标处分割 Cell |
| `Tab` | 代码补全 |
| `Ctrl + /` | 注释/取消注释 |


<img width="1358" height="975" alt="image" src="https://github.com/user-attachments/assets/4f201d98-30e4-4ca0-a95c-8d11f27ce210" />


**【截图11：Cell 分割前后对比】**

---

## 5. Kernel 内核管理

### 5.1 验证内核状态延续性

在第一个 Cell 中定义变量和函数并执行，然后在第二个 Cell 中使用这些变量和函数，观察是否能正常调用。
<img width="1276" height="289" alt="image" src="https://github.com/user-attachments/assets/a97604ac-1ea6-4366-b1ba-783b0019bdf7" />




### 5.2 关闭内核

在浏览器中关闭 Notebook 页面并不代表内核已停止。正确关闭方式为：**File > Close and Halt** 或 **Kernel > Shutdown**。

<img width="1663" height="980" alt="image" src="https://github.com/user-attachments/assets/37523f83-a1b1-4a7f-abae-4dfd109c36a7" />


---

## 6. Python 编程实践：选择排序

### 6.1 编写排序函数

新建一个 Notebook，编写选择排序算法的实现代码。

### 6.2 编写测试函数

编写测试函数，实现数据输入、调用排序函数并输出结果的功能。

### 6.3 运行验证

执行测试函数，输入一组待排序数字，验证排序结果是否正确。

<img width="1237" height="831" alt="image" src="https://github.com/user-attachments/assets/52bd423c-dc11-4866-9a72-35cfe033f335" />




---

## 7. 数据分析案例：财富世界 500 强（1955-2005）

### 7.1 导入工具库

导入数据分析所需的工具库。
<img width="1249" height="340" alt="image" src="https://github.com/user-attachments/assets/90cd8840-2ed1-4fb1-a9ce-8e584a7ae973" />

### 7.3 加载数据集

使用 pandas 读取 CSV 文件，并查看数据的基本信息。

**df.head() 输出结果——数据前5行**

<img width="1131" height="226" alt="image" src="https://github.com/user-attachments/assets/f71f1998-1c76-4c02-a8a8-1b09c1e3e8ec" />


**df.tail() 输出结果——数据后5行**

<img width="1249" height="244" alt="image" src="https://github.com/user-attachments/assets/fbb3054a-77a0-460b-b0d1-bcb31c11add9" />


**df.dtypes 输出结果——各列数据类型**




### 7.4 数据清洗

#### 7.4.1 重命名列

将列名重命名为便于访问的英文名称。
<img width="988" height="47" alt="image" src="https://github.com/user-attachments/assets/3c0d8786-cbe9-4f51-a7cf-854d83719fa1" />


#### 7.4.2 检查非数值记录

检查 profit（利润）列中是否存在非数值的记录，并查看这些记录的内容。
<img width="1108" height="265" alt="image" src="https://github.com/user-attachments/assets/35def0fd-ff7e-491c-8316-e9d6cc865637" />



#### 7.4.3 统计并可视化无效记录

统计非数值记录的总数，并使用直方图按年份查看分布情况。
<img width="1339" height="474" alt="image" src="https://github.com/user-attachments/assets/8293f3ae-d1e3-4b4d-ac2c-afb0bfbe435b" />



#### 7.4.4 删除无效记录

删除 profit 列为非数值的记录，并将 profit 列转换为数值类型。




### 7.5 数据分组统计

按年份分组，计算每年的平均利润和平均收入。

**【截图24：按年份分组统计结果】**

### 7.6 数据可视化

#### 7.6.1 绘制利润趋势图

绘制 1955 年至 2005 年财富世界 500 强企业的平均利润变化趋势图。



**【截图25：平均利润趋势图】**

#### 7.6.2 绘制收入趋势图

绘制同期平均收入的变化趋势图。
<img width="1113" height="543" alt="image" src="https://github.com/user-attachments/assets/cb4a8697-0b00-41e4-b621-1dfc103f9cef" />



**【截图26：平均收入趋势图】**
<img width="1131" height="558" alt="image" src="https://github.com/user-attachments/assets/655f3da0-2468-4d97-a0fc-66821d12d800" />



#### 7.6.3 绘制含标准差的对比图

在同一画布中绘制利润和收入的变化趋势，并添加标准差带以反映数据波动范围。
<img width="1144" height="546" alt="image" src="https://github.com/user-attachments/assets/f8c9e286-bff4-4946-b966-38a86689076a" />

#### 7.6.4 绘制一张图同时画利润和收入
<img width="1161" height="791" alt="image" src="https://github.com/user-attachments/assets/5482ab24-a8ec-47e7-8fa1-81bb10c775ce" />

