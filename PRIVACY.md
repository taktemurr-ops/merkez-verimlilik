# Gizlilik Politikası · Privacy Policy — Verimlilik / Productivity

_Son güncelleme / Last updated: 2026-11-29_

## Türkçe
- Uygulamalar internet olmadan çalışır. Notlar, görevler, kayıtlar, çizimler, belgeler ve ayarlar yalnızca **cihazınızda** saklanır. Tek istisna, sizin açıkça başlattığınız Aile Panosu paylaşımıdır (aşağıda).
- Hesap, ad, e-posta veya kişi listesi **istemeyiz ve toplamayız**. Kartvizit tarayıcı rehberinize erişmez; vCard'ı siz paylaşırsınız.
- **Kamera** yalnızca belge, kartvizit, görselden metin ve QR etiket tarama sırasında kullanılır. Metin tanıma (Google ML Kit) cihazda yapılır; görüntü yüklenmez.
- **Mikrofon** yalnızca siz ses kaydı ya da dikte başlattığınızda kullanılır. Ses kayıtları cihazda kalır.
- **Sesten yazıya**, telefonunuzun sistem konuşma tanıma hizmetini kullanır. "Yalnızca cihazda" ayarı (varsayılan açık) kapatılırsa bu hizmet sesi işlemek için internete gönderebilir; bu, telefonunuzun üreticisinin/işletim sisteminin politikasına tabidir.
- **Çevrimdışı çeviri**, onayınızla dil paketlerini (yaklaşık 30 MB) Google ML Kit üzerinden bir kez indirir; çevrilen metin cihazdan çıkmaz.
- **Fiş okuma**: fiş fotoğrafındaki metin cihazda (Google ML Kit) okunur; mağaza, tarih, tutar ve KDV tahmini yalnızca formu doldurmak içindir, fotoğraf saklanmaz ve yüklenmez.
- **Aile Panosu** varsayılan olarak yalnızca cihazdadır. "Aileyle paylaş" ya da "Davet koduyla katıl"ı seçip onaylarsanız, liste maddeleri, işaretler ve yazdığınız (isteğe bağlı) ad Google Firebase (Cloud Firestore) sunucusunda saklanır ve yalnızca davet kodunu bilenler görür; oturum anonimdir, e-posta veya telefon istenmez. Panodan ayrılabilir, sahibiyseniz panoyu sunucudan tamamen silebilirsiniz.
- **Pano geçmişi** panoyu arka planda okumaz; yalnızca "Panodan yapıştır"a bastığınızda okur.
- **Bildirimler** yalnızca hatırlatıcı ve odak zamanlayıcısı için kullanılır.
- Fatura/fiş ve fatura-teklif uygulamaları bilgilendirme amaçlıdır; resmî e-Fatura, muhasebe kaydı veya mali danışmanlık değildir.
- Reklamlar Google AdMob tarafından gösterilir. İlk açılışta bir kez seçim yaparsınız ("Kabul et" / "Yalnızca gerekli"); gereken bölgelerde Google'ın rıza formu ayrıca gösterilir. Seçiminizi Profil → Reklam ayarlarından değiştirebilirsiniz. Reklam bir işin ortasında asla gösterilmez.
- Uygulama içi satın almalar Google Play / App Store üzerinden yapılır; ödeme bilgilerinizi görmeyiz.
- Profil → "Tüm verilerimi sil" ile cihazdaki tüm verileri silebilirsiniz.
- Kumar, şans oyunu veya 18+ içerik yoktur.

