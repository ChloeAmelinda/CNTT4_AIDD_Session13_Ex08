# Báo cáo điều tra & khắc phục sự cố — `ex08/app`

## 1. Bảng đối chiếu hai thứ tự tái hiện (thu hẹp chỗ nghi)

| Kịch bản | Các bước thực hiện | Kết quả API / Web | Kết quả `node scripts/find-overlaps.js` | Bằng chứng |
|---|---|---|---|---|
| **Thứ tự 1 (đúng lời kể trong `docs/incident.md`)** | 1. Anh Minh đặt lịch lẻ Phòng Sen ngày `29/03/2027` (`09:00–10:00`) → `201 Created` (`id=4`).<br>2. Chị Hà đặt lịch lặp hằng tuần Phòng Sen từ `22/03/2027` (`09:00–10:00`, 3 tuần: `22/03`, `29/03`, `05/04`). | Server trả **`201 Created`** (`createdCount: 3`, gồm cả `2027-03-29`) và **không hỏi gì** (`partialConflict`). `GET /api/rooms?date=2027-03-29` cho thấy Phòng Sen có tới 2 slot `09:00–10:00`. | **`1 overlapping pair(s)`** (`firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00`). | `evidence/02-repro-order-1-and-overlaps.txt` |
| **Thứ tự 2 (đảo thứ tự trên CSDL sạch)** | 1. Chị Hà đặt lịch lặp hằng tuần Phòng Sen từ `22/03/2027` (`09:00–10:00`, 3 tuần) → `201 Created`.<br>2. Anh Minh đặt lịch lẻ Phòng Sen ngày `29/03/2027` (`09:00–10:00`). | Server chặn ngay với **`409 Conflict`** (`"Phòng đã có người đặt trong giờ này"`), không tạo bản ghi trùng. | **`0 overlapping pair(s)`** | `evidence/03-repro-order-2-reversed.txt` |

**Kết luận thu hẹp chỗ nghi:**
- Nhánh đặt lịch lẻ (`!repeatWeekly` tại `server/index.js:138-145`) kiểm tra trùng đúng.
- Lỗi nằm riêng trong nhánh đặt lịch lặp (`repeatWeekly: true`) khi kiểm tra xung đột từng tuần.

---

## 2. Nguyên nhân gốc & lý do `npm test` ban đầu vẫn xanh

- **Nguyên nhân gốc (`server/index.js:154-160`):**
  ```js
  for (const candidateDate of candidateDates) {
    if (clashStmt.get(roomId, date, endTime, startTime)) {
      conflictDates.push(candidateDate);
    } else {
      availableDates.push(candidateDate);
    }
  }
  ```
  Trong vòng lặp duyệt từng ngày `candidateDate`, câu truy vấn `clashStmt.get(...)` lại truyền nhầm biến `date` (ngày bắt đầu tuần 1, `2027-03-22`) thay vì `candidateDate`.
  - Khi tuần 1 (`22/03`) trống, mọi tuần sau (`29/03`, `05/04`) đều bị đánh giá sai là trống → server bỏ qua kiểm tra trùng và chèn đè lên lịch ngày `29/03`.
  - Ngược lại, nếu tuần 1 bị trùng nhưng các tuần sau trống, server cũng đánh dấu sai toàn bộ các tuần đều trùng và từ chối thay vì hỏi bỏ qua tuần trùng.
- **Lý do `npm test` ban đầu (27/27) vẫn xanh:** Bài test `'handles weekly recurring bookings and validation'` trong `tests/booking.api.test.js` chỉ kiểm tra `weeks: 1` (400) và đặt chuỗi 3 tuần hoàn toàn trống, chưa có test nào tạo lịch chặn ở tuần 2+ hoặc tuần 1 trước khi đặt lịch lặp.

---

## 3. Quy trình 2 commit (Test trượt → Sửa lỗi)

