> [!IMPORTANT]  
> Nên backup file `Kobo eReader.conf` trước khi chỉnh sửa, phòng trường hợp bị lỗi.  
> Chỉ nên sửa file bằng Notepad hoặc trình chỉnh code chuyên dụng (VS Code...). Không dùng Word hay Wordpad.

# Cách tăng độ nét của chữ

Từ firmware 3.2.0 trở về trước, bạn có thể tùy chỉnh riêng độ đậm và độ nét của font. Nhưng về sau, Kobo gộp cả hai tính năng lại, chỉ còn chức năng chỉnh độ đậm. Khi thay đổi độ đậm, độ sắc nét cũng thay đổi theo.

Hướng dẫn sẽ giúp bạn thay đổi giá trị `anti-aliasing` (khử răng cưa) của chữ trên Kobo. Chữ càng răng cưa thì nhìn càng nét.  

## Demo

Ví dụ sau khi thay đổi giá trị từ `-0.067` (mặc định) thành `0.4`. Nhìn bằng mắt thường chữ rất nét và đẹp.

https://github.com/user-attachments/assets/f85dd77d-de68-429b-a691-acd50eb16f56

## Các bước thực hiện:  

1. Mở một cuốn sách bất kỳ trên Kobo  
2. Mở hộp thoại chỉnh font  
3. Nhấn `Advanced/Nâng cao`  
4. Chọn font (vd Bookerly), sau đó điều chỉnh kích cỡ và độ đậm font. Nhấn `Apply/Áp dụng` để lưu.  
5. Kết nối Kobo với máy tính qua cổng USB  
6. Mở file `.kobo/Kobo/Kobo eReader.conf` bằng Notepad (hoặc các trình sửa code chuyên dụng)  
7. Tìm dòng bắt đầu bằng `readingFontSharpness\XXX=` trong phần `[Reading]`, với `XXX` là tên font đã chỉnh ở bước 4. Vd `readingFontSharpness\Bookerly=`.  
8. Thay số phía sau `=` để chỉnh độ nét của chữ. Số càng cao thì chữ càng nét, và ngược lại. Nên trong phạm vi từ `-0.4` đến `0.4`.  
9. Lưu file và ngắt kết nối bằng chức năng `Tháo/Eject USB`  
10. Đọc sách và kiểm tra kết quả (không cần khởi động máy lại)

<img width="389" height="335" alt="image" src="https://github.com/user-attachments/assets/6e0f584b-a3ec-4114-a63c-d63c81a1b32b" />

> [!IMPORTANT]
> Mỗi khi bạn thay đổi giá trị trong cửa sổ `Advanced/Nâng cao` (bước 4) thì giá trị `readingFontSharpness` sẽ bị Kobo chỉnh về mặc định. Khi đó bạn cần phải làm lại các bước trên để chỉnh lại độ nét của chữ.

# Bật kerning và ligature

Nếu bạn muốn bật tính năng này thì có thể thêm dòng `webkitTextRendering=optimizelegibility` vào mục `[Reading]` của `Kobo eReader.conf`. [Chi tiết](https://developer.mozilla.org/en-US/docs/Web/CSS/text-rendering).

<img width="389" height="100" alt="image" src="https://github.com/user-attachments/assets/c9386917-a128-410f-ab2e-9d81fdff0a8a" />
