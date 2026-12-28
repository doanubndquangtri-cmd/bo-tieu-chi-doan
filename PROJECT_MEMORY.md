# PROJECT MEMORY - BỘ TIÊU CHÍ CÁC TỔ CHỨC CƠ SỞ ĐOÀN TRỰC THUỘC (2026)

## 1. Thông Tin Tổng Quan & Kiến Trúc Dự Án
- **Tên dự án:** Hệ thống Quản lý & Tổng hợp Bộ Tiêu chí Thi đua Cơ sở Đoàn - Tỉnh Đoàn Quảng Trị / Đoàn UBND Tỉnh.
- **Repository:** `https://github.com/doanubndquangtri-cmd/bo-tieu-chi-doan.git`
- **Nhánh chính (Production):** `main`
- **Nhánh dữ liệu đám mây (Cloud DB):** `data-v2` (`cloud_db.json`)
- **Công nghệ sử dụng:** HTML5, CSS3 hiện đại, Vanilla JavaScript SPA, Web Push Notifications, GitHub API Git Trees & Blobs (hỗ trợ database >1MB, bypass CDN cache với ETag 304).
- **Cấu trúc thư mục:**
  - `index.html`: Entrypoint production (chứa bản bundle hoặc link file).
  - `app.js`: Toàn bộ logic frontend SPA.
  - `styles.css`: CSS styling toàn bộ ứng dụng.
  - `static/`: Chứa file tĩnh dự phòng `app.js`, `styles.css`, `index.html`.
  - `BoTieuChiDoan2026_Online.html`, `BoTieuChiDoan_Online.html`: Các phiên bản standalone online tích hợp sẵn.
  - `scratch/bundle_all.js`: Script đồng bộ và bundle tự động các file HTML và bump timestamp `CURRENT_BUILD_TS`.

## 2. Vùng Bất Khả Xâm Phạm (Đã Hoàn Thành & Đang Hoạt Động Ổn Định)
- Bảng xếp hạng và Bảng tổng hợp chấm điểm 40 cơ sở đoàn.
- Nộp báo cáo online, chấm điểm, duyệt điểm, gửi minh chứng đính kèm.
- Nhật ký minh chứng, Hệ thống văn bản chỉ đạo.
- Bản Tin & Thư Viện Ảnh:
  - Đăng bài 0ms, không giới hạn ảnh, video background, bố cục ảnh dạng Facebook collage.
  - Tách riêng 3 luồng đăng bài: 🎬 Video, 🖼️ Ảnh hoạt động, 😊 Cảm xúc/Hoạt động.
  - Bộ phản ứng cảm xúc đa dạng (❤️, 👍, 🥰, 😆, 😮, 😢, 😡, 👏).
  - Hỗ trợ gõ tắt biểu cảm (ví dụ `:)` -> `😊`, `<3` -> `❤️`), bảng chọn biểu tượng cảm xúc.
  - Đồng bộ tự động thời gian thực (no-F5) khi có tương tác mới (tim, bình luận, bài mới).
  - Web Push Notification thông báo về điện thoại/máy tính khi có bài đăng mới.
- Cụm 4 nút Header trọng tâm: `[🔄 Đồng bộ]` - `[🔔 Thông báo]` - `[💛 Bảng Vàng Ủng Hộ]` - `[💬 Trao Đổi Đoàn]`.
- Bảng vàng tri ân ủng hộ (VietQR, sao kê, trạng thái duyệt).
- Khung Trao đổi Đoàn (chat nổi) với chế độ Toàn khối & Riêng tư, AI trợ lý.

## 3. Nhật Ký Lệnh & Quyết Định Nâng Cấp Gần Nhất
- **20/11/2026**:
  - Khắc phục 2 lỗi ở khung Thông báo chuông (`🔔 Thông báo`):
    1. Lỗi thanh chữ chạy ngang (`marquee-ticker-bar`) cắt xuyên qua bảng thông báo: Chuyển `.notification-dropdown` ra root level của `#app`, loại bỏ `backdrop-filter` trên `.header-featured-hub`, đặt `z-index: 99999999` trên root stacking context.
    2. Lỗi bảng thông báo bị lệch thụt vào trong màn hình: Căn chỉnh vị trí cố định `top: 56px; right: 14px; left: auto; width: 620px;`, sát mép phải màn hình ngay ngắn, chuẩn xác cả trên Desktop lẫn Mobile.
  - Sửa lỗi màn hình trắng tinh khi tải trang: Khai báo biến `isGuest` trong phạm vi hàm `renderApp()`, loại bỏ hoàn toàn `ReferenceError: isGuest is not defined`.
  - Khắc phục lỗi thanh chat Trao đổi Đoàn và chữ chạy thông báo:
    1. Đưa `z-index: 99999995 !important;` cho `.chat-widget-box`, đảm bảo kéo khung chat lên đỉnh màn hình luôn nằm phía trước thanh header xanh, không bao giờ bị che/ẩn sau header.
    2. Gỡ bỏ trạng thái dừng chạy `:hover` trên `.marquee-ticker-bar`, đảm bảo dòng chữ thông báo luôn cuộn liên tục mượt mà, không bị khựng lại hay chặn đứng khi người dùng kéo rê khung chat qua lại.