## English
- The apps work offline. Notes, tasks, recordings, drawings, documents and settings are stored **only on your device**. The only exception is Family Board sharing, which you start yourself (below).
- We do **not** ask for or collect accounts, names, e-mail or contacts. The business card scanner never reads your contacts; you share the vCard yourself.
- The **camera** is used only while scanning documents, business cards, text or QR labels. Text recognition (Google ML Kit) runs on the device; images are not uploaded.
- The **microphone** is used only when you start a recording or dictation. Recordings stay on the device.
- **Voice to text** uses your phone's system speech service. If "on device only" (on by default) is turned off, that service may send audio over the internet for processing, under your phone maker's/OS policy.
- The **offline translator** downloads language packs (about 30 MB) once via Google ML Kit, with your consent; translated text never leaves the device.
- **Receipt reading**: the text on a receipt photo is read on the device (Google ML Kit); the shop, date, amount and VAT guess only fills in the form, and the photo is neither kept nor uploaded.
- **Family Board** is device-only by default. If you choose "Share with family" or "Join with invite code" and agree, list items, check marks and the (optional) name you enter are stored on Google Firebase (Cloud Firestore) and visible only to people with the invite code; sign-in is anonymous, no e-mail or phone number is asked. You can leave the board, and as its owner delete it from the server entirely.
- **Clipboard history** never reads the clipboard in the background; it reads it only when you tap "Paste from clipboard".
- **Notifications** are used only for reminders and the focus timer.
- The receipt and invoice/quote apps are for information only; they are not an official e-invoice, bookkeeping record or financial advice.
- Ads are served by Google AdMob. On first launch you choose once ("Accept" / "Essential only"); where required, Google's consent form is also shown. Change it any time in Profile → Ad settings. Ads never interrupt a task.
- In-app purchases are processed by Google Play / App Store; we never see payment details.
- Profile → "Delete all my data" removes everything stored on the device.
- No gambling, games of chance or 18+ content.

## Ek: Veri akışı ve güvenlik / Addendum: data flows and security

### Türkçe
- **Yedekleme:** Android'in kendi yedeklemesi açıksa uygulama verileri (ilerleme, ayarlar, kayıtlar) Google hesabınızdaki şifreli cihaz yedeğine dahil olabilir; bunu cihaz ayarlarından kapatabilirsiniz.
- **Şifre Kasası:** Kasa yalnızca şifreli hâlde (Argon2id + AES-256-GCM) saklanır ve yedeklenir; ana şifre hiçbir yerde tutulmaz. Biyometrik açma anahtarı yalnızca bu cihazın güvenli deposunda kalır, yedeğe ve başka cihaza taşınmaz. Kasa ekranında ekran görüntüsü ve ekran kaydı engellenir.
- **Doğrulama Kodları (2FA):** Gizli anahtarlar cihazın güvenli deposunda (Android Keystore / iOS Anahtar Zinciri) tutulan anahtarla AES-GCM ile şifrelenir; kodlar cihazda üretilir, hiçbir sunucuya gönderilmez. Kamera yalnızca QR kodu tararken kullanılır. Dışa aktarma yalnızca sizin belirlediğiniz parolayla şifreli yedek olarak yapılır.
- **PDF İmzala ve Doldur:** Belgeler ve imzanız cihazda işlenir ve yalnızca sizin seçtiğiniz yere kaydedilir/paylaşılır. Bu bir nitelikli elektronik imza (e-imza) değildir; çizilen imza görüntüsü belgeye eklenir.
- **Odak Kilidi (Android):** Seçtiğiniz uygulamaların ön plana gelip gelmediğini anlamak için "Kullanım erişimi" izni ve uyarı ekranı için "Diğer uygulamaların üzerinde göster" izni istenir; yalnızca odak oturumu sırasında kullanılır, kullanım verisi kaydedilmez ve cihazdan çıkmaz. iOS ve web'de yalnızca zamanlayıcı çalışır (sistem başka uygulamaları engellemeye izin vermez).
- **Özgeçmiş Oluşturucu:** Bilgileriniz yalnızca cihazda saklanır; PDF cihazda üretilir. Bazı yazı sistemleri (Çince, Japonca, Korece, Hintçe, Tayca vb.) için yazı tipi ilk kullanımda Google Fonts'tan bir kez indirilir; bu indirmede özgeçmiş içeriği gönderilmez.

