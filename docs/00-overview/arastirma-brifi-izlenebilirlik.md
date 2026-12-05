# Teknokent araştırma brifi → plan → kod izlenebilirliği

> Kaynak: "FreyaTTS ile Doğal ve İnsansı Yapay Zekâ Sesli Asistan" araştırma brifi (teknokent, 30 Ekim 2026).
> Bu belge brifi kopyalamaz; her başlığı plandaki karşılığına, PoC'taki **ölçülmüş** durumuna ve
> Usta Kulağı önerisinin ([ürün odağı](urun-odagi-usta-kulagi.md)) katkısına bağlar.
> Ölçülmemiş her değer "ölçüm bekleniyor"dur; tek örnekli gecikmeler p95 diye okunmaz.

Brifin nihai hedefi tek cümleyle: telefonda konuşan, otomotiv terimlerini doğru söyleyen, doğal vurgu ve
duraklama kullanan, mevcut sesi koruyan, düşük gecikmeli bir asistan. Plan (F0–F6 + ortak katman) bu
hedefin kendisidir; Usta Kulağı bu hedefi **gösteren uygulama** (brif çıktısı 6) olarak önerilir, yerine geçmez.

## 1. Araştırma başlıkları

### A. FreyaTTS'in teknik yapısı

| Brif maddesi | Planda | PoC bugün | Durum |
| --- | --- | --- | --- |
| Mimari, TTS aşamaları | [F5 spec](../stages/F5-neural-synthesis/spec.md), [hat v2](../01-architecture/pipeline-v2.md) | Karakter tabanlı (92 simge), G2P/fonemleyici yok; ön işlem dışarıda | Belgelendi |
| Türkçe destek ve sınırlar | [current-state](current-state.md) §2 F4 L1–L12, F5 N1–N11 | Desteklenmeyen tek karakter yanıtı düşürebiliyor (L5) | Bulgu açık |
| GPU, bellek, performans | [GPU yöneticisi](../cross-cutting/gpu-resource-manager.md), M06 | Tepe VRAM 7478 / 8188 MiB (masaüstü payı dahil, ön ısıtma öncesi) | Ölçüldü (tek ortam) |
| Özelleştirme / fine-tuning | [F5-D](../execution/packages/W5/F5-D-lora.md) | LoRA adaptörü yok | `NOT_RUN` |

### B. Türkçe telaffuz ve konuşma kalitesi

| Brif maddesi | Planda | PoC bugün | Usta Kulağı katkısı | Durum |
| --- | --- | --- | --- | --- |
| Yanlış telaffuz nedenleri | F4 spec L1–L12; F5-D katman atfı | Terim doğruluğu %48,04 (TTS→STT birleşik; hangi modelden olduğu ayrılmadı) | Dinleme seti hata türünü satır satır kaydettirir | Hedef %95; `FAIL` |
| Marka/model seslendirme | [M05](../execution/packages/W1/M05-ortak-sozluk.md), [ADR-X-04](../01-architecture/adr/ADR-X-04-sozluk-okunus-onayi.md) | Sözlük var; BMW "Be Me Ve" (çalışma kitabında "Be Em Ve") | **Söylenişe göre ek**: Peugeot'da, Renault'nun, BMW'ye, Q3'ünüz | Yapısal test `PASS`; dinleme `NOT_RUN` |
| Sayı, fiyat, tarih, para | [F4-A](../execution/packages/W2/F4-A-normalizasyon-plan.md), [ADR-F4-02](../01-architecture/adr/ADR-F4-02-saat-tarih-okuma.md) | Brifin üç örnek cümlesi doğru normalize ediliyor | **Canlı hata düzeltmesi:** teyit cümlesindeki "yarın 15.00’da" Leyla'ya "on beş.sıfırda" okutuyordu → "on beşte" | Regresyon testi `PASS` |
| Kelime sonu uzama, heceleme | F5 N11, F6 R2–R3, F4-B | Kısa ifade sınırı küçük örneklemle | — | Ölçüm bekleniyor |
| Telaffuz sözlüğü | M05; telaffuz çalışma kitabı (xlsx) | Zengin sözlük canlı yolda tam kullanılmıyor (L4) | Ek denetçisi sözlük okunuşunu kullanır; okunuş düzelince ek de düzelir | Açık |
| Normalizasyon ve G2P | [F4-B](../execution/packages/W3/F4-B-fonoloji-g2p.md) | Üç ayrı normalizer (L7/L12) | Ek motoru okunuşu tek sahip F4'ten alır (kural 8) | Açık |

### C. Doğal ve insansı konuşma

| Brif maddesi | Planda | Usta Kulağı katkısı | Durum |
| --- | --- | --- | --- |
| Vurgu, ritim, tonlama | [F4-C](../execution/packages/W4/F4-C-prozodi.md) | **Algoritmik Sezer vurgusu** (81 il + ilçeler); F4-C'deki 6 kelimelik sabit listenin yerine öneri | Kural `PASS`; dinleme `NOT_RUN` |
| Hız ve duraklama kontrolü | F4-C, F6 (hızın tek sahibi) | Yanıt parçaları C7 `ResponsePlan` biçiminde; prozodi profili F4-C'ye **öneri** | Uygulanmadı (F4-C) |
| Soru / bilgi / ikna tonlaması | F4-C konuşma eylemi profilleri | Parça türü `info`/`question`/`safety`; **"sakin ses, ciddi uyarı"**: PLANLI arızada alarm tonu yok, yalnız güvenlik parçası `emniyet_uyarisi` ve kesilemez | Yapısal test `PASS` |
| Robotikliğin azaltılması | F4-C, F5-C | Sözcük hizalama (müşteri "gıcırtı" dediyse Leyla da "gıcırtı" der), tur başına tek soru | İnsan değerlendirmesi bekleniyor |
| Mevcut kadın sesini koruma | Leyla seed 9 (kural 7), F5-C kimlik | Ses modeline dokunulmaz | Değişmedi |

