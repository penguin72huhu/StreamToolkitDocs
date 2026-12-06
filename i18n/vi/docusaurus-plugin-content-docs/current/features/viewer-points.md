---
sidebar_position: 8.3
---

# Điểm người xem

Người xem điểm danh và kiếm điểm khi xem stream của bạn: chat, theo dõi, đăng ký, tặng Bits và quyên góp. Họ có thể dùng điểm để đổi các phần thưởng bạn thiết lập, hoặc chơi mini game (cá cược, máy xèng, xúc xắc và Plinko). Mọi thứ chạy ngay trong ứng dụng: điểm được lưu trên máy tính của bạn và kết quả hiển thị trên OBS.

Twitch và YouTube có danh sách người xem và quy tắc tính điểm riêng. Phần thưởng và trò chơi được dùng chung cho cả hai nền tảng.

:::tip
Bật công tắc bên cạnh **Điểm người xem** ở menu bên trái, sau đó bật **Twitch** và/hoặc **YouTube** trong thẻ **Cài đặt**. Điểm chỉ được cộng khi bạn đang live.
:::

:::info YouTube
Ứng dụng không bao giờ đăng chữ vào chat YouTube. Trên YouTube, mọi kết quả (điểm danh, xem điểm, kết quả trò chơi) chỉ hiển thị trên overlay OBS. YouTube cần [đăng nhập một chạm](../platforms/youtube).
:::

Trang có bảy thẻ: **Cài đặt**, **Nguồn điểm**, **Lệnh**, **Danh sách phần thưởng**, **Trò chơi**, **Người xem** và **Giao diện**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URL nguồn OBS
Sao chép các URL từ **URL nguồn OBS** ở đầu trang và thêm từng URL vào OBS dưới dạng Nguồn trình duyệt. Xem [Cách thêm nguồn trong OBS](../getting-started/obs-source).

| Nguồn | URL | Hiển thị gì |
|---|---|---|
| Điểm danh / Tra cứu điểm | `http://127.0.0.1:7272/points` | Thẻ tích điểm khi người xem điểm danh, và thẻ nhỏ hiển thị kết quả lệnh (kết quả YouTube chỉ hiện ở đây) |
| Bảng xếp hạng | `http://127.0.0.1:7272/points-board?n=10` | Người xem có nhiều điểm nhất, gộp Twitch và YouTube vào một danh sách. `n` đặt số người hiển thị |
| Trò chơi | `http://127.0.0.1:7272/points-games` | Lần lượt từng trò chơi, kèm thông báo trò chơi ở phía trên |
| Danh sách phần thưởng | `http://127.0.0.1:7272/points-rewards` | Tất cả phần thưởng đang bật và giá, luôn hiển thị |

:::warning
Thẻ điểm danh và các trò chơi có phát âm thanh. Hãy tích chọn **Điều khiển âm thanh qua OBS** trong thuộc tính nguồn trình duyệt, nếu không âm thanh sẽ không phát trên luồng trực tiếp.
:::

## Thẻ Cài đặt
- **Tên điểm**: tên gọi điểm của bạn, ví dụ "Bánh quy". Tên này được dùng trong câu trả lời trên chat, trên OBS và trong tiêu đề bảng xếp hạng.
- **Kiểu điểm danh**: chọn một.
  - **Điểm danh mỗi buổi**: mỗi buổi live một lần. Những ngày bạn không live sẽ không làm đứt chuỗi. Live lại trong vòng 30 phút sau khi kết thúc được tính là cùng một buổi.
  - **Điểm danh hằng ngày**: mỗi ngày một lần, dành cho streamer live mỗi ngày. Vào ngày bạn không live, hãy đặt làm ngày tạm nghỉ (xem **Người xem**), nếu không người xem sẽ mất chuỗi.
- **Tự động điểm danh khi chat**: tin nhắn đầu tiên của người xem trong lúc bạn live sẽ tự động điểm danh, không ai cần gõ lệnh điểm danh. Lệnh cũng được tính: người xem có tin nhắn đầu tiên là `!points` sẽ được điểm danh trước, rồi mới thấy tổng điểm mới.
- **Cột mốc điểm danh liên tiếp**: điểm thưởng thêm khi chuỗi điểm danh của người xem đạt các mốc này (mặc định 7, 14 và 28). Sau mốc cuối cùng, cứ thêm N lần liên tiếp lại được thưởng. Bỏ lỡ một lần là chuỗi bị đặt lại.
- **Tài khoản bỏ qua**: các tài khoản không bao giờ điểm danh hay nhận điểm, ví dụ các bot chat khác. Mỗi dòng một tài khoản.

