# 唱片掃碼

手機用的唱片條碼查詢頁：用鏡頭掃黑膠或 CD 條碼，列出 Discogs 上的版本與最低市價，黑膠可用 Matrix / Runout 比對版本。

- 只查詢，不儲存任何資料。
- Discogs token 在頁面「設定」輸入，只存在該瀏覽器的 localStorage，不在這個 repo 裡。
- 不支援 BarcodeDetector 的瀏覽器（例如 iPhone Safari）改用 ZXing（`zxing.min.js`，@zxing/library 0.23.0，Apache-2.0，授權見 `LICENSE-zxing`）。
- 新台幣換算：Rates By Exchange Rate API。
