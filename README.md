# Customer Segmentation with K-Means 🛍️

E-ticaret müşterilerini alışveriş davranışlarına göre segmentlere ayıran bir Machine Learning projesi.

## Proje Hakkında

1460 müşterinin yıllık harcama, satın alma sıklığı ve son alışveriş tarihi bilgilerini kullanarak K-Means kümeleme algoritması ile 4 farklı müşteri segmenti oluşturuldu. Her segmente özel pazarlama kampanyası önerildi.

## Müşteri Segmentleri

| Segment | Özellik | Kampanya |
|---|---|---|
| 💎 Kayıp VIP | Yüksek harcama, uzun süredir gelmiyor | %25 indirim kuponu — geri kazan |
| 🔄 Sadık Müşteri | Sık alışveriş, orta harcama | Özel hediye kartı |
| ⚡ Sık Alan | Çok sık, düşük harcama | Sonraki 5 alışverişte %10 indirim |
| 📧 Düşük Değerli | Az harcama, seyrek geliyor | Farkındalık maili |

## Kullanılan Teknolojiler

- Python 3
- NumPy & Pandas
- Scikit-learn (K-Means, StandardScaler)
- Matplotlib

## Proje Adımları

### 1. Veri Oluşturma
- 200 müşteri, 3 özellik: yıllık harcama, satın alma sıklığı, son alışveriş günü

### 2. Optimal Küme Sayısı
- Elbow Method ile 4 kümenin optimal olduğu belirlendi

### 3. Kümeleme
- StandardScaler ile normalizasyon
- K-Means ile 4 segment oluşturuldu

### 4. İş Kararı
- Her segmente özel pazarlama kampanyası önerildi

## Öğrendiklerim

- K-Means algoritması nasıl çalışır
- Elbow Method ile optimal küme sayısı bulma
- StandardScaler ile normalizasyon neden gerekli
- Veri analizinden iş kararına geçiş
