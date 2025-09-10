# Test Summary Report – OrangeHRM

## Tổng quan
- Tổng số test case: 16
- Pass: 14
- Fail: 2 (BUG001, BUG002)

## Pass rate
- 14/16 = 87.5%

## Danh sách bug
- BUG001: Lỗi thông báo trễ khi password trống
- BUG002: Back sau logout vẫn vào được dashboard (cache)

## Kiến nghị
- Fix BUG001 để tăng phản hồi UI.
- Vô hiệu hóa cache sau khi logout.
