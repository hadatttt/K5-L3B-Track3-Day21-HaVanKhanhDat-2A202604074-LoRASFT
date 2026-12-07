# LAB 21 · Báo cáo (1 trang)

Nhóm: Ha Van Khanh Dat (2A202604074) · Máy: Kaggle Tesla T4 (dùng 1 GPU) · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-HaVanKhanhDat-2A202604074-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/11LvTeLWKqiUE3K70GOHqHMDcnbz17w0S · Công cụ AI đã dùng: Claude Code (soạn notebook Kaggle, sửa lỗi hết VRAM, điền số liệu từ `results/`, soạn nháp nhận xét và kết luận)

## 1 · Mask audit
Loss chỉ tính trên quyết định cuối của mỗi dòng (lời gọi tool hoặc câu trả lời, kèm `<|im_end|>`): 37/1194 token ở dòng mẫu, 3,1% trên toàn bộ dữ liệu train. Prompt, schema và tool result chỉ là ngữ cảnh. Tool result bị loại vì đó là lời của database; train lên nó là dạy model bịa kết quả thay vì gọi tool.

## 2 · Train
Config: r=16, α=32, all-linear, dropout 0.05, lr 2e-4, 1 epoch, batch hiệu dụng 8, seed 21, fp16 · 10.092.544 tham số train (1,67%) · rows: 1040 · thời gian: 11,2 phút.

Dữ liệu: 1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng (cả hai contract) → 1040 dòng tool-call, mỗi quyết định một dòng; 3,1% token mang loss. Tách theo `task_id` (mỗi contract 360 train / 60 dev); script `assert` không có task dev nào trong train.
Loss giảm từ 0,64 (step 5) xuống 0,005 (step 130), tức là model khớp rất tốt với câu mẫu. Nhưng đây là loss trên dữ liệu train, tính từng token khi các bước trước đều đúng sẵn. Một task thật cần nhiều bước đúng liên tiếp do model tự sinh, sai một mã xe là hỏng, nên chỉ kết luận bằng pass^k trên dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 task mỗi contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 (15/60) | 14207 |
| adapted | zero | 0.93 (56/60) | 3470 |
| regression: contract còn lại | base → adapted | 0.17 (10/60) → 0.20 (12/60) | 1816 → 1667 |

Kết luận: trên contract tool, adapter thắng rõ prompt tốt nhất đã thử của base (0.25 → 0.93), dù không cần ví dụ trong prompt, và tốn khoảng 1/4 token cho mỗi lượt giải được. Base viết đúng định dạng 100% nhưng sai quy trình: trả lời mà không gọi `get_shipment`, hoặc dừng khi chưa đổi xe, chưa mở ticket. Vậy thứ train thêm được là quy trình nhiều bước, không phải cú pháp. Adapter vẫn hỏng 4/60 task, cũng do chưa đổi xe hoặc chưa mở ticket.

Regression: không thấy contract SQL bị hỏng. Tăng 2/60 task là quá ít để nói SQL tốt lên; thứ thay đổi rõ hơn là định dạng đúng (0.67 → 0.94), còn phần lớn câu SQL vẫn cho kết quả sai. Cái giá của adapter là cần dữ liệu có verdict, phải train, và phải train lại khi luật vận hành hoặc tool thay đổi.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF, cùng 30 task) | — | 0.97 (29/30) |
| n21-f16.gguf | 1198.2 | 0.97 (29/30) |
| n21-Q8_0.gguf | 639.4 | 0.87 (26/30) |
| n21-Q4_K_M.gguf | 396.7 | 0.87 (26/30) |

Cách chạy: 30 task dev đầu của contract tool, k = 3, live. Lượt chạy bị ngắt giữa Q4_K_M nên file này được chạy lại riêng bằng cùng hàm `evaluate.run`, rồi ghép với kết quả f16 và Q8_0 đã lưu thành `export.json`. Không chạy lại f16 và Q8_0.

