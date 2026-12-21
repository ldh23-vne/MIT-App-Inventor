# Ứng dụng giải phương trình bậc nhất bằng MIT App Inventor

> Bài tập về nhà: tìm hiểu MIT App Inventor và xây dựng ứng dụng Android 3 màn hình.

| Thông tin | |
|---|---|
| **Họ và tên** | Lù Đình Hưng |
| **Lớp** | K59KTP.K01 |
| **Ngày thực hiện** | 15/12/2026 |

##  Mục lục

1. [Hiểu biết về MIT App Inventor](#1-hiểu-biết-về-mit-app-inventor)
2. [Đề bài và thiết kế ứng dụng](#2-đề-bài-và-thiết-kế-ứng-dụng)
3. [Quá trình thực hiện](#3-quá-trình-thực-hiện)
4. [Kết quả file APK và mã QR](#4-kết-quả-file-apk-và-mã-qr)
5. [Cài đặt và kiểm thử](#5-cài-đặt-và-kiểm-thử)
6. [Cấu trúc repository và đưa lên GitHub](#6-cấu-trúc-repository-và-đưa-lên-github)
7. [Kết luận](#7-kết-luận)

---

## 1. Hiểu biết về MIT App Inventor

**MIT App Inventor** là công cụ lập trình trực quan chạy trên trình duyệt web ([ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu)). Ban đầu do Google phát triển, sau đó được chuyển giao cho MIT. Người dùng kéo thả các khối lệnh (block) để tạo ứng dụng Android mà không cần viết code.

### 1.1. Hai khu vực làm việc chính

- **Designer:** thiết kế giao diện bằng cách kéo các thành phần như `Button`, `Label`, `TextBox` vào màn hình.
- **Blocks:** ghép các khối lệnh để quy định ứng dụng sẽ làm gì khi người dùng thao tác.

### 1.2. Ưu điểm và hạn chế

|  Ưu điểm |  Hạn chế |
|---|---|
| Miễn phí, không cần cài đặt phần mềm | Chủ yếu tạo ứng dụng Android |
| Dễ học, không cần gõ code | Khó làm ứng dụng phức tạp |
| Chạy thử trực tiếp trên điện thoại qua **MIT AI2 Companion** | Hiệu năng không tối ưu như lập trình chuyên sâu |

### 1.3. Các loại tệp đầu ra

- `.aia`: tệp dự án, dùng để lưu và chỉnh sửa tiếp.
- `.apk`: tệp cài đặt ứng dụng lên thiết bị Android.

---

## 2. Đề bài và thiết kế ứng dụng

**Bài toán:** giải phương trình bậc nhất `ax + b = 0`. Người dùng nhập hai số `a`, `b`; ứng dụng trả về nghiệm hoặc thông báo vô nghiệm / vô số nghiệm.

Ứng dụng gồm 3 màn hình theo yêu cầu:

| STT | Tên màn hình | Nội dung |
|:---:|---|---|
| 1 | `Screen1` | Thông báo đề bài; 2 nút: **Vào giải toán**, **Xem thông tin tác giả** |
| 2 | `TacGia` | Thông báo thông tin tác giả; nút **Quay lại** |
| 3 | `GiaiToan` | Nhập input (a, b), nút **Giải**, phần hiển thị output |

### Sơ đồ chuyển màn hình

```mermaid
flowchart LR
    S1["Screen1<br/>(Đề bài)"] -->|Vào giải toán| S3["GiaiToan<br/>(Nhập a, b, Giải)"]
    S1 -->|Xem thông tin tác giả| S2["TacGia<br/>(Thông tin tác giả)"]
    S2 -->|Quay lại| S1
    S3 -->|Quay lại| S1
```

---

## 3. Quá trình thực hiện

### Bước 1. Tạo dự án mới

1. Truy cập [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu) và đăng nhập bằng tài khoản Google.
2. Chọn **Start new project**, đặt tên `GiaiPTBac1`.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/67c68000-1bc9-4ece-92fe-bb994f498f3e" />
Tạo dự án

### Bước 2. Thiết kế `Screen1` (đề bài)

Trong tab **Designer**, kéo vào màn hình các thành phần sau:

| Thành phần | Tên | Thuộc tính `Text` |
|---|---|---|
| Label | `Label_DeBai` | Đề bài: Giải phương trình ax + b = 0. Nhập a, b rồi nhấn Giải để tìm x. |
| Button | `Button_VaoGiai` | Vào giải toán |
| Button | `Button_TacGia` | Xem thông tin tác giả |

Khối lệnh (tab **Blocks**):

```text
when Button_VaoGiai.Click  do  open another screen  screenName: "GiaiToan"
when Button_TacGia.Click   do  open another screen  screenName: "TacGia"
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/bfa4317b-218c-4649-860f-3b2f15ab6ca0" />  
Màn hình Designer của Screen 1  
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/3c3c9bef-11a1-4795-aeb7-47f997249073" />
Màn hình Blocks của Screen 1


### Bước 3. Thiết kế màn hình `TacGia`

Chọn **Add Screen**, đặt tên `TacGia`. Thêm `Label_ThongTin` (ghi họ tên, lớp, trường, năm thực hiện) và `Button_Quay` (Text: *Quay lại*).

```text
when Button_Quay.Click  do  close screen
```

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/7fea3e02-d85f-4d95-ab44-102a08049104" />  
Màn hình TacGia


### Bước 4. Thiết kế màn hình `GiaiToan`

Chọn **Add Screen**, đặt tên `GiaiToan`. Thêm các thành phần:

| Thành phần | Tên | Thiết lập |
|---|---|---|
| TextBox | `TextBox_A` | Hint: *Nhập a*; bật `NumbersOnly` |
| TextBox | `TextBox_B` | Hint: *Nhập b*; bật `NumbersOnly` |
| Button | `Button_Giai` | Text: *Giải* |
| Label | `Label_KetQua` | Hiển thị kết quả |
| Button | `Button_Quay` | Text: *Quay lại* |

Khối lệnh cho nút **Giải** (giả mã):

```text
when Button_Giai.Click
do if TextBox_A.Text = "" or TextBox_B.Text = ""
   then set Label_KetQua.Text to "Vui lòng nhập đủ a và b"
   else if TextBox_A.Text = 0
        then if TextBox_B.Text = 0
             then set Label_KetQua.Text to "Phương trình có vô số nghiệm"
             else set Label_KetQua.Text to "Phương trình vô nghiệm"
        else set Label_KetQua.Text to
             join("x = ", format as decimal((0 - TextBox_B.Text) / TextBox_A.Text, places 2))
```

Khối `Button_Quay.Click` dùng `close screen` tương tự màn hình `TacGia`.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/b0e790fd-8c42-47e8-b48d-cf325de73fb0" />  
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/99dd9462-b044-4aa1-9821-c2e6a207a159" />  
Màn hình Designer và Blocks của GiaiToan


### Bước 5. Chạy thử bằng MIT AI2 Companion

1. Cài ứng dụng **MIT AI2 Companion** trên điện thoại Android.
2. Trên máy tính chọn **Connect → AI Companion**.
3. Mở Companion trên điện thoại và quét mã QR để chạy thử ngay, thay đổi hiện lên gần như tức thì.

![Chạy thử bằng Companion](images/05-companion.png)

### Bước 6. Xuất file APK

Chọn **Build → Android App (.apk)**. Hệ thống tạo mã QR và nút tải file.

> [!NOTE]
> Mã QR chỉ có hiệu lực khoảng 2 giờ, hết hạn thì cần build lại.

Chọn **Projects → Export selected project (.aia) to my computer** để lưu file dự án.

![Build APK](images/06-build-apk.png)

---

## 4. Kết quả file APK và mã QR

- **File APK:** gói cài đặt ứng dụng Android. Có thể gửi qua Zalo, USB hoặc Drive, rồi mở lên để cài như app thông thường, hoặc nạp vào máy ảo để kiểm thử.
- **Mã QR:** quét bằng camera điện thoại để tải APK về máy mà không cần cáp kết nối.

---

## 5. Cài đặt và kiểm thử

### 5.1. Cài trên máy ảo Android

Nếu dùng Waydroid trên Ubuntu:

```bash
waydroid session start
waydroid app install GiaiPTBac1.apk
```

Hoặc mở Waydroid rồi kéo thả file APK vào cửa sổ. Với emulator khác dùng:

```bash
adb install GiaiPTBac1.apk
```

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/5935210f-00fb-4ba5-842e-37c30f08b9d3" />


### 5.2. Cài trên điện thoại Android thật

1. Quét mã QR hoặc chép file APK sang điện thoại.
2. Cho phép **Cài đặt từ nguồn không xác định** khi được hỏi.
3. Mở file APK và nhấn **Cài đặt**.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/16df66bd-ec4f-4fce-bcc5-6f9c028257fc" />


### 5.3. Sử dụng và đánh giá kết quả

Tương tác với giao diện, nhập các bộ dữ liệu sau và ghi lại kết quả:

| Test | a | b | Kết quả mong đợi | Kết quả thực tế | Đạt? |
|:---:|:---:|:---:|---|---|:---:|
| 1 | 2 | 4 | `x = -2` | | ☐ |
| 2 | 3 | 0 | `x = 0` | | ☐ |
| 3 | 0 | 5 | Vô nghiệm | | ☐ |
| 4 | 0 | 0 | Vô số nghiệm | | ☐ |
| 5 | *(trống)* | 3 | Báo nhập đủ a và b | | ☐ |

**Đánh giá:** *(điền sau khi chạy thử)* giao diện có dễ dùng không, chuyển màn hình có mượt không, ứng dụng có xử lý đúng các trường hợp đặc biệt không.

**Hạn chế:** ứng dụng mới chỉ giải được phương trình bậc nhất; có thể mở rộng sang bậc hai hoặc các bài toán khác.

---

## 6. Cấu trúc repository và đưa lên GitHub

### Cấu trúc thư mục

```text
GiaiPTBac1/
├── README.md          # file này
├── GiaiPTBac1.aia     # file dự án App Inventor
├── GiaiPTBac1.apk     # file cài đặt Android
├── push.sh            # tool commit & push nhanh
└── images/            # ảnh chụp màn hình dùng trong README
```

### Commit & push lần đầu

Tạo repository `GiaiPTBac1` trên GitHub, sau đó chạy trên máy:

```bash
mkdir GiaiPTBac1 && cd GiaiPTBac1
# chép vào: GiaiPTBac1.aia, GiaiPTBac1.apk, images/, README.md
git init
git add .
git commit -m "Thêm app giải phương trình bậc nhất"
git branch -M main
git remote add origin https://github.com/<ten-tai-khoan>/GiaiPTBac1.git
git push -u origin main
```

### Tool `push.sh`

```bash
#!/bin/bash
# Dùng: ./push.sh "nội dung commit"
git add .
git commit -m "${1:-Cập nhật}"
git push
```

Cấp quyền chạy một lần, sau đó dùng cho các lần cập nhật:

```bash
chmod +x push.sh
./push.sh "Thêm ảnh test"
```

**Link repository:** [https://github.com/&lt;ten-tai-khoan&gt;/GiaiPTBac1](https://github.com/ldh23-vne/MIT-App-Inventor)

---

## 7. Kết luận

Qua bài tập, em đã tìm hiểu MIT App Inventor, xây dựng được ứng dụng 3 màn hình, xuất file APK, cài đặt và kiểm thử trên máy ảo / điện thoại thật, đồng thời đưa sản phẩm lên GitHub. Công cụ này phù hợp để làm ứng dụng nhanh nhờ thao tác kéo thả, không cần viết code.
