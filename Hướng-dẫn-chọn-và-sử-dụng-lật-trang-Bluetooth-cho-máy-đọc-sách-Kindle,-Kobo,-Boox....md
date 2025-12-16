_(chưa hoàn thiện, quay lại sau)_  

```mermaid
flowchart TD;
  KIA{Kindle}-->LTKM[Lật trang kẹp máy];
  KOA{MĐS không BT}-->LTKM;
  XXX{Kobo có BT}-->|Cài kobo-btpt| LTBT[Thiết bị BT không hỗ trợ chức năng bàn phím];
  XXX{Kobo có BT}-->BPBT[👍 Thiết bị BT hỗ trợ chức năng bàn phím, có thể tùy chỉnh];
  XXY{Máy Android/iOS}-->LTBT;
  XXY{Máy Android/iOS}-->BPBT;
```