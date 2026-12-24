# 🐱 CatBot: Hướng dẫn sử dụng

CatBot là chú mèo robot biết nói chuyện bằng giọng nói (tiếng Việt và tiếng Anh). Màn hình
của mèo chủ yếu hiện **đôi mắt và biểu tượng**, gần như không có chữ. Bảng
[Ý nghĩa màn hình](#7-ý-nghĩa-màn-hình) giải thích từng hình.

- [1. Kết nối WiFi lần đầu](#1-kết-nối-wifi-lần-đầu)
- [2. Những lần bật sau](#2-những-lần-bật-sau)
- [3. Khi mất WiFi](#3-khi-mất-wifi)
- [4. Đổi hoặc xoá WiFi](#4-đổi-hoặc-xoá-wifi)
- [5. Nói chuyện với mèo](#5-nói-chuyện-với-mèo)
- [6. Nút bấm và cảm ứng](#6-nút-bấm-và-cảm-ứng)
- [7. Ý nghĩa màn hình](#7-ý-nghĩa-màn-hình)
- [8. Pin](#8-pin)
- [9. Cập nhật phần mềm](#9-cập-nhật-phần-mềm)
- [10. Xử lý sự cố](#10-xử-lý-sự-cố)

> Mèo đã được cài sẵn "bộ não" AI, bạn **không cần** đăng ký hay nhập mã gì. Chỉ cần kết
> nối WiFi là dùng được.

---

## 1. Kết nối WiFi lần đầu

Bạn cần: WiFi nhà loại **2.4 GHz** (mèo không bắt được WiFi 5 GHz) và một chiếc điện thoại.

**Bước 1: Bật mèo.** Đừng chạm vào đầu mèo lúc bật. Lần đầu chưa có WiFi, dưới mắt mèo hiện
**biểu tượng phát sóng**: mèo đang phát WiFi riêng để bạn cài đặt.

<img src="docs/screens/setup.png" width="264" alt="Chế độ cài WiFi">

**Bước 2: Cho điện thoại vào WiFi của mèo.** Vào *Cài đặt → WiFi* trên điện thoại, chọn mạng
**`CatBot-XXXX`** (XXXX là 4 ký tự riêng của từng con mèo), nhập mật khẩu **`12345678`**.

> Điện thoại có thể báo *"Mạng không có Internet"*. Bấm **"Giữ kết nối"** hoặc **"Vẫn dùng
> mạng này"**, vì đây là mạng riêng của mèo nên không có Internet là bình thường.

**Bước 3: Mở trang cài đặt (cổng captive).**
- **Android:** một thông báo *"Đăng nhập vào mạng"* sẽ hiện ra. Bấm vào thông báo đó.
- **iPhone:** trang cài đặt tự bật lên sau vài giây.
- **Không thấy gì?** Mở trình duyệt (Chrome, Safari) và gõ **`192.168.4.1`**.

**Bước 4: Chọn WiFi nhà.** Trên trang cài đặt:
1. Mục **Mạng WiFi**: chọn tên WiFi nhà bạn trong danh sách (bấm ↻ để quét lại).
2. Nhập **mật khẩu WiFi**.
3. Bấm **"Lưu & kết nối"**. Mục *"Cài đặt AI (dành cho chủ máy)"* để nguyên, không cần mở.

**Bước 5: Chờ khoảng 15 giây.** Màn hình mèo hiện sóng WiFi chạy lên dần:

<img src="docs/screens/wifi_testing.png" width="264" alt="Đang thử WiFi">

- ✅ **Thành công:** mèo kêu vui, đôi mắt hiện lại, trang web báo *đã kết nối*. WiFi
  `CatBot-XXXX` tự tắt sau vài giây và điện thoại quay về WiFi nhà.
- ❌ **Sai mật khẩu:** mèo kêu buồn, mắt buồn, dưới mắt hiện **WiFi gạch chéo nhấp nháy**,
  trang web báo lỗi. Nhập lại mật khẩu rồi bấm Lưu.

  <img src="docs/screens/setup_failed.png" width="264" alt="Sai WiFi">

---

## 2. Những lần bật sau

Mèo **nhớ WiFi** và tự kết nối, bạn không phải làm gì. Trong lúc kết nối, biểu tượng WiFi ở
góc trái trên **nhấp nhô**; kết nối xong nó hiện **số vạch sóng** (càng nhiều vạch, sóng càng mạnh).

| Đang kết nối | Đã kết nối |
|---|---|
| <img src="docs/screens/connecting.png" width="220"> | <img src="docs/screens/idle.png" width="220"> |

Mèo vẫn nhớ WiFi sau khi tắt nguồn, hết pin hay cập nhật phần mềm. Mèo chỉ quên WiFi khi bạn
xoá (mục 4).

---

## 3. Khi mất WiFi

Ví dụ router bị tắt hoặc mèo ở quá xa router. Mèo **tự xử lý**, báo bằng **hình và tiếng
kêu**. Mèo không nói được lúc này vì nói chuyện cần Internet.

| Thời gian mất WiFi | Mèo làm gì | Màn hình |
|---|---|---|
| Ngay lập tức | Biểu tượng WiFi ở góc **gạch chéo, nhấp nháy**. Mèo thử kết nối lại **mỗi 10 giây**, mỗi lần chờ tối đa 15 giây. | <img src="docs/screens/wifi_lost.png" width="200"> |
| Sau **30 giây** | Mèo **kêu một tiếng báo**, mắt **buồn**, biểu tượng WiFi gạch chéo hiện ở dưới trong 3 giây. Mèo vẫn tiếp tục thử lại. | |
| Sau **5 phút** | Mèo **tự bật lại chế độ cài WiFi** (biểu tượng phát sóng như mục 1) để bạn đổi sang mạng khác nếu cần. Mèo **vẫn âm thầm thử lại mạng cũ mỗi 30 giây**. | <img src="docs/screens/setup.png" width="200"> |
| Mạng có lại | Mèo **tự kết nối lại**, kêu vui, trở về mặt mèo, không cần bạn làm gì. | <img src="docs/screens/idle.png" width="200"> |

> Trong lúc bạn đang dùng điện thoại vào trang cài đặt, mèo tạm ngừng thử mạng cũ để không
> làm rớt kết nối của bạn.

---

## 4. Đổi hoặc xoá WiFi

**Giữ nút bên hông khoảng 4 giây.** Màn hình hiện thanh chạy dần:

<img src="docs/screens/wifi_reset.png" width="264" alt="Giữ nút để xoá WiFi">

- Giữ đến khi thanh đầy: mèo **xoá WiFi đã lưu** và vào chế độ cài WiFi. Làm lại từ **Bước 2** của mục 1.
- Nhả tay trước khi thanh đầy: **huỷ**, không mất gì.

Mèo chỉ xoá WiFi. **Âm lượng** và **bộ não AI** vẫn giữ nguyên.

---

## 5. Nói chuyện với mèo

1. **Chạm nhẹ lên đầu mèo.** Mèo kêu "chiếp", góc trái hiện **micro**: mèo đang nghe.
2. **Nói bình thường**, ví dụ: *"Chào mèo, kể chuyện cười đi!"*
3. **Nói xong thì im khoảng 1 giây.** Mèo trả lời, góc trái hiện **đám mây** (đang nói
   chuyện với AI), mắt đổi theo cảm xúc của câu trả lời.
4. Mèo nói xong sẽ **tự nghe tiếp**, cứ thế nói chuyện qua lại.

| Đang nghe | Đang trả lời |
|---|---|
| <img src="docs/screens/listening.png" width="220"> | <img src="docs/screens/speaking.png" width="220"> |

| Muốn… | Làm thế này |
|---|---|
| Ngắt lời mèo | Chạm đầu khi mèo đang nói, mèo im và nghe bạn ngay |
| Kết thúc trò chuyện | Chạm đầu khi mèo đang nghe, hoặc im lặng khoảng 8 giây |
| Nói tiếng Anh | Cứ nói tiếng Anh, mèo sẽ trả lời bằng tiếng Anh |

💡 Nói rõ, cách mèo khoảng 30–50 cm. Phòng ồn quá thì mèo khó nghe ra lúc bạn nói xong.

---

## 6. Nút bấm và cảm ứng

### Nút bên hông
| Thao tác | Tác dụng |
|---|---|
| **Bấm 1 lần** | 🔊 To hơn (+10%) |
| **Bấm nhanh 2 lần** | 🔉 Nhỏ hơn (−10%). Về 0% là tắt tiếng |
| **Giữ 4 giây** | Xoá WiFi, mở màn hình cài đặt (mục 4) |

Mỗi lần chỉnh âm lượng, phía dưới màn hình hiện **loa và thanh mức âm**, mèo kêu "bíp" cho bạn
nghe thử. Mức âm lượng được lưu lại. Khi **tắt tiếng**, góc phải luôn hiện loa gạch chéo.

| Âm lượng 70% | Tắt tiếng |
|---|---|
| <img src="docs/screens/volume70.png" width="220"> | <img src="docs/screens/volume0.png" width="220"> |

Nút này **không** khởi động lại mèo. Nút khởi động lại (reset) là nút nhỏ riêng trên bo mạch.

### Đầu mèo (cảm ứng)
| Thao tác | Mèo sẽ… |
|---|---|
| **Chạm 1 lần** | Bắt đầu hoặc kết thúc nói chuyện |
| **Chạm nhanh 2 lần** | Ngạc nhiên, kêu "meo" |
| **Vuốt hoặc giữ tay trên đầu** | Mắt trái tim, kêu gừ gừ 💕 |

Để mèo một mình khoảng 1 phút, mèo sẽ buồn ngủ. Chạm hoặc bấm nút để mèo tỉnh.

---

## 7. Ý nghĩa màn hình

### Biểu tượng ở góc (luôn hiện cùng đôi mắt)
| Vị trí | Biểu tượng | Ý nghĩa |
|---|---|---|
| Trái trên | Sóng WiFi 1–3 vạch | Đã kết nối, vạch càng nhiều sóng càng mạnh |
| Trái trên | Sóng WiFi nhấp nhô | Đang kết nối |
| Trái trên | WiFi gạch chéo nhấp nháy | Mất WiFi, đang thử lại |
| Trái trên + dưới mắt | Biểu tượng phát sóng | Chế độ cài WiFi: vào mạng `CatBot-XXXX` để cài |
| Trái giữa | Micro | Mèo đang nghe bạn nói |
| Trái giữa | Đám mây | Đang nói chuyện với AI |
| Phải trên | Pin | Mức pin; nhấp nháy là pin yếu |
| Phải giữa | Loa gạch chéo | Đang tắt tiếng |

### Thông báo ngắn ở dưới (mắt vẫn hiện, tự tắt sau vài giây)
| Hình | Ý nghĩa |
|---|---|
| <img src="docs/screens/volume70.png" width="200"> | Vừa chỉnh âm lượng |
| <img src="docs/screens/ai_error.png" width="200"> | **Mây gạch chéo:** không nói chuyện được với AI (mạng chập chờn hoặc hết lượt trong ngày). Chạm đầu để thử lại |
| <img src="docs/screens/wifi_lost.png" width="200"> | **WiFi gạch chéo:** mất WiFi hơn 30 giây |
| <img src="docs/screens/battery_low.png" width="200"> | **Pin nhấp nháy:** pin yếu, hãy thay pin hoặc cắm sạc |
| <img src="docs/screens/setup.png" width="200"> | **Phát sóng:** chế độ cài WiFi (mục 1) |
| <img src="docs/screens/setup_failed.png" width="200"> | **WiFi gạch chéo khi đang cài:** sai mật khẩu WiFi, nhập lại |

### Biểu cảm của mèo
| Hình | Ý nghĩa |
|---|---|
| <img src="docs/screens/idle.png" width="200"> | Bình thường, sẵn sàng |
| <img src="docs/screens/love.png" width="200"> | Đang được vuốt ve |
| <img src="docs/screens/sleepy.png" width="200"> | Buồn ngủ (không ai chơi khoảng 1 phút) |
| <img src="docs/screens/wifi_lost.png" width="200"> | Mắt buồn: mất WiFi lâu, pin yếu hoặc vừa gặp lỗi |

### Màn hình toàn phần
| Hình | Ý nghĩa |
|---|---|
| <img src="docs/screens/wifi_testing.png" width="200"> | Đang thử WiFi vừa nhập |
| <img src="docs/screens/wifi_reset.png" width="200"> | Đang giữ nút để xoá WiFi |
| <img src="docs/screens/updating.png" width="200"> | Đang cập nhật phần mềm, **đừng tắt nguồn** |
| <img src="docs/screens/update_done.png" width="200"> | Cập nhật xong, mèo tự khởi động lại |
| <img src="docs/screens/update_failed.png" width="200"> | Cập nhật lỗi, mèo sẽ tự thử lại sau |
| <img src="docs/screens/battery_empty.png" width="200"> | Hết pin, mèo đi ngủ |

---

## 8. Pin

- Biểu tượng pin ở góc phải trên cho biết mức pin.
- **Pin yếu (khoảng 15%):** mèo kêu báo, mắt buồn, pin nhấp nháy. Hãy thay pin hoặc cắm cáp USB-C.
- **Gần cạn (khoảng 3%):** mèo hiện pin rỗng kèm "Zz" rồi tự tắt để bảo vệ pin. Thay pin hoặc
  cắm sạc, rồi **bấm nút bên hông** để đánh thức.
- Nên dùng **pin alkaline**. Pin sạc NiMH có điện áp thấp hơn nên mèo có thể tắt sớm khi nói to.

---

## 9. Cập nhật phần mềm

Mèo **tự cập nhật** qua Internet, bạn không phải làm gì:
- Mèo chỉ cập nhật lúc **rảnh** (không nói chuyện) và khi **pin trên 30%**.
- Màn hình hiện **mũi tên tải xuống và thanh tiến trình**, mất khoảng 1 phút, xong hiện
  **dấu tích** rồi mèo tự khởi động lại.
- ⚠️ **Đừng tắt nguồn khi đang cập nhật.** Nếu lỡ tắt cũng không sao: mèo giữ bản cũ và lần sau
  tự cập nhật lại. Nếu bản mới có lỗi, mèo tự quay về bản cũ.

Danh sách phiên bản: mục **[Releases](../../releases)** của trang này.

---

## 10. Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy WiFi `CatBot-XXXX` | Giữ nút bên hông 4 giây để mở lại chế độ cài đặt |
| Đã vào WiFi mèo nhưng không thấy trang cài đặt | Mở trình duyệt, gõ `192.168.4.1`. Tắt dữ liệu di động nếu điện thoại cứ chuyển sang 4G |
| Đang cài WiFi thì hiện WiFi gạch chéo | Sai mật khẩu WiFi nhà, hoặc WiFi là loại 5 GHz. Nhập lại |
| WiFi gạch chéo nhấp nháy mãi | Router tắt hoặc mèo ở quá xa. Đưa mèo lại gần router; sau 5 phút mèo tự bật chế độ cài WiFi để bạn đổi mạng |
| Chạm đầu nhưng mèo chỉ kêu "meo" | Mèo chưa có Internet (xem biểu tượng WiFi), hoặc chưa được cài bộ não AI (liên hệ người bán) |
| Hiện mây gạch chéo | Mạng chập chờn hoặc hết lượt AI trong ngày. Chạm đầu để thử lại, hoặc để một lúc |
| Mèo không nghe ra lúc mình nói xong | Nói gần hơn, giảm tiếng ồn, nói xong im hẳn khoảng 1 giây |
| Chạm đầu không ăn, hoặc tự nhận chạm | Tắt rồi bật lại mèo, **không chạm vào đầu lúc bật** |
| Màn hình tối hẳn ngay sau khi bật | Có thể bạn đã giữ nút bên hông lúc cắm nguồn. Nhả nút, rút nguồn rồi cắm lại |
| Mèo tự tắt | Hết pin: thay pin hoặc cắm sạc, rồi bấm nút bên hông |

---

<details>
<summary>Dành cho chủ máy: cài bộ não AI (Gemini)</summary>

1. Tạo API key miễn phí tại <https://aistudio.google.com/apikey> (không cần thẻ thanh toán).
2. Đưa mèo vào chế độ cài đặt (giữ nút 4 giây), vào trang `192.168.4.1`.
3. Mở mục **"Cài đặt AI (dành cho chủ máy)"**, chọn **Gemini**, dán key, chọn WiFi rồi Lưu.

Key chỉ lưu trong chip của mèo, không có trong phần mềm và không bao giờ hiện ra lại trên trang
cài đặt. Xoá WiFi không xoá key.
</details>

<sub>Trang này chỉ chứa phần mềm đã đóng gói (`firmware.bin`) để mèo tự cập nhật, không có mã nguồn.</sub>