Chuyển sang GGUF f16 không làm mất điểm pass^k. Hai bản lượng tử hoá thấp hơn 3/30 task; pass^1 giảm ít hơn (0.98 → 0.94), nên có dấu hiệu kém ổn định hơn nhưng mẫu này chưa đủ để khẳng định. Q4_K_M bằng điểm Q8_0 mà nhẹ hơn 38%, nên nếu cần file nhỏ thì chọn Q4_K_M, cần chắc điểm thì giữ f16. Chat template có nằm trong GGUF.

## 5 · Điều chúng tôi chưa chắc
- Một lần train, một seed (21), nên chưa biết kết quả dao động bao nhiêu giữa các lần train.
- Dev chỉ có 60 task mỗi contract, export chỉ 30 task: mỗi task đáng 1,7 và 3,3 điểm phần trăm. Chênh 2–3 task (SQL, lượng tử hoá) có thể do ngẫu nhiên.
- Base chỉ thử `zero` và `few`, chưa thử `many`, nên baseline là "mạnh nhất trong hai prompt đã thử".
- Dev không trùng `task_id` với train nhưng cùng được sinh từ một bộ dữ liệu synthetic. Điểm 0.93 có thể không giữ được với câu hỏi thật của người dùng.
- Trước export chạy bằng transformers trên GPU, sau export chạy bằng llama.cpp (log cho thấy backend CPU), cách sinh mẫu và seed khác nhau. Chênh lệch ở §4 gồm cả phần này, không chỉ do lượng tử hoá.
- Regression chỉ đo SQL, không cho biết các khả năng khác có bị ảnh hưởng không.

## 6 · Bonus: micro-sweep rank × learning rate

Mỗi lần đổi một thứ so với cấu hình chính (r=16, lr 2e-4). Khi đổi r thì đặt α = 2r để giữ nguyên hệ số α/r. Cùng 1040 dòng train, seed 21, cùng 60 task dev tool, prompt zero, k = 3, live. Số liệu: `results/sweep-*.json`.

| cấu hình | tham số LoRA | loss cuối | pass^1 | pass^k | tokens / solved |
|---|---|---|---|---|---|
| r=4, lr 2e-4 | 2.523.136 | 0.0050 | 0.89 | 0.83 (50/60) | 3716 |
| **r=16, lr 2e-4 (chính)** | 10.092.544 | 0.0049 | 0.96 | 0.93 (56/60) | 3470 |
| r=64, lr 2e-4 | 40.370.176 | 0.0042 | 0.98 | 0.97 (58/60) | 3454 |
| r=16, lr 5e-5 | 10.092.544 | 0.0050 | 0.95 | 0.90 (54/60) | 3550 |
| r=16, lr 5e-4 | 10.092.544 | 0.0069 | 0.89 | 0.88 (53/60) | 3757 |

- **Rank:** điểm tăng theo rank, nhưng từ 16 lên 64 chỉ thêm 2 task mà tốn gấp 4 tham số. r=4 thấp hơn cấu hình chính 6 task.
- **Learning rate:** 2e-4 cao nhất trong ba mức, nhưng chỉ hơn 2–3 task nên chưa chắc chắn. Với lr 5e-4, 6 trong 7 task hỏng là hỏng cả 3 lượt, tức là sai có hệ thống chứ không phải lúc đúng lúc sai.
- **Loss không xếp hạng được adapter:** r=4 và r=16 có loss cuối gần như bằng nhau (0.0050 và 0.0049) nhưng pass^k là 0.83 và 0.93.
- Cả năm cấu hình đều hơn base few-shot (0.25), nên kết luận ở §3 không phụ thuộc vào việc chọn cấu hình.
- Mỗi cấu hình chỉ train một seed. Chúng tôi không đổi adapter chính sang r=64, vì chọn theo chính tập dev rồi báo điểm trên tập đó sẽ làm điểm bị lạc quan.
