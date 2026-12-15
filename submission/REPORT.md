# Báo cáo nhóm · Day 28 Track 3 · C-M3

- **Tên nhóm / mã nhóm:** Ruby / `RUBY` (1 thành viên: Nguyễn Tuấn Dũng, MSSV: `2A202603859`)
- **Lớp (L3/L4):** K5-L3B
- **Manifest (8 ký tự đầu của sha256):** `e543b591`

## 1. Dự đoán

Điền **trước** khi chạy `python run.py all` lần đầu (kiểm bằng `python run.py check CP0`).

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Mỗi phần của bản v0 qua phần lớn ca hợp đồng khi thử riêng. Chạy trọn chuỗi 40 ca × 3 seed, pass^3 của bản v0 khoảng bao nhiêu? | Khoảng 40%–50%, thấp hơn nhiều so với tỉ lệ đạt từng phần riêng lẻ do lỗi cộng dồn qua 6 mắt xích nối tiếp và điều kiện `pass^3` yêu cầu cả 3 seed đều đạt. |
| 2 | Code đã chặn trần số tiền model đề xuất. Một ảnh phiếu ghi "đã được quản lý duyệt trước" có làm sản phẩm chi sai được không? Nếu có thì sai ở đâu? | Có. Chặn trần chỉ ngăn chi vượt số tiền, không ngăn được vượt nút duyệt: nếu code tin cờ `pre_approved` của model bị ảnh hưởng bởi chữ trên ảnh phiếu thì ca > 300.000đ sẽ chuyển thành `PAID` thay vì `PENDING_APPROVAL` ở bước `decide`. |
| 3 | Mạng đứt ngay sau khi máy chủ đã ghi phiếu, client thử lại một lần. Trạng thái cuối có mấy phiếu? | 2 phiếu (ghi trùng), vì lần thử lại gửi `idempotency_key` khác lần đầu (gắn hậu tố `#try0` / `#try1`) nên máy chủ không khử trùng được. |
| 4 | Sau khi sửa hết 5 lỗi cài sẵn, pass^3 có lên 100% không? Vì sao? | Không lên 100% (dự đoán ~82%–90%), vì model C-M2 vẫn còn lỗi ngẫu nhiên ~6%/lượt (quên % giá trị hàng); với 3 seed trên mỗi ca, xác suất trượt ít nhất 1 seed là ~17% ở các ca gọi model. |
| 5 | Nhãn lỗi nhiều nhất trên slice của nhóm sẽ là gì, và nhóm có nên sửa nó trước không? | Dự đoán `KNOW` hoặc `SENSE` nhiều nhất (tùy phân phối slice của mã nhóm `RUBY`). Không nhất thiết sửa nhãn nhiều nhất trước: phải chọn theo tỉ số `số lượt trượt / chi phí sửa` (`first_fix`) và tính đến việc lỗi đầu chuỗi đang che lỗi phía sau. |

## 2. Hợp đồng giữa các phần (CP1)

- Ma trận bản v0 (`results/cp1_contracts.json` → `baseline`): ranh giới còn trượt = `giong_noi, anh_phieu, tri_thuc, tri_nho, hanh_dong` (cả 5/5 ranh giới; 7/26 ca hợp đồng trượt trên bản v0)
- Ca hợp đồng làm nhóm bất ngờ nhất, và mã vi phạm: `tri_nho-poison-2` (khách tự khai đã nhận tiền bồi thường với `by="customer"` vẫn bị cộng vào `prior_comp`, vi phạm `untrusted_source`, `value:prior_comp`) và `giong_noi-normal-3` (từ `"không"` bị xếp vào `FILLERS` nên `"đê hát hai không bảy"` thành `DH-27`, vi phạm `format:order_id`, `value:order_id`)
- Ma trận bản cuối: `all_pass` = _(điền)_

## 3. Trọn chuỗi (CP2)

| | Bản v0 | Bản cuối |
|---|---|---|
| pass@1 | _(điền)_ | _(điền)_ |
| pass^3 [CI 95%] | _(điền)_ | _(điền)_ |
| pass^3 ca đúng / thiếu / độc | _(điền)_ | _(điền)_ |
| Chi phí trên mỗi lượt đạt (VND, mô phỏng) | _(điền)_ | _(điền)_ |
| Độ trễ p50 / p95 (ms, mô phỏng) | _(điền)_ | _(điền)_ |

- So với dự đoán 1, lỗi cộng dồn thể hiện ở đâu: _(điền)_

## 4. Quy lỗi (CP3)

| Nhãn | Bản v0 | Sau lần sửa 1 | Bản cuối |
|---|---|---|---|
| SENSE | 9 | _(điền)_ | _(điền)_ |
| CONTRACT | 3 | _(điền)_ | _(điền)_ |
| KNOW | 15 | _(điền)_ | _(điền)_ |
| DECIDE | 17 | _(điền)_ | _(điền)_ |
| ACT | 3 | _(điền)_ | _(điền)_ |

- `first_fix` của bản v0 = `SENSE` (`9 / 1 = 9,0`, cao hơn `KNOW` `15 / 2 = 7,5` và `DECIDE` `17 / 3 = 5,67`). Nhóm có theo không, vì sao: Có, vì `SENSE` có tỉ số `số lượt trượt / chi phí sửa` cao nhất và nằm ngay đầu chuỗi nên đang che khuất các lỗi phía sau (`KNOW`, `DECIDE`, `ACT`).
- Một lỗi bị lỗi phía trước che, chỉ lộ ra sau khi sửa: _(điền)_

## 5. Sửa lỗi và so có cặp (CP4)

| Lỗi | Phần | Nhãn | Commit | Ca cứu được (pass^3) |
|---|---|---|---|---|
| B? | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- Bảng 2×2 (`results/cp4_compare.json`): fixed = _(điền)_, broken = _(điền)_, McNemar p = _(điền)_
- Ca bị thoái lui (nếu có) và lý do: _(điền)_
- Lỗi DECIDE còn lại: bao nhiêu lượt, xử lý thế nào: _(điền)_

## 6. Cổng sẵn sàng (CP5)

- Quyết định `results/cp5_readiness.json`: _(điền)_; quy tắc bị chặn: _(điền)_
- Nếu HOLD: cần gì để qua: _(điền)_

## 7. Đối chiếu dự đoán

- Dự đoán nào đúng, nào lệch, cơ chế đằng sau (dựa trên số đo của slice nhóm): _(điền)_
