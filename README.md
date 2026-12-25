<p align="center">
  <img src="https://mix.minhhien.vn/img/og-image-1.11.0.png" alt="MHS Mix - hướng dẫn sử dụng" width="800">
</p>

# MHS Mix

Phần mềm trộn hình và tiếng trực tiếp cho hội thảo, sự kiện và livestream trên Windows. Canvas kích thước tuỳ ý, số output không giới hạn và giữ nguyên chất lượng hình.

**[⬇ Tải MHS Mix bản mới nhất](https://github.com/bahien01/mhs-mix-releases/releases/latest/download/MHS_MIX_Setup.exe)** (bộ cài Windows 10 / 11, 64-bit) · [Mọi phiên bản](https://github.com/bahien01/mhs-mix-releases/releases) · **[Hướng dẫn sử dụng đầy đủ](https://mix.minhhien.vn/)**

> Repo này chỉ chứa các bản phát hành (bộ cài và thông tin cập nhật). Mã nguồn không ở đây.

## Có gì mới ở bản 1.11.0

- **Giao diện riêng cho canvas dọc** (vd 1080x1920): input bên trái, Preview / Program và âm thanh bên phải, hai khung hình to hơn hẳn. Mix tự đổi theo canvas; canvas ngang giữ như cũ.
- **Ô input dạng dọc**: hình đứng bên trái, các nút bên phải.
- **Đảo ngược hiệu ứng** cho chữ / lower third: tick một lần, khi tắt chữ biến mất đúng theo chiều ngược lại lúc vào.
- Khung Preview / Program hẹp vẫn luôn thấy thời gian còn lại của video.

<p align="center">
  <img src="https://mix.minhhien.vn/img/main-doc.png" alt="Màn hình chính với canvas dọc 1080x1920" width="80%">
</p>

### Bản 1.10.0

- **Giao diện mới**: Preview / Program trải hết chiều ngang, input và âm thanh nằm dưới; kéo vạch để chia chỗ.
- **Mixer fader dọc**, tách được thành cửa sổ riêng.
- **Chia tab cho input**: một input nằm được ở nhiều tab.
- **Chữ chạy (ticker) và after credit**: 4 hướng, chỉnh tốc độ, số lần lặp.
- **Thiết kế chữ gọn trong một trang**: có hoàn tác, bảng nội dung dán từ Excel, kho 61 mẫu.

<p align="center">
  <img src="https://mix.minhhien.vn/img/title-designer.png" alt="Trang thiết kế chữ / lower third" width="48%">
  <img src="https://mix.minhhien.vn/img/title-templates.png" alt="Kho mẫu chữ" width="48%">
</p>

### Bản 1.9.0 – 1.9.2

- **Hết rớt khung khi live và ghi hình** do khung xem trên giao diện; có nhật ký `stream.log` để tìm nguyên nhân khi có sự cố.
- **Layer có viền màu và bo góc**; trang Layer gọn, có khung xem trực tiếp, nút xoay 90°.
- **Zoom**: chỉ cần bấm "Đăng nhập Zoom", không phải tạo app riêng.
- **Camera ảo**: Windows 10 có sẵn 4 camera kể cả khi chưa mở Mix; Windows 11 theo đúng kích thước / tốc độ khung mới.

### Bản 1.8.5 – 1.8.9

- **Output ra màn hình / LED không còn bị đứng hình**: Mix tự kiểm tra và tự dựng lại; máy không ngủ, màn không tắt khi Mix chạy.
- **Đổi nguồn input (change source)**: giữ nguyên số, tên, layer, chỉnh màu, phím tắt.
- **Phím tắt bám theo input** khi kéo đổi chỗ.
- **Camera tự kết nối lại** khi mất tín hiệu.
- **Xoay Z 90°** (camera ngang trên canvas 9:16) phủ kín khung; làm mịn da AI bám theo khuôn mặt nhanh hơn.
- **Color correction và effect từng input**: kiểu Lumetri, có curves, bánh xe màu, HSL Secondary, làm mờ, LUT `.cube` / `.3dl`.

<details>
<summary><b>Các bản cũ hơn (1.8.0 – 1.8.4)</b></summary>

### Bản 1.8.4

- **Thao tác trực tiếp trên input trang web**: chuột phải lên ô input web → "Thao tác trên trang web..." (hoặc ⚙ Cài đặt input → trang Trang web). Bấm, kéo, lăn chuột và gõ phím vào trang như trên trình duyệt (gõ tiếng Việt bằng Unikey / EVKey được) để đăng nhập, bấm nút, nhập tên, chọn mục. Hiện ngay trên input, kể cả khi đang lên sóng. Ô chọn xổ xuống hiện đúng, con trỏ đổi theo trang, link tab mới mở ngay trong input.
- **Tiếng của trang web vào bàn trộn**: sửa lỗi tiếng trang web (video, nhạc trên trang) không vào được Mix. Tiếng chỉ đi qua bàn trộn (fader, mute, bus, record, livestream), không phát thẳng ra loa máy tính. Kênh tiếng có sẵn từ đầu.

### Bản 1.8.3

- **Delay tiếng cho input thiết bị âm thanh** (micro, soundcard, tiếng máy tính, card ASIO): 0 – 5000 ms, để khớp tiếng với hình đến chậm hơn (camera qua bộ chuyển đổi, mạng, màn LED) hoặc với loa ở xa. ⚙ Cài đặt input → trang **Delay**: kéo thanh trượt, gõ số ms hoặc bấm nút nhanh 40 / 80 / 120 / 200 / 500 ms.
- Đổi được khi đang lên sóng, không bị tiếng "bụp". Ô input hiện ⏳ kèm số ms khi đang có delay. Lưu cùng project. Đồng hồ đo, tai nghe, mọi bus, record và livestream đều nhận tiếng đã trễ.

<p align="center">
  <img src="https://mix.minhhien.vn/img/input-delay.png" alt="Trang Delay của input micro" width="70%">
</p>

### Bản 1.8.2

- **Sửa lỗi cập nhật**: bản 1.8.0 / 1.8.1 bấm "Cập nhật ngay" bị báo "Một file của bản cũ vẫn đang được dùng". Bấm cập nhật lại là lên 1.8.2 bình thường, Mix tự cài và mở lại đúng project. Nếu vẫn không được, thông báo ghi rõ phần mềm nào đang giữ thư mục Mix.
- Bản 1.8.2 gồm mọi thay đổi của 1.8.1 bên dưới.

### Bản 1.8.1

- **Ẩn con trỏ chuột khi chụp màn hình / cửa sổ**: chuột phải lên ô input → "Hiện con trỏ chuột", bỏ tích là ẩn ngay, kể cả khi input đang lên sóng (hoặc ⚙ Cài đặt input → trang Chụp màn hình / Chụp cửa sổ). Màn hình đứng yên cũng ẩn ngay. Mặc định vẫn hiện; lựa chọn lưu cùng project.
- **Color key giữ trọn màu trắng, xám, đen**: sửa lỗi lấy màu bằng "Chọn màu trên hình" trên phông xanh hơi nhạt làm áo trắng, chữ trắng bị trong suốt một phần. Nút Xanh lá / Xanh dương key như cũ.

### Bản 1.8.0

- **Color key cho từng input**: key phông xanh lá / xanh dương hoặc một màu bất kỳ. Bấm thẳng lên hình để lấy màu. Tách màu mép như bộ key chuyên nghiệp: tóc, ngón tay giữ trọn, không còn viền đen.
- **Làm mịn da theo vùng màu**: chọn AI nhận khuôn mặt (như trước) hoặc làm mịn mọi chỗ có màu da đã chọn, không trễ hình.
- **Play / pause cho input trực tiếp**: camera capture, luồng mạng, NDI, card Blackmagic. Pause giữ khung hình cuối, tiếng nhỏ dần rồi tắt.
- **Camera ảo**: chạy cả Windows 10 (không cần quyền admin); thêm / bớt tới 16 camera, mỗi camera lấy một output; fps theo canvas.
- **Tự cập nhật**: có bản mới thì thanh công cụ hiện nút báo, bấm là tải, cài và mở lại đúng project đang làm.

Đang dùng 1.7.1 trở về trước: tải bộ cài ở trên và cài đè một lần. Từ 1.8.0 trở đi Mix tự báo khi có bản mới.

<p align="center">
  <img src="https://mix.minhhien.vn/img/input-key.png" alt="Trang Color key" width="48%">
  <img src="https://mix.minhhien.vn/img/input-beauty-color.png" alt="Làm mịn da theo vùng màu" width="48%">
</p>

</details>

## Tính năng

| | |
|---|---|
| **Input** | Video (giải mã GPU, Mark In / Out, lặp, Auto), danh sách phát, DeckLink SDI / HDMI, capture USB / webcam, NDI, Zoom (mỗi người một input sạch), luồng mạng RTSP / SRT / RTMP / HLS, micro / soundcard / ASIO / tiếng máy tính, ảnh, PowerPoint, chữ / lower third, chữ chạy, đồng hồ, trang web (thao tác chuột / phím, có tiếng), màu, test pattern, chụp màn hình / cửa sổ (ẩn / hiện con trỏ chuột) |
| **Mỗi input** | Layer và transform (hình trong hình, xoay 3D, crop, viền, bo góc), làm mịn da (AI hoặc vùng màu), color key, color correction, làm mờ, LUT, trigger theo thời gian và sự kiện |
| **Giao diện** | Tự đổi bố cục theo canvas ngang / dọc, kéo vạch chia chỗ, chia tab cho input, mixer tách thành cửa sổ riêng |
| **Chuyển cảnh** | CUT, FADE, Quick Play, 4 lớp overlay; đổi riêng một output mà không động vào Program |
| **Output** | Không giới hạn, mỗi output một độ phân giải và nguồn riêng (Program, Preview, một input, Multiview); slice ghép màn LED; ra màn hình, card Blackmagic, NDI, camera ảo |
| **Âm thanh** | Master, tai nghe và 7 bus A–G, mỗi bus một thiết bị ra; delay tiếng 0–5000 ms, gain, lọc trầm, gate, EQ 31 băng có RTA, compressor, plugin VST3, send riêng từng bus, tiếng theo hình (AFV) |
| **Record / livestream** | Nhiều luồng song song; NVIDIA NVENC, Intel Quick Sync hoặc CPU; MP4 an toàn khi mất điện, MKV, MOV; YouTube, Facebook, RTMP / RTMPS, SRT; chịu mạng yếu, tự nối lại, tự hạ / tăng bitrate; nhiều nền tảng dùng chung một encoder |
| **Điều khiển** | Phím tắt theo danh mục, bàn MIDI (nút, fader, knob tua timeline, đèn nút theo trạng thái thật), Stream Deck; đèn tally Naya, giả lập ATEM, vMix TCP |
| **Project** | Lưu toàn bộ vào một file `.mixproj`, tự lưu mỗi 20 giây, khôi phục khi tắt đột ngột |

<p align="center">
  <img src="https://mix.minhhien.vn/img/main.png?v=1.11.0" alt="Màn hình chính của MHS Mix" width="100%">
</p>

## Yêu cầu máy

- Windows 10 / 11 bản 64-bit.
- Card NVIDIA, driver 58x trở lên. Mọi việc xử lý hình chạy trên card đồ hoạ; NVENC dùng để record và livestream.
- Máy có GPU Intel tích hợp có thể dùng Quick Sync để mã hoá, để card NVIDIA rảnh cho việc trộn hình.

| Dùng | Cần cài thêm |
|---|---|
| NDI vào / ra | NDI 6 Runtime |
| Card Blackmagic | Desktop Video 14.5 trở lên |
| PowerPoint | Microsoft PowerPoint |
| Camera ảo | Windows 11: bấm "Cài camera ảo" lần đầu, đồng ý UAC. Windows 10: có sẵn sau khi cài Mix |
| Zoom | Tài khoản Zoom, bấm "Đăng nhập Zoom" |
| Bàn MIDI | Driver của hãng (đa số bàn cắm USB là chạy) |

## Cài đặt

1. Tải `MHS_MIX_Setup.exe` ở trên (hoặc ở mục **Assets** của [bản mới nhất](https://github.com/bahien01/mhs-mix-releases/releases/latest)).
2. Chạy bộ cài. Bộ cài đã có sẵn .NET và Visual C++ runtime, không cần quyền admin, cài cho tài khoản Windows hiện tại.
3. Cài đè lên bản cũ được; project và cài đặt giữ nguyên.

Gỡ trong Settings → Apps. Dữ liệu riêng ở `%LOCALAPPDATA%\Mix` được giữ lại.

## Cập nhật

Từ bản 1.8.0, Mix tự kiểm tra bản mới 30 giây sau khi mở, rồi 6 giờ một lần. Có bản mới thì thanh công cụ hiện nút **🔔 Có bản mới**, không bật hộp thoại chen ngang lúc đang chạy chương trình. Bấm nút để xem ghi chú thay đổi rồi chọn **Cập nhật ngay**, **Để sau** hoặc **Bỏ qua bản này**. Menu **Project → Kiểm tra cập nhật…** kiểm tra bất cứ lúc nào.

- Bộ cài được kiểm tra chữ ký số và mã kiểm tra trước khi cài; file bị sửa sẽ bị từ chối.
- Không cập nhật được khi đang record, livestream hoặc bật camera ảo. Cài lỗi thì bản cũ vẫn giữ nguyên.

## Hỗ trợ

- Hướng dẫn sử dụng đầy đủ, kèm ảnh từng cửa sổ và bảng xử lý sự cố: **https://mix.minhhien.vn/**
- Khi Mix gặp lỗi, gửi kèm file `%LOCALAPPDATA%\Mix\error.log` (thêm `stream.log` nếu lỗi khi livestream / ghi hình, `output.log` nếu lỗi output ra màn hình / LED, `midi.log` nếu lỗi bàn MIDI).

© 2026 Minh Hien Solutions
