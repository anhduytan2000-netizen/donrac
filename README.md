# Dọn rác Windows (14 bước)

Mở PowerShell bằng quyền **Administrator** rồi dán lệnh:

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/donrac/main/sachse?$(Get-Random)" | iex
```

## Script xóa những gì
- File tạm của người dùng và hệ thống, cache trình duyệt, nhật ký, báo cáo lỗi
- Cache Windows Update, Delivery Optimization, ảnh thu nhỏ, Microsoft Store
- Tùy chọn (có hỏi y/n): Windows.old, Thùng rác, DISM /ResetBase

## Script KHÔNG đụng vào
- Documents, Downloads, Desktop, Pictures
- Mật khẩu, lịch sử, cookie của trình duyệt

## Lưu ý
- Đóng trình duyệt trước khi chạy. Nên tạo điểm khôi phục (System Restore) ở lần chạy đầu.
- Windows.old, Thùng rác và /ResetBase là các bước **không hoàn tác được**.
- Hãy bấm vào file để đọc code trước khi chạy.
