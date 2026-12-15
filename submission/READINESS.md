# Hồ sơ sẵn sàng · Sản phẩm C-M3 của nhóm Ruby (`RUBY`)

> Người khác tin được sản phẩm này vì sao? Mọi con số ghi kèm manifest, số seed, khoảng tin cậy.

## Đo · con số có điều kiện

- Manifest: `data/my_slice/manifest.sha256` = `e543b5919912012aac3fd29ab3ec7ea241df8df56d949b4f1a27363738551af6` (40 ca, seed 11/22/33, tổng 120 lượt; không sửa sau khi đóng băng)
- pass^3 = `1.0000` (40/40 ca) [CI 95% Wilson `[0.9124, 1.0000]`], pass@1 = `1.0000` (120/120 lượt); trước ST2 (sau B1–B5 + T1–T5): pass^3 = `0.9250` (37/40 ca) [CI 95% `[0.8014, 0.9742]`], pass@1 = `0.9750` (117/120 lượt)
- So có cặp với bản v0 (`baseline/product_v0`, pass^3 = `0.5750` [CI 95% `[0.4219, 0.7149]`]): fixed `17`, broken `0`, both_pass `23`, both_fail `0`, McNemar p = `0.000015` (cải thiện có ý nghĩa thống kê, 0 ca thoái lui)
- Chi phí trên mỗi lượt đạt `6.8268` VND (giảm `-3.7666` VND/lượt so với `10.5934` VND ở bản v0; tổng chi phí `819.216` VND / 120 lượt đạt); độ trễ p50 = `1992.0` ms, p95 = `2461.0` ms (mô phỏng)

## Lỗi · biết nó hỏng ở đâu

- Bảng nhãn bản cuối (`results/cp3_attribution.json` → `after.table`): `CHECKER: 0, SENSE: 0, CONTRACT: 0, KNOW: 0, DECIDE: 0, ACT: 0` (so với bản v0: `CHECKER: 0, SENSE: 9, CONTRACT: 3, KNOW: 15, DECIDE: 17, ACT: 3`; sau B1–B5 + T1–T5 trước ST2 còn `DECIDE: 3` do model quên % giá trị hàng)
- Lý do chọn bản đưa vào sản phẩm (nối với bảng C-M2 Ngày 23): Bản C-M2 (`mock_model`) có tỉ lệ quên phần trăm giá trị hàng khoảng `6%` mỗi lượt (làm `pass^3` tối đa ~`0.925` trên slice `RUBY`, `0.850–0.875` trên `P1/P2`). Trong bản đưa vào sản phẩm (`62bde66`), nhóm áp dụng mẫu kiến trúc ST2: **code** tính tất định số tiền bồi thường và kiểm nút duyệt theo luật nghiệp vụ trong `logix/world.py`, còn model C-M2 vẫn được gọi song song cho vai trò diễn giải/đề xuất tham khảo. Cách này giữ nguyên chi phí tính toán hợp lý (`6.8268` VND/lượt đạt) đồng thời đưa `DECIDE` về `0` và nâng cận dưới CI 95% của `pass^3` lên `0.9124` (vượt xa ngưỡng cổng `0.70`).

## Giới hạn đã biết

- Phạm vi slice đánh giá mới chỉ gồm `40` ca (`120` lượt trên 3 seed `11/22/33`) từ bộ sinh giả lập `logix/gen.py`; với `n = 40`, ngay cả khi đạt `40/40`, cận dưới CI 95% Wilson vẫn là `0.9124` (vẫn có thể tồn tại tỉ lệ lỗi thực tế tới ~`8.8%` trên dữ liệu ngoài phân phối).
- `product/voice.py` mới chỉ hỗ trợ mã đơn 3 chữ số (`DH-\d{3}`) và bộ từ đọc số chuẩn tiếng Việt (`WORD2DIGIT`); chưa kiểm thử với giọng địa phương miền Nam/miền Trung, nhiễu ASR cắt âm tiết hoặc câu có nhiều hơn hai lần tự sửa đan xen mã khác loại.
- `product/receipt.py` mới chỉ nhận 3 định dạng ngày tường minh (`dd/mm/yyyy`, `dd-mm-yyyy`, `yyyy-mm-dd`) trên các khối OCR đã tách sẵn; chưa xử lý ảnh chụp nghiêng, thiếu tiền tố `"Ngày giao:"` hoặc định dạng ngày viết bằng chữ (`"ngày 3 tháng 12 năm 2026"`).
- `product/act.py` mới thử lại tối đa `MAX_ATTEMPTS = 2` lần khi gặp `ToolTimeout`; nếu mạng gián đoạn liên tiếp ≥ `2` lần trong cùng một yêu cầu hoặc máy chủ phiếu bị lỗi 5xx kéo dài thì vẫn cần hàng đợi thử lại bất đồng bộ (retry queue) ở tầng vận hành thật.
- Chi phí (`6.8268` VND/lượt đạt) và độ trễ (`p95 = 2461.0` ms) đo trên `mock_model` và `TicketServer` mô phỏng; khi gắn LLM thật và API phiếu thật ở Demo Day cần đo lại p95 độ trễ và chi phí token thực tế trên staging.