## Nguồn điểm
Đặt số điểm cho mỗi hành động. Twitch và YouTube cài đặt riêng, và nguồn nào cũng có thể tắt.

| Nguồn | Ghi chú |
|---|---|
| Điểm danh mỗi buổi / hằng ngày | Điểm cho mỗi lần điểm danh |
| Tin nhắn chat | Điểm cho mỗi tin nhắn, có hồi chiêu và giới hạn mỗi buổi nên spam không có lợi |
| Theo dõi (Twitch) | Mỗi người chỉ một lần |
| Đăng ký, tặng đăng ký (Twitch) | Tặng đăng ký thì người tặng nhận điểm, không phải người được tặng |
| Bits (Twitch) | Điểm cho mỗi 100 Bits |
| Đăng ký kênh (YouTube) | Chỉ áp dụng cho người để công khai kênh đăng ký |
| Hội viên mới, gia hạn hội viên, hội viên được tặng (YouTube) | Hội viên được tặng thì người tặng nhận điểm |
| Super Chat, Super Sticker (YouTube) | |
| Quyên góp (cổng thanh toán) | Quyên góp qua ECPay, O'Pay, PayPal và Stripe chỉ có biệt danh, nên phần lớn không khớp được với người xem trong chat. Tắt theo mặc định |

**Thưởng theo vai trò** nhân điểm điểm danh và điểm chat cho người đăng ký, hội viên, VIP và mod. Các mức thưởng cộng dồn bằng phép nhân (100 × 120% × 150% = 180).

## Lệnh
Mọi lệnh dùng chung một tiền tố (mặc định `!`). Bạn có thể đổi từ của mọi lệnh. Các lệnh đã được tính năng khác sử dụng (Bot trò chuyện, Yêu cầu bài hát, Quay thưởng) sẽ hiển thị màu đỏ.

| Lệnh | Ai dùng được | Tác dụng |
|---|---|---|
| `!checkin` | Mọi người | Điểm danh (không cần khi bật tự động điểm danh) |
| `!points` | Mọi người | Xem điểm của mình. `!points @tên` để xem điểm của người khác |
| `!redeem tên phần thưởng` | Mọi người | Đổi phần thưởng |
| `!shop` | Mọi người, **chỉ Twitch** | Liệt kê phần thưởng trong chat Twitch. Người xem YouTube xem overlay **Danh sách phần thưởng** |
| `!addpoints @tên 100` | Streamer và mod | Cộng điểm (dùng số âm để trừ điểm) |
| `!setpoints @tên 500` | Streamer và mod | Đặt số điểm của người xem |

Từ lệnh mặc định theo ngôn ngữ của ứng dụng (tiếng Trung cho tiếng Trung Phồn thể / Giản thể, tiếng Anh cho các ngôn ngữ khác). Những từ bạn đã tự đổi sẽ được giữ nguyên.

**Trả lời bằng chữ trên Twitch**: mỗi lệnh có thể trả lời trong chat Twitch; tắt riêng cho từng lệnh. **Hiển thị cả kết quả Twitch trên màn hình OBS** sẽ hiển thị kết quả Twitch trên `/points` nữa.

### Lệnh trò chơi
Danh sách lệnh trò chơi chỉ để xem. Chấm màu xanh khi trò chơi đang bật và màu xám khi tắt. Nhấp **Sửa** để mở trò chơi đó trong thẻ **Trò chơi**.

### Ghim trò chuyện
Tạo một dòng liệt kê các lệnh người xem có thể dùng, sẵn sàng để dán vào chat và ghim. Nhấp **Sao chép** bên cạnh **Twitch** hoặc **YouTube**, gửi vào chat, rồi ghim tin nhắn đó.

- Chỉ liệt kê các lệnh người xem dùng được và đang bật. Lệnh dành cho quản lý không có trong danh sách, lệnh điểm danh bị bỏ khi bật tự động điểm danh, và `!shop` chỉ có trong dòng Twitch.
- Ghi chú màu đỏ sẽ xuất hiện khi dòng vượt quá giới hạn chat (Twitch 500, YouTube 200 ký tự).

## Thẻ Danh sách phần thưởng
### Phần thưởng
Nhấp **+ Thêm** và điền:

