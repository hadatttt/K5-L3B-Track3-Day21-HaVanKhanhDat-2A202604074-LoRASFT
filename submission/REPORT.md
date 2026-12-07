# LAB 21 · Báo cáo (1 trang)

Nhóm: Ha Van Khanh Dat (2A202604074) · Máy: Kaggle Tesla T4 (dùng 1 GPU) · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-HaVanKhanhDat-2A202604074-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/11LvTeLWKqiUE3K70GOHqHMDcnbz17w0S · Công cụ AI đã dùng: Claude Code (soạn notebook Kaggle, sửa lỗi hết VRAM, điền số liệu từ `results/`)

## 1 · Mask audit
[viết 2–3 câu: phần nào được tính loss, phần nào bị loại, vì sao]

## 2 · Train
Config: r=16, α=32, all-linear, dropout 0.05, lr 2e-4, 1 epoch, batch hiệu dụng 8, seed 21, fp16 · 10.092.544 tham số train (1,67%) · rows: 1040 · thời gian: 11,2 phút.

Dữ liệu: 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng (cả hai contract) → 1040 dòng tool-call, mỗi quyết định một dòng; 3,1% token mang loss. Tách theo `task_id` (mỗi contract 360 train / 60 dev); script `assert` không có task dev nào trong train.
[viết 1–2 câu: loss nói gì, và vì sao không dùng nó để kết luận]

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 task mỗi contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 (15/60) | 14207 |
| adapted | zero | 0.93 (56/60) | 3470 |
| regression: contract còn lại | base → adapted | 0.17 (10/60) → 0.20 (12/60) | 1816 → 1667 |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
