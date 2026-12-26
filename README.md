# CryptoDesk｜桌面行情小工具

用一個可拖曳的 Tkinter 小視窗查看自訂的加密貨幣與股票清單。適合放在副螢幕角落，按 `Esc` 可關閉。

![CryptoDesk 桌面視窗](https://github.com/user-attachments/assets/f3c26e5b-29f7-4754-890e-7503f05180aa)

## 本機啟動

需要可使用 Tkinter 的 Python 桌面環境與網路連線。

```sh
git clone https://github.com/and910805/CryptoDesk.git
cd CryptoDesk
python -m pip install -r requirements.txt
python main.py
```

## 修改顯示清單

編輯 `config.json` 後重新啟動。以下範例只顯示一個項目，並把顯示名稱設為 BTC。

```json
{
  "show_type": false,
  "crypto": [
    {"symbol": "BTCUSDT", "alias": "BTC", "exchange": "binance"}
  ]
}
```

- Binance 與 MEXC 使用交易對代號。CoinGecko 使用平台自己的資產 ID。
- 股票清單使用 `stock` 欄位，資料來自 Yahoo Finance。
- [程式](main.py)完成一輪更新後約等 5 秒再查詢，網路與資料來源延遲會影響實際更新時間。
