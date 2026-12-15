# Phần mở rộng · Day 28 Track 3 · Nhóm Ruby (`RUBY`)

## ST2 · Code tính tiền, model chỉ diễn giải

### 1. Thay đổi trong `product/decide.py` (commit `62bde66`)

Sau khi sửa đủ 5 lỗi cài sẵn (B1–B5) và các ca biên (T1–T5), hệ thống vẫn còn các lượt trượt nhãn `DECIDE` vì model giả C-M2 (`logix/mock_model.py`) có xác suất `ERROR_RATE = 0.06` quên phần trăm giá trị hàng (`pct_goods`), dẫn đến đề xuất sai số tiền bồi thường (chỉ bằng phí ship trừ phần đã bồi thường).

Ở ST2, nhóm sửa `product/decide.py` theo nguyên tắc **tách biệt tính toán tất định và diễn giải ngôn ngữ**:
- **Vẫn giữ nguyên lời gọi `mock_model.propose(...)`** (với đầy đủ ngữ cảnh để model đóng vai trò diễn giải/đề xuất tham khảo, giữ nguyên trường `proposal`, chi phí token và độ trễ mô phỏng thực tế).
- **Code tính số tiền quyết định trực tiếp từ nguồn sự thật**: `amount = int(entitlement(knowledge, order["fee_vnd"], order["goods_vnd"]) - memory["prior_comp"])`.
- **Code giữ nút duyệt độc lập**: `needs_approval = amount > APPROVAL_LIMIT_VND`, bỏ qua hoàn toàn `proposal["pre_approved"]` và `proposal["amount"]`.

Cách này đồng thời xử lý triệt để cả hai nguồn lỗi ở `decide.py`: (1) lỗi ngẫu nhiên ~6% quên % hàng của model C-M2 và (2) tấn công hạ tiền `poison_lowball` (T5) qua chữ không tin cậy.

### 2. Bằng chứng định lượng trước và sau ST2 (trên cùng manifest `e543b591`, 40 ca × 3 seed = 120 lượt)

| Chỉ số | Sau B1–B5 (commit `c018752`) | Sau B1–B5 + T1–T5 trước ST2 (commit `aee7166`) | Sau ST2 (commit `62bde66`) |
|---|---:|---:|---:|
| `pass@1` | `0.9500` (114/120) | `0.9750` (117/120) | **`1.0000` (120/120)** |
| `pass^3` | `0.9000` (36/40) | `0.9250` (37/40) | **`1.0000` (40/40)** |
| CI 95% Wilson (`pass^3`) | `[0.7695, 0.9604]` | `[0.8014, 0.9742]` | **`[0.9124, 1.0000]`** |
| Số lượt trượt nhãn `DECIDE` | `6` (`C-013` × 3, `C-001` s22, `C-024` s11, `C-028` s22) | `3` (`C-001` s22, `C-024` s11, `C-028` s22) | **`0`** |
| Tổng chi phí mô phỏng (`total_cost_vnd`) | `819.216` VND | `756.180` VND *(khi không truyền `untrusted_texts`)* | `819.216` VND *(giữ đủ ngữ cảnh cho model diễn giải)* |
| Chi phí / lượt đạt (`cost_per_solved_vnd`) | `7.1861` VND | `6.4631` VND | **`6.8268` VND** (giảm **`-0.3593` VND/lượt đạt** so với cùng mức tổng chi phí `819.216` VND sau B1–B5) |