| Commit | Hash | Nội dung | Kết quả `npm test` | Bằng chứng |
|---|---|---|---|---|
| **Commit 1 (Test trượt — TDD Red)** | `6374e8e` | `test: reproduce recurring booking overlap bug` — chỉ thêm 2 test trong `tests/booking.api.test.js` (trùng tuần 2 như lời kể + kiểm tra `skipConflicts: true`, và trùng tuần 1 trong khi tuần 2–3 trống). | **FAIL** (27 pass, **2 fail**: nhận `201` thay vì `409` ở kịch bản trùng tuần 2, thiếu `partialConflict: true` ở kịch bản trùng tuần 1). | `evidence/04-failing-test.txt` |
| **Commit 2 (Sửa lỗi — TDD Green)** | `ceefef0` | `fix: check candidateDate for recurring booking overlaps` — sửa đúng 1 dòng tại `server/index.js:155` đổi `date` thành `candidateDate`. | **PASS** (**29/29 pass**, `vite build` thành công). | `evidence/05-passing-test-and-build.txt`, `evidence/07-git-log-two-commits.txt` |

---

## 4. Kết quả chạy lại `node scripts/find-overlaps.js` & Thông báo gửi lễ tân

- **Kết quả chạy lại `find-overlaps.js` sau khi sửa (`evidence/06-after-fix-find-overlaps-and-retest.txt`):**
  - Trên CSDL có sẵn cặp trùng trước khi sửa, `node scripts/find-overlaps.js` vẫn báo **`1 overlapping pair(s)`** (`firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00`).
  - Thử lại kịch bản đặt trùng tuần 2 trên ngày mới (`19/04/2027` & lặp từ `12/04/2027`) sau khi sửa: server đã trả đúng **`409 Conflict`** với `partialConflict: true`, `conflictDates: ["2027-04-19"]`, `availableDates: ["2027-04-12", "2027-04-26"]` và **không tạo thêm cặp trùng mới**.

### Gửi bộ phận lễ tân

> **Về sự cố trùng lịch Phòng Sen ngày 29/03/2027 (09:00–10:00):**
>
> 1. **Bản sửa có làm mất cặp lịch trùng đã có không?**
>    **Không.** Bản sửa lỗi chỉ ngăn hệ thống tạo thêm lịch lặp bị chồng giờ cho các lượt đặt mới về sau; hệ thống **không tự động xóa hay hủy** bất kỳ lịch nào đã được người dùng đặt trước đó. Vì vậy, cặp lịch trùng hiện có ngày `29/03/2027` khung `09:00–10:00` tại Phòng Sen (`ID 4` của anh Minh và `ID 6` thuộc chuỗi lặp của chị Hà) vẫn còn nguyên trong hệ thống.
> 2. **Cách xử lý đề xuất:**
>    - Lễ tân liên hệ trực tiếp anh Minh và chị Hà để thống nhất một trong hai nhóm đổi phòng (ví dụ chuyển sang Phòng Trúc hoặc Phòng Mai đang trống khung `09:00–10:00` ngày `29/03/2027`) hoặc đổi khung giờ họp.
>    - Sau khi hai nhóm thống nhất, nhóm đổi lịch thực hiện **hủy đúng 1 buổi `29/03/2027`** trên web (nếu là lịch lặp của chị Hà thì chọn **`Chỉ hủy buổi này`** để không ảnh hưởng các tuần khác; trạng thái sẽ chuyển sang `Đã hủy` để giữ lịch sử, không xóa dòng) rồi đặt lại sang phòng/giờ mới. *(Lưu ý vận hành: màn hình `Lịch của tôi` hiện chỉ liệt kê lịch của `Nam` theo thiết kế không đăng nhập; với lịch thuộc người đặt khác như `Minh`/`Hà`, sau khi có sự đồng ý của người đặt, bộ phận kỹ thuật hỗ trợ hủy mềm đúng 1 buổi bằng `PATCH /api/bookings/<id>/cancel` với `{"scope":"single"}`, tuyệt đối không xóa dòng khỏi CSDL.)*
>    - Cuối cùng, kỹ thuật/lễ tân chạy lại `node scripts/find-overlaps.js` để xác nhận toàn hệ thống về `0 overlapping pair(s)` (và rà soát xem còn ngày nào khác từng bị ảnh hưởng tương tự trước thời điểm cập nhật bản sửa hay không).

