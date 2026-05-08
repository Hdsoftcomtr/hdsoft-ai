# Canliya Gecis Plani

Bu proje Node.js web servisi olarak calisir. Frontend `index.html`, backend `server.js` icindedir. Kullanici, admin ve ayar verileri varsayilan olarak JSON dosyalariyla `DATA_DIR` altinda tutulur.

## Onerilen ilk yayin

Ilk canli yayin icin en pratik secim: Render Web Service + persistent disk.

Neden:
- Uygulama backend ister; sadece statik hosting yetmez.
- Kullanici, admin, odeme ve site ayarlari dosyaya yaziliyor.
- Render gibi PaaS servislerde normal dosya sistemi gecicidir; kalici veri icin disk gerekir.
- Bu asamada veritabani kurmadan hizli canliya cikabiliriz.

Kullanici artinca ikinci asama:
- JSON dosya verilerini Postgres veya baska yonetilen veritabanina tasimak.
- Odeme callbacklerini ve fatura/abonelik durumlarini veritabaninda tutmak.

## Canliya gidecek dosyalar

- `index.html`
- `server.js`
- `package.json`
- `render.yaml`
- `.env.production.example`
- `assets/`
- `README.md`
- `DEPLOYMENT.md`

Canli pakete gitmemesi gerekenler:

- `.env`
- `.data/`
- `.data-*/`
- `.auth-test-data/`
- `.codex-preview/`
- `*.log`
- `release/`
- `node_modules/`

## Render kurulumu

1. Projeyi GitHub deposuna yukle.
2. Render Dashboard > New > Blueprint sec.
3. Depoyu bagla; `render.yaml` kok dizinde oldugu icin Render otomatik okur.
4. Ortam degiskenlerini Render panelinde doldur:
   - `OPENAI_API_KEY`
   - `ADMIN_EMAIL`
   - `ADMIN_USERNAME`
   - `ADMIN_PASSWORD`
   - `ADMIN_EMAILS`
   - PayTR ve banka bilgileri
5. Persistent disk ayari:
   - Mount path: `/opt/data`
   - `DATA_DIR=/opt/data`
6. Deploy tamamlaninca `/health` kontrol et.
7. Admin hesabi ile giris yap.
8. Admin panelinden site, odeme, AI baglantilari ve kullanici ayarlarini kontrol et.

## Render ortam degiskenleri

`render.yaml` kritik gizli degerleri `sync: false` olarak birakir. Bu degerler Git'e yazilmaz, Render panelinde elle girilir.

Zorunlu:

- `OPENAI_API_KEY`
- `SESSION_SECRET`
- `ADMIN_EMAIL`
- `ADMIN_USERNAME`
- `ADMIN_PASSWORD`
- `ADMIN_EMAILS`

Turkiye odeme:

- `PAYTR_MERCHANT_ID`
- `PAYTR_MERCHANT_KEY`
- `PAYTR_MERCHANT_SALT`
- `BANK_TRANSFER_BANK_NAME`
- `BANK_TRANSFER_ACCOUNT_NAME`
- `BANK_TRANSFER_IBAN`

## Domain ve SSL

Render servis URL'si ilk test icin yeterlidir. Domain baglaninca:

1. Render > service > custom domains bolumunden domain ekle.
2. DNS tarafinda Render'in verdigi CNAME/A kayitlarini gir.
3. SSL sertifikasinin aktif olmasini bekle.
4. Siteyi HTTPS ile test et.

## Canli oncesi kontrol listesi

- Admin sifresi guclu mu?
- `OPENAI_API_KEY` calisiyor mu?
- `/health` cevap veriyor mu?
- Kayit/giris calisiyor mu?
- Yeni kullaniciya ucretsiz kredi geliyor mu?
- Admin panelinde kullanici listesi gorunuyor mu?
- Kredi, paket, rol, silme ve sifre sifirlama calisiyor mu?
- IBAN/PayTR/kredi karti ayarlari dogru mu?
- Bakim modu kapali mi?
- Site dil ve tema ayarlari dogru mu?
- Persistent disk aktif mi?
- `.data` yedegi alinmis mi?

## Sonraki teknik asama

Canli testten sonra oncelik sirasi:

1. Verileri Postgres'e tasima.
2. PayTR callback ve odeme kaydi endpointlerini canliya alma.
3. Dosya/gorsel/video uretim servislerini gercek dosya ciktilariyla baglama.
4. Gunluk otomatik veri yedegi.
5. Admin paneline yedek indir/yukle araci.