### English
- **Backup:** If Android's own backup is on, app data (progress, settings, records) may be included in the encrypted device backup in your Google account; you can turn this off in the device settings.
- **Password Vault:** The vault is stored and backed up only in encrypted form (Argon2id + AES-256-GCM); the master password is never stored. The biometric unlock key stays in this device's secure storage and is never backed up or moved. Screenshots and screen recording are blocked on the vault screen.
- **Authenticator Codes (2FA):** Secret keys are encrypted with AES-GCM using a key held in the device's secure storage (Android Keystore / iOS Keychain); codes are generated on the device and never sent to any server. The camera is used only while scanning a QR code. Export is only an encrypted backup protected by a password you choose.
- **PDF Sign & Fill:** Documents and your signature are processed on the device and saved/shared only where you choose. This is not a qualified electronic signature; the drawn signature image is placed on the document.
- **Focus Lock (Android):** "Usage access" is requested to tell whether the apps you picked come to the foreground, and "Display over other apps" for the reminder screen; both are used only during a focus session, usage data is not stored and never leaves the device. On iOS and web only the timer works (the system does not allow blocking other apps).
- **Resume Builder:** Your details stay on the device; the PDF is created on the device. For some scripts (Chinese, Japanese, Korean, Hindi, Thai, etc.) a font is downloaded once from Google Fonts on first use; no resume content is sent with that download.

İletişim / Contact: uygulama içi Geri bildirim formu (Ayarlar › Geri bildirim gönder) / in-app Feedback form (Settings › Send feedback)

## Geri bildirim formu / Feedback form

### Türkçe
- Ayarlar › Geri bildirim gönder ile gönderilen: tür (hata / öneri / şikâyet), başlık, açıklama; isteğe bağlı e-posta adresin (yalnızca sana yanıt verebilmek için); isteğe bağlı ekran görüntüsü; onay kutusu açıksa uygulama sürümü, platform, mağaza, ekran boyutu ve dil ayarı (gönderilecek bilgi formda gösterilir).
- Mesaj rastgele bir anonim Firebase kimliğiyle Google Firebase'e (Cloud Firestore) yazılır ve geliştiriciye e-postayla iletilir; e-posta verdiysen yanıt bu adrese gelir. Ekran görüntüsü iletildikten sonra sunucudan silinir; kayıt en geç 90 gün sonra silinir. Çevrimdışıyken mesaj cihazda bekler. Forma şifre ya da kart numarası yazma.

### English
- Sent via Settings › Send feedback: type (bug / suggestion / complaint), title, description; optionally your e-mail address (only so we can reply); optionally a screenshot; if the checkbox is on, app version, platform, store, screen size and language setting (the form shows exactly what is sent).
- The message is written to Google Firebase (Cloud Firestore) under a random anonymous Firebase ID and forwarded to the developer by e-mail; if you gave an e-mail address, the reply goes to it. The screenshot is deleted from the server once forwarded; the record is deleted after at most 90 days. While offline the message waits on the device. Do not enter passwords or card numbers.

## Sunucu denetimi ve satın alma doğrulama / Server checks and purchase verification

