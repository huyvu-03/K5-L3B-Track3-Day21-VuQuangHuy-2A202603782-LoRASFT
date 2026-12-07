# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Quang Huy (cá nhân) · Máy: Windows, NVIDIA GeForce RTX 5060 Laptop GPU · Adapter: `live` (tự huấn luyện)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuQuangHuy-2A202603782-LoRASFT · Thành viên và đóng góp: xem TEAM.md
Link adapter / GGUF: [điền link HF hoặc Drive] · Công cụ AI đã dùng: Codex (hỗ trợ thiết lập môi trường, đọc kết quả và soạn nháp nhận xét CP1)

## 1 · Mask audit
Ở quyết định 3 của tác vụ A-0002, chế độ decision tính loss trên 37/1194 token (3,1%), gồm lời gọi assign_vehicle và token kết thúc. Các kết quả do tool cung cấp được giữ làm ngữ cảnh để chọn hành động, còn chế độ everything tính loss trên cả 1194 token, bao gồm kết quả tra cứu. Prompt lúc suy luận khớp chính xác với phần đầu của văn bản huấn luyện cho hàng đã kiểm tra.

## 2 · Train
Cấu hình: LoRA r=16, α=32, `all-linear`, learning rate 2e-4, 1 epoch, seed 21, CUDA BF16. Huấn luyện 1040 hàng gọi tool trong 130 bước và 621 giây (10 phút 21 giây), với 34.400 token được tính loss (3,08%).
Pipeline lọc trajectory theo verdict, khử trùng lặp và tạo một hàng cho mỗi quyết định, với tập dev tách theo `task_id`. Training loss trung bình là 0,064 trên các token được giám sát. Khả năng hoàn thành tác vụ sẽ được đo trên tập dev ở CP3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = [số])

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | [điền mode] | [số] | [số] |
| adapted | zero | [số] | [số] |
| regression: contract còn lại | base → adapted | [số] → [số] | |

Kết luận: [viết: train có thắng prompt mạnh nhất không, trên contract nào, đổi lại cái gì]

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | [số] |
| [điền file] | [số] | [số] |

[viết 1–2 câu: export có làm mất gì không? template có nằm trong GGUF không?]

## 5 · Điều chúng tôi chưa chắc
[viết: giới hạn của phép đo: số task, k, một seed, máy khác nhau …]
