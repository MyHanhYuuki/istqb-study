# Lộ trình học CTFL v4.0.1

Bản đồ đi qua đủ 64 learning objective theo kế hoạch 12 ngày, kèm checklist tự đánh dấu.

- **Phạm vi**: 64 learning objective của syllabus CTFL v4.0.1 (14 K1 · 42 K2 · 8 K3)
- **Căn cứ**: [kế hoạch 12 ngày](../ke-hoach-on-thi.md), [thông tin kỳ thi](../00-thong-tin-ky-thi.md)
- **Checklist**: [checklist-64-lo.md](checklist-64-lo.md)
- **Lý thuyết**: [ly-thuyet/](../ly-thuyet/README.md)

## Tổng quan theo tuần

| Tuần | Ngày | Nội dung | Số LO | Số câu trong đề |
|---|---|---|---|---|
| 1 | 1–2 | Ch1 Fundamentals of Testing | 14 | 8 |
| 1 | 3 | Ch2 Testing Throughout the SDLC | 10 | 6 |
| 1 | 4 | Ch3 Static Testing + Ch6 Test Tools | 8 + 2 | 4 + 2 |
| 1 | 5–7 | Ch4 Test Analysis and Design | 14 | 11 |
| 2 | 8–9 | Ch5 Managing the Test Activities | 16 | 9 |
| 2 | 10–12 | Đề mẫu A, B, C (D nếu còn thời gian), chữa lỗi | toàn bộ | 40 / đề |

- **Hết tuần 1**: đã học 48/64 LO, phủ 31/40 câu của đề.
- **Hết ngày 9**: đã học đủ 64 LO, phủ 40/40 câu.
- **Tuần 2 còn lại**: thi thử bằng đề mẫu chính thức, ôn lại LO có điểm "Tự tin" bằng 1.

```mermaid
flowchart LR
    W1["Tuần 1: Ch1, Ch2, Ch3, Ch6, Ch4"] --> W2a["Ngày 8–9: Ch5"]
    W2a --> M["Ngày 10–12: đề mẫu A, B, C"]
    M --> D{"≥ 32/40 ở 2 đề liên tiếp?"}
    D -- "Có" --> R["Đăng ký thi"]
    D -- "Chưa" --> V["Ôn LO Tự tin = 1, làm đề D"]
    V --> D
```

## Số LO theo chương và K-level

Đếm từ danh sách learning objective của syllabus v4.0.1; số câu theo Exam Structure Tables v1.21.

| Chương | LO K1 | LO K2 | LO K3 | Tổng LO | Câu trong đề (K1 · K2 · K3) |
|---|---|---|---|---|---|
| 1 | 3 | 11 | 0 | 14 | 8 (2 · 6 · 0) |
| 2 | 2 | 8 | 0 | 10 | 6 (2 · 4 · 0) |
| 3 | 4 | 4 | 0 | 8 | 4 (2 · 2 · 0) |
| 4 | 0 | 9 | 5 | 14 | 11 (0 · 6 · 5) |
| 5 | 4 | 9 | 3 | 16 | 9 (1 · 5 · 3) |
| 6 | 1 | 1 | 0 | 2 | 2 (1 · 1 · 0) |
| **Tổng** | **14** | **42** | **8** | **64** | **40 (8 · 24 · 8)** |

- Ch4 + Ch5 có 30/64 LO nhưng 20/40 câu, và giữ cả 8 câu K3.
- Ch3 có 8 LO mà chỉ 4 câu: học gọn theo từ khóa, không sa đà.

## Cách dùng checklist

1. Học xong một LO thì đổi `[ ]` thành `[x]` ở cột "Đã học".
2. Ghi điểm "Tự tin" từ 1 đến 3 (thang ở đầu [checklist](checklist-64-lo.md)).
3. Cuối mỗi tuần lọc các LO có "Tự tin" = 1 và đưa vào buổi ôn kế tiếp.
4. Trước khi đăng ký thi, mọi LO K3 nên ở mức 3.

## Tài liệu ôn kèm theo

- [Mẹo làm bài và lỗi hay sai](../kinh-nghiem/README.md)
- [Ôn tập nhanh: tóm tắt 1 trang, thẻ ghi nhớ, công thức](../on-tap-nhanh/README.md)
