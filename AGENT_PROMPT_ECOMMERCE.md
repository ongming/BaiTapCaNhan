# 🤖 AGENT PROMPT — XAY DUNG WEBSITE BAN HANG (1 LOAI SAN PHAM)

> **Tac gia:** [Ten sinh vien]  
> **Mon hoc:** Lap trinh Web / Thuong mai dien tu  
> **Muc tieu:** Huong dan AI Agent xay dung website ban hang 1 loai san pham bang HTML + Tailwind CSS + JavaScript.

---

## 📌 TONG QUAN DU AN

De tai: **Cua hang sach** (co the thay doi neu can). Website gom 3 trang chinh:
- Trang chu: khuyen mai, moi nhat, ban chay, thong tin thanh vien dang nhap
- Trang chi tiet san pham: nhieu anh, swiper, ton kho, so luong da ban, san pham tuong tu
- Trang tim kiem + loc: nhieu dieu kien loc

**Yeu cau bat buoc:**
- Dung **Tailwind CSS** (CDN) hoac template tuong duong
- Dung **JavaScript thuong** (khong can backend)
- Login thanh vien da lam o bai truoc (localStorage)

---

## 🗂️ CAU TRUC FILE CAN TAO

```
project/
│
├── index.html              # Trang chu
├── product-detail.html     # Trang chi tiet
├── search.html             # Trang tim kiem + loc
├── login.html              # Da co tu bai truoc
│
├── data/
│   └── products.js         # Mock data san pham
│
└── assets/
        └── (anh minh hoa)
```

---

## ✅ YEU CAU 1 — TRANG CHU (index.html)

### 1.1 Hien thi theo dang nhap
- Neu **chua dang nhap**: hien nut Dang nhap / Dang ky
- Neu **da dang nhap** (kiem tra `localStorage.getItem('currentUser')`):
    - Hien ten thanh vien + avatar viet tat
    - Hien nut Logout (xoa localStorage, chuyen ve login.html)
    - Hien thong bao chao mung

### 1.2 Cac khu vuc bat buoc
- **Header / Navigation:** sticky, menu, icon gio hang + badge
- **Hero banner:** slider 3-5 banner, tu dong chuyen
- **Khuyen mai:** block uu dai, CTA
- **Moi nhat:** grid 4 cot, 8 san pham moi
- **Ban chay:** grid 4 cot, sap xep theo soldCount
- **Footer:** thong tin lien he, ban quyen

---

## ✅ YEU CAU 2 — TRANG CHI TIET (product-detail.html)

### 2.1 Lay du lieu
- Doc `id` tu URL: `product-detail.html?id=1`
- Tim san pham trong `PRODUCTS`

### 2.2 Thanh phan bat buoc
- **Swiper anh:** neu >= 2 anh thi co prev/next, neu 1 anh thi an
- **Thong tin san pham:** ten, gia, danh muc, rating
- **Ton kho:** hien con hang/het hang + canh bao neu <= 5
- **So luong:** nut +/-, khong vuot qua stock
- **So luong da ban:** hien soldCount
- **San pham tuong tu:** cung danh muc, khac id
- **Danh muc:** hien badge danh muc

---

## ✅ YEU CAU 3 — TIM KIEM + LOC (search.html)

### 3.1 Doc params
```javascript
const urlParams = new URLSearchParams(window.location.search);
const keyword = urlParams.get('q') || '';
const category = urlParams.get('category') || '';
const sort = urlParams.get('sort') || 'newest';
```

### 3.2 Bo loc bat buoc
- Danh muc (checkbox)
- Khoang gia (input hoac checkbox)
- Tac gia / thuong hieu
- Trang thai (dang khuyen mai, con hang)
- Danh gia (tu 3-5 sao)
- Mau sac (neu san pham co mau)

### 3.3 Sap xep
- Moi nhat, ban chay, gia tang/giam, danh gia cao

---

## 🔐 AUTH (TU BAI TRUOC)

```javascript
function getCurrentUser() {
    const raw = localStorage.getItem('currentUser');
    return raw ? JSON.parse(raw) : null;
}

function logout() {
    localStorage.removeItem('currentUser');
    localStorage.removeItem('isLoggedIn');
    localStorage.removeItem('cart');
    window.location.href = 'login.html';
}
```

---

## 🎨 TAILWIND SETUP (BAT BUOC)

```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
    tailwind.config = {
        theme: {
            extend: {
                colors: {
                    primary: '#0f766e',
                    secondary: '#f97316'
                }
            }
        }
    }
</script>
```

---

## 🧩 MOCK DATA (data/products.js)

