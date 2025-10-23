# TradingView 股票映射数据

这个仓库包含了TradingView脚本中使用的股票代码到中文名的映射数据。

## 📁 文件结构

- `stock_mappings.csv` - 完整的股票映射数据（947个映射）
- `data/` - 按市场分类的映射文件
  - `stocks_us.csv` - 美股映射
  - `stocks_hk.csv` - 港股映射  
  - `stocks_a.csv` - A股映射
  - `stocks_crypto.csv` - 加密货币映射

## 📊 数据统计

- **美股**: 238个
- **港股**: 118个  
- **A股**: 504个
- **加密货币**: 19个
- **外汇**: 10个
- **其他**: 58个

## 🔗 使用方法

### 在TradingView脚本中使用

```pinescript
// 获取股票中文名称
getChineseName(ticker) =>
    // 从GitHub动态获取映射数据
    // URL: https://raw.githubusercontent.com/vincequant/tradingview-stock-mappings/main/stock_mappings.csv
```

## 📝 数据格式

CSV文件包含以下列：
- `ticker` - 股票代码
- `chinese_name` - 中文名称
- `market` - 市场类型（US/HK/A/CRYPTO/FOREX/COMMODITY/OTHER）
- `category` - 类别（stock/crypto/forex/commodity/other）

## 🔄 更新说明

- 数据来源：从VKQUANT_X1.txt、VKHR1.txt、VKHR2.txt、VKTREND.txt脚本中提取
- 提取时间：2025年1月
- 更新方式：通过GitHub直接编辑或批量上传

## 📞 支持

如有问题或需要添加新的股票映射，请：
1. 直接编辑CSV文件
2. 提交Pull Request
3. 或联系仓库维护者