### Türkçe
- Satın alma doğrulaması: makbuz (satın alma jetonu ya da işlem kimliği, ürün, uygulama paket adı; Amazon Appstore'da Amazon kullanıcı kimliği) ilgili mağazanın (Google Play, App Store, AppGallery, Galaxy Store, Amazon Appstore) sunucusuna sorulur ve anonim bir hesap kimliğiyle saklanır. İade ya da geri ödeme olursa o satın almanın sağladığı hak geri alınır. Ödeme bilgileri bize ulaşmaz.

### English
- Purchase verification: the receipt (purchase token or transaction ID, product, app package name; on Amazon Appstore the Amazon user ID) is checked with the store's server (Google Play, App Store, AppGallery, Galaxy Store, Amazon Appstore) and stored under an anonymous account ID. If a purchase is refunded or charged back, what it unlocked is taken back. We never receive payment details.

## Yalnız bu cihazda modu / Device only mode

### Türkçe
- **Yalnız bu cihazda modu:** Ayarlar'daki bu anahtar açıkken çevrimiçi özellikler (çevrimiçi oyun, bulut kaydı, telefon değişimi, skor tabloları, aile paylaşımı), sunucu skor denetimi, kullanım ölçümü ve çökme raporları kapanır; bu özellikler için cihazdan veri gönderilmez. Bu sırada yazdığınız geri bildirim cihazda bekler ve ancak modu kapatınca gönderilir. Satın alma yaptığınızda makbuz doğrulaması yine yapılır. Bu modda reklamlar kişiselleştirilmez; reklam gösterimi için reklam ağına yalnız temel teknik bilgiler (cihaz türü, IP adresi gibi) gider.

### English
- **Device only mode:** While this switch in Settings is on, online features (online play, cloud save, phone transfer, leaderboards, family sharing), server score checks, usage measurement and crash reports are turned off, and no data is sent from the device for them. Feedback you write meanwhile waits on the device and is sent only after you turn the mode off. If you make a purchase, the receipt is still verified. In this mode ads are not personalized; only basic technical information (such as device type and IP address) goes to the ad network to show them.

## Hesap, bulut kayıt ve sosyal özellikler / Account, cloud save and social features

### Türkçe
- **Hesap bağlama (isteğe bağlı):** Google, Apple ya da e-posta ile giriş yaparsan e-posta adresin ve hesap kimliğin Firebase Authentication'da saklanır. Amaç yalnızca ilerlemeni cihazlar arasında taşımaktır.
- **Bulut kayıt (isteğe bağlı):** Oyun ilerlemen, jetonların, satın alma hakların ve ayarların hesabına bağlı olarak saklanır; başka cihazda aynı hesapla girince geri gelir.
- **Arkadaşlar ve davetler:** Arkadaş listen, engellediğin oyuncular ve bekleyen davetler saklanır. Davet bağlantısı yalnızca masa kodunu taşır.
- **Masa iletişimi:** Hazır ifadeler ve emoji tepkileri maç süresince (sıra bekletmeli maçta en çok 31 gün) saklanır. Serbest yazı yalnızca 16 yaş ve üzeri beyan eden oyunculara açıktır.
- **Şikâyetler:** Şikâyet nedeni ve son birkaç sohbet satırı moderasyon için saklanır.
- **Yakında oyna:** Aynı Wi-Fi'deki cihazlar doğrudan haberleşir; veri sunucuya gitmez.
- **Haklar:** Ayarlar > Hesap ve bulut kayıt bölümünden verini JSON olarak indirebilir, bulut kaydını ve hesabını silebilirsin.
- Bu veriler reklam ya da ölçüm için kullanılmaz. Çocuk oyunlarında bu özelliklerin hiçbiri yoktur.

### English
- **Account linking (optional):** If you sign in with Google, Apple or e-mail, your e-mail address and account ID are stored in Firebase Authentication, only to move your progress between devices.
- **Cloud save (optional):** Your game progress, coins, purchase entitlements and settings are stored with your account and restored when you sign in on another device.
- **Friends and invites:** Your friend list, blocked players and pending invites are stored. An invite link only carries the table code.
- **Table communication:** Quick phrases and emoji reactions are kept for the duration of the match (at most 31 days for turn-based matches). Free text is only available to players who state they are 16 or older.
- **Reports:** The report reason and the last few chat lines are kept for moderation.
- **Play nearby:** Devices on the same Wi-Fi talk directly; nothing goes to a server.
- **Your rights:** In Settings > Account and cloud save you can download your data as JSON and delete your cloud save and account.
- This data is not used for ads or measurement. None of these features exist in kids games.

## Diğer Android mağazaları / Other Android stores

Galaxy Store, Amazon Appstore ve ONE store sürümlerinde uygulama içi satın almalar o mağazanın kendi ödeme sistemiyle (Samsung In-App Purchase, Amazon In-App Purchasing, ONE store IAP) yapılır; ödeme bilgileriniz bize ulaşmaz. Amazon sürümünde reklam yoktur. Xiaomi, OPPO, vivo ve HONOR sürümlerinde uygulama içi satın alma yoktur; reklamlar Google AdMob ile gösterilir (Google Play sürümüyle aynı kurallar).

In the Galaxy Store, Amazon Appstore and ONE store editions, in-app purchases go through that store's own billing (Samsung In-App Purchase, Amazon In-App Purchasing, ONE store IAP); we never receive your payment details. The Amazon edition shows no ads. The Xiaomi, OPPO, vivo and HONOR editions have no in-app purchases; ads are served by Google AdMob under the same rules as the Google Play edition.
