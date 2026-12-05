# Ürün odağı önerisi: Freya Usta Kulağı — Türkçe sesli servis kabul

> **Durum:** Öneri. Karar ürün sahibinde. Bu belge paket sırasını değiştirmez; kod PoC reposunda
> `SERVIS_KABUL_ENABLED` bayrağı arkasındadır ve bayrak kapalıyken mevcut davranış aynıdır.
> Buradaki etki beklentileri **pilotta doğrulanacak varsayımlardır**; hiçbir değer ölçülmüş gibi yazılmamıştır.

## 1. Tek cümle

**Müşteri arızayı nasıl anlatırsa anlatsın, usta aracı lifte almadan önce nereye bakacağını bilir.**

## 1.1 Araştırma brifiyle ilişki

Teknokent araştırma brifinin hedefi Leyla'nın **konuşma kalitesidir** (telaffuz, prozodi, gecikme, ince ayar).
Usta Kulağı bu hedefin yerine geçmez; brifin 6. çıktısı olan "örnek ses kayıtlarıyla desteklenen PoC" için
**zor durumları bir araya getiren bir uygulama** olarak önerilir: marka + ek, noktalı saat, yer adı vurgusu,
soru/uyarı tonlaması ve LLM'siz hızlı tur. Madde madde eşleme:
[araştırma brifi izlenebilirliği](arastirma-brifi-izlenebilirlik.md).

## 2. Sorun

Servis hattını arayan müşteri arızayı kendi diliyle anlatır:

> "Sabahları ilk çalıştırınca motordan tıkır tıkır ses geliyor, ısınınca geçiyor."
> "Tümsekten geçerken sağ önden takırtı var, iki haftadır."
> "Bakımdan sonra frenlerde gıcırtı başladı."

Bugün bu cümleler iş emrine çoğu zaman "müşteri ses şikâyeti" diye geçer. Varsayımımız:

1. Usta aracı lifte aldığında nereden başlayacağını bilmez; ilk muayene uzar.
2. Randevu yanlış süreyle ve yanlış uzmanlığa açılır (fren işi süspansiyon ustasına düşer).
3. Aynı sistemde kısa süre önce onarım yapıldıysa (tekrar arıza / comeback) bu kimsenin aklına gelmez;
   işçilik garantisi tartışması araç teslim edildikten sonra başlar.
4. Kırmızı bayraklar (kırmızı yağ lambası, yakıt kokusu, frende metal sesi) normal randevu sırasına girer.

## 3. Neden ses, neden Türkçe, neden Freya

Arıza tarifi sözlüdür ve Türkçede bilginin büyük kısmı **eklerdedir**:

| Bilgi | Türkçede taşıyan yapı | Örnek |
| --- | --- | --- |
| Ne zaman? | Zarf-fiil: `-(y)IncA`, `-ken`, `-DIkçA`, `-DIğIndA` | fren yap**ınca**, soğuk**ken**, hızlan**dıkça** |
| Nereden? | Ayrılma hâli `-DAn` | sağ ön**den**, motor**dan**, alt**tan** |
| Ne zamandır? | Süre eki `-DIr` | üç gün**dür**, dün**den** beri |
| Ne sesi? | Yansıma + ikileme + `-dA-`/`-lA-`/`-tI` | **gıcır gıcır**, tıkır**dı**yor, vın**lı**yor, uğul**tu** |

Genel amaçlı (İngilizce merkezli) bir asistan bu yapıları kaçırır. Freya'nın elinde zaten Türkçe heceleme,
vurgu, normalizasyon ve yerel çalışan bir hat var (KVKK açısından ses ve hafıza buluta gitmez). Bu odak,
Freya'yı "her şeyi yapan sesli asistan" yerine **yeri doldurulamayan tek bir işte** öne çıkarır.

### Ekspertiz Masası önerisiyle karşılaştırma

