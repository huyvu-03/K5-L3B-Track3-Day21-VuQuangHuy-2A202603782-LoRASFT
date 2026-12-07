# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Quang Huy (cá nhân) · Máy: Windows, NVIDIA GeForce RTX 5060 Laptop GPU · Adapter: `live` (tự huấn luyện)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuQuangHuy-2A202603782-LoRASFT · Thành viên và đóng góp: xem TEAM.md
Link adapter / GGUF: https://drive.google.com/drive/folders/1wWaMoTk7c9jV8PrD2pgl4uoZC8l9Cxmx?usp=sharing · Công cụ AI đã dùng: Codex (hỗ trợ thiết lập môi trường, đọc kết quả và soạn nháp nhận xét CP1)

## 1 · Mask audit
Ở quyết định 3 của tác vụ A-0002, chế độ decision tính loss trên 37/1194 token (3,1%), gồm lời gọi assign_vehicle và token kết thúc. Các kết quả do tool cung cấp được giữ làm ngữ cảnh để chọn hành động, còn chế độ everything tính loss trên cả 1194 token, bao gồm kết quả tra cứu. Prompt lúc suy luận khớp chính xác với phần đầu của văn bản huấn luyện cho hàng đã kiểm tra.

## 2 · Train
Cấu hình: LoRA r=16, α=32, `all-linear`, learning rate 2e-4, 1 epoch, seed 21, CUDA BF16. Huấn luyện 1040 hàng gọi tool trong 130 bước và 621 giây (10 phút 21 giây), với 34.400 token được tính loss (3,08%).
Pipeline lọc trajectory theo verdict, khử trùng lặp và tạo một hàng cho mỗi quyết định, với tập dev tách theo `task_id`. Training loss trung bình là 0,064 trên các token được giám sát. Khả năng hoàn thành tác vụ sẽ được đo trên tập dev ở CP3.

## 3 · Base vs adapted trên cùng tập dev (60 tác vụ mỗi contract, k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.2833 | 13505 |
| adapted | zero | 0.9833 | 3415 |
| kiểm tra hồi quy SQL | few cho cả hai | 0.1667 → 0.3167 | |

Tất cả các lượt đánh giá đều chạy live. Trên tác vụ gọi tool, adapter tăng pass^3 thêm 70 điểm phần trăm so với base few-shot và giảm khoảng 75% số token trên mỗi lượt giải được. Trên tập SQL với cùng prompt few-shot, pass^3 tăng 15 điểm phần trăm.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.0000 |
| n21-f16.gguf | 1198,2 | 1.0000 |
| n21-Q8_0.gguf | 639,4 | 1.0000 |
| n21-Q4_K_M.gguf | 396,7 | 0.9667 |

Trên cùng 30 tác vụ dev, FP16 và Q8_0 giữ nguyên pass^3, còn Q4_K_M giảm từ 30/30 xuống 29/30 tác vụ đạt cả ba lượt. File GGUF chứa chat template.

## 5 · Điều chúng tôi chưa chắc
Kết quả hiện dựa trên một lần huấn luyện (seed 21) và 60 tác vụ LogiX-VN tổng hợp cho mỗi contract, với ba lượt thử mỗi tác vụ.
