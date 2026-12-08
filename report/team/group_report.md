# Báo cáo nhóm Day 22 OMS

## Seat map và bộ dữ liệu

Nhóm 2A202603231, L2, ca sáng, gói `class-a-student`. Đã kiểm SHA-256 của 20 JPEG theo [manifest](../../qc/pack_manifest.jsonl); giữ tên d22_wa01.jpg–d22_wa20.jpg và kích thước 960×640. Dữ liệu render SVIRO / DFKI, Renault Zoe hàng sau, CC BY-NC-SA 4.0; xem [ghi công](../../data/licenses/SVIRO.md).

Seat map `zoe_rear_v1`: S3 trái ảnh, S4 giữa, S5 phải ảnh; S1/S2 không quan sát được. Xác định ghế theo vị trí hông. Ghế trẻ trống vẫn có box, không suy dây an toàn đã cài từ ghế trẻ hoặc cờ occluded.

## Before/after và ca khó

[Before](../../exports/before/) giữ nguyên bản hỗ trợ ban đầu. [After](../../exports/after/) là bản nhóm đã tự gán lại, kiểm và chọn làm nhãn cuối trên CVAT. Hai lượt độc lập của Quân và Thành được giữ riêng ở [qc/independent](../../qc/independent/). Nhóm xác nhận mọi người đã tự gán lại độc lập; bản hỗ trợ trước đó được lưu riêng. Metadata hoặc trường source không tự chứng minh điều kiện độc lập.

| Hạng mục | Before | After |
|---|---:|---:|
| Ảnh OMS / box | 20 / 41 | 20 / 41 |
| Person / child_seat / item | 20 / 16 / 5 | 20 / 16 / 5 |
| Ảnh pose / skeleton / điểm | 8 / 8 / 136 | 8 / 8 / 136 |
| ERROR / REVIEW | 0 / 12 | 0 / 12 |

OMS giữ nguyên nhãn quan sát được so với before. Pose có 63 điểm thay đổi vượt dung sai khi đối chiếu before/after; đây là thay đổi tọa độ, không phải 63 lỗi được xác nhận. Không kết luận cải thiện chất lượng chỉ từ số ERROR giữ nguyên.

Đối chiếu bản chính với lượt độc lập, xem [agreement.json](../../qc/agreement.json) và [25 bất đồng](../../qc/disagreements.csv):

- **OMS:** 5 ảnh, 14 cặp box, không có box không ghép được ở IoU ≥ 0,50. Nhãn lớp/seat/occluded khớp 14/14; age/belt/can_review khớp 8/8 person. IoU trung bình **0,996645**. Box S5 w11 khác mép trên 20,5 px, IoU **0,953036**; nhóm chốt bản chính.
- **Pose:** 3 ảnh, 4 skeleton; trạng thái khớp **68/68 điểm**. Trong 64 điểm có tọa độ ở cả hai bản, **40/64** trong dung sai và **24/64** vượt dung sai (13 ở w08, 4 ở w13, 7 ở w20). Dùng max(|dx|,|dy|) ≤ 5 px nếu có trạng thái visible, ≤ 20 px khi cả hai occluded; bỏ tọa độ outside. Nhóm chốt bản chính, giữ nguyên lượt độc lập.
- **Scope:** w05 (trẻ trong ghế sơ sinh, ảnh tối) và w09 (người cúi sát mép ảnh) không có skeleton sau khi nhóm kiểm và xác nhận chưa đủ scope: ít nhất 6/17 điểm visible và một mốc đầu visible/occluded. Giữ box OMS. Tám ảnh trong XML không có nghĩa mọi ảnh đều có skeleton.

Các số trên là đồng thuận giữa hai lượt gán, không phải accuracy/PCK với gold của Coach.

## QC và quyết định bàn giao

[Phiếu QC](../../qc/qc_form.csv) trả lời đủ 8 câu, có bằng chứng và vòng kiểm Quân → Thành → Tính → Quân. [Review log](../../qc/review_log.csv) có **39 mục đã xử lý**: 12 R_PENDING, 2 ca scope và 25 bất đồng. Trạng thái `ignored` nghĩa nhóm đã đối chiếu và chấp nhận có lý do, không có nghĩa bỏ qua không kiểm. Không còn mục open.

Nhóm đã xác nhận giữ 12 R_PENDING ở w03/04/05/08/09/11/12/13/15/17/18/20 do can_review cho trẻ hoặc ca belt/che khuất chưa đủ căn cứ. Belt giữ unknown khi chưa thấy đủ bằng chứng. Không tự tính cờ review thành lỗi. Nhóm đề xuất **Release phần nhãn trong phạm vi đã QC**, để Coach đối chiếu gold và duyệt scope/bằng chứng.

**Hồ sơ nộp hiện Hold:** nhóm thực tế có 3 người, trong khi đề và `verify-submission` yêu cầu 4–5. Cần Coach xác nhận ngoại lệ/hướng nộp hoặc bổ sung thành viên thực tế. Giữ nguyên checker và không thêm thành viên giả. Chưa công bố tỷ lệ lỗi với gold, điểm C2, PCK gold hoặc kết quả Release của grader. Chi tiết [qc_summary.json](../../qc/qc_summary.json).

## Phân công và lệnh chạy lại

Xem [TEAM.md](../../TEAM.md), báo cáo [Quân](2A202603081_PhiMinhQuan.md), [Thành](2A202603231_DinhTuanThanh.md), [Tính](2A202603145_LeVanTrungTinh.md). Thành tích hợp XML chung; mỗi người 2 commit bằng tài khoản mình. Môi trường Python 3.13 riêng; starter đã chạy 33 test thành công. Chạy từ gốc repo sau khi kích hoạt `.venv`:

```text
python -m oms_lab preflight --config config/lab.yaml
python -m oms_lab normalize --input exports/before --manifest work/images.jsonl --out work/before
python -m oms_lab check --input work/before --out reports/before --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab normalize --input exports/after --manifest work/images.jsonl --out work/after
python -m oms_lab check --input work/after --out reports/after --config config/lab.yaml --fail-on-confirmed-errors
python -m oms_lab compare --before reports/before --after reports/after --out reports/compare
python -m oms_lab strip-metadata
python -m oms_lab verify-submission
```

Chuẩn hóa và check before/after đã chạy, 0 ERROR / 12 REVIEW mỗi bản. Bốn XML đã bỏ meta, đúng tên ảnh và kích thước. Lệnh verify-submission còn bị điều kiện 4–5 thành viên; không ghi PASS toàn hồ sơ. Chưa tạo tag `day22-submission` hoặc push bài. Giữ ảnh lớp, prelabel, ZIP, tài khoản và metadata CVAT trên máy.
