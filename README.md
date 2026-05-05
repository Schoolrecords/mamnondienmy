# Brand — Hệ thống Hồ sơ số Mầm non

Repository chứa **tài nguyên thương hiệu chung** cho toàn bộ hệ sinh thái Hồ sơ số Mầm non.

## Mục đích

Mỗi trường mầm non sử dụng hệ thống Hồ sơ số có 1 repository riêng (vd `mamnonnghivan`, `mamnondiexuan`...). Tuy nhiên có một số tài nguyên chung không nên copy lẻ tẻ vào từng repo:

- **Banner Open Graph** — ảnh hiển thị khi share link qua Zalo / Facebook / Messenger
- *(Sau này có thể bổ sung)* logo chung, favicon, fonts, icon set, v.v.

Tập trung tại 1 repo giúp:

- ✅ Đổi banner một lần → **toàn bộ N trường** tự động cập nhật
- ✅ Repo trường gọn gàng, chỉ chứa code (4 file)
- ✅ Dễ phối hợp khi muốn nâng cấp thiết kế đồng bộ

## Cấu trúc

```
hoso-mamnon-brand/
├── og-banner.jpg          Banner share Zalo/FB (1200×630px)
└── README.md              Tài liệu này
```

## URL công khai

Sau khi bật GitHub Pages, các tài nguyên sẽ truy cập được tại:

- `https://schoolrecords.github.io/hoso-mamnon-brand/og-banner.jpg`

Đây là URL được tham chiếu trong `index.html` của các trường thông qua thẻ:

```html
<meta property="og:image"
      content="https://schoolrecords.github.io/hoso-mamnon-brand/og-banner.jpg">
```

## Cảnh báo

⚠ **KHÔNG xóa, đổi tên, hoặc chuyển repo** — sẽ làm hỏng tính năng share Zalo/Facebook trên TẤT CẢ trường đang sử dụng.

⚠ Nếu cần đổi banner: thay file `og-banner.jpg` (giữ nguyên tên), commit. Sau ~1-2 phút GitHub Pages cập nhật.

⚠ Zalo và Facebook **cache ảnh OG trong 24-48h** ở phía họ. Để force refresh nhanh: vào https://www.opengraph.xyz/ → dán URL trang web → tool sẽ kích bot crawl lại ảnh mới.

## Quy chuẩn ảnh banner

- **Kích thước:** 1200 × 630 px (tỉ lệ 1.91:1) — chuẩn Open Graph
- **Định dạng:** JPG (nén tốt, dung lượng nhỏ)
- **Dung lượng:** dưới 5 MB (giới hạn của Facebook/Zalo)
- **Nội dung:** giữ logo/biểu tượng ở **vùng trung tâm an toàn** (768×384px) vì Zalo/FB có thể crop 2 bên trên 1 số thiết bị
