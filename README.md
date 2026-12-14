# 陳勤亨｜AI 應用工程師

AI 會說錯，我讓程式攔下。我開發 LLM 應用，從需求、測試做到上線。

**個人網站與履歷：[me.zebra-ai-gateway.com](https://me.zebra-ai-gateway.com)**

## 代表作

| 專案 | 做什麼 | 實測結果 |
|---|---|---|
| [**Trust Intelligence**](https://github.com/hh123456tw/toyota-trust-intelligence-mvp)<br>和泰 AI 黑客松決賽佳作，4 人團隊隊長 | 車主用手機看懂維修建議。規則決定結論，AI 只負責解釋，程式再核對 | [417 次攻擊測試，違規 0](https://github.com/hh123456tw/toyota-trust-intelligence-mvp/blob/19366a14fa6be3ada9d2edab5277d33f836efd7a/README.md#L57)<br>[打開正式站](https://toyota-trust-intelligence-mvp.vercel.app) |
| [**停車地獄雷達**](https://github.com/hh123456tw/parking-radar)<br>個人專案，已上線 | 告訴駕駛現在該停哪裡。LLM 只解析地點，推薦由規則決定 | [622 個測試，覆蓋率 95.67%](https://github.com/hh123456tw/parking-radar/actions/runs/48854283419)<br>[打開正式站](https://aipe04.zebra-ai-gateway.com) |
| [**job-rag**](https://github.com/hh123456tw/job-rag)<br>個人專案 | 附出處的求職情報問答。資料不足就回「找不到」 | [RAGAS 忠實度 0.982（69 題）](https://github.com/hh123456tw/job-rag/blob/3a79b791927e15db5dcbdc613e7ade73434cac25/eval/results_ragas_sonnet.txt#L8)<br>[檢索 MRR 0.867（72 題）](https://github.com/hh123456tw/job-rag/blob/3a79b791927e15db5dcbdc613e7ade73434cac25/eval/results_heldout.txt#L7) |

## 模型微調

- [QLoRA 聊天機器人](https://github.com/hh123456tw/nlp-humor-chatbot-finetune)：在 RTX 3080 12GB 上微調 Qwen2.5-1.5B，約 23 分鐘完成
- [BERT 中文情緒分類](https://github.com/hh123456tw/nlp-bert-emotion-classifier)：8 種情緒，驗證集 macro F1 0.87

## 我怎麼開發

我定義需求和驗收標準，AI Agent 寫主要程式碼。測試先寫，不同模型互相審查，最後由我親自驗收。

**常用技術：** Python、TypeScript、FastAPI、Flask、Next.js、MySQL、Docker、GitHub Actions、GCP
