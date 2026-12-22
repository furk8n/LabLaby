# LabLaby Gizlilik Politikası

*Son güncelleme: 22 Aralık 2026 (Google ile senkron eklendi)*

LabLaby (Chrome eklentisi ve Windows masaüstü programı), Furkan Safa Belen tarafından geliştirilen ücretsiz bir akademik okuma aracıdır. Bu politika, eklentinin hangi bilgileri nerede tuttuğunu açıklar.

## Hangi bilgiler tutulur?

Yalnızca senin eklediğin bilgiler:

- etiketlediğin makalelerin başlığı, yazar satırı, adresi ve DOI'si,
- okudum / okuyacağım durumu, etiketlerin ve kısa notların,
- kaydettiğin alıntılar, alıntılara yazdığın yorumlar ve sayfa numaraları,
- takip ettiğin yazarlar, hatırlatıcıların ve eklenti ayarların.

## Bu bilgiler nerede durur?

- **Chrome'un kendi depolama alanında**, senin bilgisayarında. Etiket, not ve okuma listesi, Chrome'da senkronizasyon açıksa Google hesabın üzerinden kendi diğer bilgisayarlarına taşınır. Bu, Chrome'un kendi senkronizasyonudur; geliştirici bu verilere erişemez.
- Alıntılar yalnızca o bilgisayarda tutulur.
- **LabLaby masaüstü programı** kuruluysa eklenti onunla yalnızca bilgisayarın içinde (127.0.0.1) konuşur: indirilen makale PDF'lerini programa bildirir, etiketleri ve vurguları eşitler. Bu bağlantı internete çıkmaz.

## Google ile senkron (masaüstü programı, isteğe bağlı)

Masaüstü programında **Ayarlar → Google ile senkron** ile giriş yaparsan:

- Giriş Google'ın kendi sayfasında yapılır; şifren LabLaby'ye gelmez. LabLaby yalnızca iki dar izin ister: Drive'ında kendine ayrılmış gizli bir uygulama alanı (`drive.appdata`) ve yalnızca kendi oluşturduğu dosyalar (`drive.file`). **Drive'ındaki diğer dosyalarını göremez.**
- Kütüphanenin bir kopyası (etiketler, notlar, vurgular, okuma ilerlemesi, yapay zekâ özetleri) bu gizli alana yazılır. "PDF'leri de eşitle" açıksa PDF'ler Drive'ında görünür bir **LabLaby** klasörüne yüklenir.
- Bu veriler **senin Google hesabında** durur; geliştiriciye ya da başka bir sunucuya gitmez. Giriş anahtarı bilgisayarında Windows şifrelemesiyle saklanır.
- **Çıkış yap** eşitlemeyi durdurur ve izni geri alır; **Buluttaki veriyi sil** gizli alandaki kopyaları siler, istersen PDF klasörünü de Drive'ın çöp kutusuna taşır. İzni istediğin an https://myaccount.google.com/permissions adresinden de kaldırabilirsin.

## Ne gönderilir, kime?

- **Geliştiriciye hiçbir veri gönderilmez.** Eklentide analiz, izleme ya da reklam yoktur; veriler satılmaz ve paylaşılmaz.
- Yalnızca sen kaynakça (APA 7 / BibTeX) istediğinde, makalenin başlığı ya da DOI'si künye bilgisini almak için **Crossref**'e (api.crossref.org) gönderilir. Başka bir bilgi gönderilmez.
- Geri bildirim düğmesine basarsan e-posta programında bir taslak açılır; göndermek senin kararındır.

## İzinler neden gerekiyor?

Eklenti, Google Scholar, DergiPark, ERIC, PubMed, YÖK Tez ve ProQuest sayfalarında makale başlıklarının yanına etiket düğmelerini koymak için bu sitelerde çalışır. Yayıncı sitelerinde çalışması isteğe bağlıdır ve yalnızca sen izin verirsen açılır. Diğer izinler (sağ tık menüsü, hatırlatıcı bildirimleri, indirmeler, depolama) yalnızca adı geçen özellikler için kullanılır.

## Verilerini silmek

Eklentinin okuma listesinden tek tek silebilir, ayarlardan yedek alabilir ya da eklentiyi kaldırarak tüm verilerini silebilirsin.

## İletişim

Soruların için: https://github.com/furk8n/LabLaby/issues

---

# LabLaby Privacy Policy (English)

LabLaby (Chrome extension and Windows desktop app) is a free academic reading tool developed by Furkan Safa Belen.

- **What is stored:** only what you add: titles, author lines, URLs and DOIs of papers you tag; read / to-read status, tags and short notes; saved quotes and comments; followed authors, reminders and settings.
- **Google sync (desktop app, optional):** if you sign in with Google, LabLaby uses only two narrow Drive permissions (`drive.appdata` and `drive.file`). It cannot see your other Drive files. A copy of your library is stored in a hidden app folder in your own Drive, and your PDFs go to a visible "LabLaby" folder if you choose. This data stays in your Google account and is never sent to the developer.
- **Where:** in Chrome's own storage on your computer. Your tags, notes and reading list are synced to your other computers through your Google account if Chrome sync is on; the developer has no access to this data. Quotes stay on the computer they were saved on. If the LabLaby desktop app is installed, the extension talks to it only inside your computer (127.0.0.1).
- **What is sent:** nothing is sent to the developer: there are no analytics, tracking or ads, and data is never sold or shared. When you ask for a reference (APA 7 / BibTeX), only the paper's title or DOI is sent to Crossref (api.crossref.org) to fetch its metadata.
- **Deleting your data:** remove items from your reading list, or uninstall the extension to delete all of its data.
- **Contact:** https://github.com/furk8n/LabLaby/issues
