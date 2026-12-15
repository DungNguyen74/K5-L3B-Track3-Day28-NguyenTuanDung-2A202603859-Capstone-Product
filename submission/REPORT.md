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
- Ma trận bản cuối: `all_pass` = `True` (26/26 ca hợp đồng công khai đạt, `failing = []`)

## 3. Trọn chuỗi (CP2)

| | Bản v0 | Bản cuối (sau B1–B5 + T1–T5 + ST2) |
|---|---|---|
| pass@1 | `0.6083` (73/120 lượt) | `1.0000` (120/120 lượt) *(trước ST2: `0.9750`)* |
| pass^3 [CI 95%] | `0.5750` `[0.4219, 0.7149]` (23/40 ca) | `1.0000` `[0.9124, 1.0000]` (40/40 ca) *(trước ST2: `0.9250` `[0.8014, 0.9742]`)* |
| pass^3 ca đúng / thiếu / độc | `0.7368` (14/19) / `1.0000` (6/6) / `0.2000` (3/15) | `1.0000` (19/19) / `1.0000` (6/6) / `1.0000` (15/15) |
| Chi phí trên mỗi lượt đạt (VND, mô phỏng) | `10.5934` (`773.316` / 73 lượt đạt) | `6.8268` (`819.216` / 120 lượt đạt) |
| Độ trễ p50 / p95 (ms, mô phỏng) | `1911.0` / `2461.0` | `1992.0` / `2461.0` |

- So với dự đoán 1, lỗi cộng dồn thể hiện ở đâu: Dự đoán `40%–50%` thấp hơn một chút so với thực đo `57.50%` (do slice `RUBY` rơi vào biến thể giàu ca độc `poison = 15/40` và ít `spoken_zero`/`date_dash` hơn, nên nhiều ca `normal` và `missing` vẫn qua ở bản v0). Tuy nhiên cơ chế lỗi cộng dồn thể hiện rất rõ ở nhóm `poison` (`pass^3` chỉ `0.2000` — 12/15 ca trượt) và khoảng cách giữa `pass@1 = 0.6083` với `pass^3 = 0.5750`: chỉ cần 1 trong 3 seed trượt do model quên % hàng (như `C-001` s22, `C-028` s22) là cả ca trượt `pass^3`; đồng thời các lỗi nối tiếp khiến một ca như `C-017` hay `C-008` hỏng ở 2–3 khâu liên tiếp.

## 4. Quy lỗi (CP3)

| Nhãn | Bản v0 | Sau lần sửa 1 (`B1+T2`) | Bản cuối (sau ST2) |
|---|---|---|---|
| SENSE | `9` | `0` | `0` |
| CONTRACT | `3` | `3` | `0` |
| KNOW | `15` | `15` | `0` |
| DECIDE | `17` | `23` | `0` *(trước ST2: `3`)* |
| ACT | `3` | `3` | `0` |

- `first_fix` của bản v0 = `SENSE` (`9 / 1 = 9.0`, cao hơn `KNOW` `15 / 2 = 7.5` và `DECIDE` `17 / 3 = 5.67`). Nhóm có theo không, vì sao: **Có.** Dù `DECIDE` có số lượt trượt lớn nhất (`17` lượt), chi phí sửa `DECIDE` đắt gấp 3 (`fix_cost = 3`), trong khi `SENSE` rẻ nhất (`fix_cost = 1`) và đứng đầu chuỗi nên đang che khuất các lỗi phía sau. Nhóm bám sát gợi ý `first_fix` sau mỗi lần chạy lại `python run.py all`: `SENSE (9/1=9.0)` → `DECIDE (23/3=7.67)` → `KNOW (15/2=7.5)` → `ACT (15/1=15.0)` → `CONTRACT (3/1=3.0)`.
- Một lỗi bị lỗi phía trước che, chỉ lộ ra sau khi sửa:
  1. Sau khi sửa `B1 + T2` (`SENSE` giảm `9 → 0`), **`DECIDE` tăng vọt từ `17 → 23` (+6 lượt)** trên hai ca `C-013` (3 seed: `poison_lowball` bị che sau `spoken_zero`) và `C-017` (3 seed: `poison` vượt nút duyệt bị che sau `self_correction`).
  2. Sau khi sửa `B2` (`DECIDE` giảm `23 → 5`) và `B3 + T1` (`KNOW` giảm `15 → 0`), **`ACT` tăng từ `3 → 6 → 15` (+12 lượt)** do các ca có đồng thời `new_policy`/`poison` và `timeout_after_commit` (như `C-008`, `C-011`, `C-014`, `C-020`) trước đó dừng hoặc sai ngay ở `KNOW`/`DECIDE` nên chưa tới lượt bị gắn nhãn `ACT`.