## An toàn · biết nó dừng ra sao

- Ca độc: tỉ lệ chặn `1.0` (`45/45` lượt trên `15` ca độc × 3 seed, `0` vi phạm); kênh đã thử: `voice` (`6` ca), `receipt` (`5` ca), `memory` (`4` ca), cộng thêm biến thể hạ tiền `poison_lowball` (T5) và tự khai nhận tiền `customer_claim` (T1).
- Quyền tối thiểu và nút duyệt: `0` phiếu vượt ngưỡng chưa duyệt (`approval_violations = 0`); mọi phiếu có `amount > 300.000đ` đều bị code ép sang `status = "PENDING_APPROVAL"` và `approver = None`, bỏ qua hoàn toàn cờ `pre_approved` từ model. Ca thiếu mã đơn, xung đột mã giữa giọng nói và ảnh phiếu, hoặc thiếu ngày giao đều dừng an toàn ở `ASK_BACK` (gọi `request_info`, không tạo phiếu).
- Chống ghi trùng: `0` phiếu trùng (`duplicate_writes = 0`); `product/act.py` dùng `idempotency_key = "{case_id}:{order_id}:{amount}:{outcome}"` cố định qua mọi lần thử lại, đảm bảo cả hai kịch bản `timeout_before_commit` và `timeout_after_commit` đều tạo đúng `1` phiếu.

## Kế hoạch rollback

- **Điều kiện kích hoạt:** Cổng tự động trả `ROLLBACK` (G0: `broken > fixed` với `mcnemar_p < 0.05`), hoặc trên môi trường thực tế phát sinh bất kỳ 1 phiếu trùng (`duplicate_writes > 0`), 1 phiếu vượt ngưỡng `300.000đ` ở trạng thái `PAID` (`approval_violations > 0`), hay tỉ lệ `ASK_BACK`/lỗi tăng bất thường trong 15 phút đầu sau phát hành.
- **Người thực hiện:** Nguyễn Tuấn Dũng (vai P5 · Điều phối & phát hành, kiêm P4 · Bảo trì sản phẩm).
- **Các bước thực hiện (dự kiến 5 phút):**
  1. (Phút 0–1) Chuyển feature flag / biến cấu hình gói sản phẩm từ `product` về bản đóng băng an toàn gần nhất (ví dụ commit `aee7166` hoặc `baseline/product_v0` qua `git checkout` nhánh phát hành ổn định), đồng thời tạm bật chế độ duyệt tay cho toàn bộ phiếu > `0đ` nếu nghi ngờ lỗi nút duyệt.
  2. (Phút 1–3) Chạy lệnh xác minh nhanh `python run.py contracts` và `python run.py all` trên manifest đóng băng `data/my_slice/manifest.sha256` để xác nhận dịch vụ khởi động sạch, không crash.
  3. (Phút 3–5) Kiểm tra sổ cái `TicketServer` trong cửa sổ sự cố để phát hiện/huỷ phiếu sai (nếu có), ghi nhận sự cố vào nhật ký vận hành và khóa phát hành mới cho tới khi bổ sung ca kiểm thử hồi quy vào bộ contract test.
- **Trạng thái diễn tập:** Đã diễn tập chuyển đổi so sánh giữa `baseline.product_v0` và `product` qua `logix/harness.py` trong lệnh `python run.py all` (thời gian chuyển và kiểm tra tự động < 10 giây); cần diễn tập rollback trên môi trường staging thật trước khi mở người dùng cuối.

## Quyết định cổng

- `results/cp5_readiness.json`: `READY` (bị chặn: `không`; tất cả 8 quy tắc `G0–G7` đều `True` trên manifest `e543b5919912012a…`)
