# TrumpPrison Auto Check-in

Tự động check-in trumpprison.fun qua GitHub Actions.

## Lịch chạy

| Giờ UTC | Giờ GMT+7 | Hành động |
|---------|-----------|-----------|
| 06:00   | 13:00     | Check-in sáng + Open Cell Door |
| 18:00   | 01:00     | Check-in tối |

## Cài đặt

1. Fork repo này
2. Vào **Settings → Secrets and variables → Actions → New repository secret**
3. Thêm secret:
   - Name: `TOKEN`
   - Value: JWT token từ trumpprison.fun

## Lấy token mới

Khi token hết hạn (~30 ngày), vào [play.trumpprison.fun](https://play.trumpprison.fun), mở DevTools (F12) → Network → filter `check-in` → copy giá trị `Authorization: Bearer ...`
