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

Ở mode `decision`, chỉ quyết định cuối cùng của row (`<tool_call>…</tool_call><|im_end|>`, 37 / 1194 token, chiếm 3.1%) được tính loss; toàn bộ system prompt, câu hỏi của user, các lượt assistant trước đó, các khối `<tool_response>` và phần prefix `<think>\n\n</think>\n\n` đều bị gán nhãn `-100` để loại khỏi loss. Kết quả tool (`<tool_response>`) không bao giờ được tính loss vì đó là phản hồi từ môi trường/database chứ không phải lời của model—nếu tính loss lên phần này, model sẽ học cách tự bịa observation thay vì chờ kết quả thực tế. Ngoài ra, khi render cả trajectory chỉ có 1/4 lượt assistant khớp prefix lúc inference do chat template của Qwen3 chỉ chèn khối `<think>\n\n</think>\n\n` ở lượt assistant cuối, nên việc tách mỗi quyết định thành một row đảm bảo prompt lúc inference luôn là prefix của text lúc train. Nếu dùng mode `everything` (1194/1194 token), model sẽ vừa học vẹt system prompt/user prompt vừa học tự sinh `<tool_response>`, làm giảm chất lượng tool-calling.