- **Tên phần thưởng** và **Giá**
- **Sau khi đổi**:
  - **Thông báo trên OBS (streamer tự thực hiện)**: một thẻ hiện lên trên `/points` và bạn tự thực hiện
  - **Yêu cầu bài hát chen hàng (phát tiếp theo)**: người xem gõ `!redeem tên phần thưởng tên bài hoặc link`; bài hát được đưa lên phát tiếp theo trong [Yêu cầu bài hát](./song-request)
  - **Quay vòng quay một lần**: quay một trong các [vòng quay](./turntable) của bạn
  - **Thêm thời gian cho bộ đếm**: thêm (hoặc bớt) số giây cho một trong các [bộ đếm ngược](./timer) của bạn
- **Mỗi người mỗi buổi live** và **Hồi chiêu** (0 = không giới hạn)
- **Cần streamer duyệt**: lượt đổi sẽ chờ trong **Chờ duyệt** cho đến khi bạn **Duyệt**. **Từ chối** sẽ hoàn lại điểm
- **Chỉ khi đang live**

Mỗi phần thưởng có nút **Thử** để hiển thị thẻ của nó trên OBS (không có gì được thực hiện và không ai bị trừ điểm). Kéo tay cầm ⠿ để sắp xếp lại phần thưởng; overlay danh sách phần thưởng cũng theo cùng thứ tự.

Bên dưới phần thưởng là **Chờ duyệt** và **Lịch sử đổi thưởng**, riêng cho Twitch và YouTube.

### Overlay danh sách phần thưởng
`/points-rewards` hiển thị mọi phần thưởng đang bật cùng giá, và cách đổi bên cạnh tiêu đề. Phần thưởng yêu cầu bài hát có lệnh đầy đủ bên dưới, ví dụ `!redeem Chen bài tên bài hoặc link`. Giao diện được đặt trong thẻ **Giao diện**.

## Thẻ Trò chơi
Bốn trò chơi: **Cá cược**, **Máy xèng**, **Xúc xắc** và **Plinko**. Cài đặt dùng chung cho Twitch và YouTube.

- Trò chơi chỉ hoạt động khi bạn đang live.
- Ứng dụng quyết định mọi kết quả; OBS chỉ phát hoạt ảnh.
- Điểm bị trừ (và được cộng khi thắng) ngay khi trò chơi vào hàng đợi. Mọi trò chơi dùng chung một hàng đợi tối đa 20 lượt; khi đầy, người xem được báo thử lại sau và không bị trừ điểm.
- Mỗi trò chơi có **Cược tối thiểu**, **Cược tối đa** (0 = không giới hạn) và **Hồi chiêu** cho mỗi người xem. Người xem có thể cược `all` (tất cả).
- Trang cài đặt hiển thị **tỷ lệ hoàn trả dài hạn** của mỗi trò chơi. Trên 100% nghĩa là người xem càng chơi càng có nhiều điểm hơn.
- Mỗi trò chơi có nút **Thử** để phát một mẫu trên OBS.

Ở đầu thẻ:

- **Chữ thông báo trò chơi**: phông chữ, màu và cỡ chữ của thông báo phía trên trò chơi trên `/points-games`, ví dụ "Bob: Hàng đợi trò chơi đã đầy". Thông báo luôn ghi rõ lệnh của ai. Nhấp **Thử thông báo** để xem lần lượt các mẫu.
- **Độ trễ kết quả trong chat**: kết quả cá cược, máy xèng và xúc xắc được gửi vào chat Twitch sau khi OBS hiển thị bấy nhiêu giây, để người xem không đọc kết quả trước khi thấy trên stream. Hãy đặt bằng độ trễ stream của bạn (thường 2–10 giây trên Twitch).

Mỗi trò chơi có thẻ **Cài đặt** và **Giao diện**.

### Cá cược
`!gamble 500`. Đặt **tỷ lệ thắng** và số tiền trả khi thắng (cược × tỷ lệ trả). Một đồng xu được tung trên OBS. Giao diện: hình thắng/thua, màu đồng xu và chữ.

### Máy xèng
`!slots 500`. Ba cuộn; ba biểu tượng giống nhau trả cược × hệ số **Bộ ba** của biểu tượng đó, hai biểu tượng giống nhau trả hệ số **Đôi** dùng chung (0 = không trả).