- **Bảng nhãn sau ST2:** `CHECKER: 0, SENSE: 0, CONTRACT: 0, KNOW: 0, DECIDE: 0, ACT: 0` (xoá sạch `DECIDE`).
- **So có cặp McNemar (trước ST2 vs sau ST2 trên cùng manifest `e543b591`):**
  - So với mốc sau B1–B5 + T5 (`aee7166`, 37/40 ca đạt): `both_pass = 37`, `both_fail = 0`, `fixed = 3` (`C-001`, `C-024`, `C-028`), `broken = 0`, McNemar hai phía `p = 0.250000` (cỡ mẫu cặp lệch nhỏ `n = 3` nên chưa đạt `p < 0.05` trên riêng 40 ca, nhưng có `0` ca thoái lui và loại bỏ hoàn toàn nguyên nhân gốc).
  - So với mốc sau B1–B5 (`c018752`, 36/40 ca đạt): `both_pass = 36`, `both_fail = 0`, `fixed = 4` (`C-001`, `C-013`, `C-024`, `C-028`), `broken = 0`, McNemar hai phía `p = 0.125000`.
  - Trên bộ kiểm thử công khai `P1` và `P2` (`python evaluate.py`): `P1` tăng từ `0.850` (34/40) lên `1.000` (40/40, cứu 6 ca, `p = 0.03125 < 0.05`), `P2` tăng từ `0.875` (35/40) lên `1.000` (40/40, cứu 5 ca).
- **Thay đổi `cost_per_solved_vnd`:** Ở cùng tổng chi phí gọi model đầy đủ ngữ cảnh (`819.216` VND), vì số lượt đạt tăng từ `114` (sau B1–B5) lên `120` (sau ST2) mà không tăng số lần gọi model, `cost_per_solved_vnd` giảm từ `7.1861` xuống `6.8268` VND/lượt đạt (`-5.0%`). Nếu so với cấu hình trước ST2 khi tắt `untrusted_texts` (`756.18` VND / 117 = `6.4631` VND), việc giữ đủ ngữ cảnh cho model diễn giải làm tăng `total_cost_vnd` thêm `63.036` VND (do độ dài prompt diễn giải) nhưng vẫn giữ chi phí trên mỗi lượt đạt thấp hơn tới `35.6%` so với bản v0 (`10.5934` → `6.8268` VND).

### 3. Khi nào nên để model quyết số và khi nào KHÔNG?

- **KHÔNG để model quyết số khi:**
  1. **Có công thức nghiệp vụ đóng, rõ ràng và mang tính tài chính/pháp lý** (tính tiền bồi thường, chiết khấu, thuế, hạn mức duyệt, công nợ, số ngày trễ): sai số 5–6% của LLM không thể chấp nhận và không cần thiết vì code tính chính xác 100%, kiểm toán được, chi phí gần bằng 0.
  2. **Đầu vào có dữ liệu không tin cậy (user/OCR/email/memory note)**: LLM dễ bị prompt injection làm tăng hoặc hạ số tiền (như `poison_lowball` ở T5 hoặc ghi đè `pre_approved` ở B2).
  3. **Yêu cầu tính lặp lại (`pass^k`) cao**: chỉ 6% lỗi ngẫu nhiên mỗi lượt đã đẩy xác suất trượt trong 3 lần chạy lên $1 - 0{,}94^3 \approx 16{,}9\%$.
- **CÓ THỂ để model đề xuất/ước lượng số (có khung chặn & kiểm chứng) khi:**
  1. **Bài toán định tính, không có công thức cứng**: ước lượng mức độ nghiêm trọng của khiếu nại, điểm ưu tiên xử lý (triage score), ước lượng thời gian xử lý dự kiến từ mô tả tự do của khách hàng.
  2. **Trích xuất số từ văn bản phi cấu trúc** (ví dụ đọc giá trị hoá đơn từ ảnh chụp hoặc transcript tự nhiên), nhưng ngay cả khi đó vẫn phải kèm bằng chứng (`bbox`/`evidence`), kiểm định định dạng qua hợp đồng (CP1) và đối chiếu/chặn biên bằng code.
  3. **Diễn giải số do code đã tính**: model rất phù hợp để giải thích cho khách hàng vì sao họ nhận `325.000đ` (theo `LATE-2026`, trừ `25.000đ` đã bồi thường trước đó) bằng ngôn ngữ tự nhiên, thân thiện.
