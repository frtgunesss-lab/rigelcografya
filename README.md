# 🌍 Rigel — KPSS Coğrafya

Türkiye Coğrafyası soru bankası ve pratik uygulaması. TYT / AYT / KPSS için hazırlanmıştır.

## 📁 Dosya Yapısı

```
├── index.html      ← Uygulama (bunu açarak çalıştır)
└── sorular.js      ← Soru veritabanı (güncellenebilir)
```

## 🚀 Kullanım

1. `index.html` ve `sorular.js` dosyalarını **aynı klasörde** tut
1. `index.html`’i tarayıcıda aç — hepsi bu kadar!

> GitHub Pages’de yayınlamak için **Settings → Pages → Branch: main** seç.

## 📊 İçerik

|Modül             |Soru Sayısı|
|------------------|-----------|
|Coğrafi Konum     |35         |
|Yer Şekilleri     |66         |
|İklim ve Bitki    |67         |
|Madenler ve Enerji|53         |
|Beşeri Coğrafya   |63         |
|Toprak ve Çevre   |35         |
|Karışık (deneme)  |50         |
|**TOPLAM**        |**369**    |

Harita Pratik: 10 interaktif il sorusu

## ✏️ Yeni Soru Ekleme

`sorular.js` dosyasını aç, ilgili modülün dizisine ekle:

```js
{
  modul: `Yer Şekilleri`,
  metin: `Soru metni buraya gelecek?`,
  siklar: [`A şıkkı`, `B şıkkı`, `C şıkkı`, `D şıkkı`, `E şıkkı`],
  cevap: 2,          // 0=A, 1=B, 2=C, 3=D, 4=E
  ipucu: `İpucu metni`,
  aciklama: `Cevap açıklaması`,
  zorluk: `ORTA`     // KOLAY | ORTA | ZOR
},
```

## 🔧 Özellikler

- ✅ 369 soru — şık sırası karıştırılmış, cevap dağılımı dengelenmiş
- 🗺️ İnteraktif Türkiye haritası ile pratik
- 📊 Bölgesel performans analizi
- ⏱️ Zamanlı sınav modu
- 📱 Mobil uyumlu (PWA-ready)
- 🔐 Kullanıcı girişi ekranı

-----

*Rigel © 2025 — Tüm hakları saklıdır.*