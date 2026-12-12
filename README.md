# Chúc Mừng Ngày Phụ Nữ 8/3

Thiệp chúc mừng Ngày Quốc tế Phụ nữ 8/3 với hiệu ứng vẽ hoa hồng, pháo hoa và nhạc nền.

## Demo


## Tính năng

- **2 cảnh chuyển tiếp** — Cảnh 1: hoa hồng SVG vẽ từng nét; Cảnh 2: hoa hồng trong lọ thủy tinh CSS art
- **Vẽ hoa hồng SVG** — Animation vẽ từng nét hoa hồng bằng anime.js
- **Trái tim SVG** — Chữ chạy theo đường viền hình trái tim
- **Hiệu ứng** — Cánh hoa rơi, trái tim bay lên, ngôi sao lấp lánh, confetti, pháo hoa
- **Nhạc nền** — Playlist 4 bài nhạc piano/acoustic, tự động chuyển bài
- **Lời chúc xoay vòng** — Các câu trích dẫn về phụ nữ tự động thay đổi
- **Gửi bạn bè** — Tạo link cá nhân hóa với tên người nhận (`?to=TenNguoiNhan`)
- **Hiệu ứng con trỏ** — Sparkle lấp lánh theo chuột/touch
- **Hoa hồng CSS** — Hoa hồng trong lọ thủy tinh được vẽ hoàn toàn bằng CSS với hiệu ứng phát sáng
- **Bụi ma thuật** — Các hạt sáng bay xung quanh lọ hoa
- **Responsive** — Hiển thị tốt trên cả máy tính và điện thoại

## Cấu trúc

```
happy-women-8-3/
├── index.html          # Trang chính (HTML + CSS + JS trong 1 file)
├── music/              # Nhạc nền
│   ├── piano-romantisme.mp3
│   ├── dawns-break.mp3
│   ├── al-andalus.mp3
│   └── through-the-woods.mp3
└── README.md
```

## Cá nhân hóa

Thêm tham số `?to=` vào URL để gửi lời chúc đến người cụ thể:

```
https://domain/?to=Nguyen%20Thi%20B
```

## Công nghệ

- HTML / CSS / JavaScript
- SVG animation (trái tim, hoa hồng)
- [anime.js](https://animejs.com/) (line drawing animation)
- [Animate.css](https://animate.style/) (CSS animations)
- Bootstrap Grid
- Google Fonts (Dancing Script, Great Vibes, Quicksand)
- Deploy trên Vercel