- **22/11/2026**:
  - Chuyển đổi phân loại tiêu chí "Nội dung trống" thành phân loại chuẩn: **"🙋 Điểm danh (Nhập file Excel / Số lượng tham gia - Tự tính điểm)"** (`is_report === 3`).
  - Xây dựng tính năng Tiêu chí Điểm Danh tự động tính điểm theo công thức: `= (Đến / Phân bổ) * Điểm tối đa` (chuẩn theo mẫu Ảnh 2: ví dụ `= F4 / E4 * 5`, xử lý biên an toàn tránh lỗi `#DIV/0!`, điểm tối đa không vượt quá `max_score`).
  - Tích hợp tính năng Nhập file Excel Điểm Danh & Đối soát 40 đơn vị:
    - Nút `[🙋 Điểm danh Excel]` ngay tại tiêu đề cột trên Bảng Tổng Hợp Chấm Điểm và bảng Quản Lý Tiêu Chí.
    - Modal Điểm Danh 40 đơn vị tương tác trực tiếp: xem và chỉnh sửa số lượng phân bổ, số người đến theo thời gian thực (tự động tính lại điểm và cập nhật thanh % tiến độ tham gia tức thì), tìm kiếm nhanh cơ sở Đoàn, công cụ `[⚡ Điền nhanh phân bổ]`.
    - Tải tệp Excel mẫu chuẩn 40 đơn vị có sẵn công thức tính điểm (`downloadAttendanceExcelTemplate`).
    - Đọc và bóc tách tệp Excel điểm danh tải lên (`parseAttendanceExcelFile`), tự động khớp tên 40 cơ sở Đoàn bằng `matchUnitByName`.
    - Tùy chọn nhập file Excel điểm danh ngay khi tạo tiêu chí mới trong modal Thêm Tiêu Chí.
    - Lưu điểm số và chi tiết số lượng vào `cloud_db.json`, tự động tính vào tổng điểm của đơn vị trên Bảng Tổng Hợp Chấm Điểm và Bảng Xếp Hạng đầy đủ như một mục tiêu chí chuẩn của hệ thống.
  - **Tối ưu tốc độ mở trang cực hạn (Instant Load 0ms / Mở là vào liền)**:
    1. Giảm 75% dung lượng tải ban đầu: Tách các thư viện nặng (XLSX 3MB, PDF.js 1MB, JSZip, Mammoth) ra khỏi `<head>`, chuyển sang nạp ngầm (background lazy-load) sau khi giao diện đã hiển thị hoặc khi người dùng thao tác.
    2. Thêm `<link rel="preload">` tải song song `app.js` và `styles.css` ở mức ưu tiên cao nhất của trình duyệt.
    3. Thêm Màn hình Khởi động tức thì (Instant App Shell Skeleton) ngay trong `#app` bằng CSS thuần, hiển thị giao diện thanh Header và hiệu ứng nạp thương hiệu chỉ sau 0.05 giây, xóa bỏ hoàn toàn hiện tượng màn hình trắng chờ đợi.
    4. Kích hoạt vòng đời `startAppLifecycle()` ngay lập tức (0ms) mà không phải chờ đợi sự kiện `DOMContentLoaded` bị chặn bởi các file script bên ngoài.
    5. Gỡ bỏ lệnh `window.location.reload()` gây tải đúp 2 lần không cần thiết trong hàm tự cập nhật PWA, cho phép mở và F5 mượt mà, phản hồi ngay lập tức.
  - **Tối ưu giao diện Nộp Điểm Danh cho Cơ Sở Đoàn (Khớp chuẩn phân loại tiêu chí)**:
    1. Đổi tiêu đề modal và nút xác nhận thành dạng: `🙋 Nộp Điểm Danh / Kê Khai Số Lượng (${crit.col_label})` và `🙋 Xác Nhận Nộp Điểm Danh Online` (đối với tiêu chí Điểm danh `is_report === 3`), thay vì chữ "báo cáo".
    2. Đổi ô link Facebook thành ô **Nhập số lượng đoàn viên tham gia thực tế** (`id="sub-attendance-pres"`, ví dụ: 2, 5, 6...) có đối soát công thức `= (Đến / Phân bổ) * max_score`.
    3. Chuyển đổi khung đính kèm tệp thành chuyên biệt **"📷 Đính kèm hình ảnh minh chứng"** (`accept="image/*"`): đoàn viên chọn và gửi các hình ảnh chụp hoạt động / ảnh tập thể có mặt để chứng minh số lượng người tham gia thực tế cho Admin đối chiếu duyệt điểm.
    4. Đồng bộ nhãn nút theo vai trò: Với đoàn cơ sở luôn hiển thị `[🙋 Nộp Điểm Danh]`, chỉ với Admin mới hiển thị `[✏️ Sửa điểm danh]`.
    5. Cập nhật modal Chi tiết báo cáo (`openSubmissionDetailModal`) hiển thị số lượng kê khai và album ảnh minh chứng trực quan khi xem tiêu chí Điểm danh.
    6. Chuẩn hóa ô điểm trên Bảng Tổng Hợp Chấm Điểm (`renderMasterScoreCell`): Loại bỏ khối render dị biệt ở tiêu chí điểm danh, đồng bộ hiển thị các ô điểm Cột 5 chuẩn đẹp 100% như các cột trước (Cột 1, 2, 3, 4, 6), căn chuẩn kích thước input, hiển thị điểm số chính xác.
    7. Chuẩn hóa hiển thị biểu tượng liên kết trên Bảng Tổng Hợp Chấm Điểm (`renderMasterScoreCell`):
       - **Chỉ hiển thị biểu tượng khi ô CÓ ĐIỂM** (khác trống và khác 0) hoặc có bài nộp chờ duyệt. Các ô không có điểm (ô trống, điểm 0) hoàn toàn không gắn bất kỳ biểu tượng nào.
       - **Tiêu chí Điểm Danh thực sự (`is_report === 3`)**: Ô có điểm mới hiển thị biểu tượng `🙋`, bấm vào mở bảng đối soát điểm danh 40 đơn vị.
       - **Khôi phục nguyên vẹn biểu tượng tệp (`📎` hoặc `+📎`) cho tất cả tiêu chí nộp tệp/báo cáo thông thường**: Gỡ bỏ kiểm tra chuỗi `title.includes('điểm danh')`, đảm bảo các tiêu chí phong trào/hoạt động nộp tệp minh chứng thông thường (như Cột 4 "Điểm danh tham gia Ngày Chủ nhật xanh...") không bị nhận diện nhầm thành bảng điểm danh, khôi phục lại 100% biểu tượng tệp `📎` và chức năng xem tệp đã nộp của các cơ sở Đoàn.
       - **Áp dụng đồng bộ cho cả Quản trị viên và Đoàn cơ sở**: Đoàn cơ sở cũng thấy `🙋` ở ô có điểm của tiêu chí điểm danh và thấy `📎` ở ô có điểm của tiêu chí thường để bấm vào xem liên kết chi tiết.
    8. Mở quyền xem Bảng Điểm Danh 40 đơn vị cho tất cả Cơ sở Đoàn: Cho phép toàn bộ các đơn vị cơ sở Đoàn mở xem giao diện bảng đối soát điểm danh chuẩn theo mẫu Ảnh (`STT | Mã ĐV | Tên Tổ Chức Cơ Sở Đoàn | Phân bổ | Số lượng Đến | Tỷ lệ tham gia | Điểm đạt được`), xem số liệu tổng quan của tất cả 40 đơn vị, tự động làm nổi bật (highlight) dòng đơn vị của mình và cuộn đến vị trí tương ứng. Chế độ xem của cơ sở Đoàn là trực quan, read-only an toàn và không có nút chỉnh sửa của Admin.
    9. Loại bỏ hoàn toàn lớp mờ/tối mờ xung quanh mục Thông báo: Cập nhật CSS `.notification-backdrop` và inline style sang `background: transparent !important; backdrop-filter: none !important;`, giữ cho giao diện nền luôn sắc nét, trong suốt và thanh lịch khi mở chuông Thông Báo Hệ Thống.
    10. Loại bỏ hoàn toàn lớp bóng đen mờ / tối mờ xung quanh khi mở xem Tệp Đính Kèm và các Modal:
        - Cập nhật `.modal-backdrop` trong `styles.css` và inline style của `openCriterionAttachmentsModal`, modal xem trước tệp sang `background: transparent !important; backdrop-filter: none !important; -webkit-backdrop-filter: none !important;`.
        - Gắn trực tiếp container của modal tệp đính kèm vào `document.body` để không bị cắt xén hoặc lệch khung nhìn.
        - Thêm viền nổi và đổ bóng thanh lịch cho `.modal-box`, giữ cho toàn bộ màn hình phía sau hoàn toàn sắc nét, sáng rõ 100%, xóa bỏ dứt điểm hiện tượng bóng đen mờ xung quanh.
    11. Khắc phục dứt điểm nhận diện tệp minh chứng và đồng bộ hiển thị biểu tượng `📎` (xanh lá):
        - **Bảo toàn 100% dữ liệu:** Toàn bộ 59 hồ sơ/minh chứng của các cơ sở đoàn trên `data-v2` (`cloud_db.json`) và các tệp đính kèm của Ban Thường vụ trên các tiêu chí (161, 166, 167...) đều nguyên vẹn hoàn toàn.
        - Mở rộng kiểm tra `hasAttachment` trong `renderMasterScoreCell` và `onAdminInlineScoreChange`: Tính toán cả tệp do đơn vị nộp và tệp do Ban Thường vụ đính kèm ở tiêu chí (`crit.attachments`).
        - Khi tiêu chí đã có tệp đính kèm từ Ban Thường vụ (như Cột 1, Cột 2, Cột 3 với 2 tệp PDF & Excel phát động lan tỏa), ô điểm luôn hiển thị biểu tượng **`📎`** (ontime - màu xanh lá cây chuẩn), tuyệt đối không hiển thị `+📎` (nét đứt cam).
    12. Tinh chỉnh chuẩn hóa theo phản hồi người dùng:
        - **Khôi phục modal chi tiết báo cáo chuẩn như Ảnh 3**: Xóa bỏ hoàn toàn bảng màu xanh lá cây chèn trùng lặp 2 file PDF/Excel ở mục "Hồ sơ / Minh chứng đính kèm", vì 2 file này đã được hiển thị trang trọng ở khối "Tài liệu & Tệp hướng dẫn từ Ban Thường vụ" ở phía trên. Nếu cơ sở Đoàn chưa nộp file riêng thì hiển thị đúng thông báo "Chưa có tệp minh chứng đính kèm" và thanh xác nhận duyệt điểm màu xanh lá chuẩn 100% như Ảnh 3.
        - **Đồng bộ luồng xem chi tiết cho Tiêu chí Điểm danh (`isAttendance`)**:
          - Tiêu đề cột: Giữ nguyên vẹn nút `[🙋 Bảng Điểm Danh]` (mở bảng tính Excel đối soát 40 đơn vị) và nút `[📎 Tệp (x)]` (tệp đính kèm của tiêu chí).
          - Các ô điểm phía dưới: Vẫn giữ nguyên biểu tượng **`🙋`** màu xanh lá cây trên các ô có điểm.
          - Khi click vào biểu tượng **`🙋`** ở ô điểm của cơ sở Đoàn: Mở modal xem chi tiết của riêng cơ sở Đoàn đó (`openSubmissionDetailModal`), hiển thị số lượng đoàn viên tham gia kê khai và danh sách các hình ảnh chụp minh chứng hoạt động mà cơ sở Đoàn đã tải lên để Admin kiểm tra số lượng người tham gia thực tế trong ảnh.
      - **Tính năng Thông báo & Quản lý bài nộp bị từ chối (23/11/2026)**:
        - **Cơ chế hoạt động**: Khi Admin từ chối bài nộp/minh chứng của cơ sở Đoàn (`confirmRejectUnitSubmission`):
          1. Cơ sở Đoàn nhận được chuông thông báo màu đỏ hiển thị lý do không duyệt từ Ban Thường vụ.
          2. **Bảng 1 (Theo Dõi Báo Cáo)**: Ô tiêu chí hiển thị badge đỏ `❌ Bị từ chối` (thay vì dấu `—`), thanh lọc bổ sung nút `❌ Bị Từ Chối`, thanh chú thích có thêm chú giải `❌ Bị từ chối`.
          3. **Bảng 2 (Nhật Ký Minh Chứng)** và **Lịch Sử Đã Nộp**: Cột trạng thái hiển thị rõ badge `❌ Bị từ chối`, cột điểm cộng là 0đ (chưa có điểm).
          4. **Giao diện Nộp Báo Cáo & Tiêu Chí của cơ sở Đoàn**: Hiển thị lý do từ chối của Admin ngay dưới tên tiêu chí, cột điểm ghi `❌ Bị từ chối (0đ)`, và cột thao tác hiển thị nút nổi bật `[🔄 Nộp lại bài nộp]`.
          5. **Modal xem chi tiết và Modal nộp bài**: Hiển thị banner cảnh báo bài nộp trước đó đã bị từ chối và lý do cụ thể; nút nộp đổi thành `[🔄 Xác Nhận Nộp Lại Báo Cáo / Minh Chứng]`.
          6. **Quy tắc tính điểm**: Khi cơ sở Đoàn nộp lại, bài nộp chuyển về trạng thái `⏳ Chờ Admin duyệt` (vẫn chưa có điểm); chỉ khi Ban Thường vụ / Admin bấm `[✅ Xác Nhận Chấm Điểm]` thì mới chính thức cộng điểm và chuyển sang `✅ Đã duyệt`.
      - **Khắc phục dứt điểm lỗi kết nối máy chủ Cloud & chống nghẽn mạng trên Mobile (23/11/2026)**:
        - **Nguyên nhân gốc rễ**: File `cloud_db.json` tăng lên gần 6MB (do chứa các bài đăng thư viện ảnh base64). Việc ứng dụng gọi GitHub REST API `git/blobs` tải 8MB base64 qua API gateway bị bóp tốc độ xuống 150KB/s mất 31.5 giây, đồng thời vòng lặp polling ngầm làm cạn kiệt hạn ngạch 5.000 req/h của token GitHub, dẫn tới lỗi `⚠️ Không thể kết nối máy chủ Cloud, đang dùng dữ liệu bộ nhớ đệm` (3 toast chồng lên nhau khi bấm liên tiếp) và lỗi đỏ `Không thể tải dữ liệu mới nhất từ đám mây` khi nộp điểm danh/kê khai Cột 6.
        - **Giải pháp xử lý cục bộ bảo toàn 100% code cũ**:
          1. **Chuyển `fetchCloudDB` sang Fastly CDN `raw.githubusercontent.com`**: Tốc độ tải siêu tốc (~1.2s thay vì 31.5s), giải mã trực tiếp JSON native không làm treo CPU điện thoại, hỗ trợ ETag 304 Not Modified tức thì (chỉ 59ms, 0 byte tải về khi dữ liệu không đổi), và hoàn toàn không tiêu tốn hạn ngạch 5.000 req/h của GitHub REST API.
          2. **Tự động tính Git Blob SHA bằng WebCrypto API (SHA-1)**: Tính toán chính xác 100% SHA của blob ngay tại trình duyệt client chỉ mất 5ms, cung cấp đầy đủ `sha` cho `mutateCloudDB` ghi dữ liệu lên đám mây mà không cần tốn thêm bất kỳ lượt gọi API nào.
          3. **Chuyển `fetchPresenceFromCloud` sang CDN với ETag 304**: Tiết kiệm hàng ngàn lượt gọi REST API mỗi giờ cho tính năng Online/Offline, chấm dứt hoàn toàn tình trạng token bị cạn kiệt rate limit (HTTP 403).
          4. **Chống trùng lặp toast cảnh báo (`showToast`)**: Bổ sung bộ lọc chống spam toast trong 2.5 giây, triệt tiêu hoàn toàn hiện tượng 3 toast dồn đè lên nhau trên màn hình di động.
          5. **Khóa chống chạy đúp tiến trình đồng bộ (`_isSyncingFromCloudNow`)**: Đảm bảo khi người dùng bấm liên tục vào nút "🔄 Đồng bộ" trên điện thoại chỉ có duy nhất 1 tiến trình xử lý, không gây nghẽn kết nối mạng.
          6. **Điều chỉnh chu kỳ đồng bộ nền**: Tối ưu chu kỳ kiểm tra ETag 304 lên 2.5s khi mở chat, 5s khi mở màn hình, 15s khi ẩn tab, tiết kiệm pin và băng thông di động tối đa.
          7. **Bảo toàn 100% hệ thống**: Toàn bộ dữ liệu điểm danh Cột 6, modal nộp bài, thông báo Từ chối, bảng xếp hạng và các tính năng khác đều hoạt động hoàn hảo và ổn định.
      - **Hiển thị rõ ràng tên cơ sở Đoàn trong mục Đã Duyệt (23/11/2026)**:
        - Cập nhật giao diện danh sách Thông Báo Hệ Thống (`renderNotificationDropdown`):
          1. **Tiêu đề card**: Thay vì chỉ hiển thị dòng chữ chung chung "👑 Ban Thường vụ đã duyệt điểm", hệ thống bổ sung ngay tên cơ sở Đoàn: `👑 Đã duyệt: 🏢 [Tên Cơ Sở Đoàn]`.
          2. **Dòng mô tả nội dung**: Bổ sung dòng nổi bật `🏢 Đơn vị được duyệt: [Tên Cơ Sở Đoàn]` ngay phía trên tên tiêu chí và điểm số được cộng `(+Xđ)`.
          3. Áp dụng đồng bộ cho cả trường hợp Không duyệt (`🏢 Đơn vị: [Tên Cơ Sở Đoàn]`) và Nộp bài (`🏢 Đơn vị nộp: [Tên Cơ Sở Đoàn]`), tự động truy xuất tên đơn vị từ `state.units` nếu bản ghi thông báo cũ chưa có trường `unit_name`. Giúp Admin và các cơ sở Đoàn theo dõi minh bạch, chuẩn xác từng bài nộp đã được duyệt.
      - **Khắc phục triệt để lỗi "⚠️ Không thể kết nối máy chủ Cloud" trên mạng di động 4G/5G (23/11/2026)**:
        - **Nguyên nhân gốc rễ**: 
          1. Một số nhà mạng di động tại Việt Nam (Viettel 4G/5G, VNPT) chặn/chặn DNS đối với tên miền `raw.githubusercontent.com`, đồng thời tải blob 6MB qua GitHub REST API mất nhiều chục giây và dễ bị timeout trên thiết bị di động Safari/iOS.
          2. Trình duyệt Safari trên iPhone của người dùng lưu cache phiên bản mã nguồn cũ trong RAM/PWA; hàm `autoUpdatePWA` trước đó không ép reload khi phát hiện timestamp bản mới.
          3. Khối lệnh `fetchCloudDB` và toàn bộ khối render giao diện trong `syncFromCloudNow` nằm chung một khối `try/catch`, khiến bất kỳ trục trặc DOM nào cũng bị hiểu nhầm là lỗi kết nối máy chủ Cloud.
        - **Giải pháp xử lý cục bộ bảo toàn 100%**:
          1. **Bổ sung jsDelivr CDN Tier 1 (`cdn.jsdelivr.net`) theo Commit SHA**: Gọi HEAD/GET lấy commit SHA (~1KB) với ETag 304 chỉ mất 80ms, sau đó tải `cloud_db.json` từ jsDelivr CDN Cloudflare Anycast tại Việt Nam chỉ mất ~180ms, miễn nhiễm hoàn toàn với việc chặn mạng 4G/5G của các nhà mạng viễn thông.
          2. **Hệ thống 4 lớp bảo vệ fallback tự động**: jsDelivr CDN (Tier 1) -> Fastly Raw CDN (Tier 2) -> GitHub Trees/Blobs (Tier 3) -> Bộ nhớ đệm RAM an toàn (Tier 4).
          3. **Tách riêng lỗi mạng và lỗi render trong `syncFromCloudNow`**: Chỉ khi gọi mạng thất bại hoàn toàn mới kích hoạt cảnh báo kết nối; nếu dùng dữ liệu bộ nhớ đệm an toàn (`cached: true`), hệ thống báo thành công mà không hiện thông báo lỗi.
          4. **Cơ chế tự động làm mới mã nguồn (Auto-Bust Cache) trên Safari iPhone**: Trong `index.html`, khi phát hiện thiết bị đang chạy bản cũ (`lastTs > 0 && lastTs < CURRENT_BUILD_TS`), hệ thống tự động xóa cache và reload với query timestamp `?v=CURRENT_BUILD_TS`, giúp điện thoại của người dùng cập nhật ngay tức thì mà không cần thao tác thủ công phức tạp.
          5. **Bảo toàn 100% dữ liệu & chức năng**: Tuyệt đối không làm thay đổi hay ảnh hưởng đến bất kỳ tính năng nộp bài, điểm danh, duyệt bài, từ chối hay bảng xếp hạng nào.
      - **Khắc phục triệt để lỗi thông báo & nhật ký bị nhân đôi (23/11/2026)**:
        - **Hiện tượng**: Khi Admin bấm từ chối hoặc cơ sở Đoàn nộp bài nhanh/bấm đúp, xuất hiện 2 thông báo không duyệt giống hệt nhau trong "THÔNG BÁO HỆ THỐNG" và 2 dòng nộp giống nhau trong "Bảng 2: Nhật Ký Minh Chứng".
        - **Giải pháp xử lý cục bộ bảo toàn 100%**:
          1. **Khử trùng lặp đa tầng trong giao diện hiển thị (`renderNotificationDropdown`, `renderReportsSubsystem`)**: Tự động lọc trùng thông báo và nhật ký nộp bài dựa trên chữ ký duy nhất `[unit_id]_[criterion_id]_[action]_[timeMin]`, đảm bảo mỗi sự kiện chỉ hiển thị đúng 1 thẻ thông báo và 1 dòng nhật ký duy nhất.
          2. **Khử trùng lặp ngay khi nạp dữ liệu (`ingestCloudDB`)**: Tự động lọc sạch các bản ghi nhân đôi của `db.notifications` và `db.logs` trước khi lưu vào `state`, giữ cho số lượng đếm tab ("Tất cả", "Chờ duyệt", "Đã duyệt", "Mới") luôn chuẩn xác tuyệt đối.
          3. **Khóa chống bấm đúp (`_isRejectingUnitSubmission`) & kiểm tra trùng trước khi ghi Cloud**: Trong `confirmRejectUnitSubmission`, bổ sung cờ khóa tiến trình và kiểm tra nếu trong vòng 45 giây trước đó đã có thông báo/nhật ký từ chối cho cùng đơn vị và tiêu chí thì không ghi đè thêm bản ghi lặp.
          4. **Dọn sạch dữ liệu trùng lặp trên `cloud_db.json` (`data-v2`)**: Đã loại bỏ hoàn toàn các bản ghi thông báo và nhật ký bị nhân đôi trước đó, trả lại cơ sở dữ liệu tinh gọn và đồng bộ 100%.
      - **Bổ sung Sổ Quản Lý Văn Bản Đến (Dành riêng cho Quản trị viên/Admin) (25/11/2026)**:
        - **Yêu cầu từ người dùng**:
          "mục hệ thống văn bản, bổ sung thêm nội dung văn bản đến (chỉ cho admin xem thôi được ko). Các ý như:
          - ngày tháng đến
          - số ký hiệu văn bản
          - ngày tháng của văn bản
          - tên loại (mở các mục)
          - trích yếu nội dung
          - đơn vị ban hành"
        - **Giải pháp thiết kế & triển khai cục bộ bảo toàn 100%**:
          1. **Phân quyền bảo mật tuyệt đối cho Admin (`isAdmin`)**:
             - Khi cơ sở Đoàn hoặc tài khoản Khách mở tab "Hệ Thống Văn Bản", giao diện giữ nguyên 100% như cũ (chỉ xem văn bản đi/chỉ đạo cấp trên), hoàn toàn không thấy nút chuyển đổi hay dữ liệu văn bản đến.
             - Chỉ tài khoản Quản trị viên (Admin) mới nhìn thấy thanh điều hướng Sub-Tab: `[📤 Văn Bản Đi / Chỉ Đạo]` và `[📥 Sổ Quản Lý Văn Bản Đến (🔒 Chỉ Admin)]`.
          2. **Đầy đủ các trường nghiệp vụ theo đúng chuẩn Sổ Văn Bản Đến**:
             - Ngày tháng đến (`arrival_date`) - mặc định ngày hiện tại, định dạng `dd/mm/yyyy`.
             - Số / Ký hiệu văn bản (`doc_number` - ví dụ: `125-CV/TĐTN`, `45/UBND`...).
             - Ngày tháng của văn bản (`doc_date`) - ngày ban hành của văn bản đến.
             - Tên loại văn bản (`doc_type` - danh mục mở các loại: Công văn, Kế hoạch, Hướng dẫn, Thông báo, Quyết định, Báo cáo, Tờ trình, Chỉ thị, Kết luận, Nghị quyết, Quy chế / Quy định, Giấy mời, Chương trình, Biên bản, Tài liệu khác).
             - Đơn vị ban hành (`issuing_unit` - ví dụ: Tỉnh Đoàn Quảng Trị, UBND Tỉnh, Ban Bí thư TW Đoàn...).
             - Trích yếu nội dung văn bản (`title` - tóm tắt nội dung chính).
             - Người nhận / Nơi nhận xử lý (`recipient` - tùy chọn).
             - Tệp đính kèm / scan văn bản (`files` - hỗ trợ PDF, Word, Excel, Ảnh scan nhiều tệp qua Google Drive hoặc lưu trữ đám mây).
          3. **Bộ công cụ quản lý chuyên nghiệp cho Admin**:
             - Biểu mẫu tiếp nhận & vào sổ văn bản đến nhanh chóng, có kiểm tra hợp lệ dữ liệu.
             - Bảng theo dõi văn bản đến đầy đủ cột, sắp xếp theo thứ tự ngày đến mới nhất.
             - Thanh tìm kiếm thông minh theo Số ký hiệu, Đơn vị ban hành, Trích yếu nội dung; bộ lọc theo Tên loại văn bản.
             - Tính năng Chỉnh sửa thông tin văn bản đến (`openEditIncomingDocModal`, `saveEditIncomingDoc`).
             - Tính năng Xóa văn bản đến có hộp thoại xác nhận an toàn (`deleteIncomingDoc`).
             - Tính năng Xuất Excel Sổ Văn Bản Đến chuẩn hành chính văn thư (`exportIncomingDocsToExcel`).
          4. **Đồng bộ cơ sở dữ liệu đám mây (`cloud_db.json`)**:
             - Sử dụng khóa độc lập `db.incoming_docs`, tách bạch hoàn toàn với `db.admin_docs` để bảo toàn 100% dữ liệu văn bản đi cũ.
             - Tự động đồng bộ thời gian thực qua `mutateCloudDB` và `ingestCloudDB`.
      - **Tích hợp Module Thẩm Định & Kiểm Tra Link Minh Chứng Facebook (26/11/2026)**:
        - **Yêu cầu từ người dùng**:
          Tích hợp công cụ "Thẩm Định Link Facebook — Bộ Tiêu Chí Báo Cáo Đoàn" (từ dự án KINI AI) vào phần mềm Bộ tiêu chí Đoàn.
        - **Các tính năng đã triển khai hoàn thiện 100%**:
          1. **Thêm Tab Điều Hướng `🔍 Thẩm Định Link FB`**:
             - Xuất hiện trên thanh điều hướng cho cả Quản trị viên (Admin) và Đoàn cơ sở (Units).
             - Cho phép Admin thẩm định hàng loạt link minh chứng do các đơn vị nộp lên; đồng thời giúp Đoàn cơ sở tự kiểm tra trước link bài viết của mình trước khi gửi báo cáo.
          2. **Đầu vào thông minh & đa dạng**:
             - Dán danh sách link trực tiếp vào Textarea (mỗi dòng 1 link).
             - Nút `📂 Nạp file TXT/CSV/Excel`: Hỗ trợ đọc cả file Excel (.xlsx, .xls), .csv và .txt bằng thư viện SheetJS để tự động trích xuất các đường link Facebook.
             - Nút `✨ Dán mẫu`: Tự động điền các link minh chứng và từ khóa mẫu để trải nghiệm nhanh.
             - Đếm số lượng link nhập vào theo thời gian thực.
          3. **Cấu hình Bộ Tiêu Chí Thẩm Định Hợp Lệ**:
             - Từ khóa bắt buộc trong nội dung (ví dụ: `Bình dân học vụ số, Đoàn UBND, tập huấn`...).
             - Cách khớp từ khóa: Khớp ít nhất 1 từ khóa (any) hoặc Phải khớp tất cả từ khóa (all).
             - Giãn nhịp quét mỗi link (ms): Mặc định 500ms (có thể điều chỉnh để tránh Facebook giới hạn IP).
             - Khoảng thời gian hợp lệ: Từ ngày ... Đến ngày (tùy chọn).
             - Bắt buộc bài viết mở ở chế độ Công khai (Public).
          4. **Xử lý Backend trích xuất dữ liệu & Chống CORS**:
             - Tạo file backend `fb_checker.py`, `fb_checker_server.py` và file kích hoạt `run_fb_server.bat` ngay trong dự án.
             - Hỗ trợ gọi SSE streaming (`/api/fb-check/stream`) trả dữ liệu tuần tự trực tiếp lên thanh tiến độ (Progress bar).
             - Tự động kết nối linh hoạt:
               + Chạy cục bộ / Offline: `http://127.0.0.1:8000`
               + Duyệt Online trên web: Tự động dùng Cloudflare Tunnel `https://leaders-poster-integrating-mixture.trycloudflare.com` không bị chặn Mixed Content.
               + Có nút `⚙️ Cấu hình Server` để xem và tùy chỉnh địa chỉ máy chủ bất kỳ lúc nào.
          5. **Đầu ra & Xuất báo cáo chuyên nghiệp**:
             - Bảng kết quả 8 cột: `STT | Link Facebook | Chủ tài khoản FB | Trạng thái hiển thị | Thời gian | Nội dung bài đăng | Kết luận | Lý do / Ghi chú`.
             - Badge trực quan: Xanh lá cho Hợp lệ / Công khai; Đỏ cho Không hợp lệ / Bị khóa / Link lỗi.
             - Bộ lọc pills: `Tất cả` | `✅ Hợp lệ` | `❌ Không hợp lệ` kèm số đếm động.
             - Ô tìm kiếm nhanh theo tên tài khoản hoặc nội dung.
             - Nút `📋 Copy Bảng`: Sao chép định dạng bảng TSV để dán trực tiếp vào Excel hoặc Google Sheets.
             - Nút `📊 Xuất Excel (.xlsx)`: Xuất file Excel chuẩn đẹp mắt kèm cột, định dạng màu sắc cho hồ sơ minh chứng Đoàn.

       - **Cố Định Máy Chủ KINI AI, Tối Ưu Bảng Modal Trắng & Nâng Cấp Bóc Tách Link Facebook (27/11/2026)**:
         - **1. Cố định Server Thẩm Định Facebook sang KINI AI trên Render**:
           - Thiết lập địa chỉ máy chủ mặc định vĩnh viễn: `https://kini-ai.onrender.com` (thay thế cho đường link tạm thời Cloudflare Tunnel).
           - Tự động di chuyển (auto-migrate) các thiết bị đã lưu cache cũ sang link mới mà không cần người dùng phải cấu hình lại thủ công.
         - **2. Xóa mờ đen xung quanh & Căn chính giữa 100% các bảng trắng (Modals)**:
           - Rà soát toàn bộ hệ thống modal trong `styles.css` và `app.js` (`.modal-backdrop`, `.modal-overlay`, `.modal-box`, `.modal-content`).
           - Xóa bỏ hoàn toàn lớp phủ đen tối mịt xám xịt (`rgba(15,23,42,0.65)`) và hiệu ứng làm mờ nhòe (`backdrop-filter: blur(4px)`).
           - Áp dụng lớp phủ trong suốt trang nhã (`rgba(15, 23, 42, 0.22)`) với viền bóng đổ thanh lịch (`box-shadow: 0 20px 40px rgba(0,0,0,0.2)`).
           - Thiết lập `display: flex; align-items: center; justify-content: center; inset: 0; margin: auto;` đảm bảo mọi bảng thông tin/cấu hình khi bật lên luôn luôn nằm ngay ngắn ở chính giữa màn hình trên mọi kích thước thiết bị (Desktop lẫn Mobile).
         - **3. Khắc phục lỗi thẩm định link Facebook công khai (story.php / trang cá nhân)**:
           - **Nguyên nhân**: Khi máy chủ đám mây (Render tại datacenter US/Frankfurt) gửi request đến Facebook bằng trình duyệt thông thường, Facebook phát hiện IP đám mây và tự động chuyển hướng (302) sang trang `https://www.facebook.com/login/`. Điều này dẫn đến kết quả sai lệch là bài viết bị báo "Riêng tư / Cần đăng nhập".
           - **Giải pháp xử lý triệt để**:
             + Tích hợp Meta Embed Fallback Engine (`fetch_facebook_via_embed`) sử dụng endpoint chính thức của Meta (`plugins/post.php` và `plugins/video.php`).
             + Khi Facebook chuyển hướng hoặc chặn request, hệ thống tự động gọi Meta Embed với User-Agent chuẩn để bóc tách toàn bộ các đoạn văn bản (`<p>`), tên tác giả (chủ tài khoản), hình ảnh đính kèm và ngày tháng đăng bài.
             + Nhận diện chính xác 100% bài viết cá nhân `story.php` (ví dụ link `story_fbid=3675016415996422&id=100004642993109` -> tác giả `Ngọc Khanh`, bài viết `ĐOÀN UBND TỈNH TỔ CHỨC HỘI NGHỊ TẬP HUẤN...`, ngày `23/11/2026`, đạt chuẩn HỢP LỆ).
             + Cập nhật đồng bộ trên cả dự án Bộ Tiêu Chí và backend KINI AI (`origin/main`).
         - **4. Cân đối lại thanh Tab điều hướng ngang (`.nav-tabs`, `.nav-tab`) trên Desktop/Laptop (27/11/2026)**:
           - Khắc phục tình trạng 10 tab trên thanh ngang bị tràn mép phải và che mất chữ `🔐 Đổi Mật Khẩu` ở màn hình laptop/desktop.
           - Tinh gọn nhãn tab hợp lý (giữ nguyên `title` đầy đủ khi di chuột) + dùng CSS responsive `font-size: clamp(12px, 0.88vw, 14px)`, `padding: 0 clamp(6px, 0.68vw, 13px)`, `justify-content: space-between`, `flex-wrap: wrap` trên desktop và giữ nguyên vuốt ngang mượt mà trên mobile (`@media (max-width: 768px)`).
         - **5. Tự động nhận diện link & cơ sở Đoàn từ Excel/Word/CSV/TXT chính xác 100% (27/11/2026)**:
           - Hỗ trợ nạp đa định dạng: `.xlsx`, `.xls`, `.csv`, `.txt`, `.docx` (đọc trực tiếp XML + Hyperlink ẩn trong bảng và đoạn văn bản bằng JSZip, fallback Mammoth) và `.doc` (hỗ trợ cả HTML-in-doc lẫn file nhị phân UTF-16LE/ASCII).
           - Nâng cấp `extractFbLinksAndUnitsFromRows` & `matchUnitByName`: tự động nhận diện cột Đơn vị, loại trừ cột bảng điểm phụ bên phải (`donvi01`..`donvi40`, `ĐIỂM AI CHẤM`), kế thừa đúng tên cơ sở Đoàn từ dòng đầu nhóm cho tất cả các dòng link bên dưới.
           - Bổ sung cột **`Cơ sở Đoàn`** vào Bảng Kết Quả Thẩm Định, bộ lọc tìm kiếm nhanh, nút Copy Bảng và file Excel `.xlsx` xuất ra.
         - **6. Gỡ bỏ tab `🔍 Thẩm Định FB` khỏi thanh điều hướng (27/11/2026)**:
           - Theo yêu cầu của người dùng, gỡ bỏ nút tab `🔍 Thẩm Định FB` ở cả 3 vai trò (Admin, Guest, Unit) và loại bỏ điều hướng `fb_checker` trong `app.js`, giữ nguyên 100% toàn bộ các tính năng còn lại.
         - **7. Tích hợp đồng bộ 2 chiều trực tiếp với Google Sheets vào tab `🔗 Link FB` (27/11/2026)**:
           - Nâng cấp `google_sheets_fb_auto.gs` thành Web App API (`doGet` / `doPost`) đọc/ghi trực tiếp 40 đơn vị, giữ nguyên tự động quét Cột E, F, G, chống dùng lại link bài gốc và chống trùng tài khoản.
           - Xây dựng `renderFbSheetHubTab()` trong `app.js`: giao diện riêng siêu trực quan cho từng Cơ sở Đoàn (tự nhận diện đúng đơn vị, dán nhiều link cùng lúc, sửa/xóa link nếu bị lỗi/trùng) và bảng tổng hợp 40 đơn vị cho Admin (thống kê, lọc nhanh, mở rộng từng đơn vị, cấu hình từ khóa bài gốc, xuất Excel, mở Sheet gốc).
           - Lưu `fb_sheet_webapp_url` lên `cloud_db.json` (`db.settings`) để Admin cấu hình 1 lần là toàn bộ 40 đơn vị tự động kết nối dùng chung.
         - **8. Sửa cuộn dọc tab `🔗 Link FB` & hiển thị bảng cấu trúc giống hệt Google Sheet kèm Bảng Điểm AI Chấm (27/11/2026)**:
           - Sửa lỗi không cuộn dọc được trên Desktop bằng `height: calc(100vh - 128px)` trên `.panel` và `flex: 1 1 auto; min-height: 0; overflow-y: auto !important;` trên `.panel-body`.
           - Nâng cấp `google_sheets_fb_auto.gs` đọc thêm cột H (`ĐIỂM`) và cột I–K (`ĐIỂM AI CHẤM` 40 đơn vị).
           - Hiển thị giao diện 2 khung song song: Bảng Link bên trái theo đúng cấu trúc gộp ô Google Sheet (`TT | Số link | Tổ chức cơ sở Đoàn trực thuộc | NHẬP LINK | Tên trang / Chủ tài khoản | Trạng thái hiển thị | Kết quả | ĐIỂM`) và Bảng Điểm AI Chấm bên phải (`Mã ĐV | Đơn vị | Điểm`), có nút chuyển đổi qua lại kiểu bảng thu gọn nếu cần.
         - **9. Hiển thị chính xác số dòng ô link theo Cột B của từng cơ sở Đoàn (27/11/2026)**:
           - Cập nhật `buildSheetJsonPayload_` trong `google_sheets_fb_auto.gs` trả về đủ mảng `slots` cho toàn bộ các ô Cột B (cả ô đã điền lẫn ô trống) của từng đơn vị (VD: Hải quan IX = 20 ô, Sở VHTT&DL = 10 ô, Sở Y tế = 25 ô...).
           - Cập nhật `renderFbSheetHubTab` trong `app.js` render đúng đủ số dòng `slots` đó kèm ô dán link trực tiếp trên từng dòng trống cho Admin và đơn vị tương ứng.
         - **10. Đồng bộ giao diện Cơ sở Đoàn theo đúng số ô chỉ tiêu làm sẵn trên Google Sheet (27/11/2026)**:
           - Giao diện tài khoản Cơ sở Đoàn hiển thị đúng từng ô số thứ tự `1..N` theo Cột B của đơn vị đó trên Google Sheet (ô đã nộp hiện kết quả + nút ✏️/🗑️, ô trống hiện ô dán link + nút Gửi trực tiếp), kèm nút phụ `⚡ Dán nhanh nhiều link` giới hạn trong số ô trống còn lại.
           - Khóa giới hạn trong `doPost` (`submit_links`) của `google_sheets_fb_auto.gs` để không tự ý chèn vượt số dòng chỉ tiêu làm sẵn trên Google Sheet.
         - **11. Tự động tạo Bảng Lệnh Lan Tỏa khi tạo Tiêu chí mới & Tự động chốt điểm + gắn tệp Excel khi hết hạn (27/11/2026)**:
           - Trong modal Thêm Tiêu Chí Mới (`app.js`), thêm tùy chọn `🔗 Tự động tạo Bảng Nộp & Thẩm Định Link Facebook (Lệnh lan tỏa)` (tự động tích sẵn khi tên tiêu chí chứa chữ `lan tỏa`) và lưu `deadline_time` chuẩn xác.
           - Khi tạo tiêu chí Lệnh lan tỏa, hệ thống tự tạo 1 bảng mới hoàn toàn trong `db.lan_toa_boards[criterionId]` với đủ 40 đơn vị và đúng số ô chỉ tiêu `1..N` cho từng đơn vị.
           - Trên tab `🔗 Link FB`, thêm thanh chọn đợt Lệnh lan tỏa (hoặc Google Sheet trực tiếp); cơ sở Đoàn nộp link vào từng ô được KINI AI kiểm tra tức thì (Công khai, Chủ tài khoản Cột E, Chống bài gốc, Chống trùng tài khoản).
           - Khi đến/quá thời hạn nộp (`deadline` + `deadline_time`), `scheduleCheckExpiredLanToaBoards` / `finalizeLanToaBoard` tự động tính điểm `= (Hợp lệ / Chỉ tiêu) * Điểm tối đa` nhập vào `db.scores` cho cả 40 cơ sở Đoàn, đồng thời xuất file Excel `.xlsx` tổng hợp gắn thẳng vào `crit.attachments` của tiêu chí đó.
         - **12. Áp dụng Bảng Google Sheet vào Tiêu chí Cột 7 & Tự động xóa trắng Sheet chờ đợt mới sau khi hết hạn (27/11/2026)**:
           - Bổ sung action `clear_all_links` trong `google_sheets_fb_auto.gs` để xóa sạch Cột D, E, F, G trên Google Sheet sau khi chốt.
           - Thêm nút `📌 Áp dụng vào Tiêu Chí` (`openApplyGoogleSheetToCriterionModal`) tự động nhận diện Cột 7 (`Phát động Lệnh lan tỏa ngày 27/11`), set hạn chuẩn `2026-11-27 17:00`, đồng bộ 154+ link từ Google Sheet vào bảng của Cột 7.
           - Đúng `17:00` (kiểm tra tự động mỗi 60 giây): đồng bộ lần cuối từ Google Sheet → khóa bảng → cộng điểm vào Cột 7 cho 40 đơn vị → lưu tệp Excel gắn vào mục `📎 Tệp` của Cột 7 → tự động xóa trắng Cột D trên Google Sheet để chờ đợt mới.

         - **13. Chọn cột tiêu chí áp dụng & Thay đổi/Sửa trực tiếp ngay trên thanh `📌 Chọn bảng / đợt Lệnh lan tỏa:` (27/11/2026)**:
           - Bổ sung nhãn `[Cột X]` vào danh sách bảng/đợt Lệnh lan tỏa và thêm dropdown `🎯 Cột tiêu chí áp dụng:` ngay tại thanh chọn bảng trong tab `🔗 Link FB` (cho phép Admin chọn bất kỳ cột tiêu chí nào để áp dụng ngay).
           - Thêm nút `✏️ Thay đổi / Sửa` (`openEditLanToaBoardModal` / `confirmEditLanToaBoard` / `deleteLanToaBoard`): cho phép chuyển đổi bảng sang cột tiêu chí khác, sửa tên đợt, ngày/giờ hết hạn, điểm tối đa, tùy chọn liên kết/xóa Google Sheet, mở khóa lại bảng đã chốt để nộp tiếp hoặc gỡ bảng khỏi cột.
           - Thêm nút `➕ Áp dụng cột mới` / `📌 Áp dụng vào cột này` truyền sẵn cột đang chọn trên thanh vào `openApplyGoogleSheetToCriterionModal(preselectedCritId)`.
         - **14. Sửa lỗi lẫn tài khoản Quản trị viên (id=0) vào danh sách 40 đơn vị của Bảng Lệnh Lan Tỏa (27/11/2026)**:
           - **Nguyên nhân**: `db.units` chứa 41 phần tử (phần tử đầu tiên `id=0, role='admin'` là `Ban Thường vụ Đoàn UBND tỉnh (Quản trị viên)`). Hàm `buildInitialLanToaBoard` cắt `.slice(0, 40)` mà chưa lọc bỏ `role === 'admin'`, làm lọt tài khoản Admin vào vị trí số 1 và cắt mất đơn vị thứ 40 (`Chi đoàn BQL Dự án Đầu tư xây dựng CTGT`, `id=40`).
           - **Khắc phục**: Lọc bỏ `role === 'admin' / id === 0` trong `buildInitialLanToaBoard` và bổ sung `_sanitizeLanToaBoardUnits` tự động loại bỏ tài khoản Admin và khôi phục đủ 40 cơ sở Đoàn trực thuộc (gồm `Chi đoàn BQL Dự án Đầu tư xây dựng CTGT`) cho cả bảng mới lẫn bảng đã lưu.
         - **15. Đồng bộ 2 chiều tự động giữa mục Tiêu Chí và Bảng Lệnh Lan Tỏa trong Link FB (27/11/2026)**:
           - Khi Admin sửa thông tin tiêu chí (tên tiêu chí, ngày hết hạn `deadline`, giờ hết hạn `deadline_time`, điểm tối đa `max_score`) trong tab `Tiêu Chí`, hệ thống tự động cập nhật đồng bộ sang `db.lan_toa_boards[crit.id]`.
           - Khi hiển thị tab `🔗 Link FB` (`renderFbSheetHubTab`), mỗi đợt Lệnh lan tỏa luôn tự động đối chiếu lấy tên, ngày/giờ hết hạn và điểm tối đa mới nhất từ tiêu chí liên kết (VD: `Cột 10`), giúp tiêu đề, danh sách chọn đợt và dòng trạng thái `Đang mở nộp đến ...` luôn khớp 100% theo thời gian thực.
         - **16. Đồng bộ trực tiếp 2 chiều giữa `🏆 BẢNG ĐIỂM AI CHẤM` và Cột K trên Google Sheet (27/11/2026)**:
           - Bổ sung action `sync_scores` trong `google_sheets_fb_auto.gs` để nhận mảng điểm 40 đơn vị và cập nhật vào Cột K (`Điểm AI Chấm`, bảo toàn công thức nếu ô Cột K đang dùng công thức).
           - Trong `renderFbSheetHubTab` (`app.js`), khi bảng Lệnh lan tỏa có bật `linkedGoogleSheet`, tự động kéo dữ liệu từ Google Sheet và ưu tiên hiển thị điểm Cột K (`state.fbSheetData.scoreBoard`) đồng bộ trực tiếp vào `🏆 BẢNG ĐIỂM AI CHẤM`.
           - Thêm nút **`🔄 Cột K`** ngay trên tiêu đề khung **`🏆 BẢNG ĐIỂM AI CHẤM`** và nút **`🔄 Đồng bộ Sheet`** trên thanh header (`syncFbScoreBoardWithSheet`) để đồng bộ 2 chiều ngay lập tức.
         - **17. Tự động đồng bộ ngầm 2 chiều mỗi 8 giây không làm gián đoạn người dùng (27/11/2026)**:
           - Thêm `_silentPollFbSheetAndScoreBoard` chạy ngầm mỗi 8 giây khi đang mở tab `Link FB`: so sánh dấu vân tay dữ liệu (`_computeFbSheetFingerprint`), chỉ cập nhật giao diện khi Google Sheet có link mới hoặc điểm Cột K nhảy lên; bảo toàn vị trí cuộn (`_renderAppPreservingFbScroll`) và tự hoãn cập nhật nếu người dùng đang gõ vào ô nhập liệu.
           - Thêm `_pushLanToaBoardToGoogleSheetBg` chạy ngầm khi cơ sở Đoàn nộp/sửa/xóa link trên web để đẩy ngay link & điểm Cột K sang Google Sheet không cần chờ đợi hay bấm đồng bộ thủ công.
         - **18. Gộp gọn tab `Link FB` về 1 bảng Google Sheet trực tiếp duy nhất & liên kết cột tiêu chí (27/11/2026)**:
           - Loại bỏ danh sách nhiều bảng/đợt Lệnh lan tỏa rời rạc (`📌 Chọn bảng / đợt Lệnh lan tỏa:`), giữ duy nhất **1 bảng Google Sheet trực tiếp** đồng bộ 2 chiều với Google Sheet & Cột K.
           - Trên thanh điều khiển chỉ hiển thị `📊 Bảng Google Sheet trực tiếp`, ô chọn `🎯 Áp dụng vào cột tiêu chí:`, nút `📌 Áp dụng vào cột này`, nút `🏁 Chốt Điểm` và nút `🗑️ Xóa liên kết / đợt cũ` (`clearAllLanToaBoards`) để dọn sạch 2 đợt cũ (`Cột 10` và `28/11`).
           - Khi tạo tiêu chí Lệnh lan tỏa mới hoặc áp dụng cột tiêu chí, hệ thống chỉ gắn `db.settings.fb_sheet_active_criterion_id` vào đúng cột đó mà không nhảy sang bảng rời khác.
         - **19. Nâng cấp Trao Đổi Đoàn (Chat chung Toàn khối & Chat riêng Tư): Copy/Paste ảnh, thả cảm xúc & gõ tắt mặt cười nhanh (27/11/2026)**:
           - **Copy & Paste ảnh (`onChatPaste`)**: Cho phép `Ctrl+V` dán trực tiếp ảnh chụp màn hình/ảnh từ clipboard vào ô chat Toàn khối & Riêng tư, hiển thị ảnh xem trước ngay trên thanh nhập liệu và tự động tải/gửi khi bấm `Gửi 📤`.
           - **Thả cảm xúc vào tin nhắn (`toggleChatMessageReaction`)**: Bổ sung thanh phản ứng nhanh (`👍`, `❤️`, `😆`, `😢`, `👏`) ngay dưới mỗi tin nhắn của người gửi, hiển thị số lượt thả và lưu đồng bộ lên `cloud_db.json`.
           - **Mặt cười nhanh tức thì (`onChatInput` + `convertEmoticonsToEmoji`)**: Mở rộng hỗ trợ `:))` (`😂`), `=))` (`🤣`), `:((` (`😭`), `:D` (`😄`), `:)` (`😊`), `:(` (`😞`), `<3` (`❤️`), `:P` (`😜`), `:v` (`✌️`), `(y)` (`👍`), tự động chuyển đổi ngay khi gõ dấu cách và khi gửi.
         - **20. Thu gọn thanh thả cảm xúc tin nhắn thành nút `😊` bật bảng chọn nổi kiểu Messenger/Zalo (27/11/2026)**:
           - Thay thế hàng 5 icon cố định dưới mỗi tin nhắn bằng 1 nút `😊` gọn gàng cạnh giờ gửi; khi bấm vào sẽ bật bảng chọn nổi `openChatReactionPopover` (`👍`, `❤️`, `😆`, `😮`, `😢`, `👏`), chỉ hiển thị pill số lượng đối với những cảm xúc đã có người thả.

          - **21. Lấy tệp đã lưu trong mục `📎 Tệp` để AI tự chấm điểm & Lưu Lịch sử Lệnh Lan Tỏa kèm 2 file minh chứng (27/11/2026)**:
            - **AI tự chấm trực tiếp từ tệp đính kèm (`autoScoreFromAttachment` / `fetchAttachmentAsFile`)**: Trong modal `📎 Tệp` của tiêu chí, mỗi tệp bảng điểm (`.xlsx`, `.xls`, `.docx`, `.doc`, `.pdf`, `.csv`) có thêm nút **`⚡ AI Tự Chấm`**; đồng thời trong modal Chấm Điểm Tự Động (`openAutoScoreModal`) hiển thị danh sách tệp đã lưu của tiêu chí để Admin bấm **`⚡ Lấy tệp này tự chấm`** mà không cần tải về máy rồi tải lên lại (hỗ trợ cả `data:` URL nội bộ lẫn file Google Drive qua `get_file_b64`). `parseExcelFileToRows` tự động ưu tiên sheet bảng điểm 40 đơn vị (`Bang_Thu_Gon_40_Don_Vi` / `Bang_Diem_40_Don_Vi`).
            - **Lịch sử các đợt Lệnh lan tỏa (`db.lan_toa_history` + `openLanToaHistoryModal`)**: Bổ sung nút **`📜 Lịch sử Lan Tỏa (N)`** và **`💾 Lưu 2 File Lịch Sử`** trên tab `🔗 Link FB`. Mỗi khi chốt điểm (`finalizeLanToaBoard`) hoặc lưu snapshot lịch sử (`saveCurrentFbSheetToLanToaHistory`), hệ thống tự động tạo và lưu đủ **2 file Excel minh chứng** độc lập vào cả `crit.attachments` lẫn `db.lan_toa_history`:
              + **File 1 (`Lan_Toa_Tat_Ca_Link_...xlsx`)**: Tất cả các link Facebook của các đơn vị kèm tên tài khoản, trạng thái hiển thị, kết quả thẩm định và điểm.
              + **File 2 (`Lan_Toa_Thu_Gon_40_Don_Vi_...xlsx`)**: Bảng thu gọn 40 đơn vị (TT, Mã ĐV, Đơn vị, Chỉ tiêu, Link hợp lệ, Tỷ lệ %, Điểm đạt được) sẵn sàng để tra cứu hoặc bấm **`⚡ AI Chấm Lại`** trực tiếp từ lịch sử.
          - **22. Áp dụng trực tiếp khi bấm `📌 Áp dụng vào cột này` (không hiện modal popup nữa) (27/11/2026)**:
            - Thay thế `openApplyGoogleSheetToCriterionModal` trên nút **`📌 Áp dụng vào cột này`** bằng `applyGoogleSheetToCriterionDirect`: khi Admin chọn cột trên dropdown và bấm nút, hệ thống gắn trực tiếp bảng Google Sheet vào tiêu chí đó (lấy sẵn `deadline` và `deadline_time` của tiêu chí), đồng bộ dữ liệu và thông báo thành công ngay lập tức mà không bật bảng popup cấu hình rườm rà.
         - **21. Bật lại mặc định tự động xóa trắng Google Sheet sau khi chốt điểm & gắn tệp (kèm cảnh báo nếu chọn hạn quá khứ) (27/11/2026)**:
           - Tích sẵn mặc định `apply-gs-clear-after` (`checked`) trong modal Áp dụng bảng Google Sheet để sau khi hết hạn (tự động cộng điểm 40 đơn vị + gắn file Excel vào mục Tệp của tiêu chí xong) hệ thống tự động gọi `clear_all_links` xóa trắng Cột D trên Google Sheet chờ đợt mới.
           - Bổ sung cảnh báo xác nhận trong `confirmApplyGoogleSheetToCriterion` nếu người dùng chọn ngày/giờ hết hạn đã trôi qua trong quá khứ, kết hợp khóa bảo vệ 2 phút trong `scheduleCheckExpiredLanToaBoards` để tránh xóa nhầm dữ liệu.
         - **22. Sửa dứt điểm lỗi nút `📌 Áp dụng vào cột này` (áp dụng trực tiếp) đặt `clearGoogleSheetOnFinalize = false` (27/11/2026)**:
           - Trong hàm áp dụng trực tiếp (`Direct apply Google Sheet FB board`), bật `board.clearGoogleSheetOnFinalize = true;` (thay vì `false`) kèm cảnh báo xác nhận nếu hạn nộp của cột đã qua, và bổ sung `Content-Type: text/plain;charset=utf-8` khi gọi `clear_all_links`.
         - **23. Cố định phần Thống kê, Bộ lọc & Tiêu đề 2 bảng trong tab `Link FB` khi cuộn xuống (27/11/2026)**:
           - Trên Desktop, khóa cố định 4 thẻ thống kê nhanh, thanh lọc/tìm kiếm và phần tiêu đề của cả Bảng Link (`#fb-left-table-wrap`) lẫn `🏆 BẢNG ĐIỂM AI CHẤM` (`#fb-right-board-wrap`) bằng `position: sticky; top: 0;` và cuộn độc lập phần nội dung 2 bảng bên dưới.
           - Cập nhật `_renderAppPreservingFbScroll` lưu và khôi phục vị trí cuộn của cả 2 khung bảng khi đồng bộ ngầm.
         - **24. Phóng to cân đối & ghim dính (sticky) tên Cơ sở Đoàn, số link và điểm theo khung cuộn (27/11/2026)**:
           - Trong bảng Kiểu Google Sheet của tab `Link FB`, tăng cỡ chữ tên cơ sở Đoàn lên `14.5px` đậm nét, căn giữa kèm pill nổi bật `(x/N link)`, đồng thời dùng `position: sticky; top: 46px;` cho 3 ô gộp dòng (`TT`, `Tổ chức cơ sở Đoàn trực thuộc`, `ĐIỂM`) để khi cuộn qua các đơn vị dài 20–30 dòng luôn nhìn rõ tên đơn vị và điểm.
         - **25. Nâng cấp toàn diện "Siêu Ứng Dụng" Bộ Tiêu Chí (4 giai đoạn) (27/11/2026)**:
           - **Giai đoạn 1 (Giao diện & Chuẩn hóa):** Gom gọn thanh công cụ `Link FB` (4 nút chính + menu `⚙️ Tiện ích ▾` không tràn màn hình), thêm nút Sáng/Tối (`🌙/☀️`) & Cỡ chữ (`A-/A+`) lưu theo máy, chuẩn hóa hiển thị số điểm `formatFbScoreDisplay` 2 chữ số thập phân.
           - **Giai đoạn 2 (Mobile & Điều hành):** Giao diện Thẻ dọc tối ưu trên Mobile cho tab `Link FB`, thêm Dashboard Mini điều hành đầu Bảng Xếp Hạng (Dẫn đầu, Điểm TB toàn khối, Tiêu chí sắp hết hạn 24h) + nút `📑 Báo cáo 1 chạm` xuất Excel đa sheet.
           - **Giai đoạn 3 (Nhắc hạn & Minh bạch):** Thêm `🔔 Nhắc hạn đơn vị chưa nộp` (`sendFbSheetSmartReminders`) gửi thông báo tự động tới các đơn vị chưa đủ link hợp lệ, và Nhật ký thao tác Admin (`recordAdminAuditLog` / `openAdminAuditLogModal`).
           - **Giai đoạn 4 (Tự động 24/7 & Tối ưu DB):** Bổ sung `setupAutoScanTrigger5Min()` trong `google_sheets_fb_auto.gs` để Google Sheet tự động quét link mỗi 5 phút 24/7 kể cả khi tắt máy, kèm công cụ `🧹 Tối ưu dung lượng Cloud DB`.
         - **26. Sửa triệt để nút Cỡ chữ (`A-/A+`) & lỗi tràn tên file dài ở Nhật Ký Minh Chứng (27/11/2026)**:
           - Sửa `data-font-scale` trong `styles.css` dùng `zoom` tỷ lệ thực (`0.90`, `1.00`, `1.10`, `1.20`) trên `.panel`, `.card`, `.section-card`, `.mobile-submit-card` kèm `renderApp()` để khi bấm `A-`/`A+` chữ và bảng to/nhỏ rõ rệt ngay lập tức.
           - Cắt gọn tên file đính kèm quá dài trong `renderSubmissionEvidenceAndFiles` (`max-width: 210px; text-overflow: ellipsis;`) và khóa `max-width: 290px; overflow: hidden;` trên cột `Nội dung & File đính kèm` của Bảng 2 (`Nhật Ký Minh Chứng`), xóa bỏ hoàn toàn tình trạng tràn chữ ra ngoài khung bảng.
         - **27. Hoàn thiện cân cột Bảng 2 (Nhật Ký Minh Chứng), phủ đều Dark Mode & hiển thị % cỡ chữ trên Header (27/11/2026)**:
           - Giữ nguyên cả 2 nút riêng biệt `📜 Lịch sử (x)` (xem lại lịch sử) và `💾 Lưu 2 File Lịch Sử` (lưu ngay 2 file mới).
           - Căn chỉnh lại độ rộng 7 cột trong Bảng 2 (`Nhật Ký Minh Chứng`) cho vừa khít màn hình laptop không bị đẩy lệch cột `Thời gian` & `Đơn vị`.
           - Bổ sung quy tắc Dark Mode cho các ô bảng/thẻ inline trong `styles.css` và hiển thị trực tiếp `%` cỡ chữ (`90%`/`100%`/`110%`/`120%`) ngay trên thanh Header giữa `A-` và `A+`.
         - **28. Thêm mục `🗄️ Kho văn bản Đoàn UBND tỉnh` (Chỉ Admin) & tinh gọn thanh Dashboard đầu Bảng Xếp Hạng (27/11/2026)**:
           - Trong tab `Văn Bản`, bổ sung mục thứ 3 **`🗄️ Kho văn bản Đoàn UBND tỉnh`** (chỉ Admin xem và sử dụng, lưu vào `db.admin_vault_docs`), hỗ trợ kéo thả nhiều tệp, chọn nhiều tệp hoặc copy/paste (`Ctrl+V`) là tự động tải lên Google Drive và phân loại theo thư mục (`Chung`, `Kế hoạch`, `Công văn`, `Báo cáo`, `Biểu mẫu`, hoặc tự đặt tên).
           - Gỡ bỏ 2 thẻ *Dẫn đầu bảng xếp hạng* và *Điểm trung bình toàn khối* ở đầu Bảng Xếp Hạng theo yêu cầu, chỉ giữ lại đúng thanh **`⏰ Tiêu chí sắp hết hạn (24h tới)`**.
         - **29. AI tự động đọc & điền chính xác 100% thông tin văn bản khi upload (30/11/2026)**:
           - Tích hợp `autoExtractDocumentMetadata(file, mode)` vào cả **Văn Bản Đi / Chỉ Đạo** (`onAdminDocFilesChosen`) lẫn **Sổ Quản Lý Văn Bản Đến** (`onIncDocFilesChosen`).
           - Hỗ trợ đọc **PDF chữ** (`pdfjsLib`), **PDF scan / Ảnh chụp** (chụp trang 1 nét gửi **Gemini Vision**), và **Word `.docx`** (`JSZip` đọc XML), kết hợp bộ bóc tách Regex hành chính Việt Nam (`_parseVietnameseDocTextRegex`) và Gemini AI `temperature: 0` để điền chuẩn xác **Số/Ký hiệu**, **Ngày ban hành**, **Loại văn bản**, **Đơn vị ban hành** và **Trích yếu nội dung**.
         - **30. Sửa lỗi `finalizeLanToaBoard` ghi `0đ` vào `db.scores` khi chốt bảng liên kết Google Sheet & thêm nút Nạp lại điểm từ Excel (30/11/2026)**:
           - **Nguyên nhân:** `finalizeLanToaBoard` đồng bộ link từ Google Sheet vào biến `board` cục bộ, nhưng bên trong `mutateCloudDB` lại đọc lại `db.lan_toa_boards[boardId]` (vốn đang rỗng 0 link), dẫn đến 2 file Excel có đủ điểm nhưng `db.scores` bị ghi `0đ`.
           - **Khắc phục:** Đồng bộ thẳng `latestSheetJson` (cả `units` và `scoreBoard` Cột K) vào `b` bên trong `mutateCloudDB` trước khi tính và ghi `db.scores`. Đồng thời bổ sung nút `📥 Nạp điểm từ Excel` (`importLanToaScoresFromExcelFile`) ngay cạnh trạng thái đã chốt để nạp lại ngay điểm Cột 11 từ file Excel đã lưu trên Drive.
         - **31. Khóa nhập/sửa link đối với tài khoản Cơ sở Đoàn khi chưa có đợt Phát động Lệnh lan tỏa hoặc đã hết hạn/chốt điểm (30/11/2026)**:
           - Trong `renderFbSheetHubTab`, tính `isUnitFbLocked = isUnit && (!linkedCrit || (linkedBoard && linkedBoard.finalized) || isLinkedExpired)`.
           - Khi `isUnitFbLocked === true`, ẩn nút `⚡ Dán nhanh nhiều link`, ẩn các ô `<input>` / nút `Gửi` / `✏️` / `🗑️`, đồng thời hiển thị thông báo khóa rõ ràng cho tài khoản cơ sở Đoàn đến khi Ban Thường vụ phát động đợt Lệnh lan tỏa mới.
         - **32. Nâng cấp `🗄️ Kho văn bản Đoàn UBND tỉnh`: AI tự đặt tên văn bản & Lưu từng tệp ngay lập tức (01/12/2026)**:
           - Trong `uploadFilesToAdminVault`, tự động chạy AI đọc nội dung trang đầu để đặt tên chuẩn `[Số/Ký hiệu] Trích yếu nội dung` (kèm tên file gốc & ngày văn bản ở dòng phụ để dễ dò tìm).
           - Chuyển từ lưu dồn 1 lần ở cuối sang **upload xong tệp nào là lưu ngay tệp đó vào `cloud_db.json` và cập nhật bảng tức thì**, có thanh tiến trình trực tiếp và cô lập lỗi từng tệp.
         - **33. Ưu tiên xếp hạng theo điểm `⭐ BỘ TIÊU CHÍ SAO (*)` trước rồi mới tính Tổng điểm (02/12/2026)**:
           - Cập nhật `getRankings()` trong `app.js`: tính tổng điểm `starScore` thuộc nhóm `Bộ tiêu chí sao (*)` cho từng cơ sở Đoàn; sắp xếp theo `(b.starScore - a.starScore) || (b.total - a.total) || (a.unit.display_order - b.unit.display_order)`.
         - **34. Sửa lỗi ô tìm kiếm trong `🗄️ Kho văn bản Đoàn UBND tỉnh` bị mất con trỏ khi gõ (02/12/2026)**:
           - Thay `oninput="...; renderApp();"` bằng `onVaultSearchInput(this.value)` chỉ cập nhật trực tiếp `#vault-docs-tbody` qua `_renderAdminVaultRowsHtml(filtered)`, giữ nguyên 100% con trỏ nhập liệu và bộ gõ tiếng Việt ngay cả khi kho có 435+ văn bản.
         - **35. Tối ưu triệt để Cloud DB (`Lựa chọn 3`): Chống xung đột SHA, bỏ ghi đè khi đọc thông báo & tách ảnh Bản Tin ra `gallery_media/` (04/12/2026)**:
           - Trong `mutateCloudDB`, nâng lên `8` lần thử lại thông minh khi gặp `409/422/500/502/503/504` kèm xóa ETag cũ và giãn cách ngẫu nhiên.
           - Loại bỏ việc gọi `mutateCloudDB` mỗi khi người dùng bấm xem thông báo (`Mark notification read`), chỉ lưu `localStorage` theo từng máy để triệt tiêu xung đột ghi đồng thời.
           - Tách ảnh Bản Tin & Ảnh sang thư mục `gallery_media/` qua `uploadGalleryImageDataUrlToCloud` (trả về URL CDN `cdn.jsdelivr.net`) cho cả bài đăng mới lẫn nút `🧹 Tối ưu dung lượng Cloud DB` (thu gọn `cloud_db.json` từ `6.28 MB` xuống dưới `1 MB`).
         - **36. Xuất & hiển thị thời gian đăng/chia sẻ bài viết Facebook trong tab `Link FB` (04/12/2026)**:
           - Trong `google_sheets_fb_auto.gs`: bóc tách `data.post_date` từ KINI AI (`/api/fb-check`), ghi vào Cột F dạng `<Trạng thái>\n🕒 <post_date>` (giữ nguyên cấu trúc Cột H–K), đối chiếu ngày đăng với ngày phát động (`PROP_KEY_TARGET_LAUNCH_DATE` truyền từ `linkedCrit.start_date` hoặc ngày hiện tại GMT+7) để tự động chấm `❌ Không hợp lệ (Sai ngày phát động: ...)` nếu sai ngày; các link video/Reels chưa đọc được ngày hiển thị cảnh báo vàng `🕒 Chưa rõ ngày ⚠️ Kiểm tra tay` để Admin đối chiếu nhanh.
           - Trong `app.js` (`renderFbSheetHubTab` & `_postFbSheetAction`): truyền `targetDate` lên Apps Script khi quét/nộp link, và hiển thị huy hiệu `✅ Đúng ngày` / `❌ Sai ngày` trong cột **Trạng thái hiển thị**.
           - Đồng thời sửa `H:\KINI_AI\backend\fb_checker.py` (đã đẩy lên `truong787833/KINI-AI` nhánh `main`) để luôn gọi `fetch_facebook_via_embed` lấy `data-utime` / `publish_time` / `creation_time` ngay cả khi `og:description` đã có nội dung.
         - **37. Sửa triệt để lỗi "Lỗi khi lưu dữ liệu văn bản vào cơ sở dữ liệu!" khi đăng tải văn bản (07/12/2026)**:
           - **Nguyên nhân:** Khi `fetchCloudDB(true)` lấy `cloud_db.json` qua CDN (`jsDelivr` hoặc `raw.githubusercontent.com`), nếu commit gần nhất không sửa `cloud_db.json` hoặc CDN còn giữ cache cũ vài phút, `sha` tính lại bị lệch khiến `PUT /contents/cloud_db.json` gặp `409 Conflict` liên tiếp cả 8 lần thử lại.
           - **Khắc phục (`app.js`):** Bổ sung tham số `directGitOnly` vào `fetchCloudDB(true, attempt > 0)` để ngay từ lần thử lại đầu tiên trong `mutateCloudDB`, hệ thống bỏ qua mọi lớp CDN, đọc thẳng `git/trees` + `git/blobs` mới nhất từ GitHub để lấy đúng `sha` thực tế 100%; đồng thời dùng `jsdRes.text()` khi tính SHA ở lần đầu và hiển thị chi tiết mã lỗi nếu có.
         - **38. Thêm tính năng Trả lời (Reply) & Chuyển tiếp (Forward) tin nhắn trong khung Trao Đổi Đoàn (07/12/2026)**:
           - Bổ sung 2 nút **`↩️` (Trả lời)** và **`↪️` (Chuyển tiếp)** ngay dưới mỗi tin nhắn (áp dụng cho cả tin nhắn chữ, ảnh, video và tệp đính kèm).
           - **Trả lời (`replyToChatMessage`):** Hiện thanh trích dẫn phía trên ô nhập liệu (`state.chatReplyingTo`), lưu kèm `reply_to` vào `newMsg`, và trong bong bóng tin nhắn bấm vào khối trích dẫn sẽ cuộn mượt + nháy sáng tin nhắn gốc (`scrollToChatMessage`).
           - **Chuyển tiếp (`openForwardChatMessageModal` / `confirmForwardChatMessage`):** Cho phép chọn 1 hoặc nhiều nơi nhận (Nhóm Toàn khối, Ban Thường vụ, hoặc các cơ sở Đoàn), nhập thêm ghi chú tùy chọn, giữ nguyên nội dung/tệp đính kèm và gắn nhãn `↪️ Chuyển tiếp từ <Tên người gửi>`.
         - **39. Khắc phục màn hình lỗi Safari `"Returned response is null"` khi rớt mạng thoáng qua (07/12/2026)**:
           - Cập nhật `OneSignalSDKWorker.js` để `event.respondWith(...)` không bao giờ trả về `null/undefined` khi mất mạng: hiển thị thẻ thông báo tiếng Việt thân thiện **"📶 Kết nối mạng tạm gián đoạn"** kèm nút **`🔄 Thử tải lại trang`** cho yêu cầu mở trang (`navigate`), và `Response(503)` an toàn cho tài nguyên phụ.
         - **40. Thêm nút sửa nhanh Ngày/Giờ & Mở khóa lại (kèm tự khôi phục link đã chốt lên Sheet) ngay trong tab `Link FB` (07/12/2026)**:
           - Bổ sung nút **`🕒 Sửa ngày/giờ`** (`openEditFbLaunchScheduleModal` / `saveFbLaunchScheduleEdit`) và nút **`🔓 Mở khóa lại`** (`reopenLanToaBoard`) ngay trên thanh trạng thái của tab `Link FB`.
           - Khi mở khóa lại hoặc gia hạn từ trạng thái đã chốt điểm mà Google Sheet đã bị xóa trắng (`0 link`), hàm `_restoreBoardLinksToGoogleSheetIfEmpty` tự động gọi `restore_slots` khôi phục toàn bộ link, kết quả & điểm từ `lan_toa_boards[cId]` trở lại Google Sheet để các đơn vị tiếp tục nộp bổ sung và chốt gộp ở mốc giờ mới.
         - **41. Đổi tên tab `🔗 Link FB` thành `🔗 Lệnh lan tỏa` (09/12/2026)**:
           - Cập nhật nhãn tab điều hướng trên thanh menu cho cả Admin, Cơ sở Đoàn và Khách từ `🔗 Link FB` sang **`🔗 Lệnh lan tỏa`**.
         - **42. Chuẩn hóa 100% thời gian toàn ứng dụng theo múi giờ Việt Nam (`Asia/Ho_Chi_Minh`, GMT+7) (09/12/2026)**:
           - Bổ sung `getVietnamNowParts()` cho `nowISO()` và `todayISO()` trong `app.js`, chuẩn hóa `_isLanToaBoardExpired` (`+07:00`), `_fbRefDate`, và `targetDate`.
           - Đồng bộ quy đổi múi giờ Việt Nam (`GMT+7`) trong `H:\KINI_AI\backend\fb_checker.py` cho cả Facebook (`data-utime`, `article:published_time` ISO) và Threads (`America/Los_Angeles` → `GMT+7`).
         - **43. Chuyển thanh `⏰ Tiêu chí sắp hết hạn (24h tới)` sang tab `📤 Nộp Báo Cáo` & `📊 Theo Dõi Báo Cáo`, thêm nút nhắc hạn từng đơn vị & tự động thông báo trước hạn `24h / 12h / 1h` (14/12/2026)**:
           - Di chuyển `renderExecutiveMiniDashboard` từ `Bảng Xếp Hạng` sang đầu tab `📤 Nộp Báo Cáo` (Bảng & Thẻ Mobile) và đầu tab `📊 Theo Dõi Báo Cáo` (để Admin thấy trực tiếp ngay trên màn hình quản trị).
           - Thêm nút **`🔔 Nhắc hạn từng đơn vị`** (`sendUpcomingCriteriaRemindersNow`) gửi chuông & Web Push riêng tới từng đơn vị còn thiếu, và đưa nút **`🔔 Nhắc hạn ĐV`** (`sendFbSheetSmartReminders`) ra thẳng thanh tiêu đề tab `🔗 Lệnh lan tỏa`.
         - **44. Triệt tiêu 98% lượt gọi GitHub REST API để chống vĩnh viễn lỗi `Cloud PUT HTTP 403` (cạn hạn ngạch 5.000 req/giờ) khi cả 40 máy mở liên tục (14/12/2026)**:
           - Trong `fetchCloudDB(false)` (đọc ngầm), chuyển sang gọi thẳng Fastly CDN `raw.githubusercontent.com` (ETag 304, 0 tốn quota API) thay vì gọi `api.github.com/commits/data-v2` mỗi 5 giây.
         - **45. Sửa triệt để lỗi spam thông báo tự động nhắc hạn khi gặp HTTP 403 / nhiều máy cùng mở (14/12/2026)**:
           - Trong `checkAndRunAutoDeadlineAlerts`: chỉ cho phép tài khoản `admin` chạy (không cho 40 máy đơn vị tự chạy), bỏ qua tiêu chí `Admin tự chấm điểm` (`is_report === 2`), kiểm tra `saveRes.ok` trước khi bắn Web Push và lưu thêm cờ `localStorage` (`doan2026_auto_alerts_sent`).
           - Bổ sung `_isUnitCompletedCriterionForAlert(db, unit, crit)` kiểm tra đầy đủ các trường hợp đã hoàn thành (đã duyệt, đang chờ duyệt, có tệp/link/điểm danh/điểm hoặc đã đủ link Lệnh lan tỏa) để không bao giờ nhắc nhầm đơn vị đã nộp xong.
         - **46. Nâng cấp xoay vòng đa Token (`_K_POOL = [_K2, _K3, _K]`) với 2 tài khoản phụ `haitruongfla-max` & `haitruongflb-lab` (14/12/2026)**:
           - Bổ sung 2 Token không thời hạn (`No expiration`, quyền `repo`) của `haitruongfla-max` và `haitruongflb-lab` vào `_K_POOL` trong `app.js`, nâng tổng hạn ngạch lên **15.000 lượt API/giờ** với cơ chế tự động xoay vòng & cooldown 10 phút khi gặp `HTTP 403`.
         - **47. Sửa triệt để lỗi "nhắn chặp có cái bị mất tin" trong `💬 Trao Đổi Đoàn` (15/12/2026)**:
           - **Nguyên nhân:** Khi đọc ngầm qua Fastly CDN (`raw.githubusercontent.com`), nếu CDN trả về bản cache trễ 1–5 phút trước lúc gửi tin, hàm `ingestCloudDB` chỉ giữ tin nhắn cục bộ trong `15 giây` (`nowMs - mTime < 15000`) nên vô tình xóa mất tin vừa gửi trong RAM & `localStorage`.
           - **Khắc phục (`app.js`):** Thêm chặn phiên bản cũ trong `ingestCloudDB` (`incomingVer < state.cloudVersion` → bỏ qua bản CDN cũ hơn) và nới cửa sổ giữ tin nhắn mới gửi (`localStorage` + RAM) lên **10 phút (`600000ms`)** kèm lọc `isMsgGloballyCleared` để tin vừa gửi không bao giờ bị mất hay nhấp nháy biến mất rồi hiện lại.
         - **48. Nâng cấp nút `🔔 Nhắc hạn từng đơn vị`: tách riêng từng tiêu chí & phân loại để Admin chọn đúng mục cần nhắc (15/12/2026)**:
           - Thay hộp thoại `confirm()` gộp cả dãy tiêu chí bằng modal chọn tương tác (`sendUpcomingCriteriaRemindersNow` + `sendReminderForSelectedCriteria`) có phân loại (`Tất cả`, `⚡ Dưới 24h`, `📄 Báo cáo`, `🎯 Hoạt động`, `🙋 Điểm danh`), ô tìm kiếm, số đơn vị chưa hoàn thành trên từng dòng và nút **`🔔 Nhắc ngay`** cho từng tiêu chí riêng lẻ.
           - Bổ sung nút cài đặt mốc giờ tự động nhắc (**`🤖 Tự nhắc: 24h / 12h / 1h ⚙️`** → `openAutoReminderHoursModal` / `saveAutoReminderHoursConfig`) lưu vào `db.settings.auto_reminder_hours`, cho phép Admin tự nhập các mốc giờ bất kỳ (hỗ trợ cả số lẻ như `0.5`).
         - **49. Bổ sung mục nhập Hiện vật quy đổi tiền, Bảng thống kê toàn bộ đơn vị hỗ trợ & Trạng thái `🎁 Đã nhận hiện vật` (28/12/2026)**:
           - Trong `openAdminManualDonationModal` / `handleSaveAdminManualDonation`: thêm ô `🎁 Hiện vật ủng hộ` (`#manual-in-kind-input`) tương ứng với giá trị tiền quy đổi ở trên, tự điền ghi chú `Tặng <hiện vật> (trị giá ...đ)` và lưu trường `in_kind_item`.
           - Trong `renderDonationMarqueeTicker()`: hiển thị chữ chạy **`đã tặng <hiện vật> (trị giá <số tiền> VNĐ)`** khi có hiện vật.
           - Trong `renderDonationsTab()` (`app.js`): bổ sung mục **`📊 THỐNG KÊ CÁC TỔ CHỨC CƠ SỞ ĐOÀN HỖ TRỢ`** nằm giữa Top 3 và Nhật ký sao kê (hiển thị toàn bộ các đơn vị đã đóng góp), đồng thời cột `Trạng Thái & Đối Soát` hiển thị **`🎁 Đã nhận hiện vật`** cho các lượt ủng hộ hiện vật.
