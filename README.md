 城市级电力负荷预测系统 (City-level Electric Load Forecasting)

基于 XGBoost 与 深度神经网络 (MLP) 的双核融合预测模型。

📖 项目介绍 (Introduction)

本项目是一个端到端的电力负荷时间序列预测系统，旨在通过历史用电数据（PJM East Region）预测未来的城市电力消耗。

为了突破传统单一模型的瓶颈，本项目采用了 Ensemble Learning (集成学习) 策略，结合了 XGBoost (擅长捕捉短期突变) 和 MLP 神经网络 (擅长拟合平滑趋势) 的优势，显著降低了预测误差 (RMSE)。

🛠️ 核心技术栈 (Tech Stack)

数据清洗:

异常值检测与剔除 (>19000 MW 阈值过滤)。

重复索引清洗与时间序列排序。

特征工程 (Feature Engineering):

时间特征: Hour, DayOfWeek, Quarter, WeekOfYear 等。

循环编码: 使用 Sin/Cos 变换处理小时和月份的循环特性（解决 23 点和 0 点的连续性问题）。

滞后特征 (Lag): 引入 Lag-24, Lag-168 (周周期) 以及 Jitter Lags (Lag-23/25) 增加容错。

趋势特征: 24小时及7天的移动平均 (Rolling Mean) 和标准差 (Rolling Std)。

目标编码 (Target Encoding): 基于 Hour/Month/Day 组合的历史均值编码，大幅提升模型对特定时间段的感知能力。

模型架构:

Model A: XGBoost Regressor (梯度提升树) - 捕捉高频波动与细节。

Model B: MLP Regressor (多层感知机/深度学习) - 捕捉非线性趋势。

Fusion: 加权融合策略 (0.6 * XGB + 0.4 * MLP)。

📊 项目成果 (Results)

经过 10 个版本的迭代优化，模型性能如下：

版本

策略

RMSE (均方根误差)

V1

Baseline (基础特征)

~3700 MW

V5

清洗异常值 + 正则化

~2400 MW

V10

双核融合 (XGBoost + MLP)

< 2000 MW 🚀

(注：性能提升约 45%)

🚀 如何运行 (Quick Start)

克隆仓库

git clone [https://github.com/Rainbow66861/Power-Load-Forecast.git](https://github.com/Rainbow66861/Power-Load-Forecast.git)
cd Power-Load-Forecast


安装依赖

pip install pandas numpy matplotlib seaborn xgboost scikit-learn


运行预测脚本

python power_forecast_tutorial.py


程序将自动处理数据、训练双模型并生成预测对比图。

📂 目录结构 (Directory)

├── data/                   # 数据存放目录
│   └── PJME_hourly.csv     # 原始电力数据 (需下载)
├── power_forecast_tutorial.py # 完整训练与预测代码 (V10版本)
├── README.md               # 项目说明文档
└── requirements.txt        # 依赖包列表


Created by Rainbow66861