# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Công Quân (cá nhân) · Máy: laptop Windows 11, GPU NVIDIA RTX 3060 Laptop 6 GB (bf16) · Adapter: live do tôi tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenCongQuan-2A202603675-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1uSy5v_v-w3KgBdtNp2_ujqSOHcKgW5Fr?usp=sharing (adapter `n21-lora-adapter.zip`, GGUF `n21-f16.gguf`; bản Q8_0 / Q4_K_M không upload, kết quả của chúng nằm ở `results/export.json`) · Công cụ AI đã dùng: Claude Code (Claude Opus 5.5) để chạy lệnh, sửa lỗi môi trường và soạn nháp báo cáo; mọi số liệu lấy từ `results/`

## 1 · Mask audit
Ở mode `decision`, chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37 / 1194 token (3.1%) ở dòng mẫu, 3.08% trên toàn tập train.
System prompt, câu của user, các lượt assistant trước và mọi `<tool_response>` đều bị gán `-100`. Tool result là lời của thế giới (database), không phải của model;
train lên nó là dạy model tự bịa observation. Prompt lúc inference là prefix của text lúc train (script `assert`), nên tách mỗi quyết định một dòng là cần thiết
(render cả trajectory chỉ có 1/4 lượt khớp prefix vì template Qwen3 chỉ chèn `<think></think>` ở lượt cuối).

## 2 · Train
Config: r=16, α=32, dropout 0.05, target all-linear (10.09M tham số train / 606M), lr 2e-4, 1 epoch, effective batch 8 (batch 1 × grad-accum 8, vì batch 2 bị OOM trên 6 GB), max_length 1536, seed 21
· rows: 1040 (1058 trajectory → 782 qua verdict → 727 sau khử trùng → 1040 dòng quyết định; 1.12M token, 34.4k token mang loss)
· thời gian: 17.1 phút (130 step).
Loss giảm từ 0.68 (step 5) xuống khoảng 0.001–0.005 từ step 100 (trung bình 0.064). Loss thấp chỉ cho biết model chép lại tốt các quyết định trong train,
nó không nói model có làm đúng task chưa thấy hay không, và không đo regression. Tách split theo `task_id` (script `assert` không task dev nào vào train), kết luận chỉ dựa vào §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

Đủ 60 dev task mỗi contract, cùng task IDs cho base và adapted, temperature 0.7, tất cả chạy `live` trên máy tôi.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.2667 | 13848 |
| adapted | zero | 0.9667 | 3413 |
| regression: contract còn lại | base → adapted | 0.1333 → 0.25 | |

Base zero-shot chỉ được 0.0667 pass^k (20870 token / task giải được), nên few-shot (4 ví dụ) là baseline mạnh nhất của base.

Kết luận: Trên contract A (tool-call), adapter zero-shot thắng rõ prompt tốt nhất của base: pass^3 0.97 so với 0.27 (pass^1 0.99 so với 0.28).
Chi phí cũng thấp hơn khoảng 4 lần (3413 so với 13848 token / task giải được), vì prompt zero-shot ngắn hơn (1055 so với 1917 token / call) và gần như không có lượt hỏng.
Lỗi chính của base là không gọi `assign_vehicle` / `create_ticket` / huỷ lô, hoặc trả lời mà không gọi `get_shipment`; adapter chỉ còn 2 lượt hỏng trên 180.
Regression trên contract B (SQL, không train, cùng prompt few-shot, chỉ khác adapter): không thấy bị hỏng, pass^3 còn tăng từ 0.13 lên 0.25 (pass^1 0.27 → 0.41).
Phần tăng chủ yếu đến từ format: lỗi "cần đúng một khối ```sql```" giảm từ 51 xuống 15 lượt (format 0.72 → 0.92). Adapter có vẻ làm model trả lời gọn hơn,
chưa chắc là viết SQL giỏi hơn: lỗi "kết quả lệch (30 vs 3 dòng)" lại tăng từ 15 lên 26.

## 4 · Export
30 dev task đầu của contract tool, k = 3, prompt zero, cùng task IDs (`same_task_ids: true`). GGUF chạy bằng `llama-server --jinja` (llama.cpp b12977, bản Windows Vulkan, `-ngl 99`).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.9667 |
| n21-f16.gguf | 1198.2 | 1.0 |
| n21-Q8_0.gguf | 639.4 | 1.0 |
| n21-Q4_K_M.gguf | 396.7 | 1.0 |

Export không làm mất điểm: cả ba file đạt 30/30 task (pass^1 1.00), kể cả Q4_K_M nhỏ hơn bản f16 3 lần. Chênh 0.97 → 1.00 chỉ là một task (1 lượt hỏng trên 90 ở bản HF),
nằm trong nhiễu sampling ở temperature 0.7 với sampler khác nhau, nên tôi không coi đó là cải thiện. Chat template có nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự)
và server dùng chính template đó; vẫn gửi `enable_thinking=false` qua template kwargs (`template_kwargs_sent: true`). Chưa thử `--no-template-kwargs`.

## 5 · Điều chúng tôi chưa chắc
- Một seed train (21), một lần chạy eval; k = 3 ở temperature 0.7. 60 task mỗi contract, nên mỗi task lệch là ±1.7 điểm pass^k. Chưa có khoảng tin cậy.
- Dev task sinh từ cùng thế giới LogiX và cùng phân phối với train (chỉ khác `task_id`), nên 0.97 là điểm in-distribution, không nói gì về câu hỏi thật ngoài phân phối.
- Chỉ đo một config (r=16, lr 2e-4); chưa có sweep. Batch per-device 1 thay vì 2 (cùng effective batch 8) vì giới hạn VRAM.
- Regression chỉ đo một contract (SQL). Phần SQL tăng chủ yếu là format, chưa kiểm tra adapter có làm hỏng khả năng khác (hội thoại chung, tiếng Việt tự do) không.
- Môi trường: torch 2.7.1+cu118 (driver GPU chỉ hỗ trợ CUDA 11.7) thay vì bản pin trong `requirements.txt`; transformers / peft đúng bản pin.
  Phải đặt `USE_HUB_KERNELS=NO` để transformers không tải kernel từ Hub. Bước export dùng llama.cpp b12977 bản Windows Vulkan, khác bản Linux/Colab mà script mặc định tải.
