Amazon Customer Review Analysis (2010–2015)
本專題分析 2010–2015 年間 Amazon 在高速擴張與行動購物成長期間的 6.9M 筆顧客評論，
透過評論趨勢、情緒分類與服務痛點關鍵字挖掘，找出負評上升的主因並提出改善策略。

🎯 專題目的
分析 Amazon 行動購物興起期間（2010–2015）的負評變化
使用 NLP 與規則式標註找出最常見的顧客痛點
建立客服/品管可導入的問題分類架構
以資料為基礎提出降低負評的改善方案

🛠 分析方法
1. ETL（資料清理                          
使用 Kaggle Amazon US Reviews Dataset（6,931,166 筆）
移除：Vine 計畫、重複評論、無效評論
建立英中欄位說明與資料字典
清理 review_body、標準化日期、統一格式
建立服務痛點標籤（客服、延誤、退換貨/退款、包裝損壞）

2. NLP
情緒分類：
★ 4–5：正向
★ 3：中立
★ 1–2：負向

服務痛點分類：
CS：客服 / 技術支援
DLV：物流延誤
RET：退換貨 / 退款
FUL：包裝損壞 / 產品破損

3. 視覺化
月評論量折線圖
月負評量趨勢
不同品類之正/負評比例
服務痛點關鍵字長條圖

📈 主要發現（Insights）
2010–2015 評論量從 9k → 239k，成長極快
平均星等穩定在 4.3–4.5
2014 負評暴增與 Amazon Prime 年費調整有關
最高頻痛點：
技術支援問題
商品破損
包裝體驗不佳
數位品類正評穩定，但電子 / 通訊用品負評較集中

🛠 使用工具
Python：Pandas, NumPy
NLP：Regex, Text Processing
Data Visualization：Matplotlib, Seaborn
Jupyter Notebook

🚀 改善策略
技術支援自助化（FAQ、聊天機器人）
降低破損率（包材分級、倉儲與運輸風險點調整）
提升包裝體驗（流程標準化、抽驗機制）

📂 專案架構
project/
│── data/                     # 原始/清理後資料
│── notebooks/                # 逐步分析與視覺化
│── src/                      # ETL 與文字標註程式碼
│── visuals/                  # 圖表輸出
│── README.md
│── requirements.txt

👤 作者
Una Chen（2025）
