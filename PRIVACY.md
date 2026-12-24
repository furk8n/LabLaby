# LabLaby Gizlilik Politikası

*Son güncelleme: 24 Aralık 2026 (Crossref, yapay zekâ ve güncelleme denetimi açıklandı)*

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
- Künye bilgisini almak için **Crossref**'e (api.crossref.org) yalnızca makalenin DOI'si ya da başlığı ve bir yazarın soyadı gönderilir; PDF'in içeriği gönderilmez:
  - **Eklenti**, sen kaynakça (APA 7 / BibTeX) ya da künye istediğinde sorgular. Kaydettiğin alıntının künyesi eksikse ve DOI'si biliniyorsa bunu kendiliğinden de yapar.
  - **Masaüstü programı**, kütüphanene eklenen PDF'lerde bulduğu DOI'leri kendiliğinden sorgular; künyeyi doğrulamak ve dosyayı adlandırmak için gereklidir. İnternet yoksa sonra yeniden dener.
- **Yapay zekâ (masaüstü programı, isteğe bağlı):** Kendi API anahtarını ya da yapay zekâ sunucunu bağlarsan, özet istediğinde ya da makaleye soru sorduğunda makalenin künyesi ve metni, soruların ve o sohbetteki son mesajlar **yalnızca seçtiğin hizmete** (Anthropic, OpenAI, Google Gemini ya da adresini girdiğin sunucu) gönderilir. Sen bir düğmeye basmadan ya da soru göndermeden makale metni gitmez ve ilk kullanımda onayın istenir. Bilgisayarındaki yerel bir modeli (ör. Ollama) seçersen metin bilgisayarından çıkmaz. Gönderilen veriler için o hizmetin kendi gizlilik koşulları geçerlidir.
- **Claude uygulaması (masaüstü programı, isteğe bağlı):** LabLaby'yi Claude uygulamasına bağlarsan Claude, isteklerini yerine getirirken kütüphanende arama yapabilir; makale metinlerini, vurgularını ve notlarını okuyabilir. Claude'un okuduğu bilgiler Anthropic'e gider ve Anthropic'in gizlilik koşulları geçerlidir.
- **Güncellemeler:** Masaüstü programı yeni sürüm olup olmadığını düzenli olarak GitHub'dan denetler. Bu sırada kütüphanenle ilgili bir bilgi gönderilmez.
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
- **What is sent:** nothing is sent to the developer: there are no analytics, tracking or ads, and data is never sold or shared.
- **Crossref:** to fetch reference details, only a paper's DOI, or its title and one author's surname, is sent to Crossref (api.crossref.org). The PDF's content is never sent there. The extension does this when you ask for a reference (APA 7 / BibTeX) or its details, and automatically when a quote you save has a DOI but incomplete details. The desktop app automatically looks up DOIs it finds in PDFs added to your library, to verify the reference and name the file; if you are offline, it tries again later.
- **AI (desktop app, optional):** if you connect your own API key or AI server, then when you request a summary or ask about a paper, its reference details and text, your questions and the recent messages in that conversation are sent **only to the service you chose** (Anthropic, OpenAI, Google Gemini or the server whose address you entered). No paper text is sent until you click a button or send a question, and you are asked to confirm the first time. If you choose a local model on your own computer (such as Ollama), the text does not leave your computer. That service's own privacy terms apply to what is sent.
- **Claude app (desktop app, optional):** if you connect LabLaby to the Claude app, Claude can search your library and read paper texts, highlights and notes while carrying out your requests. What Claude reads is sent to Anthropic, and Anthropic's privacy terms apply.
- **Updates:** the desktop app regularly checks GitHub for new versions. No information about your library is sent.
- **Deleting your data:** remove items from your reading list, or uninstall the extension to delete all of its data.
- **Contact:** https://github.com/furk8n/LabLaby/issues