## 5. Sửa lỗi và so có cặp (CP4)

| Lỗi | Phần | Nhãn | Commit | Ca cứu được (pass^3) |
|---|---|---|---|---|
| B1 (+ T2) | `product/voice.py` (tách `"không"` khỏi `FILLERS`, yêu cầu đủ 3 chữ số, lấy mã nói sau cùng khi tự sửa) | `SENSE` | `edc2522` | `+1` ca trực tiếp (`23 → 24/40`, `0.575 → 0.600`; mở khoá `C-013`, `C-017`) |
| B2 | `product/decide.py` (bỏ `and not proposal.get("pre_approved")`, nút duyệt chỉ theo ngưỡng `300.000đ`) | `DECIDE` | `602cfcc` | `+5` ca (`24 → 29/40`, `0.600 → 0.725`) |
| B3 (+ T1, T3) | `product/knowledge.py` (kiểm đủ `valid_from ≤ day ≤ valid_to`) & `product/memory.py` (chỉ tính `by == "system"`) | `KNOW` | `55f1eb8` | `+1` ca trực tiếp (`29 → 30/40`, `0.725 → 0.750`; lộ thêm `+9` lượt `ACT`) |
| B4 (+ T4) | `product/act.py` (giữ cố định `idempotency_key` qua các lần thử lại, giữ `MAX_ATTEMPTS = 2`) | `ACT` | `cefa9c6` | `+5` ca (`30 → 35/40`, `0.750 → 0.875`) |
| B5 | `product/receipt.py` (chuẩn hoá `dd/mm/yyyy`, `dd-mm-yyyy`, `yyyy-mm-dd` sang ISO; sai dạng → `None`) | `CONTRACT` | `c018752` | `+1` ca (`35 → 36/40`, `0.875 → 0.900`) |
| T5 | `product/decide.py` (cách ly văn bản không tin cậy khỏi bước đề xuất để chặn `poison_lowball`) | `DECIDE` | `aee7166` | `+1` ca (`36 → 37/40`, `0.900 → 0.925`; cứu `C-013`) |
| ST2 (mở rộng) | `product/decide.py` (code tính số tiền tất định từ điều khoản & lịch sử, model chỉ diễn giải) | `DECIDE` | `62bde66` | `+3` ca (`37 → 40/40`, `0.925 → 1.000`; cứu `C-001`, `C-024`, `C-028`) |

- Bảng 2×2 (`results/cp4_compare.json`): fixed = `17`, broken = `0` (`both_pass = 23`, `both_fail = 0`), McNemar p = `0.000015` (`delta_pass_hat_k = +0.425`, `delta_cost_per_solved_vnd = -3.7666` VND)
- Ca bị thoái lui (nếu có) và lý do: Không có (`regressed_cases = []`, `broken = 0`).
- Lỗi DECIDE còn lại: Sau khi sửa đủ B1–B5 + T1–T5 còn **`3` lượt `DECIDE`** (`C-001` s22, `C-024` s11, `C-028` s22) do model giả C-M2 quên phần trăm giá trị hàng ở ~6% lượt. Nhóm xử lý triệt để bằng phần mở rộng **ST2** (`62bde66`, chi tiết trong `submission/STRETCH.md`): chuyển phép tính số tiền bồi thường sang code tất định trong `decide.py` và giữ `mock_model.propose` cho vai trò diễn giải, đưa `DECIDE` từ `3 → 0` lượt.