### D. Fine-tuning

| Brif maddesi | Planda | Not |
| --- | --- | --- |
| Destek, sesi değiştirmeden uyarlama, LoRA/PEFT | [F5-D](../execution/packages/W5/F5-D-lora.md) | Önce hata katmanlara ayrılır; ön uç düzeltmesi yetiyorsa `NO_TRAINING_NEEDED` geçerli sonuçtur |
| Otomotiv Türkçe veri seti | [veri kümeleri](../testing/datasets.md) | Usta Kulağı dinleme seti (152 cümle) hata atfı ve sonraki veri hazırlığı için girdi; **eğitim verisi değildir** |
| Veri miktarı, GPU, süre; önce/sonra karşılaştırma | F5-D bellek bütçesi, [ölçüm planı](../testing/measurement-plan.md) | `NOT_RUN` |

### E. Gerçek zamanlı entegrasyon

| Brif maddesi | Planda | PoC bugün | Usta Kulağı katkısı | Durum |
| --- | --- | --- | --- | --- |
| LLM ile birlikte çalışma | F3, M06 | LLM gerektiren tur ~6 s (tek örnek) | Arıza kabul turu **LLM'e gitmez** (test SK86) | Yapısal `PASS` |
| Streaming TTS, düşük gecikme | [F2-C](../execution/packages/W4/F2-C-akis-tanima.md), F5-A, F6-A | İlk ses 1,4–3,2 s LLM'siz turlarda (tek örnek) | Kabul analizi CPU p50 0,44 / p95 0,55 / p99 0,68 ms, n=1800, hata 0 (PoC `evidence/URUN-USTA-KULAGI/20261205-1923-5d0bdf5`, 2 çekirdekli bulut CPU; önceki çalıştırmada p95 0,72 ms — hedef makinede tekrar ölçülmeli; **TTFA değildir**, toplanmaz) | Hedef 1,2 s p95: ölçüm bekleniyor |
| TTFA, RTF, toplam gecikme | [gecikme bütçesi](../01-architecture/latency-budget.md) | p95 ölçümü yok | Beklenen yanıt türü (C6 `expected_slot`) F1 tur sonu profili için hazır | `NOT_RUN` |
| Barge-in | [F1-B](../execution/packages/W3/F1-B-soz-kesme.md) | Ölçülmedi | Güvenlik parçası `interruptible=false` önerisi | `NOT_RUN` |
| Telefon kalitesi, SIP/Asterisk | [F6-D](../execution/packages/W5/F6-D-chan-websocket.md), [ADR-X-01](../01-architecture/adr/ADR-X-01-asterisk-dagitim.md), [G5](../execution/stages/G5-gercek-insan-sip.md) | Gerçek SIP ve insan sesi `HOLD` | — | `HOLD` |

## 2. Beklenen çıktılar

| # | Çıktı | Karşılayan | Eksik |
| --- | --- | --- | --- |
| 1 | Teknik araştırma raporu | PoC'taki mimari/teknik rapor belgeleri + bu plan | Brif başlıklarına göre tek rapor; bu tablo iskelet olabilir |
| 2 | Türkçe telaffuz problemleri ve çözümleri | current-state L1–L12; M05/F4; ek motoru, ek denetçisi, noktalı saat düzeltmesi | Dinleme sonuçları |
| 3 | Doğal konuşma ve prozodi önerileri | F4-C; Sezer; "sakin ses, ciddi uyarı"; C7 parça türleri | F4-C uygulaması ve dinleme |
| 4 | Fine-tuning uygulanabilirliği | F5-D | Hata atfı ölçümü |
| 5 | Gerçek zamanlı performans analizi | Gecikme bütçesi; tek örnekli ölçümler | p50/p95/p99 + örnek sayısı (G4), SIP (G5) |
| 6 | Örnek ses kayıtlarıyla PoC | Usta Kulağı paneli + `scripts/usta_kulagi_dinleme_seti.py --sentezle` (yerel sunucu, Leyla seed 9) | Kayıtlar ve dinleyici notları henüz yok |

## 3. Sunumda söylenebilecekler / söylenemeyecekler

Söylenebilir: kodda olan ve testi geçen davranışlar (ek seçimi, noktalı saat düzeltmesi, kimlik doğrulamalı
hafıza, LLM'siz kabul turu), yukarıdaki ölçülmüş tek ortam değerleri ve neyin ölçülmediği.

Söylenemez: "doğal konuştuğu kanıtlandı", "gecikme hedefi tuttu", "ön sınıflama %X isabetli",
"Sezer vurgusu Leyla'da doğru" — bunlar dinleme, G4 ve G5 ölçümü ister.