`urun/ekspertiz-masasi` önerisi (PoC #4, plan #4) rapor/PDF/gönderim takibine odaklanır. O iş değerlidir
ancak sesli asistanın ve Türkçe dil katmanının katkısı yoktur; DMS/CRM ürünlerinin zaten yaptığı bir
ekrandır. Usta Kulağı ise telefondaki **serbest anlatımı** yapılandırır — sesli asistanın gerçekten
gerekli olduğu yer. İki öneri birbirini dışlamaz; karar ürün sahibinindir (§9).

## 4. Hedef kullanıcı (varsayım)

| Rol | Ne kazanır |
| --- | --- |
| Servis danışmanı | Yapılandırılmış iş emri taslağı, doğru süre ve uzmanlıkla randevu |
| Usta | Lift öncesi kontrol listesi, müşterinin kendi cümlesi ve vurgulu kanıtı |
| Servis şefi | Tekrar arıza işaretleri (aynı sistem, ≤ 90 gün / ≤ 5.000 km) |
| Müşteri | Kendi kelimesiyle anlaşılmak; kırmızı bayrakta "aracı kullanmayın" uyarısı |

Hedef segment: çok markalı bağımsız servis zincirleri ve yetkili servislerin satış sonrası çağrı hatları.
Gerçek bir firma adı veya pazar büyüklüğü bu belgede iddia edilmez.

## 5. Beş sütun

1. **Yansıma kulağı.** `gıcır gıcır`, `tıkırdıyor`, `vınlama`, `uğultu` → akustik sınıf + biçimbilim dökümü.
   Sözlükte olmayan ses ("zırrr diye bir ses") Türkçe ses sembolizmiyle düşük güvenli tahmin alır
   (uzatılmış r/z → titreşim; tonlu patlamalı + kalın ünlü → tok darbe). ASCII'ye düşmüş ASR
   ("gicirdiyor") kabul edilir; "çizik", "lastik tak", "vinç", "tıkanık" yanlış pozitif vermez.
2. **Eki okuyan bağlam.** Koşul, konum, başlangıç, sıklık; "bakımdan sonra" tekrar arıza sinyali.
3. **Önce güvenlik.** `ACIL` (aracı kullanmayın, yol yardım, 112) · `BUGUN` · `PLANLI`. Mevcut
   `dispatch_emergency` önce çalışmaya devam eder.
4. **Araç Hafızası.** Kaynak etiketi zorunlu (müşteri beyanı / servis kaydı / teknisyen / danışman);
   rıza olmadan yazma yok; arayana hatırlatma yalnız ADR-F3-01 kimlik doğrulamasından sonra
   (arayan numarası + plakanın son haneleri, sözlü söylenebilir: "sıfır altmış bir");
   KVKK "beni unut"; LLM'e ad/telefon/plaka gitmez.
5. **Leyla'nın Türkçesi.**
   * Sözcük hizalama: müşteri "gıcırtı" dediyse Leyla da "gıcırtı" der; teknik dil iş emrinde kalır.
   * Tur başına tek soru: iki aday yakınsa onları ayıran soru ("virajda uğultu değişiyor mu?" → rulman mı lastik mi).
   * **Söylenişe göre ek:** Peugeot'**da** (Pejo), Renault'**nun** (Reno), BMW'**ye**, 15.00'**te**, Q3'**ünüz**.
   * **Algoritmik Sezer vurgusu:** 81 il ve servis bölgesi ilçeleri için hesaplanır (AN-ka-ra, KAY-se-ri,
     ER-zu-rum, an-TAL-ya). FreyaTTS vurgu işareti almadığı için çıktı dinleme QA'sı ve prozodi planı
     meta verisidir; literatür dışı satırlar "dinleme doğrulaması bekliyor".

## 6. PoC'ta yapılanlar (`urun/usta-kulagi`)

| Alan | Dosya | Not |
| --- | --- | --- |
| Çekirdek | `backend/servis_kabul/` | yansıma, bağlam, güvenlik, ön sınıflama, ek, Sezer, hafıza, yanıt, motor |
| API | `backend/routers/servis_kabul.py` | `analiz`, `hafiza` bayrağa bağlı; `ek`, `ek-denetle`, `sezer` yan etkisiz |
| Diyalog | `backend/dialogue.py` | bayrak açıkken arıza anlatımı → kabul turu; teyit/seçenek beklerken devreye girmez |
| Veri | `migrations/versions/025_servis_kabul_hafiza.py` | idempotent |
| Ayar | M03 kataloğu + `feature_flags` | `servis_kabul_enabled` (kapalı), `servis_kabul_max_soru` (2) |
| Arayüz | `frontend/src/UstaKulagiPanel.tsx` | Kabul Masası + Türkçe Laboratuvarı |
| Canlı hata düzeltmesi | `normalizer_rules.py`, `dialogue.py`, lift/kuyruk mesajları | "yarın 15.00’da" → Leyla "on beş.sıfırda" diyordu; "Ford’nın", "Renault’nın" |

Son madde bayraktan bağımsızdır (H01 kapsamına aday); ayrı commit'tedir.

## 7. Ölçüm planı (hepsi `NOT_RUN`)

| Ölçüt | Tanım | Nasıl |
| --- | --- | --- |
| Ön sınıflama isabeti | İlk/ilk üç hipotez ustanın kapanış bulgusundaki sistemle aynı mı | Anonim çağrı transkripti ↔ iş emri kapanış notu eşleşmesi; eşik kalibrasyon kümesinde dondurulur |
| İlk muayene süresi | Lift'e alış → teşhis kaydı | Pilot öncesi/sonrası, aynı servis |
| Tekrar arıza yakalama | Servis şefinin doğruladığı comeback işaretleri / tüm işaretler | Haftalık |
| Netleştirme yükü | Kabul başına soru sayısı, soru sırasında kapatılan çağrı oranı | Görüşme izi |
| Ek hatası | Leyla yanıtlarında ek denetçisi bulgusu | Otomatik; hedef 0 |
| Sezer dinleme | 81 il örnek cümlesinde vurgu doğru mu | İnsan dinleyici; MOS/ABX gibi simüle edilmez |

Kural puanı bir olasılık değildir ve arayüzde öyle etiketlenmiştir. Gerçek insan sesi ve SIP ölçümü G5'tedir.

## 8. Yürütme planıyla ilişki

* **F2-B** otomotiv terim düzeltme: yansıma ve ikaz lambası terimleri hotword/kanonik eşlemeye aday.
* **F3** diyalog: kabul turu bugün `dialogue.py` içinde ince bir kanca; F3-B yönlendirme/onay geldiğinde
  oraya taşınır. Hafızaya yazma ve iş emri açma **M07** onay + idempotency + makbuz kuralına bağlanmalı.
* **F4-B/C** fonoloji ve prozodi: Sezer hesaplaması F4-C'deki altı kelimelik sabit listenin yerine
  önerilir (sahip F4; bu PR F4-C'yi değiştirmez).
* **M05** sözlük: ek motoru okunuşu F4 normalizasyonundan alır; "BMW → Be Me Ve" ile çalışma kitabındaki
  "Be Em Ve" farkı M05'te çözülmeli (ek seçimi ikisinde de aynı).
* **G3** kokpit: panel operatör ve yönetici görünümüne eklendi.

## 9. Açık kararlar (ürün sahibi)

1. Ürün odağı: Usta Kulağı, Ekspertiz Masası veya ikisi birlikte?
2. Hafıza saklama süresi ve rıza metni (sözlü onay cümlesi).
3. Tekrar arıza eşikleri (öneri: 90 gün / 5.000 km).
4. Pilot servis ve veri sahibi onayı (kapanış notlarıyla eşleştirme için).

## 10. İlham: sonraki adımlar

* **Usta geri bildirim döngüsü.** Teknisyen Dikte'deki kapanış bulgusu ↔ ilk hipotez; kural puanları
  insan onayıyla kalibre edilir (öğrenen ama denetlenen kurallar).
* **"Sesi taklit edin" modu.** Müşteri "tık tık tık" derken ritmin hızı ölçülür; hızla artan ritim teker/aks
  devriyle orantılı olabilir (araştırma; F0 zamanlama özelliği gerekir).
* **Konuşma dili ve ağızlar.** "gıcırdıyo", "tıkırdıyo" (-yo) zaten yakalanıyor; bölgesel yansımalar
  (ör. "zangırdıyo") sözlüğe veriyle eklenir.
* **Proaktif kapanış.** Onarımdan 7 gün sonra giden çağrı: "Gıcırtı geçti mi?" — yanıt hafızaya
  müşteri beyanı olarak yazılır, tekrar arıza erken yakalanır.
* **Servis şefi ısı haritası.** Sistem × teknisyen tekrar arıza dağılımı (yalnız ölçülmüş veriyle).
* **Dinleme seti → kayıt → atıf.** `scripts/usta_kulagi_dinleme_seti.py --sentezle` yerel sunucudan Leyla
  kayıtlarını üretir; dinleyici notları telaffuz çalışma kitabının DINLEME_QA sayfasına girer ve F5-D'nin
  istediği "hata hangi katmanda" atfına veri olur.
