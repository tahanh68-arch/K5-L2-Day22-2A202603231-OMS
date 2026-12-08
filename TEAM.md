# Nhóm Day 22 OMS

## Thông tin nhóm

- Tên nhóm: 2A202603231
- Level và ca: L2, ca sáng (`class-a`)
- Mã gói đề: `class-a-student`, xem `qc/pack_manifest.jsonl`
- URL fork: https://github.com/tahanh68-arch/K5-L2-Day22-2A202603231-OMS
- Nhóm thực tế có 3 người. Đề và checker yêu cầu 4–5 người; cần Coach xác nhận ngoại lệ hoặc bổ sung thành viên trước khi nộp. Giữ nguyên checker của đề.

## Thành viên

| STT | Họ tên | MSSV | Vai trò và phần việc |
|---:|---|---|---|
| 1 | Phí Minh Quân | 2A202603081 | OMS w01–w05; pose w01/w03/w04/w05; gán độc lập OMS w08/w15/w17 và pose w08/w20; kiểm chéo phần Thành; báo cáo seat map và ca khó. |
| 2 | Đinh Tuấn Thành | 2A202603231 | Trưởng nhóm; OMS w06–w10; pose w08/w09; gán độc lập OMS w11/w13 và pose w13; kiểm chéo phần Tính; tích hợp XML, kiểm bài nộp và bàn giao. |
| 3 | Lê Văn Trung Tính | 2A202603145 | Sửa OMS w11–w20; pose w13/w20; kiểm chéo phần Quân; tổng hợp QC và so sánh before/after. |

## Phạm vi và kiểm chéo

`wNN` là `d22_waNN.jpg`. Pose có đúng 8 ảnh: w01/w03/w04/w05/w08/w09/w13/w20. Chỉ S3/S4/S5 quan sát được; xác định ghế theo hông và seat map.

Quân kiểm Thành → Thành kiểm Tính → Tính kiểm Quân. Ghi bằng chứng theo ảnh, đối tượng, thuộc tính hoặc ID điểm. Bất đồng của phần độc lập do người thứ ba phân xử:

| Phạm vi | Gán chính | Gán độc lập | Phân xử |
|---|---|---|---|
| OMS w08; pose w08 | Thành | Quân | Tính |
| OMS w11/w13; pose w13 | Tính | Thành | Quân |
| OMS w15/w17; pose w20 | Tính | Quân | Thành |

Lượt độc lập dùng task trống riêng, không mở XML chính hoặc prelabel trước khi xuất xong lượt của mình. Giữ hai bản trên máy để reviewer đối chiếu. Chỉ ghi xác nhận độc lập sau khi người gán thực hiện và xác nhận; không gọi nhãn tự động hoặc bản sao là lượt gán độc lập của thành viên.

Nhóm xác nhận mọi người đã tự gán lại độc lập. Quân phụ trách OMS w08/w15/w17 và pose w08/w20; Thành phụ trách OMS w11/w13 và pose w13. Bản hỗ trợ trước đó được lưu riêng trên máy. Hai bản độc lập hiện được giữ tại `qc/independent/`; không sửa bản độc lập để làm tăng đồng thuận.

Nhóm đã QC chéo theo vòng trên, chốt bản chính cho 1 khác biệt box và 24 điểm pose vượt dung sai, giữ ngoài scope pose w05/w09 và chấp nhận 12 cờ R_PENDING có căn cứ. Bằng chứng trong `qc/review_log.csv`, `qc/disagreements.csv`, `qc/agreement.json` và báo cáo nhóm. Xác nhận gán độc lập là thông tin do nhóm cung cấp, không được suy ra chỉ từ metadata CVAT.

## Git và báo cáo

- Mỗi thành viên 2 commit dưới tài khoản của mình; Thành đẩy phần nền trước.
- XML cấp task là tệp chung: Thành tích hợp 4 XML bắt buộc để tránh ghi đè đóng góp.
- Mỗi người có báo cáo cá nhân bắt buộc trong `report/team/`.
- Giữ JPEG, ZIP, prelabel, bản xuất còn metadata và thông tin tài khoản trên máy. Chạy `strip-metadata` trước khi stage XML.
- Kết quả gán nhãn và QC theo xác nhận của nhóm và bằng chứng export; không báo accuracy với gold của Coach khi chưa có gold.