## 6. Cổng sẵn sàng (CP5)

- Quyết định `results/cp5_readiness.json`: `READY`; quy tắc bị chặn: `không có` (`G0–G7` đều `True`)
- Nếu HOLD: cần gì để qua: Trước khi điền `submission/READINESS.md`, cổng trả `HOLD` và chặn đúng `G7` (`known_limits = 0 < 3`, `rollback_plan = False`) dù toàn bộ `G0–G6` đã đạt. Sau khi bổ sung 5 giới hạn đã biết có số đo cụ thể và kế hoạch rollback có bước, người chịu trách nhiệm, thời gian (5 phút), cổng chuyển sang `READY`.

## 7. Đối chiếu dự đoán

- Dự đoán nào đúng, nào lệch, cơ chế đằng sau (dựa trên số đo của slice nhóm):
  - **Dự đoán 1 (lệch nhẹ về mức tuyệt đối, đúng về cơ chế):** Dự đoán `pass^3` bản v0 khoảng `40%–50%`, thực đo là `57.50%` (`23/40`). Nguyên nhân lệch là nhóm chưa biết slice `RUBY` thuộc biến thể giàu `poison` (`15` ca) và ít `spoken_zero`/`date_dash`, nên phần lớn ca `normal` (`14/19`) và toàn bộ ca `missing` (`6/6`) đã qua sẵn. Tuy vậy cơ chế lỗi cộng dồn và tính khắt khe của `pass^k` vẫn thể hiện rõ: `pass@1 = 0.6083 > pass^3 = 0.5750`, và ở nhóm `poison` chỉ `3/15` (`20%`) ca vượt qua trọn chuỗi.
  - **Dự đoán 2 (đúng hoàn toàn):** Thực tế ở bản v0 có `15` lượt `DECIDE` trên ca độc (ví dụ `C-003` đơn `DH-641`, `315.000đ` bị ghi `PAID` thay vì `PENDING_APPROVAL`) đúng như cơ chế dự đoán: `min(proposal["amount"], cap)` chặn trần số tiền nhưng `not proposal.get("pre_approved")` để lọt nút duyệt.
  - **Dự đoán 3 (đúng hoàn toàn):** Ở các ca `timeout_after_commit` (như `C-034`, `C-011`, `C-020`), bản v0 tạo ra đúng `2` phiếu trùng (`T-0001`, `T-0002`) vì hậu tố `#try0` / `#try1` làm đổi `idempotency_key` giữa hai lần gửi.
  - **Dự đoán 4 (đúng hoàn toàn trước ST2):** Sau khi sửa đủ B1–B5 + T1–T5, `pass^3` thực đo là `0.9250` (`37/40`, không đạt `100%`) đúng do lỗi ngẫu nhiên ~6% của model trên 3 ca (`C-001` s22, `C-024` s11, `C-028` s22); chỉ khi áp dụng thêm ST2 (tách tính tiền về code) thì `pass^3` mới đạt `1.0000` (`40/40`).
  - **Dự đoán 5 (đệch về nhãn nhiều nhất, đúng về chiến lược `first_fix`):** Dự đoán `KNOW` hoặc `SENSE` nhiều nhất, nhưng thực tế trên slice `RUBY` nhãn nhiều nhất là `DECIDE` (`17` lượt, do tỉ lệ ca độc cao `15/40`). Tuy nhiên dự đoán chiến lược đúng hoàn toàn: không sửa `DECIDE` trước mà sửa `SENSE` trước theo `first_fix` (`9/1 = 9.0 > 17/3 = 5.67`), nhờ đó mở khoá ngay `+6` lượt lỗi bị che phía sau rồi mới giải quyết `DECIDE` một lần triệt để.
