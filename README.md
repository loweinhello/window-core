# Đồi mây dreamcore

Trang chủ dreamcore chạy hoàn toàn trong trình duyệt: đồi cỏ 3D, mây trôi, ba folder lơ lửng, dock và HUD, tất cả nằm sau mặt kính của một màn hình CRT.

Trang tĩnh, không cần build.

## Chạy thử trên máy

```
python3 -m http.server 8000
```

Mở `http://localhost:8000`. Mở thẳng `index.html` bằng trình duyệt sẽ không tải được mây và font.

## Sửa ở đâu

Tất cả nằm trong `index.html`:

| Muốn đổi | Tìm |
|---|---|
| Nội dung ba folder | `const FOLDERS` |
| Màu folder | `const TINT` |
| Địa điểm trên HUD | `const PLACE` và `const CLIMATE` |
| Thông số CRT mặc định | `const DEFAULTS` |
| Hình dáng đồi | `const LOOK` |
| Mây | `const CLOUDS` |
| Âm thanh | `const SOUNDS` |

## Nguồn

- [Three.js](https://threejs.org) 0.170.0, tải từ jsDelivr (giấy phép MIT).
- `geist-pixel-vi.woff2` là Geist Pixel Square của Vercel, bổ sung 88 chữ tiếng Việt. Giấy phép SIL OFL 1.1, xem `OFL-GeistPixel.txt`.
- Khí hậu Đà Lạt trung bình 1991-2020: weatherandclimate.com, dữ liệu Open-Meteo (ERA5).
