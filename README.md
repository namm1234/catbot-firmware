# 🐱 CatBot: Hướng dẫn sử dụng

CatBot là chú mèo robot biết nói chuyện. Mèo có đôi mắt biểu cảm trên màn hình, nghe bạn
nói và trả lời bằng giọng nói, nói được tiếng Việt lẫn tiếng Anh. Phần mềm của mèo tự cập
nhật qua Internet.

- [1. Lần đầu sử dụng](#1-lần-đầu-sử-dụng)
- [2. Nói chuyện với mèo](#2-nói-chuyện-với-mèo)
- [3. Nút bấm và cảm ứng](#3-nút-bấm-và-cảm-ứng)
- [4. Pin](#4-pin)
- [5. Cập nhật phần mềm](#5-cập-nhật-phần-mềm)
- [6. Xử lý sự cố](#6-xử-lý-sự-cố)

---

## 1. Lần đầu sử dụng

Bạn cần: một mạng WiFi **2.4 GHz** có Internet, và một điện thoại hoặc máy tính.

### Bước 1: Lấy "chìa khoá" Gemini (miễn phí, làm một lần)
Mèo dùng trí tuệ nhân tạo Google Gemini để nói chuyện.
1. Vào **https://aistudio.google.com/apikey** và đăng nhập bằng tài khoản Google.
2. Bấm **Create API key**. Nếu được hỏi chọn project thì chọn project bất kỳ.
3. Bấm **Copy** để sao chép key. Key là một chuỗi dài bắt đầu bằng `AIza…` hoặc `AQ.…`.

> ⚠️ Không cần nhập thẻ thanh toán. Nếu trang web đòi "billing" thì bấm đóng, gói miễn phí
> là đủ dùng. Giữ key cho riêng mình, đừng chia sẻ.

### Bước 2: Kết nối WiFi cho mèo
1. Bật nguồn mèo. **Đừng chạm vào đầu mèo lúc bật**, vì mèo đo cảm ứng ngay lúc khởi động.
2. Lần đầu tiên, màn hình mèo hiện **"Cai dat WiFi"** kèm tên WiFi riêng của mèo.
3. Trên điện thoại, kết nối vào WiFi **`CatBot-XXXX`**, mật khẩu **`12345678`**.
4. Trang cài đặt sẽ tự mở. Nếu không tự mở, vào trình duyệt và gõ **`192.168.4.1`**.
5. Điền các mục:
   - **WiFi**: chọn mạng nhà bạn và nhập mật khẩu.
   - **Tên mèo**: tuỳ ý.
   - **AI**: chọn **Gemini (miễn phí)** và dán key từ Bước 1.
6. Bấm **Lưu**. Mèo thử kết nối. Thành công thì mèo kêu vui và mắt mở bình thường. Sai mật
   khẩu thì màn hình hiện **"Sai WiFi! Thu lai"** và bạn nhập lại.

Xong! Lần sau bật nguồn, mèo tự kết nối, không cần cài lại.

---

## 2. Nói chuyện với mèo

1. **Chạm nhẹ lên đầu mèo.** Mèo kêu "chiếp" và mở to mắt, nghĩa là mèo đang nghe.
2. **Nói bình thường**, ví dụ: *"Chào mèo, hôm nay trời thế nào?"*
3. **Nói xong thì im lặng khoảng 1 giây.** Mèo hiểu là bạn đã nói xong và trả lời.
4. Mèo trả lời xong sẽ **tự nghe tiếp**, cứ thế nói chuyện qua lại, không cần chạm lại.

| Muốn… | Làm thế này |
|---|---|
| Ngắt lời khi mèo đang nói | Chạm đầu, mèo im và nghe bạn luôn |
| Kết thúc cuộc trò chuyện | Chạm đầu khi mèo đang nghe, hoặc im lặng khoảng 8 giây |
| Nói tiếng Anh | Cứ nói tiếng Anh, mèo sẽ trả lời bằng tiếng Anh |

💡 Mẹo:
- Nói rõ, cách mèo khoảng 30–50 cm. Phòng ồn quá thì mèo khó nghe khi nào bạn ngừng nói.
- Mắt mèo đổi theo cảm xúc của câu trả lời: vui, buồn, ngạc nhiên, yêu thương…
- Gói Gemini miễn phí có giới hạn số lượt mỗi ngày. Nếu dùng quá nhiều, mèo có thể tạm báo
  lỗi; để một lúc là lại dùng được.

---

## 3. Nút bấm và cảm ứng

### Nút bên hông
| Thao tác | Tác dụng |
|---|---|
| **Bấm 1 lần** | 🔊 To hơn (+10%) |
| **Bấm nhanh 2 lần** | 🔉 Nhỏ hơn (−10%). Về 0% là tắt tiếng |
| **Giữ 4 giây** | Xoá WiFi đã lưu và mở lại trang cài đặt (để đổi WiFi hoặc đổi key) |

- Mỗi lần chỉnh, màn hình hiện thanh **"Am luong"** và mèo kêu "bíp" cho bạn nghe thử. Âm
  lượng được lưu lại, tắt máy bật lại vẫn giữ nguyên.
- Khi giữ nút, màn hình hiện thanh tiến trình. **Nhả tay trước 4 giây là huỷ**, không mất gì.
- Nút này **không** khởi động lại mèo. Nút khởi động lại (reset) là nút nhỏ riêng trên bo mạch.

### Đầu mèo (cảm ứng)
| Thao tác | Mèo sẽ… |
|---|---|
| **Chạm 1 lần** | Bắt đầu hoặc kết thúc nói chuyện |
| **Chạm nhanh 2 lần** | Ngạc nhiên và kêu "meo" |
| **Vuốt hoặc giữ tay trên đầu** | Mắt hình trái tim và kêu gừ gừ 💕 |

Để mèo một mình khoảng 1 phút, mèo sẽ buồn ngủ (zZ). Chạm hoặc bấm nút để mèo tỉnh.

---

## 4. Pin

- Biểu tượng pin ở góc màn hình cho biết mức pin còn lại.
- **Pin còn khoảng 15%:** mèo báo **"Pin yeu!"**. Hãy thay pin hoặc cắm cáp USB-C.
- **Pin gần cạn (khoảng 3%):** mèo nói "đi ngủ" rồi tự tắt để bảo vệ pin. Thay pin hoặc cắm
  sạc, rồi **bấm nút bên hông** để đánh thức.
- Nên dùng **pin alkaline**. Pin sạc NiMH có điện áp thấp hơn nên mèo có thể tắt sớm khi
  đang nói to.

---

## 5. Cập nhật phần mềm

Mèo **tự cập nhật**, bạn không phải làm gì:
- Mèo kiểm tra bản mới khi vừa kết nối WiFi, sau đó định kỳ. Khi có bản mới, mèo cũng nhận
  được thông báo ngay.
- Mèo chỉ cập nhật lúc **đang rảnh** (không trò chuyện) và khi **pin còn trên 30%**.
- Trong lúc cập nhật, màn hình hiện **"Cap nhat vX.Y.Z"** kèm phần trăm, mất khoảng 1 phút.
  Sau đó mèo tự khởi động lại.

> ⚠️ **Đừng tắt nguồn khi đang hiện "Cap nhat".** Nếu lỡ tắt cũng không sao: mèo vẫn giữ
> bản cũ và lần sau tự cập nhật lại. Nếu bản mới có lỗi, mèo tự quay về bản cũ.

Danh sách các phiên bản: xem mục **[Releases](../../releases)** của trang này.

---

## 6. Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy WiFi `CatBot-XXXX` | Giữ nút bên hông 4 giây để mở lại chế độ cài đặt |
| Màn hình **"Sai WiFi! Thu lai"** | Kiểm tra lại mật khẩu. Mèo chỉ bắt được WiFi **2.4 GHz** (không bắt 5 GHz) |
| **"Khong ket noi duoc … Dang thu lai"** | Router đang tắt hoặc mèo ở quá xa. Mèo sẽ tự thử lại. Muốn đổi mạng thì giữ nút 4 giây |
| Chạm đầu nhưng mèo chỉ kêu "meo", không nói chuyện | Chưa có key Gemini, hoặc chưa có Internet. Giữ nút 4 giây và nhập lại key |
| Màn hình **"loi AI" / "mat ket noi AI"** | Mạng chập chờn, key sai, hoặc hết lượt miễn phí trong ngày. Chạm đầu để thử lại; vẫn lỗi thì kiểm tra lại key |
| Mèo không nghe ra lúc mình nói xong | Nói gần hơn, giảm tiếng ồn xung quanh, nói xong im hẳn khoảng 1 giây |
| Chạm đầu không ăn, hoặc tự nhận chạm | Tắt rồi bật lại mèo, **không chạm vào đầu lúc bật** |
| Tiếng quá nhỏ hoặc quá to | Bấm nút bên hông (to hơn) hoặc bấm 2 lần (nhỏ hơn) |
| Màn hình tối hẳn ngay sau khi bật | Có thể bạn đã giữ nút bên hông lúc cắm nguồn. Nhả nút và nhấn nút reset (hoặc rút nguồn rồi cắm lại) |
| Mèo tự tắt | Hết pin: thay pin hoặc cắm sạc, rồi bấm nút bên hông |

---

<sub>Trang này chỉ chứa bản phần mềm đã đóng gói (`firmware.bin`) để mèo tự cập nhật.</sub>
