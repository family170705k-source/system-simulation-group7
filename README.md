# 痘痘貼光機瑕疵檢測：訂單排程模擬

**第 7 組**：郭育岑、張宸維、楊謹銨、林楷宸

系統模擬期末專題。以 40 筆假設訂單，比較依進單順序（FIFO）與模擬退火（SA）排程的遲到情形。

## 檔案說明

| 資料夾 | 檔案 | 用途 |
|---|---|---|
| Arena | `第7組FIFO.doe`、`第7組SA.doe` | 兩種排程的 Arena 模型（Arena 16.1） |
| Arena | `FIFO.out`、`SA.out` | Arena 輸出，供 VBA 匯入 |
| Python | `第7組_系統模擬.ipynb` | SimPy 模擬與 SA 排程（Google Colab） |
| Python | `痘痘貼訂單.xlsx` | 訂單資料 |
| Python | `FIFO_結果.xlsx`、`SA_結果.xlsx`、`SA_收斂圖.png` | Python 執行結果 |
| VBA | `痘痘貼VBA.xlsm` | 績效比較分析與圖表（需啟用巨集） |
| VBA | `schedule_FIFO.csv`、`schedule_SA.csv` | 排程資料，供 VBA 匯入 |

## 執行順序

1. Python：在 Colab 開啟 `.ipynb`，上傳 `痘痘貼訂單.xlsx` 後執行，得到 SA 排程順序。
2. Arena：分別執行兩個 `.doe`，得到 `FIFO.out` 與 `SA.out`。
3. VBA：開啟 `.xlsm`，匯入兩個 `.csv` 與兩個 `.out`，執行分析。

## 結果

| 指標 | FIFO | SA |
|---|---|---|
| 遲到訂單 | 16 筆（40%） | 4 筆（10%） |
| 總遲到時間 | 449,980 秒 | 16,720 秒 |
| 全部完成時間 | 126,605 秒 | 126,605 秒 |
