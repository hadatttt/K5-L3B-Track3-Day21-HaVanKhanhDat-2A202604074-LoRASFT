# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở dòng mẫu này chỉ 37/1194 token (3,1%) mang loss: đúng một lời gọi `assign_vehicle` và token dừng `<|im_end|>`. System prompt, schema tool, câu của người dùng và các lượt trước chỉ là ngữ cảnh: model đọc nhưng không bị chấm.

Tool result bị loại vì nó do database trả về, không phải do model viết. Nếu tính loss lên nó, ta dạy model tự đoán mã xe, trạng thái lô; lúc chạy thật model có thể bịa ra kết quả thay vì gọi tool rồi chờ.

Với mode `everything`, cả 1194 token đều mang loss, nên khoảng 97% tín hiệu học rơi vào việc chép lại prompt và tool result, còn quyết định cần học thì bị loãng.

Kiểm tra cuối cho thấy nếu render cả trajectory thì chỉ 1/4 lượt có prompt khớp với lúc inference, vì template Qwen3 chỉ chèn khối `<think>` rỗng ở lượt cuối. Đây là lý do phải tách mỗi quyết định thành một dòng train.
