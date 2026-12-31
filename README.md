# Phi đội Cánh Đỏ

Game bắn máy bay chạy trên trình duyệt, có 5 máy bay, xưởng nâng cấp và bảng xếp hạng chung.

- `index.html`: toàn bộ game.
- `firestore.rules`: luật truy cập kho điểm Firestore.

## Bật bảng xếp hạng

1. Tạo dự án ở https://console.firebase.google.com rồi tạo Firestore Database, chế độ production.
2. Dán nội dung `firestore.rules` vào thẻ **Rules** của Firestore, bấm **Publish**.
3. Điền Project ID vào dòng `const PROJECT=''` trong `index.html`.

Muốn xóa một điểm xấu, mở Firestore, vào `scores` và xóa mục đó.

## Cờ tỷ phú Việt Nam

Thư mục `co-ty-phu/`: chơi trên một máy hoặc online bằng mã phòng (dùng PeerJS, giấy phép ở `co-ty-phu/peerjs-LICENSE`).
