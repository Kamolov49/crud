# 🛒 Django Marketplace - Qo'llanma

## 📋 Loyiha haqida
Bu loyiha Django framework yordamida yaratilgan to'liq Marketplace (online bozor) saytidir. CRUD amallarini to'liq qo'llab-quvvatlaydi.

## ⚙️ Texnologiyalar
- **Backend:** Django 4.2+
- **Ma'lumotlar bazasi:** SQLite3
- **Frontend:** HTML, CSS (custom)
- **Rasm boshqaruvi:** Pillow

## 🗂 Loyiha tuzilishi
```
django_marketplace/
├── manage.py                    # Django boshqaruv fayli
├── requirements.txt             # Python paketlari
├── db.sqlite3                   # Ma'lumotlar bazasi (yaratiladi)
├── media/                       # Yuklangan rasmlar (yaratiladi)
│
├── marketplace_project/         # Asosiy loyiha papkasi
│   ├── __init__.py
│   ├── settings.py             # Sozlamalar
│   ├── urls.py                 # Asosiy URL yo'nalishlari
│   ├── wsgi.py                 # WSGI konfiguratsiyasi
│   └── asgi.py                 # ASGI konfiguratsiyasi
│
├── products/                    # Marketplace ilovasi
│   ├── __init__.py
│   ├── admin.py                # Admin panel sozlamalari
│   ├── apps.py                 # Ilova konfiguratsiyasi
│   ├── models.py               # Ma'lumotlar modellari
│   ├── views.py                # Ko'rinishlar (CRUD)
│   ├── urls.py                 # URL yo'nalishlari
│   ├── forms.py                # Formalar
│   ├── tests.py                # Testlar
│   ├── migrations/             # Migratsiyalar
│   └── templates/products/     # HTML shablonlar
│       ├── base.html           # Asosiy shablon
│       ├── home.html           # Bosh sahifa
│       ├── product_list.html   # Mahsulotlar ro'yxati
│       ├── product_detail.html # Mahsulot tafsilotlari
│       ├── product_form.html   # Mahsulot qo'shish/tahrirlash
│       ├── product_confirm_delete.html # O'chirish tasdiqlash
│       ├── category_form.html  # Kategoriya qo'shish
│       └── search_results.html # Qidiruv natijalari
│
└── static/                      # Statik fayllar
    └── css/
        └── style.css            # CSS stillar
```

## 🚀 O'rnatish va ishga tushirish

### 1-qadam: Virtual muhit yaratish (tavsiya etiladi)
```bash
# Windows
cd django_marketplace
python -m venv venv
venv\Scripts\activate

# macOS/Linux
cd django_marketplace
python3 -m venv venv
source venv/bin/activate
```

### 2-qadam: Kerakli paketlarni o'rnatish
```bash
pip install -r requirements.txt
```

### 3-qadam: Ma'lumotlar bazasini yaratish
```bash
python manage.py makemigrations products
python manage.py migrate
```

### 4-qadam: Superuser yaratish (admin panel uchun)
```bash
python manage.py createsuperuser
```
Username, email va parolni kiriting.

### 5-qadam: Statik fayllarni yig'ish
```bash
python manage.py collectstatic
```

### 6-qadam: Serverni ishga tushirish
```bash
python manage.py runserver
```

Brauzeringizda http://127.0.0.1:8000/ manzilini oching.

## 🔑 Admin panel
Admin panelga kirish: http://127.0.0.1:8000/admin/

## 📱 CRUD Amallar

### ✅ Create (Qo'shish)
- **Mahsulot qo'shish:** Bosh sahifa yoki "Barcha mahsulotlar" sahifasidan "+ Mahsulot qo'shish" tugmasini bosing
- **Kategoriya qo'shish:** "+ Kategoriya" tugmasi orqali

### ✅ Read (Ko'rish)
- **Barcha mahsulotlar:** /products/ sahifasi
- **Bitta mahsulot:** Mahsulot kartasidagi "Ko'rish" tugmasi
- **Kategoriya bo'yicha:** Kategoriya nomini bosish

### ✅ Update (Tahrirlash)
- Mahsulot kartasidagi "Tahrirlash" tugmasi orqali

### ✅ Delete (O'chirish)
- Mahsulot kartasidagi "O'chirish" tugmasi, keyin tasdiqlash

### 🔍 Qidirish
- Navbar'dagi qidiruv maydoni orqali

## 👥 Test ma'lumotlarini yaratish
Admin panelga kirib quyidagi ma'lumotlarni qo'shing:

**Kategoriyalar:**
- Elektronika
- Kiyim
- Oziq-ovqat
- Uy-ro'zg'or buyumlari
- Kitoblar

**Mahsulotlar:**
- iPhone 15 Pro - 18 000 000 so'm
- Samsung Galaxy S24 - 12 000 000 so'm
- Nike krossovka - 1 200 000 so'm
- Lenovo noutbuk - 8 500 000 so'm

## 🛠 Model maydonlari

### Product (Mahsulot)
| Maydon | Tavsif |
|--------|--------|
| name | Mahsulot nomi |
| category | Kategoriya |
| description | Tavsif |
| price | Narxi |
| image | Rasm |
| quantity | Miqdori |
| is_available | Mavjudligi |
| seller_name | Sotuvchi ismi |
| seller_phone | Telefon raqami |
| location | Joylashuv |

### Category (Kategoriya)
| Maydon | Tavsif |
|--------|--------|
| name | Kategoriya nomi |
| slug | URL slug |
| description | Tavsif |

## 📞 Muammolar bo'lsa
Django rasmiy hujjatlari: https://docs.djangoproject.com/
