# YZM101 - Ödev: Algoritma ve Dokümantasyon

* **Öğrenci Adı Soyadı:** Mohamad Obari
* **Öğrenci Numarası:** [260411201]
* **Seçilen Senaryo:** Senaryo B (Öğrenci Not Değerlendirme)

## 1. Problem Tanımı ve Süreç
Bu sistem, bir öğrencinin dönem içi ve dönem sonu başarısını değerlendirerek geçme/kalma durumunu ve harf notunu belirler. Kullanıcıdan girdi olarak vize ve final notlarını alır; ağırlıklı ortalamayı hesapladıktan sonra çıktı olarak 40'ın altındaki notlar için "Kaldı" bilgisini, 40 ve üzeri notlar için ise ağırlıklı ortalama ile karşılık gelen harf notunu üretir.

## 2. Sözde Kod (Pseudocode)
```text
BAŞLA
  GİRDİ: Vize, Final
  Ortalama = (Vize * 0.40) + (Final * 0.60)
  EĞER (Ortalama < 40) İSE:
    YAZDIR: "Kaldı"
  DEĞİLSE:
    HarfNotu = Ortalamaya göre harf aralığını hesapla (AA - DC)
    YAZDIR: Ortalama, HarfNotu
BİTİR
```

## 3. Akış Şeması (Flowchart)
![Akış Şeması](assets/flowchart.png)

## 4. Kullanılan Araçlar ve Karşılaşılan Zorluklar
* **Akış Şeması Aracı:** draw.io
* **Kısa Değerlendirme:** Akış şemasındaki karar dallanmalarını standart sembollerle hizalamak ve Markdown görsel bağlantısını doğru dosya yoluyla eşleştirmek başlangıçta dikkat gerektirdi.

## 5. Depo Bağlantısı
https://github.com/mohamadoubari249-prog/yzm101-odev
