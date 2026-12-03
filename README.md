# RUBIX 3D — Trải Nghiệm Khối Rubik Siêu Thực & Học Giải 7 Bước

Trang chủ web mô phỏng **khối Rubik 3D 3×3×3 khổng lồ** dựng hoàn toàn bằng **Three.js (`0.170.0` ES Modules)**, kết hợp vật liệu PBR chân thật, âm thanh cơ học Web Audio API, cơn mưa Rubik 3D vật lý 60fps và **Trợ lý Giải Rubik 3D cho người mới chơi**.

## ✨ Tính năng nổi bật

- **Khối Rubik 3D Trung Tâm Siêu Chân Thật (`HeroRubiksCube`)**:
  - Mô hình 27 viên bo vát cạnh (`RoundedBoxGeometry`), lõi cầu cơ học bên trong và 54 mặt màu nổi.
  - Phản chiếu ánh sáng chân thực qua `RoomEnvironment` (`PMREMGenerator`), 3 đèn viền đa sắc và đổ bóng mềm `PCFSoftShadowMap`.
  - Xoay từng tầng mượt mà bằng `Pivot Group` + làm tròn ma trận góc quay trực giao để không bị lệch trục.
  - Kéo trực tiếp từng mặt trên mọi góc nhìn (`Raycaster`) và xoay camera 360° bằng `OrbitControls`.
- **Trợ lý Người Mới & Hướng Dẫn 7 Bước (`SliceGuide3D`)**:
  - Chế độ **Người mới** hiển thị khung sáng và **4 mũi tên 3D chuyển động** trực tiếp trên tầng cần xoay, kèm ký hiệu chuẩn (`U, D, L, R, F, B`) và hướng dẫn tiếng Việt từng bước.
  - Hỗ trợ 3 mức luyện tập (`Dễ • 5`, `Vừa • 10`, `Chuẩn • 20`), kiểm tra từng nước xoay tay theo thời gian thực, `Thực hiện 1 bước` và `Tự giải chậm`.
  - Bảng ký hiệu 6 mặt tương tác và lộ trình học 7 bước LBL kèm sơ đồ SVG và trình mô phỏng công thức 3D trực tiếp.
- **4 Chất Liệu PBR Chuyển Đổi Trực Tiếp**:
  - **Nhựa bóng cổ điển** (`Clearcoat 1.0`)
  - **Neon Cyberpunk** (`Emissive` + `UnrealBloomPass`)
  - **Pha lê mờ** (`Transmission` + `IOR 1.5`)
  - **Carbon nhám** (vân carbon procedural `CanvasTexture` + `BumpMap`)
- **Background Tương Tác & Mưa Rubik 60 FPS (`MiniRubikRain`)**:
  - Bầu trời shader vũ trụ, 190 hạt bokeh lấp lánh và 16 khối Rubik 3D bay lơ lửng phía sau.
  - Nhấp vào khối nền, vùng nền trống hoặc nút **Cơn mưa Rubik** để làm bùng nổ hàng loạt khối Rubik nhỏ li ti rơi theo trọng lực, xoay lộn nhào 3 trục, nảy chạm đáy màn hình rồi thu nhỏ và mờ dần (tối ưu bằng một `InstancedMesh` object pool 280 khối).
- **Âm Thanh Cơ Học Web Audio API & Bảng Xếp Hạng**:
  - Tổng hợp tiếng "tách/cạch" đa tầng, tiếng đúng bước, tiếng bùng nổ mưa Rubik và hợp âm chúc mừng khi giải xong.
  - Bấm giờ, đếm bước và lưu kỷ lục cá nhân tự động qua `localStorage`.

## 📁 Cấu trúc thư mục

- `index.html` — Cấu trúc trang chủ ngữ nghĩa và toàn bộ engine Three.js ES Modules (`<script type="importmap">`).
- `styles.css` — Giao diện Cosmic Glassmorphism, hỗ trợ responsive cho máy tính và điện thoại.
- `README.md` — Tài liệu giới thiệu dự án.
- `.gitignore` — Loại trừ tệp hệ thống và tệp tạm.

## 🚀 Cách chạy trên máy cá nhân

1. Mở trực tiếp tệp `index.html` bằng trình duyệt hiện đại (Chrome, Edge, Firefox) **hoặc** chạy máy chủ tĩnh bất kỳ:
   ```bash
   npx serve .
   ```
2. Để bật **GitHub Pages** sau khi push lên GitHub: vào **Settings → Pages → Source: Deploy from a branch (`main` / `/ (root)`)**.

## ⌨️ Phím tắt nhanh

- `U`, `D`, `L`, `R`, `F`, `B`: Xoay các mặt tương ứng (`Shift + Phím` để đảo chiều).
- `Space`: Kích hoạt Cơn mưa Rubik.
- `Z`: Hoàn tác nước đi trước đó.
- `M`: Bật/tắt âm thanh.
