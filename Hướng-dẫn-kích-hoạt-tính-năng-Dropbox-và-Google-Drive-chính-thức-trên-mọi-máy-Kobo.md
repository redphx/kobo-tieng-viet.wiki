Bình thường thì tính năng chính thức cho phép kết nối với Dropbox chỉ có trên một vài máy Kobo như Libra Colour, Sage... Bài viết này sẽ hướng dẫn cho bạn sử dụng nó trên các máy khác.  

---

Nếu muốn làm thủ công bạn có thể làm theo hướng dẫn bên dưới:

- Bài viết chỉ đề cập đến tính năng chính năng chính thức của Kobo. Ngoài ra bạn có thể sử dụng [KoboCloud](https://github.com/fsantini/KoboCloud) với nhiều tính năng hơn, nhưng nó nằm ngoài phạm vi của bài viết này.  
- Hiện tại NickelMenu chưa hỗ trợ Google Drive nên chưa thể viết hướng dẫn

> [!WARNING]
> Đã cài thành công trên Kobo Clara BW, firmware 4.43. Chưa thử trên các máy khác.  
> Rủi ro có thể xảy ra, vui lòng backup dữ liệu trước khi làm. Mình không chịu trách nhiệm.  

## Yêu cầu
- Firmware từ 4.18 trở lên  
- Máy đã đăng nhập tài khoản Kobo  

## Các bước thực hiện

1. Cài đặt NickelMenu ([hướng dẫn](https://github.com/redphx/kobo-tieng-viet/wiki/H%C6%B0%E1%BB%9Bng-d%E1%BA%ABn-c%C3%A0i-%C4%91%E1%BA%B7t-NickelMenu-cho-Kobo))  
2. Kết nối Kobo với máy tính  
3. Mở file `.adds/nm/config` trên Notepad, thêm dòng:  
    
    ```
    menu_item : main : Dropbox : nickel_open : library : dropbox
    ```
    Lưu và đóng file. Việc này sẽ cho phép truy cập tính năng Dropbox từ menu của NickelMenu.   
4. Mở file `.kobo/Kobo/Kobo eReader.conf` trên Notepad
    - Tìm dòng `dropbox_link_account_poll=`, thay cả dòng đó bằng  
      ```
      dropbox_link_account_poll=https://authorize.kobo.com/linkcloudstorage/provider/dropbox
      ```  
    - Tìm dòng `kobo_dropbox_link_account_enabled=False`, thay cả dòng đó bằng  
      ```
      kobo_dropbox_link_account_enabled=True
      ```  
    - Lưu và đóng file.  
    <br>
    <img width="956" height="244" alt="image" src="https://github.com/user-attachments/assets/b95ca6ab-7f22-47d8-998a-cb0d8780c28b" />
5. Ngắt kết nối Kobo với máy tính bằng tính năng `tháo/eject USB`

Nếu làm đúng, bạn sẽ thấy trong NickelMenu có thêm mục `Dropbox`. Nhấn vào, làm theo hướng dẫn để kết nối Dropbox là xong.  
Xem thêm [hướng dẫn cách đưa và tải sách trên Dropbox](https://help.kobo.com/hc/en-us/articles/360033830114-Add-books-to-your-eReader-using-Dropbox).

<img height="600" alt="screen_002" src="https://github.com/user-attachments/assets/fe363e14-be5a-4242-8fbb-67823a9b9faf" /><img height="600" alt="screen_001" src="https://github.com/user-attachments/assets/11ef8314-28e4-4888-a120-20d493928403" />
