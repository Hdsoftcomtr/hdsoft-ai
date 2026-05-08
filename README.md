# Yapay Zeka Temeli

Bu proje HTML arayuzlu basit bir AI sohbet uygulamasi iskeletidir. API anahtari tarayiciya yazilmaz; `server.js` uzerinden guvenli sekilde OpenAI Responses API'ye istek atilir.

## Calistirma

1. `.env.example` dosyasini `.env` olarak kopyala.
2. `.env` icindeki `OPENAI_API_KEY` degerini kendi anahtarinla doldur.
3. Sunucuyu baslat:

```powershell
npm start
```

4. Tarayicida ac:

```text
http://localhost:3000
```

## Canliya gecis

Ilk canli yayin icin onerilen yol Render Web Service + persistent disk yapisidir.

- `render.yaml` Render Blueprint ayarlarini tasir.
- `.env.production.example` canli ortam degiskenleri icin guvenli sablondur.
- `DEPLOYMENT.md` adim adim yayin planini ve kontrol listesini icerir.
- Canliya `.env`, `.data`, test klasorleri, loglar ve `node_modules` yuklenmemelidir.

Bu uygulama ilk surumde kullanici ve admin verilerini `DATA_DIR` altinda JSON dosyalariyla tutar. Bu nedenle canli ortamda `DATA_DIR` kalici diske baglanmalidir. Render icin hazir deger:

```text
DATA_DIR=/opt/data
```

## Dosyalar

- `index.html`: Sohbet arayuzu ve tarayici mantigi.
- `server.js`: Guvenli backend ve `/api/chat` ucu.
- `.env.example`: Gerekli ortam degiskenleri icin ornek.

## Eklenen AI modlari

- Gorsel: gorsel prompt, analiz ve medya arsivi planlari.
- Video: storyboard, sahne akisi, seslendirme ve altyazi metni.
- Icerik: sosyal medya, reklam, e-posta ve urun metinleri.
- NLP: dogal dil isleme, baglam anlama, siniflandirma, ozetleme ve yanit uretme akislari.
- Makaleler: blog, SEO, teknik yazi ve yeniden yazim.
- Web kodlama: HTML, CSS, JavaScript, backend, olceklenebilirlik ve guvenilirlik yardimi.
- Derin arastirma: tarihi donemler, medeniyetler, yakin tarih, veri analizi, karar verme ve gunumuze uzanan kaynakli arastirma akisi.
- Ozel gelisim: tarayicida yerel kullanim sinyallerini saklayip onerileri siralar; adaptasyon ve kisisellestirme alanlarini tasir.
- Yardim: guvenlik, veri gizliligi, adalet, onyargisizlik, sorumluluk ve aciklanabilir AI ilkeleri.
- Planlar: Turkiye odakli abonelik paketleri, TL fiyatlandirma ve odeme paneli.

Ozel gelisim algoritmasi kendi kendine kod degistirmez. Guvenli sekilde hangi modlarin kullanildigini localStorage icinde tutar ve sohbet istegine kisa tercih baglami ekler.

Gercek AI baglantisinda `/api/chat` aktif modu ayri uzman profiline cevirir. Her profil modele rol, amac, cevap formati, kalite standardi ve guvenlik siniri olarak gider; bu sayede Gorsel, Video, Makale, Web Kodlama ve Ozel Gelisim ayni genel sohbet komutuyla degil, kendi uretim kurallariyla cevap verir.

- `/api/chat/modes` aktif uzman profillerini JSON olarak dondurur.

## Dil ve odeme

- Site arayuzu Turkce kalir.
- Mesaj kutusu yazilan dili otomatik algilar ve rozette bayrak gosterir.
- Gercek model baglandiginda algilanan dil sunucuya iletilir; ana cevap dili Turkce tutulur.
- Odeme yontemleri yalnizca Turkiye icindir: kredi karti, PayTR ve havale/EFT.
- `/api/payments/options` Turkiye odeme seceneklerini JSON olarak dondurur.
