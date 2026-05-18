# Uzak Dosya Erişim Portalı

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/MSSQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Durum-Canlıda-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/Tür-Özel%20Kurumsal%20Yazılım-blue?style=flat-square" />
</p>

---

> Bu proje bir otomotiv bayilik grubu için özel kurumsal yazılım olarak geliştirilmiştir.
> Bu repo yalnızca proje yapısını ve dokümantasyonu **portfolyo amaçlı** paylaşmaktadır. Kaynak kod dahil edilmemiştir.

---

## Genel Bakış

Farklı lokasyonlardaki kullanıcıların merkezdeki ERP sistemi sipariş eklerine **tarayıcı üzerinden güvenli erişim** sağladığı web portalı. Önceden dosyalar e-posta ile paylaşılıyor ve güncel versiyona ulaşmak zaman alıyordu.

Sistem merkezdeki ERP veritabanına bağlanarak ilgili bölgeye ait siparişleri listeler; kullanıcılar belgeleri tarayıcıdan görüntüleyebilir veya indirebilir.

---

## Teknoloji Yığını

```
Backend    → FastAPI · Python
Frontend   → React 18 · TypeScript · Vite
Veritabanı → MSSQL (ERP doğrudan bağlantı)
Auth       → Kullanıcı bazlı yetkilendirme
```

---

## Mimari

```
backend/
├── main.py              # FastAPI uygulama giriş noktası
├── create_admin.py      # Yönetici hesabı oluşturma aracı
├── requirements.txt
└── src/
    ├── routes/          # Dosya listeleme ve indirme endpoint'leri
    ├── auth/            # JWT tabanlı kimlik doğrulama
    ├── db/              # ERP veritabanı sorguları
    └── utils/

frontend/
└── src/
```

---

## Temel Özellikler

- ERP veritabanına canlı bağlantı — her zaman güncel dosyalar
- Kullanıcı bazlı yetkilendirme: her kullanıcı yalnızca kendi bölgesini görür
- PDF, Excel ve görsel dosyalar için tarayıcı içi önizleme
- Tüm erişim işlemleri kayıt altında (denetim trail'i)
- E-posta yoluyla dosya paylaşım trafiğini sıfıra indirdi


