NickelMenu là một tiện ích cho Kobo, cho phép thêm menu để thực hiện nhanh các việc như tắt, restart máy, mở KOReader...

<img height="600" alt="screen_005" src="https://github.com/user-attachments/assets/00bc53c4-ebdf-4741-9f4a-ef6dd9bded04" />


- **Trang chủ:** https://pgaskin.net/NickelMenu/
- **Yêu cầu:** firmware 4.6 trở lên  

## Cách cài đặt NickelMenu  
1. Kết nối Kobo với máy tính qua cáp USB  
2. Tải NickelMenu bản mới nhất: https://github.com/pgaskin/NickelMenu/releases
3. Chép file `KoboRoot.tgz` vừa tải vào thư mục `.kobo` trên máy (để nguyên, không giải nén, phải đúng tên file)  
4. Dùng chức năng `tháo/eject USB` trên máy tính để ngắt kết nối an toàn  
5. Máy sẽ tự khởi động lại. Chờ vài phút. Khi máy chạy lại bạn sẽ thấy thêm mục `NickelMenu`. Như vậy là đã thành công.

## Cấu hình NickelMenu  
> [!IMPORTANT]
> Để tránh bị lỗi, chỉ nên sử dụng Notepad hoặc các trình chỉnh sửa code chuyên dụng (VS Code...). Không dùng Wordpad hay Word để sửa.

Để thêm, bớt các menu trong NickelMenu, bạn cần mở file `.adds/nm/config` trên Kobo với Notepad.  
Sau khi chỉnh sửa xong, lưu lại và ngắt kết nối Kobo với máy tính.  
Xem đầy đủ tài liệu tại: https://github.com/pgaskin/NickelMenu/blob/master/res/doc

## Các menu hữu ích  

- Bật/tắt chức năng chụp màn hình bằng nút nguồn  
   ```
   menu_item:main:Screenshots:nickel_setting:toggle:screenshots
   ```
- Kết nối USB  
   ```
   menu_item:main:USB Connect:nickel_misc:force_usb_connection
   ```
- Mở chức năng Dropbox  
   ```
   menu_item:main:Dropbox:nickel_open:library:dropbox
   ```
- Bật/tắt chế độ nền tối/Dark Mode
   ```
   menu_item:main:Dark Mode:nickel_setting:toggle:dark_mode
   ```
- Đặt máy vào chế độ ngủ
    ```
    menu_item:main:Sleep:power:sleep
    ```
- Khởi động lại máy
    ```
    menu_item:main:Reboot:power:reboot
    ```
- Tắt máy
    ```
    menu_item:main:Shutdown:power:shutdown
    ```
- Thêm thông tin chủ máy (không dùng ký tự ":" trong phần thông tin liên lạc)
    ```
    menu_item:main:Device Owner/Chủ máy:dbg_msg:<b>Name</b> Le Van A<br><b>Email</b> levana@gmail.com
    ```  
    <img height="600" alt="screen_006" src="https://github.com/user-attachments/assets/d3f7203f-7dd7-4fe8-9ec8-b9cb781cb857" />

## Thay đổi nút NickelMenu

Thêm các dòng sau vào file `.adds/nm/config` để chỉnh sửa nút NickelMenu

### Thay đổi nhãn NickelMenu (vd đổi thành "Nickel")
```
experimental:menu_main_15505_label:Nickel
```

### Thay đổi icon của NickelMenu
1. Chuẩn bị sẵn icon định dạng PNG, tầm 96x96 ([ví dụ](https://cdn-icons-png.freepik.com/512/5938/5938215.png?fd=1&filename=nickel.png))

2. Chép icon đó vào thư mục `.adds/nm/`, đổi tên thành `.icon.png`. Bắt buộc phải có dấu chấm ở đầu tên file, nếu không sẽ bị lỗi.

3. Thêm dòng vào file `.adds/nm/config`
```
experimental:menu_main_15505_icon:/mnt/onboard/.adds/nm/.icon.png
```

4. Lưu và ngắt kết nối

## Cách ẩn/hiện tab Home, Discover, Activity...

Nếu bạn muốn ẩn/hiện các tab ở màn hình chính, thêm dòng tương ứng vào file `.adds/nm/config`.  
> **Lưu ý:**  
> - Không thêm khoảng trắng trước và sau số 0 và 1 (lỗi NickelMenu, phải là `:0` chứ không phải `: 0`)  
> - Sau khi sửa file và eject, kết nối Kobo với máy tính rồi eject một lần nữa thì mới thấy kết quả


- Ẩn tab Home/Trang chủ:
    ```
    experimental:menu_main_15505_0_enabled:0
    ```
- Ẩn tab Discover/Khám phá:
    ```
    experimental:menu_main_15505_4_enabled:0
    ```
- Hiện tab Activity/Hoạt động:
    ```
    experimental:menu_main_15505_2_enabled:1
    ```

Nếu làm đúng mà vẫn không ẩn/hiện được tab thì có thể bạn đang gặp [lỗi giống thế này](https://github.com/pgaskin/NickelMenu/issues/198).

## Cách gỡ bỏ NickelMenu  
1. Kết nối Kobo
2. Tạo 1 file bất kỳ có tên `uninstall`, đặt nó trong thư mục ẩn `.adds/nm/` trên máy  
3. Ngắt kết nối Kobo và khởi động lại máy  