# ☕ Coffee Shop Sales Data Cleaning Project

## 📖 项目简介 (Introduction)

这是一个数据预处理与清洗项目。原始数据集 (`dirty_cafe_sales.csv`) 包含了一家咖啡店的销售记录，其中充满了许多“脏数据”，例如：
- 缺失值 (NaN)
- 异常值 (ERROR, UNKNOWN)
- 错误的格式 (字符串混入数字列)
- 数据不一致 (单价与总价不匹配)

本项目使用 Python 的 Pandas 库对数据进行了全面的清洗，修复了缺失的商品信息、价格和数量，并输出了干净的数据集 (`coffee.csv`) 以供后续分析使用。

## 🛠️ 技术栈 (Tech Stack)
- **Python 3.x**
- **Pandas**: 数据处理核心库
- **NumPy**: 数值计算
- **Matplotlib**: 数据可视化（用于探索性分析）

## 🧹 数据清洗流程 (Cleaning Process)

1.  **数据加载与概览**: 加载原始 CSV 数据，使用 `info()` 和 `describe()` 检查数据概况。
2.  **处理异常标记**: 将文本中的 `"ERROR"` 和 `"UNKNOWN"` 统一替换为 `NaN`，便于后续计算。
3.  **数据类型转换**: 强制将 `Quantity`, `Price Per Unit`, `Total Spent` 转换为数字类型，将 `Transaction Date` 转换为日期格式。
4.  **逻辑修复与填补**:
    - 定义标准价格字典 (`prices`)。
    - 基于商品名修正错误的单价。
    - 基于单价反推缺失的商品名。
5.  **数学关系填补**: 利用公式 `Total = Price * Quantity` 互相填补缺失值。
6.  **分类数据处理**: 对支付方式和地点中的缺失值填充为 `"missing"`。
7.  **最终过滤**: 删除无法修复的关键信息缺失行（如交易日期缺失）。
8.  **输出**: 导出清洗后的文件 `coffee.csv`。

## 📂 文件结构 (File Structure)

```text
.
├── dirty_cafe_sales.csv    # 原始脏数据
├── coffee.csv              # 清洗后的干净数据
├── coffee_cleaning.ipynb   # 数据清洗代码 (Jupyter Notebook)
└── README.md               # 项目说明文档