- 3 đến 8 biểu tượng. Mỗi biểu tượng có **Trọng số** (càng cao càng hay xuất hiện); xác suất của từng biểu tượng hiển thị bên cạnh. Đổi hình biểu tượng ngay tại chỗ, hoặc kéo ⠿ để sắp xếp lại.
- Dùng biểu tượng có sẵn hoặc tải lên hình của riêng bạn.
- **Ảnh máy xèng**: máy có sẵn (có thể đổi ba màu), hoặc ảnh PNG 1024 × 1024 của riêng bạn với các lỗ cuộn trong suốt. Nhấp **Tải ảnh mẫu** để xem vị trí các lỗ và chữ.
- Âm thanh quay, tiếng tách khi dừng và nhạc thắng đều có thể bật hoặc tắt. Hệ số có thể hiển thị dưới mỗi biểu tượng.

### Xúc xắc
Một ván tự động mở mỗi N phút khi bạn đang live (mặc định 30), hoặc nhấp **Mở ván ngay**. Người xem đặt cược trong thời gian đặt cược (mặc định 60 giây):

| Cược | Lệnh | Thắng khi ra |
|---|---|---|
| Lẻ / Chẵn | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Tài / Xỉu | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Một số | `!1` đến `!6`, ví dụ `!6 500` | Số đó |

- Người xem có thể đặt nhiều cược trong một ván, tối đa **Tối đa mỗi người mỗi ván**. Đặt tỷ lệ trả cho từng loại cược.
- Trong lúc ván đang diễn ra, các trò chơi khác tạm dừng và người xem được báo thử lại sau ít phút.
- Khi offline, nhấp **Hủy ván này (hoàn tiền cược)** hoặc đóng ứng dụng, mọi cược đều được hoàn lại.
- Cược không có trả lời trong chat. Trên Twitch, việc mở ván và kết quả được thông báo trong chat mỗi thứ một lần.
- Nhạc chờ (8 bản có sẵn hoặc không dùng, có chỉnh âm lượng) và âm thanh tung xúc xắc.

### Plinko
`!plinko 500`. Quả bóng rơi qua 8–12 hàng chốt và trả cược × hệ số của ô mà nó rơi vào. Ô ở rìa hiếm, ô ở giữa phổ biến; bạn tự đặt hệ số cho từng ô. Một người xem có thể thả tối đa 5 quả bóng cùng lúc, và người chơi kế tiếp trong hàng không phải chờ bảng đóng rồi mở lại. Plinko không bao giờ trả lời trong chat.

## Thẻ Người xem
Tìm người xem, sửa điểm thủ công và xem chuỗi điểm danh của từng người xem.

- **Ngày tạm nghỉ** (điểm danh hằng ngày): đánh dấu ngày không ai có thể điểm danh (không live, bị cấm, mất điện). Người xem bỏ lỡ ngày đó vẫn giữ chuỗi. Tối đa 14 ngày trước.
- **Buổi live không tính chuỗi** (điểm danh mỗi buổi): tích chọn các buổi live chỉ dành cho hội viên hoặc người đăng ký. Người xem bỏ lỡ các buổi đó vẫn giữ chuỗi.

Dữ liệu người xem được lưu trong một tệp riêng và được sao lưu mỗi lần bạn bắt đầu live (giữ 7 bản sao lưu gần nhất). Nếu không đọc được tệp, bản sao lưu mới nhất sẽ được tải và ứng dụng sẽ báo cho bạn.

## Thẻ Giao diện
Chọn **Điểm danh / Tra cứu điểm**, **Bảng xếp hạng** hoặc **Danh sách phần thưởng** ở phía trên. Mỗi mục có bản xem trước, phông chữ, màu và cỡ chữ cho từng loại chữ, màu nền và CSS tùy chỉnh. **Khôi phục mặc định** đưa giao diện về như cũ.

Cả ba đều có thể chia sẻ dưới dạng [chủ đề giao diện](./themes) và áp dụng từ Steam Workshop. Trò chơi có thẻ **Giao diện** riêng trong thẻ **Trò chơi** và không thuộc chủ đề.

:::info Giới hạn phiên bản dùng thử
- Chỉ bật được một trò chơi mỗi lúc
- Máy xèng không dùng được hình của riêng bạn (biểu tượng hoặc ảnh máy xèng)
- Chỉ 1 phần thưởng
- Nhạc chờ xúc xắc: chỉ dùng bài có sẵn
- Không đổi được tên điểm (chỉ dùng tên mặc định)
- Không có CSS tùy chỉnh và không áp dụng được chủ đề
- Overlay hiển thị hình mờ: trên overlay điểm danh và trò chơi khi đang hiển thị nội dung, và cứ vài phút một lần trên bảng xếp hạng và danh sách phần thưởng

Xem [So sánh phiên bản dùng thử / phiên bản chính thức](../getting-started/trial-comparison).
:::
