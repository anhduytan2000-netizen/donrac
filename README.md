# Kiểm tra bản quyền & Dọn rác Windows

Mở PowerShell bằng quyền **Administrator** rồi dán lệnh cần dùng.

## 1. Kiểm tra bản quyền Windows / Office (chỉ mang tính tham khảo)

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/kiemtra.ps1/main/lenh" | iex
```

Script chỉ **đọc** thông tin bản quyền trên máy, không sửa gì và không gửi dữ liệu đi đâu.

## 2. Dọn rác Windows (14 bước)

```powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/kiemtra.ps1/main/donrac.ps1" | iex
```

### Script xóa những gì
- File tạm của người dùng và hệ thống, cache trình duyệt, nhật ký, báo cáo lỗi
- Cache Windows Update, Delivery Optimization, ảnh thu nhỏ, Microsoft Store
- Tùy chọn (có hỏi y/n): Windows.old, Thùng rác, DISM /ResetBase

### Script KHÔNG đụng vào
- Documents, Downloads, Desktop, Pictures
- Mật khẩu, lịch sử, cookie của trình duyệt
- Prefetch và chế độ ngủ đông (giữ nguyên)

## Lưu ý
- Đóng trình duyệt trước khi chạy. Nên tạo điểm khôi phục (System Restore) ở lần chạy đầu.
- Windows.old, Thùng rác và /ResetBase là các bước **không hoàn tác được**.
- Hãy bấm vào file để đọc code trước khi chạy.
- Kết quả kiểm tra bản quyền chỉ để tham khảo, không phải bằng chứng pháp lý.