```javascript
const PRODUCTS = [
    {
        id: 1,
        name: 'Sach Ky Nang Giao Tiep',
        category: 'ky-nang',
        categoryName: 'Ky nang',
        price: 180000,
        originalPrice: 220000,
        discount: 18,
        images: [
            'https://picsum.photos/seed/book1/600/600',
            'https://picsum.photos/seed/book1b/600/600'
        ],
        description: 'Sach huong dan giao tiep tu tin va hieu qua... ',
        stock: 12,
        soldCount: 340,
        rating: 4.6,
        reviewCount: 128,
        isNew: true,
        isHot: true,
        isSale: true,
        createdAt: '2024-12-01',
        author: 'Nguyen Van A',
        tags: ['ky nang', 'giao tiep']
    }
];

const CATEGORIES = [
    { id: 'van-hoc', name: 'Van hoc', icon: '📚', count: 45 },
    { id: 'kinh-te', name: 'Kinh te', icon: '💼', count: 32 },
    { id: 'thieu-nhi', name: 'Thieu nhi', icon: '🧒', count: 28 },
    { id: 'ky-nang', name: 'Ky nang', icon: '🧠', count: 40 }
];
```

---

## 🚀 DE BAI CHO AGENT (CONG VIEC CAN LAM)

1) Tao 3 trang HTML: index, product-detail, search (Tailwind CSS).
2) Them logic login state tu bai truoc (localStorage).
3) Them swiper anh cho trang chi tiet.
4) Hoan thien tim kiem + loc + sap xep.
5) Dam bao UI dep, responsive.

---

Book Store © 2026 | Nhom Lap Trinh Web

### Màu sắc và Typography
- **Font chính:** Be Vietnam Pro (phù hợp tiếng Việt)
- **Màu primary:** Tự chọn phù hợp với chủ đề sản phẩm
- **Responsive:** Mobile-first, breakpoints: sm (640px), md (768px), lg (1024px), xl (1280px)

---

## 📋 CHECKLIST KIỂM TRA SAU KHI HOÀN THÀNH

### Trang chủ (`index.html`)
- [ ] Hiển thị thông tin user khi đã đăng nhập
- [ ] Nút Logout hoạt động, xóa localStorage
- [ ] Hero banner tự động chuyển slide
- [ ] Section "Hàng mới" hiển thị đúng sản phẩm mới nhất
- [ ] Section "Bán chạy" hiển thị đúng sản phẩm theo `soldCount`
- [ ] Flash sale có đồng hồ đếm ngược
- [ ] Responsive trên mobile

### Trang chi tiết (`product-detail.html`)
- [ ] Swiper ảnh hoạt động với nhiều ảnh
- [ ] Chọn size, màu sắc highlight đúng
- [ ] Tăng/giảm số lượng không vượt quá tồn kho
- [ ] Hiển thị "Hết hàng" khi `stock = 0`
- [ ] Sản phẩm tương tự đúng danh mục
- [ ] Breadcrumb hiển thị đúng

### Trang tìm kiếm (`search.html`)
- [ ] Tìm kiếm real-time hoạt động
- [ ] Lọc nhiều điều kiện cùng lúc
- [ ] Sort hoạt động đúng
- [ ] Pagination hiển thị đúng
- [ ] Hiển thị "Không có kết quả" khi lọc trống
- [ ] URL params được đọc đúng khi vào từ link ngoài

---

## 🚀 HƯỚNG DẪN CHO AGENT THỰC HIỆN

```
Hãy đọc kỹ toàn bộ prompt này và thực hiện theo thứ tự:

BƯỚC 1: Tạo file `data/products.js` với ít nhất 20 sản phẩm mock data đa dạng.

BƯỚC 2: Tạo `index.html` — trang chủ đầy đủ theo mục YÊU CẦU 1, 
         dùng Tailwind CSS CDN, tích hợp kiểm tra đăng nhập localStorage.

BƯỚC 3: Tạo `product-detail.html` — trang chi tiết theo YÊU CẦU 2,
         tích hợp Swiper.js cho gallery ảnh.

BƯỚC 4: Tạo `search.html` — trang tìm kiếm & lọc theo YÊU CẦU 3,
         đảm bảo logic lọc đa điều kiện hoạt động chính xác.

BƯỚC 5: Đảm bảo navigation giữa các trang hoạt động đúng.
         Kiểm tra checklist ở cuối prompt.

Chủ đề sản phẩm: [ĐIỀN VÀO ĐÂY — ví dụ: Giày thể thao / Cà phê / Sách]
Màu chủ đạo: [ĐIỀN VÀO ĐÂY — ví dụ: #E63946 (đỏ) / #2D6A4F (xanh lá)]
Tên cửa hàng: [ĐIỀN VÀO ĐÂY — ví dụ: SneakerZone / CafeBook]
```

---

*Prompt này được viết cho mục đích học tập — Bài tập lập trình Web.*  
*Phiên bản: 1.0 | Ngày tạo: 05/2025*
