# FREYA 2.0 — MASTER DEVELOPMENT & IMPLEMENTATION PLAN

**Tek Markdown belgesi · 29 Kasım 2026 · Registry snapshot**

- Plan: [FreyaOtomotivUltra](https://github.com/seydivakkas/FreyaOtomotivUltra)
- Kod: [FreyaTTS_Automotive_PoC](https://github.com/seydivakkas/FreyaTTS_Automotive_PoC)
- Kaynak registry: [registry.json](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/registry.json)
- Registry blob SHA: `4aa92077007231b817d18da45aa7c2d7f1422020`

Bu belge mevcut planın birleştirilmiş okuma/yürütme kopyasıdır. Yeni görev, test veya kabul kararı icat etmez. Asıl paket dosyaları algoritma, fixture, ayrıntılı görev uygulama talimatı ve rollback için yetkili kaynak olarak korunmuştur. Bu belgede **800 görevin tamamı özgün kimlik ve başlığıyla, 2.878 testin tamamı senaryo ve beklenen sonucuyla, 677 kapının tamamı koşuluyla** ayrı ayrı listelenir. Merkezi kurallar, sözleşmeler ve G3 arayüz planı ayrıca eklenmiştir. Paketlerdeki ayrıntılı uygulama metinlerinin tamamı bu kopyaya gömülmemiştir.

## 1. Kapsam

| Kayıt | Toplam | Zorunlu | İsteğe bağlı |
| --- | --- | --- | --- |
| Paket/aşama | 39 | 37 | 2 |
| Atomik görev | 800 | 752 | 48 |
| Test tanımı | 2878 | 2668 | 210 |
| Kabul kapısı | 677 | 637 | 40 |


Bu adetler plan kayıtlarıdır; gerçekleştirilmiş deney veya başarılı test sonucu değildir. Registry anlık görüntüsünde bütün durumlar NOT_RUN; kod deposu [M00 PR #2](https://github.com/seydivakkas/FreyaTTS_Automotive_PoC/pull/2) ve [H01 PR #3](https://github.com/seydivakkas/FreyaTTS_Automotive_PoC/pull/3) HOLD olarak raporlanmıştır. Önkoşulları ve kanıtı yeniden doğrulamadan sonraki paket başlatılmaz. G5 gerçek insan/SIP ve pilot ayrı izin gerektirir.

## 2. Paket indeksi ve doğrudan bağımlılıklar

| Sıra | Paket | Dalga | Önkoşullar | Görev | Test | Kapı | Kapsam |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | [M00](#paket-m00) | W0 | — | 16 | 0 | 11 | Zorunlu |
| 2 | [H01](#paket-h01) | W0 | M00 | 16 | 18 | 6 | Zorunlu |
| 3 | [M01](#paket-m01) | W1 | M00, H01 | 16 | 36 | 13 | Zorunlu |
| 4 | [M02](#paket-m02) | W1 | M01 | 18 | 48 | 14 | Zorunlu |
| 5 | [M03](#paket-m03) | W1 | M01 | 18 | 48 | 14 | Zorunlu |
| 6 | [M04](#paket-m04) | W1 | M01, M02 | 20 | 56 | 16 | Zorunlu |
| 7 | [M05](#paket-m05) | W1 | M01, M03 | 20 | 56 | 16 | Zorunlu |
| 8 | [M06](#paket-m06) | W1 | M02, M03, M04 | 22 | 64 | 18 | Zorunlu |
| 9 | [M07](#paket-m07) | W1 | M01, M02, M04 | 24 | 72 | 20 | Zorunlu |
| 10 | [M08](#paket-m08) | W1 | M00, M01, M02, M04 | 24 | 80 | 20 | Zorunlu |
| 11 | [CORE_GATE](#paket-core-gate) | W1 | M00, H01, M01, M02, M03, M04, M05, M06, M07, M08 | 0 | 24 | 12 | Zorunlu |
| 12 | [F0-A](#paket-f0-a) | W2 | CORE_GATE, M01, M02, M08 | 20 | 64 | 16 | Zorunlu |
| 13 | [F1-A](#paket-f1-a) | W2 | CORE_GATE, F0-A, M02 | 22 | 72 | 18 | Zorunlu |
| 14 | [F2-A](#paket-f2-a) | W2 | CORE_GATE, F1-A, M05, M06 | 22 | 72 | 18 | Zorunlu |
| 15 | [F3-A](#paket-f3-a) | W2 | CORE_GATE, F2-A, M07 | 24 | 80 | 20 | Zorunlu |
| 16 | [F4-A](#paket-f4-a) | W2 | CORE_GATE, F3-A, M05 | 24 | 80 | 20 | Zorunlu |
| 17 | [F5-A](#paket-f5-a) | W2 | CORE_GATE, F4-A, M06 | 24 | 80 | 20 | Zorunlu |
| 18 | [F6-A](#paket-f6-a) | W2 | CORE_GATE, F5-A, M02 | 24 | 84 | 20 | Zorunlu |
| 19 | [W2_GATE](#paket-w2-gate) | W2 | CORE_GATE, F0-A, F1-A, F2-A, F3-A, F4-A, F5-A, F6-A | 0 | 24 | 12 | Zorunlu |
| 20 | [F1-B](#paket-f1-b) | W3 | W2_GATE, F1-A, F5-A, F6-A | 24 | 80 | 20 | Zorunlu |
| 21 | [F6-B](#paket-f6-b) | W3 | W2_GATE, F6-A, F1-B | 24 | 88 | 20 | Zorunlu |
| 22 | [F2-B](#paket-f2-b) | W3 | W2_GATE, F2-A, F3-A, M05 | 24 | 88 | 20 | Zorunlu |
| 23 | [F3-B](#paket-f3-b) | W3 | W2_GATE, F3-A, F2-B, M07 | 24 | 96 | 20 | Zorunlu |
| 24 | [F4-B](#paket-f4-b) | W3 | W2_GATE, F4-A, F2-B, M05 | 24 | 96 | 20 | Zorunlu |
| 25 | [F5-B](#paket-f5-b) | W3 | W2_GATE, F5-A, M03, M06 | 24 | 100 | 20 | Zorunlu |
| 26 | [F0-B](#paket-f0-b) | W4 | W2_GATE, F0-A, F6-B | 24 | 100 | 20 | Zorunlu |
| 27 | [F2-C](#paket-f2-c) | W4 | W2_GATE, F2-B, M06 | 24 | 100 | 20 | Zorunlu |
| 28 | [F1-C](#paket-f1-c) | W4 | W2_GATE, F1-B, F2-C, F3-A, F0-B | 24 | 100 | 20 | Zorunlu |
| 29 | [F3-C](#paket-f3-c) | W4 | W2_GATE, F3-B | 24 | 112 | 20 | Zorunlu |
| 30 | [F4-C](#paket-f4-c) | W4 | W2_GATE, F4-B | 24 | 100 | 20 | Zorunlu |
| 31 | [F5-C](#paket-f5-c) | W4 | W2_GATE, F5-B, F4-C | 24 | 102 | 20 | Zorunlu |
| 32 | [F6-C](#paket-f6-c) | W4 | W2_GATE, F6-B, F4-C, F5-B | 24 | 108 | 20 | Zorunlu |
| 33 | [F6-D](#paket-f6-d) | W5 | W2_GATE, F6-B | 24 | 106 | 20 | İsteğe bağlı |
| 34 | [G2](#paket-g2) | Ürün aşaması | F1-C, F3-C, F5-C, F6-C | 8 | 0 | 8 | Zorunlu |
| 35 | [G3](#paket-g3) | Ürün aşaması | G2 | 24 | 100 | 20 | Zorunlu |
| 36 | [G4](#paket-g4) | Ürün aşaması | G3 | 24 | 120 | 20 | Zorunlu |
| 37 | [G5](#paket-g5) | Ürün aşaması | G4 | 24 | 120 | 20 | Zorunlu |
| 38 | [PILOT_DECISION](#paket-pilot-decision) | Ürün aşaması | G5 | 6 | 0 | 5 | Zorunlu |
| 39 | [F5-D](#paket-f5-d) | W5 | W2_GATE, F5-C | 24 | 104 | 20 | İsteğe bağlı |


## 3. Master agent çalışma kuralları, mimari ve sözleşmeler


---

### Kaynak belge: CLAUDE.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/CLAUDE.md) · Blob SHA `1be9e72df83d99bf8d9f25ad8120684ea97789ce`

# Kodlama ajanı rehberi — FreyaOtomotivUltra

Bu repo **yalnızca plan** içerir. Kod [`seydivakkas/FreyaTTS_Automotive_PoC`](https://github.com/seydivakkas/FreyaTTS_Automotive_PoC) reposunda yazılır. Bu dosya planı uygulayan kodlama ajanının **tek kural kaynağıdır**; paket dosyaları kural tekrarlamaz, buraya başvurur.

## 1. Çalışma düzeni

İki repoyu yan yana açın:

```text
workspace/
├── FreyaOtomotivUltra/          ← bu repo (plan; uygulama sırasında salt okunur)
└── FreyaTTS_Automotive_PoC/     ← kodun yazıldığı repo
```

**Yol kuralı:** `backend/`, `frontend/`, `tests/`, `scripts/`, `config/`, `data/`, `evidence/`, `contracts/`, `experimental/`, `automotive_voice/`, `asterisk/` ile başlayan yollar **PoC reposundadır**. `docs/` ile başlayan yollar **bu plan reposundadır**. Tek istisna: bu repodaki `scripts/build_registry.py` (plan denetleyicisi).

## 2. Görev seçimi

1. Plan: [`docs/execution/`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/README.md). Giriş noktası `docs/execution/README.md`; sıra `docs/execution/execution-order.md`.
2. Yürütme birimi **pakettir** (`docs/execution/packages/<dalga>/<ID>-*.md`) veya **ürün aşamasıdır** (`docs/execution/stages/*.md`). Eski `F2-T15` biçimli görevler ve AIP'ler yürütme birimi değildir; eşlemesi [`legacy-mapping.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/legacy-mapping.md)'dedir.
3. Kullanıcı açıkça başlatmadıkça hiçbir paket başlatılmaz ("F2-B paketini başlat"). Bir paketin kabulü sonrakini başlatmaz.
4. Başlamadan önce:
   - Paket dosyasını baştan sona okuyun.
   - **§2 Başlamadan önce** kutularını doğrulayın: doğrudan önkoşulların her biri `evidence/<ÖNKOŞUL>/<run_id>/decision.json` içinde `PASS`. Değilse kod yazmadan durun ve nedenini bildirin.
   - Paket bir sözleşmeye dokunuyorsa [`interfaces.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/interfaces.md) ilgili bölümünü okuyun.
   - Teknik ayrıntı için paketin `Kaynak` satırındaki spec bölümünü okuyun. Paket dosyası ile spec çelişirse paket dosyası geçerlidir; çelişkiyi PR açıklamasına yazın.
5. Bir oturumda **tek paket**. Aynı anda tek ajan.

## 3. Değişmez kurallar

| # | Kural |
| --- | --- |
| 1 | **Mevcut testler her görevden sonra geçer:** `pytest tests/ experimental/tests/ -q -m "not llm and not gpu and not pbx"`. (H01 hermetik test minimumunu kurana kadar bazı test dosyaları torch olmadan toplanamaz — bulgu X8; o zamana kadar torch kurulu ortamda çalıştırın.) Davranış değişikliği gerektiren test güncellemesi gerekçeyle yapılır; test silinmez. |
| 2 | **Yeni hat bayrak arkasındadır** (`f0_pipeline_v2` … `f6_pipeline_v2` ve paketlerin M03 profilleri). Bayrak kapalıyken PoC davranışı değişmez. |
| 3 | **İstisna:** H01 paketindeki düzeltmeler bayraktan bağımsızdır. |
| 4 | **Yeni ağır model yüklenmez.** Whisper, Qwen ve FreyaTTS'in tek örneği kullanılır. RTX 4070 Laptop 8 GB sınırı ([`constraints.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/00-overview/constraints.md)). Model indirme yok. Tek istisna: [ADR-F3-02](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-F3-02-gomme-modeli.md) gömme modeli — yalnız CPU'da, kullanıcının yerelde sağladığı yapıtla. |
| 5 | **GPU işi ortak yöneticiden geçer** (`backend/runtime_resources/`, M06). Doğrudan `torch.cuda` veya kilitsiz `to_thread` çağrısı eklenmez. |
| 6 | **Sözleşmeler [`interfaces.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/interfaces.md) ile birebir uyumludur.** Sözleşme değişikliği önce plan reposunda (ayrı PR), sonra kodda. |
| 7 | **FreyaTTS ağırlıkları değiştirilmez.** Leyla kimliği: seed 9; seed hiçbir yolda sessizce değişmez. |
| 8 | **Her DSP / normalizasyon işlemi tek yerde ve tek kez uygulanır** (F4 normalize eder, F5 sentezler, F6 duraklama/fade/EQ uygular; hızın tek sahibi vardır). |
| 9 | **Eski generation'a ait ses, transkript veya yanıt hiçbir yerde kullanılmaz.** |
| 10 | **Kişisel veri:** Ham ses kaydı varsayılan kapalı; LLM bağlamına yalnızca gerekli alanlar girer; kimlik doğrulamasız özel kayıt paylaşılmaz ([`security-and-privacy.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting/security-and-privacy.md)). |
| 11 | **Lisans başlığı:** PoC dosyalarındaki "ÖZEL LİSANS — TÜM HAKLAR SAKLIDIR" başlığı yeni dosyalara da eklenir. |
| 12 | **İş etkisi yalnız M07 üzerinden:** randevu, kayıt değişikliği, aktarım gibi etkiler onay + idempotency + makbuzla; kısmi ASR sonucu onay değildir; bilinmeyen sonuç kör yeniden denenmez, uzlaştırılır. |
| 13 | **Ağ ve kurulum:** İnternetten paket/model indirme, dış servise veri gönderme, gerçek çağrı başlatma yok; paket açıkça izin vermedikçe. |

## 4. Ölçüm ve kanıt dürüstlüğü

Ayrıntı: [`docs/execution/evidence.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/evidence.md).

- Ölçülmemiş değer belgeye, kod yorumuna, arayüze veya PR'a **kanıt olarak yazılmaz**. Bilinmeyen alan `null` / "Ölçüm bekleniyor".
- Durumlar: `NOT_RUN`, `PASS`, `FAIL`, `HOLD`, `DEFERRED` (yalnız isteğe bağlı kapsam). "Hazır" bayrağı kabul değildir.
- Gecikmeler p50/p95/p99 + örnek sayısı + hata sayısıyla. Tek çalıştırma p95 diye raporlanmaz; aşama p95'leri toplanarak uçtan uca değer üretilmez.
- Kalibrasyon kümesi ile test kümesi ayrıdır; eşikler yalnız kalibrasyon kümesinde, ölçümden önce dondurulur.
- MOS, ABX, konuşmacı benzerliği eşiği gibi insan veya kalibrasyon gerektiren ölçümler simüle edilerek başarılı gösterilmez.
- Mock/simülasyon verisi her yerde açıkça etiketlenir.
- `acceptance.md` kutuları yalnız laboratuvar raporu `data/<aşama>/lab-report-*.json` yazıldıktan sonra işaretlenir.

## 5. Kanıt nereye

Her paket çalıştırması: `evidence/<PAKET>/<run_id>/` (PoC reposu), `run_id = YYYYMMDD-HHMM-<kısa sha>`. Zorunlu: `manifest.json`, `test-log.txt`, `decision.json` (şablonlar: [`docs/execution/templates/`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/templates)) + paket dosyasının §9'unda listelenen raporlar. PoC reposunda `docs/` altına kanıt yazılmaz.

## 6. Kod düzeni

Paket → dizin → tek yetki: [`ownership.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/ownership.md). Ayrıntı: [`code-layout.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/code-layout.md). Mevcut modüller silinmez; yeni paket onları uyumluluk sarmalayıcısıyla kullanır. Taşınmaması gereken kodlar [`from-poc.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/migration/from-poc.md) §4'te. Paylaşılan bileşim dosyalarına (`session.py`, `models.py`, `audio.py`, `supervisor/`, `db.py`, `dsp.py`) yalnız en küçük değişiklik; PR açıklamasında hangi sahibin alanına dokunulduğu yazılır.

## 7. Test

- Birim testleri GPU, Ollama veya ağ gerektirmez. Modeller için sahte motorlar kullanılır (H01 hermetik test minimumu, M08 test altyapısı).
- GPU gerektiren testler `@pytest.mark.gpu`, canlı Ollama gerektirenler `@pytest.mark.llm`, gerçek Asterisk gerektirenler `@pytest.mark.pbx` ile işaretlenir ve varsayılan çalıştırmada atlanır.
- Test kimlikleri paket dosyasındakiyle aynıdır (`CT01`, `LN44` …); test adında veya docstring'inde kimlik geçer.
- Laboratuvar testleri `tests/<paket dizini>/lab/` altında; sonuç raporları `data/<aşama>/` altında.
- Gerçek model ölçümleri G4'te, insan ve SIP ölçümleri G5'te yapılır; paket kabulü yapısal testlerle olur.

## 8. Git, commit ve PR

- Dal: `paket/<ID>` (ör. `paket/F2-B`); ürün aşamaları için `asama/<ID>`.
- Commit başlığı görev kimliğiyle başlar: `F2-B.07: kanonik varlık eşleme`.
- Bir PR = bir paket. Sözleşme değişikliği plan reposunda ayrı PR'dır.
- PR açıklaması: paket kimliği; tamamlanan görevler; çalıştırılan test komutları ve özet; kapı kararları; kanıt klasörü yolu; açık kalan noktalar; spec çelişkileri.
- `main`'e doğrudan push, force push ve etiket yok.
- Paket kabul edildiğinde plan reposunda paket dosyasının `Durum` satırı güncellenir (ayrı küçük PR).

## 9. Takıldığınızda

- Önkoşul eksik veya bir giriş kutusu sağlanmıyorsa: kod yazmadan durun, nedeni ve eksik kanıtı bildirin.
- Spec ile mevcut kod çelişiyorsa: kodu değiştirmeden önce çelişkiyi PR açıklamasına veya plan reposuna issue olarak yazın.
- Karar ADR gerektiriyorsa ([`adr/README.md`](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/README.md)): ölçümü yapın, ADR taslağını yazın, kararı kullanıcıya bırakın. ADR "Kabul edildi" olmadan ilgili kapı `HOLD` kalır.
- Verilmiş kullanıcı kararları ADR dosyalarındadır ([master plan §Verilen kararlar](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/master-plan.md#verilen-kararlar)); paket dosyası ile kabul edilmiş ADR çelişirse ADR geçerlidir ve çelişki bildirilir. Bekleyen konular: [§Açık kararlar](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/master-plan.md#açık-kararlar).

## 10. Plan reposunu değiştirirken

Paket veya aşama dosyası değişirse `python scripts/build_registry.py` çalıştırın (`registry.json` ve `legacy-mapping.md` yeniden üretilir; kimlik, bağımlılık, bölüm ve bağlantı denetimi yapılır). PR'dan önce `python scripts/build_registry.py --check` temiz olmalıdır.



---

### Kaynak belge: docs/execution/master-plan.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/master-plan.md) · Blob SHA `e2f78b2061181d011b5ab70ea8cd7e64e701cd92`

# Freya 2.0 — Ana plan (paket planı)

> Bu belge projenin **tek yürütme planıdır**. Eski AIP/Faz planı ([docs/roadmap/master-plan.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/roadmap/master-plan.md)) emekliye ayrılmıştır; eşleme [legacy-mapping.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/legacy-mapping.md) dosyasındadır. Teknik ayrıntı aşama spec'lerinde ([docs/stages/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages)) ve ortak katman belgelerinde ([docs/cross-cutting/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting)) kalır. Çalışma kuralları yalnız [CLAUDE.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/CLAUDE.md)'dedir.

## Amaç

FreyaTTS Automotive PoC'u, RTX 4070 Laptop 8 GB üzerinde çevrimdışı çalışan, Türkçe konuşan, telefon ve mikrofon üzerinden otomotiv servis işlemlerini yürüten bir sesli asistana dönüştürmek. Yeni ağır model eklemeden (Whisper, Qwen, FreyaTTS tek örnek), mevcut özellikleri kaybetmeden, her yeni davranışı bayrak arkasında ve ölçerek.

Öncelik sırası (mevcut ölçümlere göre): otomotiv terimlerinin güvenilir işlenmesi (tanıma %48 → ≥ %95), görüşme gecikmesi (LLM turu 6 sn → ilk duyulur ses 1,2 sn hedefi), söz kesme ve ses kalitesi, sonra arayüz ve gerçek koşul kabulü.

## Yapı: dalgalar, paketler, aşamalar

Bir **paket** tek oturumda bir ajanın uygulayacağı, kendi testleri ve kabul kapılarıyla kapanan iş birimidir. Paketler **dalgalara** gruplanır; dalgalar arasında **kapı** paketleri vardır. Tüm zorunlu paketler bittikten sonra **ürün aşamaları** (G2–G5) gelir.

| Dalga | Paketler | Öncelik | Amaç |
| --- | --- | --- | --- |
| W0 | [M00](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W0/M00-baseline-envanter.md), [H01](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W0/H01-guvenli-zemin.md) | P0 | Salt okunur envanter; bugün canlıyı etkileyen hataların bayraktan bağımsız düzeltilmesi |
| W1 | [M01](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M01-cekirdek-sozlesmeler.md) … [M08](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M08-test-altyapisi.md), [CORE_GATE](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/CORE_GATE-cekirdek-kapisi.md) | P0 | Ortak çekirdek: sözleşmeler, oturum/iptal, yapılandırma, gözlem, sözlük, GPU, güvenlik, test altyapısı |
| W2 | [F0-A](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F0-A-ses-girisi.md) … [F6-A](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F6-A-render-aktarim.md), [W2_GATE](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/W2_GATE-w2-kapisi.md) | P0 | Uçtan uca dikey dilim: her aşamanın temel sürümü bayrak arkasında |
| W3 | [F1-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F1-B-soz-kesme.md), [F6-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F6-B-oynatma-kuyrugu.md), [F2-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F2-B-baglamsal-duzeltme.md), [F3-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F3-B-yonlendirme-onay.md), [F4-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F4-B-fonoloji-g2p.md), [F5-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F5-B-ses-profili-onbellek.md) | P0 | Söz kesme, oynatma kuyruğu, otomotiv terim düzeltme, onaylı işlem, Türkçe fonoloji, ses profili/önbellek |
| W4 | [F0-B](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F0-B-uyarlanir-dsp.md), [F2-C](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F2-C-akis-tanima.md), [F1-C](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F1-C-anlamsal-tur-sonu.md), [F3-C](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F3-C-coklu-niyet-rag.md), [F4-C](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F4-C-prozodi.md), [F5-C](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F5-C-ode-kimlik.md), [F6-C](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F6-C-birlestirme-dsp.md) | P1 | Uyarlanır DSP/AEC, akış tanıma, anlamsal tur sonu, çoklu niyet ve RAG, prozodi, ODE profilleri, gelişmiş render |
| W5 | [F6-D](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W5/F6-D-chan-websocket.md) (isteğe bağlı), [F5-D](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W5/F5-D-lora.md) (araştırma) | P2 | Alternatif aktarım; LoRA araştırması (yalnız gerçek ve atfedilmiş hata varsa) |

| Aşama | Belge | Çıkış koşulu |
| --- | --- | --- |
| G0 | Bu plan | Kapsam, değişmezler, DAG ve riskler net |
| G1 | [packages/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages) | Her pakette giriş/çıkış, bağımlılık, test, geri dönüş, kabul tanımlı |
| G2 | [stages/G2-entegrasyon.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G2-entegrasyon.md) | Zorunlu W0–W4 kabul; tam regresyon; M00 özellik kapanışı; riskler kapalı |
| G3 | [stages/G3-arayuz.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G3-arayuz.md) | Dört alanlı kokpit gerçek API/yetkiye bağlı; özellik ↔ rota/eylem/test eşlemesi |
| G4 | [stages/G4-sentetik-kabul.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G4-sentetik-kabul.md) | Sentetik veriyle katman ve uçtan uca ölçüm (mock ve gerçek model ayrı); insan/SIP HOLD |
| G5 | [stages/G5-gercek-insan-sip.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G5-gercek-insan-sip.md) | Gerçek insan sesi, dinleyici değerlendirmesi, gerçek SIP ve uç ölçümü |
| PILOT | [stages/PILOT-karari.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/PILOT-karari.md) | Kullanıcının açık kararıyla sınırlı pilot |

Sıra, bağımlılık grafiği ve paralellik: [execution-order.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/execution-order.md).

## Mimari özet

F0 ses girişi ve iyileştirme → F1 ses ve tur algılama → F2 konuşma tanıma → F3 diyalog zekâsı → F4 dilbilim ön ucu → F5 nöral sentez → F6 render ve aktarım. Ortak katman: M01 sözleşmeler, M02 oturum/generation/iptal, M03 yapılandırma ve model kaydı, M04 olay ve gözlem, M05 ortak otomotiv sözlüğü, M06 GPU zamanlayıcı, M07 güvenlik ve işlem otoritesi, M08 test altyapısı. Ayrıntı: [pipeline-v2.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/pipeline-v2.md), sözleşmeler: [interfaces.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/interfaces.md), paket → dizin: [ownership.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/ownership.md).

Her işlem tek yerde ve bir kez: F4 normalize eder, F5 sentezler, F6 duraklama/fade/EQ uygular; hız tek sahiplidir. Eski generation'a ait ses, transkript veya yanıt hiçbir yerde kullanılmaz.

## Hedefler

Bunlar **önerilen başlangıç hedefleridir; ölçülmüş değer değildir.** Kapsam, veri kümesi, donanım ve ölçüm sınırı ölçümden önce sabitlenir. Paket kabulleri yapısal testlerle olur; gerçek model ölçümleri G4'te, insan/SIP ölçümleri G5'tedir.

| Alan | Hedef |
| --- | --- |
| F0 | Normal koşulda örnek kaybı 0; DSP p95 ≤ 10 ms (20 ms çerçeve eşdeğeri); gürültüde ASR tabandan iyi, temiz konuşmada gerileme yok |
| F1 | VAD kesinlik/duyarlılık ≥ %95; onset p95 ≤ 100 ms; kısa yanıt endpoint p95 ≤ 500 ms; yanlış söz kesme ≤ %2 |
| F2 | WER ≤ %10, CER ≤ %4; otomotiv terim doğruluğu ≥ %95; yanlış otomatik düzeltme ≤ %1; kısa son ASR p95 ≤ 500 ms |
| F3 | Niyet makro-F1 ≥ %95; görev başarısı ≥ %95; yetkisiz/onaysız yazma, çift kayıt, uydurma fiyat = 0 |
| F4 | Kritik sayı/fiyat anlam kaybı 0; normalizasyon ≥ %99; korumalı atom ihlali 0; p95 ≤ 50 ms |
| F5 | Ilık kısa parça TTFA p95 ≤ 500 ms; RTF p95 ≤ 0,30; bozuk ses ve izinsiz seed değişimi 0; konuşmacı benzerliği/F0 referansla kalibre |
| F6 | 20 ms PCM çerçeve biçimi %100; yerel tempo sapması p95 ≤ 5 ms; iptal sonrası eski generation gönderimi 0; duyulur söz kesme p95 ≤ 200 ms (gerçek uçta) |
| Uçtan uca | İlk duyulur ses p95 ≤ 1,2 sn (kısa ve standart tur ayrı); tüm modeller açıkken tek görüşmede OOM 0; eşzamanlı kapasite ölçülür |

Kurallar: uçtan uca değer aşama p95'leri toplanarak hesaplanmaz, doğrudan ölçülür. Endpoint'ten ilk paket ve ilk duyulur ses ayrı metriktir. Ilık/soğuk, önbellek isabet/ıska, p50/p95/p99, örnek sayısı, hata sayısı ve yük koşulu ayrı kaydedilir. MOS/ABX gerçek dinleyici olmadan geçmiş sayılmaz. Ulaşılamayan hedef FAIL veya HOLD olarak gerekçelendirilir.

## Test seviyeleri

| Seviye | İçerik | Nerede |
| --- | --- | --- |
| T0 | Birim ve sözleşme testleri | Her paket |
| T1 | Kayıttan oynatma / fikstür | Her paket |
| T2 | Katman benchmark'ı (protokol pakette, gerçek ölçüm G4'te) | Paket + G4 |
| T3 | F0–F6 sentetik uçtan uca (mock ve gerçek model ayrı) | W2_GATE, G4 |
| T4 | Hata enjeksiyonu ve yük | Paket (belirlenimci) + G4 (yerel) |
| T5 | Gerçek kullanıcı ve SIP | Yalnız G5 |

Ayrıntı: [M08 §5.2](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M08-test-altyapisi.md), [docs/testing/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/testing).

## Yayılım

Eski davranış → gölge (yan etkisiz) → korumalı salt okunur → korumalı işlem → gerçek SIP/insan pilotu. Üretimde model, sözlük, çözücü veya aktarım değişikliği yalnız yetenek/bayrakla açılır. Hata durumunda güvenli baza dönülür; işlem sonucu bilinmiyorsa önce uzlaştırma yapılır.

## Yönetişim

- **Başlatma:** Her paket veya aşama kullanıcının açık komutuyla başlar ("M03 paketini başlat", "G4 aşamasını başlat"). Bir paketin kabulü sonrakini kendiliğinden başlatmaz.
- **Tek ajan:** Aynı anda tek ajan, tek paket. [execution-order.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/execution-order.md)'deki "sırası değiştirilebilir" grupları yalnız sıra esnekliğidir.
- **Bağımsız inceleme:** CORE_GATE, W2_GATE, G2, G3, G4, G5 ve PILOT kararları paketi uygulayan ajandan **ayrı** bir oturum veya kişi tarafından kanıt üzerinden verilir. Diğer paketlerde PR incelemesi yeterlidir.
- **Git:** Dal `paket/<ID>` (aşamalar için `asama/<ID>`); commit başlığı `<GÖREV-ID>: <kısa açıklama>`; paket başına bir PR; `main`'e doğrudan push, force push ve etiket yok.
- **Durum sözlüğü:** `NOT_RUN`, `PASS`, `FAIL`, `HOLD`, `DEFERRED` (yalnız isteğe bağlı kapsam). Ölçülmemiş değer `null`.
- **Kanıt:** [evidence.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/evidence.md).
- **Bayrak varsayılanları:** Canlı varsayılan yalnız PILOT_DECISION kapsamında değişir. G4'te aday profiller yalnız laboratuvar yapılandırmasıyla seçilir.
- **Sözleşme değişikliği:** Önce plan reposunda [interfaces.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/interfaces.md) güncellenir (ayrı PR), sonra kod.
- Ayrıntılı gerekçeler: [decisions.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/decisions.md).

## Verilen kararlar

Kullanıcı (ürün sahibi) kararları, 2026-11-26. Karar günlüğü numarası parantez içinde. Kullanıcı tercihi bekleyen karar kalmadı; aşağıdaki açık kararlar ölçümle verilir.

| Karar | Özet | Etkilediği paket |
| --- | --- | --- |
| [ADR-F3-01](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-F3-01-arayan-kimlik-dogrulama.md) (ADR-001) — Arayan kimliği | Arayan numarası + doğum yılı; kayıtta yoksa plaka son 3–4 hanesi; görüşme başına en çok 3 deneme, sonra operatör | H01, M07, F3-A, F3-B |
| [ADR-X-03](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-X-03-yapay-zeka-bildirimi.md) (ADR-002) — Yapay zekâ bildirimi | Her görüşmenin başında: "Merhaba, Freya yapay zekâ destekli müşteri temsilcisine ulaştınız." | H01, F3-A, G5, PILOT |
| [ADR-F4-02](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-F4-02-saat-tarih-okuma.md) (ADR-003) — Saat okuma | Doğal Türkçe, gün dilimiyle: "sabah dokuz buçuk", "öğleden sonra iki", "akşam altı buçuk" | F4-A, F4-B, F2-B, F3-A |
| [ADR-F4-03](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-F4-03-telefon-numarasi-okuma.md) (ADR-004) — Telefon okuma | `05xx xxx xx xx` gruplaması: "sıfır beş yüz otuz iki, yüz yirmi üç, kırk beş, altmış yedi" | F4-A, F2-B |
| [ADR-X-04](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-X-04-sozluk-okunus-onayi.md) (ADR-005) — Sözlük okunuş onayı | Ürün sahibi + ilgili iş birimi; ajan onaylamaz | M05, F4-B |
| [ADR-X-01](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-X-01-asterisk-dagitim.md) (ADR-006) — Asterisk dağıtımı | Pilot/geliştirme aynı makine (WSL2/VM, loopback); üretim ayrı sunucu, özel ağ/şifreli tünel | F6-A, F6-D, G5, PILOT |
| [ADR-F3-02](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-F3-02-gomme-modeli.md) (ADR-007) — Gömme modeli | Yalnız `bge-m3`, CPU'da, yerel yapıt; model yoksa yalnız BM25 | F3-C, M03 |
| [ADR-X-05](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/ADR-X-05-belge-arsivi-onayi.md) (ADR-008) — Belge arşivi onayı | Lisans, kullanım hakkı, güncellik ve içerik doğruluğu için nihai onay iş sahibi / veri sahibinde; teknik ekip yalnız teknik doğrulama | F3-C, F5-D |

## Açık kararlar

Hepsi ölçüm (ve gerekiyorsa lisans) gerektirir: ilgili pakette ölçülür, ADR taslağı yazılır, karar kullanıcıya sunulur. Karar verilene kadar paket güvenli varsayılanla ilerler ama ilgili kapı `HOLD` kalır.

| Karar | Tür | Etkilediği paket | Öneri / güvenli varsayılan |
| --- | --- | --- | --- |
| ADR-X-02 — VRAM bütçesi ve Ollama `num_gpu` | Ölçüm | M06 | M06 ölçümüyle |
| ADR-F1-01 — Silero VAD oturum izolasyonu | Ölçüm | H01, F1-A | Oturum başına durum ayrımı; kanıt yoksa HOLD |
| ADR-F1-02 — F0 çerçeve boyu ve söz kesme bütçesi | Ölçüm + kullanıcı | F0-A, F1-B | Ölçümle seçenek A–D |
| ADR-F4-01 — Ara parça noktalaması / prozodi | Akustik ölçüm | F4-C | G4 dinleme ölçümüyle |
| ADR-F0-02 / F0-03 — AEC yöntemi, RNNoise | Ölçüm + lisans | F0-B | Lisans ve ölçüm yoksa bypass |
| ADR-F2-01 — N-best desteği | Ölçüm | F2-B | Desteklenmiyorsa tek hipotez + alternatif çözme |
| ADR-F5-01 — Konuşmacı kodlayıcı (ECAPA) yerel yapıtı ve lisansı | Ölçüm + lisans | F5-C, F5-D, G4, G5 | Lisanslı yerel yapıt yoksa benzerlik null |
| ADR-F6-01…04 — Yeniden örnekleyici, hız sahibi, sessizlik/konfor gürültüsü, web oynatma | Ölçüm | F6-A, F6-B, F6-C | Pakette ölçümle |

ADR dizini: [docs/01-architecture/adr/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/adr/README.md).



---

### Kaynak belge: docs/execution/execution-order.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/execution-order.md) · Blob SHA `3ba1dd46925d7a6173e71a821684bb646e128437`

# Yürütme sırası

> Hangi paketin ne zaman başlayabileceğini gösterir. Bir paket yalnız **doğrudan önkoşullarının tümü kabul edildiyse** başlar. Aynı anda tek ajan çalışır; aşağıdaki "sırası değiştirilebilir" grupları yalnız sıra esnekliğidir. Kaynak doğruluğu paket dosyalarındaki `Önkoşullar` satırlarıdır; bu sayfa ve [registry.json](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/registry.json) onlardan üretilir/denetlenir (`python scripts/build_registry.py --check`).

## Önerilen seri sıra

| # | Paket / aşama | Doğrudan önkoşullar | Not |
| ---: | --- | --- | --- |
| 1 | M00 | — | Salt okunur; kod değişmez |
| 2 | H01 | M00 | Bayraktan bağımsız düzeltmeler |
| 3 | M01 | M00, H01 | |
| 4 | M02 | M01 | M02 ve M03 sırası değiştirilebilir |
| 5 | M03 | M01 | |
| 6 | M04 | M01, M02 | |
| 7 | M05 | M01, M03 | |
| 8 | M06 | M02, M03, M04 | |
| 9 | M07 | M01, M02, M04 | M05, M06, M07, M08 sırası önkoşullar izin verdikçe değiştirilebilir |
| 10 | M08 | M00, M01, M02, M04 | |
| 11 | CORE_GATE | M00, H01, M01–M08 | Bağımsız inceleme |
| 12 | F0-A | CORE_GATE, M01, M02, M08 | |
| 13 | F1-A | CORE_GATE, F0-A, M02 | |
| 14 | F2-A | CORE_GATE, F1-A, M05, M06 | |
| 15 | F3-A | CORE_GATE, F2-A, M07 | |
| 16 | F4-A | CORE_GATE, F3-A, M05 | |
| 17 | F5-A | CORE_GATE, F4-A, M06 | |
| 18 | F6-A | CORE_GATE, F5-A, M02 | |
| 19 | W2_GATE | CORE_GATE, F0-A … F6-A | Bağımsız inceleme |
| 20 | F1-B | W2_GATE, F1-A, F5-A, F6-A | |
| 21 | F6-B | W2_GATE, F6-A, F1-B | |
| 22 | F2-B | W2_GATE, F2-A, F3-A, M05 | F2-B ve F5-B, F1-B/F6-B'den bağımsızdır; sırası değiştirilebilir |
| 23 | F3-B | W2_GATE, F3-A, F2-B, M07 | |
| 24 | F4-B | W2_GATE, F4-A, F2-B, M05 | F3-B ve F4-B sırası değiştirilebilir |
| 25 | F5-B | W2_GATE, F5-A, M03, M06 | |
| 26 | F0-B | W2_GATE, F0-A, F6-B | |
| 27 | F2-C | W2_GATE, F2-B, M06 | |
| 28 | F1-C | W2_GATE, F1-B, F2-C, F3-A, F0-B | |
| 29 | F3-C | W2_GATE, F3-B | W3 sonrası herhangi bir noktada yapılabilir |
| 30 | F4-C | W2_GATE, F4-B | |
| 31 | F5-C | W2_GATE, F5-B, F4-C | |
| 32 | F6-C | W2_GATE, F6-B, F4-C, F5-B | |
| 33 | G2 | F1-C, F3-C, F5-C, F6-C (tüm zorunlu zincir) | Bağımsız inceleme |
| 34 | G3 | G2 | Bağımsız inceleme |
| 35 | G4 | G3 | Bağımsız inceleme |
| 36 | G5 | G4 | Bağımsız inceleme; ayrı izin |
| 37 | PILOT_DECISION | G5 | Kullanıcı kararı |
| — | F6-D (isteğe bağlı) | W2_GATE, F6-B | W3 sonrası herhangi bir zaman; G2 kapsamına alınırsa G2'den önce |
| — | F5-D (araştırma) | W2_GATE, F5-C + gerçek atfedilmiş hata | Normalde G5 bulgusundan sonra; ana ürünü engellemez |

## Bağımlılık grafiği

```mermaid
flowchart TD
  M00 --> H01 --> M01
  M00 --> M01
  M01 --> M02 & M03
  M01 & M02 --> M04
  M01 & M03 --> M05
  M02 & M03 & M04 --> M06
  M01 & M02 & M04 --> M07
  M00 & M01 & M02 & M04 --> M08
  M05 & M06 & M07 & M08 --> CORE_GATE
  CORE_GATE --> F0A[F0-A]
  M01 & M02 & M08 --> F0A
  F0A --> F1A[F1-A] --> F2A[F2-A] --> F3A[F3-A] --> F4A[F4-A] --> F5A[F5-A] --> F6A[F6-A]
  M05 & M06 --> F2A
  M07 --> F3A
  M05 --> F4A
  M06 --> F5A
  F6A --> W2_GATE
  W2_GATE --> F1B[F1-B] & F2B[F2-B] & F5B[F5-B]
  F1A & F5A & F6A --> F1B
  F6A & F1B --> F6B[F6-B]
  F2A & F3A --> F2B
  F3A & F2B --> F3B[F3-B]
  F4A & F2B --> F4B[F4-B]
  F5A & M03 --> F5B
  F0A & F6B --> F0B[F0-B]
  F2B & M06 --> F2C[F2-C]
  F1B & F2C & F3A & F0B --> F1C[F1-C]
  F3B --> F3C[F3-C]
  F4B --> F4C[F4-C]
  F5B & F4C --> F5C[F5-C]
  F6B & F4C & F5B --> F6C[F6-C]
  F1C & F3C & F5C & F6C --> G2 --> G3 --> G4 --> G5 --> PILOT[PILOT_DECISION]
  F6B -.-> F6D[F6-D isteğe bağlı]
  F5C -.-> F5D[F5-D araştırma]
```

Grafikte tüm W1 paketlerinin CORE_GATE'e, tüm W2 paketlerinin W2_GATE'e ve tüm W3/W4 paketlerinin W2_GATE'e bağlı olduğu kenarlar sadelik için kısaltılmıştır.

## Ortam gereksinimi

| Ortam | Paketler |
| --- | --- |
| Yalnız CPU (bulut ajanı yeterli) | M00, H01, M01–M05, M07, M08, CORE_GATE, F0-A, F1-A, F3-A, F4-A, F6-A, W2_GATE, F1-B, F6-B, F3-B, F4-B, F0-B, F1-C, F3-C, F4-C, F6-C, G2, G3 |
| GPU'lu makinede ek duman/ölçüm | M06, F2-A, F5-A, F2-B, F5-B, F2-C, F5-C (birim testleri yine CPU'da sahte motorla) |
| GPU + gerçek modeller | G4 |
| PBX | F6-D (yalnız `@pytest.mark.pbx`), G4 isteğe bağlı PBX laboratuvarı, G5 |
| İnsan | G5 |

## Durum takibi

Her paketin `Durum` satırı ve `evidence/<PAKET>/<run_id>/decision.json` dosyası gerçek durumu taşır. Paket kabul edildiğinde plan reposunda ilgili paket dosyasının `Durum` satırı `PASS` yapılır ve kanıt yolu eklenir (ayrı küçük PR).



---

### Kaynak belge: docs/execution/ownership.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/ownership.md) · Blob SHA `17ea1396afc28cc1cc823b4c7c3f4291b610fe36`

# Sahiplik ve sözleşme sınırları

> Hangi paketin hangi dizinin ve hangi kararın tek sahibi olduğu. Yollar plan önerisidir; gerçek dosya ve sembol sahipliği M00'da çıkarılan envantere göre kesinleşir. Bir dosyaya aynı anda tek yazar; paylaşılan bileşim dosyalarına (aşağıda) yalnız seri, incelenmiş ve en küçük değişiklik.

## Paket → dizin → tek yetki

| Sahip | Dizinler (PoC reposu) | Tek yetkili olduğu konu | Tüketiciler |
| --- | --- | --- | --- |
| M00 | `evidence/M00/` | Taban özellik kimlikleri, rota ve kaynak envanteri | Hepsi (salt okunur) |
| H01 | Mevcut dosyalarda en küçük düzeltmeler | Bayraktan bağımsız hata/güvenlik düzeltmeleri | Hepsi |
| M01 | `backend/core/contracts/`, `backend/core/adapters/` | Kanonik değiştirilemez iç şemalar, birimler, sürüm ve doğrulama | M02–M08, F0–F6 |
| M02 | `backend/core/runtime/` | Oturum/enkarnasyon, tur/generation kabulü, iptal, duraklatma jetonu, kaynak sahipliği | Hepsi; özellikle F1, F6, M06, M07 |
| M03 | `backend/core/configuration/`, `backend/core/model_registry/`, `config/` | Tipli ayarlar, istenen/etkin anlık görüntü, model/ses/uyarlayıcı/yetenek kaydı | M05, M06, F4, F5, F6, F5-D |
| M04 | `backend/observability/` | Olay yolu, iz ve güvenli metrikler (kalıcı iş denetimi değil) | Hepsi; kontrol bağımlılığı yok |
| M05 | `backend/shared_lexicon/`, `config/linguistics/` | Kanonik otomotiv kimlikleri, takma adlar, telaffuzlar, inceleme/revizyon | F2, F3, F4 (iş kataloğu değil) |
| M06 | `backend/runtime_resources/` | Kabul, yerleşim, sağlayıcı yürütme kirası, GPU adaleti | F2, F3, F5; F5-D özel bakım |
| M07 | `backend/supervisor/security/` + mevcut Supervisor geçit/politika noktaları | Kimlik doğrulama, onay, kalıcı talep/idempotency/makbuz/denetim | F3, F6-D (F2 son sonucu yetki değildir) |
| M08 | `tests/harness/`, `tests/fixtures/`, `tests/golden/`, `tests/integration/`, `scripts/run_gate.py` | Güvenli çalıştırıcı, fikstür protokolü, entegrasyon ve regresyon kanıtı | Hepsi |
| F0-A/B | `backend/audio_frontend/`, `backend/car_denoiser.py` | Giriş koşullandırma, ham DTMF musluğu, örnek defteri, AEC/kalite | F1, F2; F6 referansını okur |
| F1-A/B/C | `backend/voice_activity/`, `backend/audio.py` içindeki endpoint | VAD durumu, geri bakış, konuşma sınırları, söz kesme kontrolü | M02 geçiş yetkisi; F2 kısmi ipucu; F3 bağlam; F0 akustik |
| F2-A/B/C | `backend/speech_recognition/`, `experimental/asr_mapper.py` | Tek çözücü adaptörü; ham/normalize/kanonik ASR; pencere revizyonları; son karar | F1 yalnız ipucu; F3 yalnız kabul edilmiş son sonuç |
| F3-A/B/C | `backend/supervisor/dialogue/`, `backend/supervisor/knowledge/`, `backend/dialogue.py`, `backend/db.py`, `backend/caller_memory.py` | Diyalog durumu, iş akışı, doğrulanmış bilgiler, RAG, yönlendirme, sağlayıcı adaptörleri | M07 uygulayıcı; F4 anlamsal yanıt |
| F4-A/B/C | `backend/linguistic_frontend/`, `backend/text.py`, `backend/automotive_frontend.py`, `backend/normalizer_rules.py`, `backend/morphology/` | Tek normalizasyon, korumalı atomlar, G2P, prozodi, değiştirilemez plan | F5 model metni; F6 sınır kontrolleri |
| F5-A/B/C | `backend/neural_synthesis/`, `backend/batched_ode.py` | Ham model çıkarımı, öğe başı RNG, süre/önbellek/kalite, kalibre profiller | M06 yürütme; F4 kesin plan; F6 ham parça |
| F6-A/B/C/D | `backend/audio_rendering/`, `backend/media_transport/`, `backend/dsp.py`, `backend/audiosocket_server.py`, `backend/telephony.py` | Tek render, oynatma kuyruğu/imleç, gönderim çiti, kodek laboratuvarı, isteğe bağlı aktarım | F1-B kontrol; F0 referans; M07 korumalı çağrı eylemleri |
| F5-D | `backend/neural_synthesis/research/adapters/` | Ayrı araştırma; haklar, bölümler, checkpoint, değerlendirme | M03 etkinleştirme; M06 kaynak; F5-B kimlik — asla kendiliğinden canlı değil |
| Bileşim sahibi | `backend/session.py`, `backend/models.py`, herkese açık router'lar, yapılandırma/kilit dosyaları, uygulama bileşim kökü | En küçük ortak bağlama (ikinci alan sahibi değil) | Etkilenen her sahibin seri, incelenmiş yamaları |
| G3 | `frontend/` | Dört alanlı kokpit, UI rota/eylem eşlemesi | Tüm arka uç sahipleri, gerçek yetenekler ve M07 |

## Paylaşılan dosyalar (çakışma riski)

`session.py` F0–F6 ve M02'yi kapsar; `models.py` M03/M06/F2/F3/F5'i; `audio.py` VAD ve ortak dönüşümleri; `supervisor/` M07/F3'ü; `db.py` ve migration'lar M07/F3'ü; `dsp.py` ve aktarım yolları F6 ile F0 referansını. Bu dosyalara dokunan paket, değişikliği en küçük tutar ve PR açıklamasında hangi sahibin alanına dokunduğunu yazar.

## Sözleşme sınırları (üretici ve tüketici gerçek kaynakla test edilir)

| Sınır | Veri | Değişmezler / negatif kontroller | İlgili test aileleri |
| --- | --- | --- | --- |
| M00 → hepsi | Özellik kaydı ve taban soyu | Tam kimlik eşlemesi; çözülmemiş kritik özellik HOLD | M00-G00…G10; CI01, CI22, CI24; WI01, WI23, WI24 |
| M01 → M02/M04 | SessionIdentity, TurnRef, GenerationRef, StreamRef, EventEnvelope | Kapsam, monoton sıra, sahte başvuru yok, saat alanı, bayat ret, kişisel veri yok | CT, RT, OB; CI02–CI04 |
| M03 → M02/M05/M06/M07 | Değiştirilemez yapılandırma/model/ses/sözlük/yetenek revizyonları | İstenen/etkin; sabit anlık görüntü; eksik = bilinmiyor; atomik yayın; tur ortasında etkinleştirme yok | CR, LX, GPU, SEC; CI05–CI10, CI19 |
| M02 → M06 | İş kapsamı, iptal, kira | Gerçek yerel terminal; mantıksal iptal fiziksel değildir; karantina; bir kez bırakma | RT, GPU; CI11–CI13 |
| M02 → M07 | Kabul, talep, commit, uzlaştırma | Kabulden önce bayat yok; commit sonrası uzlaştırma; kalıcı denetim ayrı | RT, SEC; CI14–CI19 |
| F0 → F1 | 16 kHz mono AudioFrame, kesin kaynak/çıkış eşlemesi | Durum/hız/dönem, geçerli örnek sayısı, süreksizlik/EOS, DTMF musluğu DSP'den önce | AI, VA, AD, SC |
| F1 → F2 | Değiştirilemez sonlanmış Utterance / ön-son görünüm | Tek sahip; kesin ön/son pay; tek kabul edilmiş tur; ikinci kırpma/yeniden örnekleme yok | VA, AS, PS |
| F2-C → F1-C | Özel SpeechScopeRef, kısmi revizyon, kararlı önek, anlamsal ipucu | Aynı konuşma/dönem; kapsam; yaş/TTL; geri alınabilir önek; sahte TurnRef yok | PS, SC |
| F3 → F1/F2 | Önceki commit edilmiş beklenen slot/bağlam, sınırlı herkese açık ipuçları | Aynı kapsam, durum revizyonu, TTL; hotword bağlamında özel müşteri verisi yok | DF, AE, PS, SC |
| F0-B → F1-C/F2 | AcousticEvidence | Kalite tahmini ASR güveninden ayrı; referans kökeni; hizalama belirsizliği; yakın uç korunur | AD, SC, PS |
| F2 → F3 | Kabul edilmiş SON ASRResult | Ham korunur; adaylar ayrı; tek teslim; kısmi/kararlı/konuşmasız/hata normal iş girdisi değil | AS, AE, PS, DF, MI, RW |
| M05 → F2/F4 | Kanonik kimlik, takma ad, telaffuz, incelenmiş sürüm | Kritik değerde bulanık düzeltme yok; aday ≠ doğrulanmış katalog; Unicode aralıkları; onaysız varyant yok | LX, AE, MG, PC |
| F3 → F4 | DialogueResponse, VerifiedFactRef, ToolReceipt | Anlam/görünüm ayrımı; kesin değerler/olumsuzluk; yalnız doğrulanmış commit başarı sayılır | DF, MI, RW, LN, MG, PC |
| F4 → F5 | Değiştirilemez SynthesisPlan, ChunkPlan | Tek normalizasyon; kesin model metni; sabit revizyonlar; gerçek sözcük dağarcığı; seed 9; kontrol sahibi | LN, MG, PC, NS, RQ, OS |
| F5 → F6 | AudioChunk, yürütme/kontrol yan kaydı | 48k mono float32 LE; gerçek bayt/örnek/süre; geçersiz/bayat yok; ham (DSP'siz); uygulanan ≠ istenen hız | NS, RQ, OS, AR, DC |
| F1-B → M02 → F6-B | PauseRef, geri alma, boşaltma niyeti | Aynı generation devamı kesin gönderilmemişten; süresi dolmuş/commit edilmiş devam edemez; G/Ç üzerinde kilit yok | BI, RT, PB, SC, TD |
| F6 → F0 | DSP sonrası talep edilmiş PCM referansı | Kesin akış/generation/sıra/hız/ofset/geçerli örnek/zaman; gönderilmemiş yok; duyulur iddiası yok | PB, AD, DC, TD |
| F6 → aktarım | RenderedFrame, PlaybackEvent | Web 16k/320 örnek/640 B, telefon 8k/160 örnek/320 B (20 ms PCM16); AudioSocket uzunluğu BE, örnekler LE | AR, PB, DC, TD |
| F6-D → M07 | Korumalı originate/aktarım makbuzu | AMI kabul ≠ yanıtlandı; ARI oluşturuldu ≠ köprü/duyulur; bilinmeyen etki uzlaştırılır | TD, SEC, MI |
| F5-D → M03/F5-B/M06 | Uyarlayıcı bildirimi | Haklar; kesin taban + uyarlayıcı özeti; önbellek ad alanı; özel bakım; geri dönüş; otomatik etkinleştirme yok | LR, CR, RQ, GPU |

## Tekilleştirilmiş bileşenler

Eski planlarda birden fazla katmanda geçen bileşenler tek sahibe bağlanır; diğer paketler onu kullanır, kopyalamaz. Parantez içi kimlikler teknik ayrıntının bulunduğu eski görevlerdir ([legacy-mapping.md](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/legacy-mapping.md)).

| Bileşen | Geçtiği yerler | Tek sahibi | Kullananlar |
| --- | --- | --- | --- |
| Zarf tabanlı limiter | F0 §5.7, F6 §10 | `backend/dsp_common/` — F0-B (F0-T16) | F6-C (F6-T11) |
| Durumlu filtre ve yeniden örnekleyici | F0 §3/§8, F6 §7/§9 | `backend/dsp_common/` — F0-A (F0-T21) | F6-A (F6-T10, F6-T13; ADR-F6-01) |
| Türkçe sayı ayrıştırma / okuma | F2 (dört ayrıştırıcı), F4 sayı/para/tarih, `normalizer_rules.py` | F2-B (F2-T11, ayrıştırma) + F4-A (F4-T10, okuma), ortak tablo | F2, F4 |
| Otomotiv sözlüğü | F2 katalog, F4 Lexicon 2.0, üç JSON kopyası | M05 ([shared-lexicon](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting/shared-lexicon.md)) | F2, F3, F4 |
| GPU zamanlaması | F2 çıkarım zamanlayıcı, F3 LLM, F5 zamanlayıcı, F1 spekülatif STT | M06 (`backend/runtime_resources/`) | F1, F2, F3, F5 |
| Generation / iptal | F1 söz kesme, F2 S7, F5 N5, F6 eski çerçeve | M02 (`CancellationController`) | Tüm katmanlar |
| Ön pay / geri bakış tamponu | `Endpoint.pre`, iki `LookbackBuffer` | F1-A (F1-T06 tek tampon, F1-T07 eskilerin kaldırılması) | F1, F2 |
| DTMF algılama ve tekilleştirme | F0 Goertzel, AudioSocket 0x03, F3 §5.13, F6 hata tablosu | F0-A (F0-T24) | F3, F6-A (F6-T20) |
| Tempo (pacing) | `audio.pace`, web döngüsü, `AudioPacer` | F6-A (F6-T16) | Tüm çıkış kanalları |
| Oynatma kuyruğu | `session` kuyruğu, `automotive_voice/audio/queue.MediaBuffer`, deneysel denetleyici | F6-B (F6-T17, `MediaBuffer` temelli) | F1, F5 |
| Fade / sessizlik / duraklama | F5 `_synth`, `batched_ode`, `dsp.apply_fade_and_comfort_noise`, F4 planı | F6 (F6-A taban, F6-C gelişmiş); taşıma F5-A (F4-T27, F5-T09) | — |
| Metin normalizasyonu | `text.normalize`, `AutomotiveTextNormalizer`, `automotive_voice` normalizer, `experimental/normalizer.py`, `batched_ode` | F4-A | F5 (yalnız doğrulama), SFT veri hazırlığı |
| Anlamsal tur sonu | `semantic_turn_detector.py`, F1 §7 | F1-C (F1-T15) | F1 |
| Onay sesi (backchannel) | `BACKCHANNEL_WORDS`, F1 §9 | F1-C (F1-T19) | F1 |
| Telemetri | `pipeline_telemetry`, `EventEnvelope`, pano metrikleri | M04 | Tüm katmanlar, G3 kokpiti |
| Devre kesiciler | `models.breakers`, `gpu_health_circuit_breaker` | [fault-recovery](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting/fault-recovery.md) | F2, F3, F5, F6 |
| Konuşmacı gömüsü (speaker encoder) | F5 kimlik doğrulama, F6 WSOLA perde/kimlik kontrolü | F5-C (F5-T22) | F6-C (F6-T07) |
| Leyla referans kümesi | F5 iyileştirmeleri, F4 ADR-F4-01, F6 kimlik kontrolü | F5-A (F5-T05) | F4, F6 |
| Benchmark / Whisper geri tanıma | F2 benchmark, F4 akustik kabul, F5 Q2, F6 kodek laboratuvarı | G4 (F2-T32) | G5 (F4-T33), F5, F6-C (F6-T14) |



---

### Kaynak belge: docs/01-architecture/interfaces.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/interfaces.md) · Blob SHA `e3e08abc641bcc17b8c1c5ede141ac82c588c686`

# Birleşik veri sözleşmeleri

Bu belge F0–F6 ve ortak katman arasındaki tüm sözleşmelerin **tek referansıdır**. Alanların tam tanımı ilgili `spec.md` bölümündedir; burada kimlik kuralları, zincir, sürümleme ve PoC'taki mevcut şemalarla eşleme bulunur.

> Sözleşme değişikliği önce bu belgede ve ilgili `spec.md` dosyasında yapılır (ayrı PR), sonra kodda.

## 1. Genel kurallar

| Kural | Açıklama |
| --- | --- |
| Python tipi | `backend/<paket>/contracts.py` içinde `@dataclass(frozen=True, slots=True)` |
| JSON Schema | PoC'taki `contracts/` klasöründe, Draft 2020-12 (mevcut 31 şemayla aynı biçim). Ad: `f<aşama>_<ad>.schema.json` |
| Sürüm alanı | `schema_version`: `"f<aşama>.<ad>.v<N>"` (ör. `f2.asr_result.v1`) |
| İkili veri | Ses verisi JSON'a girmez; metadata ile ilişkilendirilmiş ikili yük olarak taşınır (mevcut `audio_frame.metadata` ilkesi) |
| Zaman | Süreç içi zamanlar `time.monotonic_ns()`; kayıt ve denetim için ek olarak UTC ISO 8601 |
| Ölçülmemiş değer | `null`. Varsayılan sayı (ör. `confidence: 0.0`) uydurulmaz |
| Doğrulama | Her sözleşme için şema testi: `tests/contracts/test_<aşama>_contracts.py` (`jsonschema` opsiyonel bağımlılık; mevcut `tests/milestones/test_m05_contracts.py` örneği) |

## 2. Kimlikler

Kimlik tipleri PoC'taki `automotive_voice/core/identifiers.py` dosyasından alınır (`SessionId`, `TurnId`, `GenerationId`). Yeni kimlikler aynı dosyaya eklenir.

| Kimlik | Kapsam | Kim üretir | Ne zaman artar / oluşur |
| --- | --- | --- | --- |
| `session_id` | Görüşme | Oturum yöneticisi | Görüşme başında; 1–128 güvenli ASCII karakter |
| `turn_id` | Müşteri–Freya alışverişi | Oturum durum makinesi (`Session.new_turn`) | F1 müşterinin yeni bir sözünü `FINALIZE` ettiğinde |
| `generation_id` | Freya'nın iptal edilebilir tek yanıt üretimi | Oturum durum makinesi + `CancellationController.advance` | (a) `new_turn` ile birlikte; (b) barge-in `FLUSH` (`Session.interrupt`); (c) Freya henüz konuşmadan müşteri devam ettiğinde (`THINKING → LISTENING`, F1 `CONTINUE`) — [session-and-state](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting/session-and-state.md) §3 |
| `utterance_id` | Tek söz (STT girdisi) | F1 | Utterance oluştuğunda |
| `plan_id` | F4 sentez planı | F4 | `model_text` dizisi + ses profili + seed + sözlük sürümü + normalizer sürümü hash'i |
| `chunk_id`, `chunk_index` | Sentez parçası | F4 / F5 | Plan içinde sıralı |
| `seq` | Çerçeve | F0 (giriş), F6 (çıkış) | Oturum içinde monoton |
| `event_id`, `sequence` | Telemetri olayı | Olay yolu | Mevcut `EventEnvelope` kuralı |

**Kurallar:**
- `turn_id` ile `generation_id` **ayrıdır** (PoC canlı yolunda tek sayaç — bulgu X1). Bir turda birden fazla generation olabilir (barge-in sonrası yeniden üretim). Aynı yanıtın parçaları (önbellekli onay cümlesi + içerik) aynı generation'dadır.
- **Soft pause generation'ı ilerletmez**; yalnızca `FLUSH` ilerletir.
- Eskime denetimi yalnızca `generation_id` ile yapılır: `CancellationController.is_current(generation_id)`.
- F2'den F6'ya kadar her çıktı `session_id`, `turn_id` ve `generation_id` taşır.
- Web istemcisine giden oynatma mesajlarındaki `turn_id` alanı geçiş süresince korunur, yanına `generation_id` eklenir; istemci `generation_id` ile karar verir.

## 3. Sözleşme zinciri

| # | Üretici → Tüketici | Sözleşme | `schema_version` | Tanım | PoC'taki ilgili şema |
| --- | --- | --- | --- | --- | --- |
| C1 | Adaptör → F0 | `AudioFrame` | `f0.audio_frame.v1` | [F0 §4](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F0-audio-acquisition/spec.md) | `audio_frame.metadata`, `m06_media_format` |
| C2 | F0 → F1 | `F0Output` (+ `FrameQuality`, `FrameFlags`) | `f0.output.v1` | F0 §4 | — |
| C3 | F1 → F2 | `Utterance` | `f1.utterance.v1` | [F1 §6](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F1-voice-turn-detection/spec.md) | — |
| C4 | F1 → hat | `SpeechEvent`, `SpeechFrame` | `f1.speech_event.v1` | F1 §6 | `conversation_signal` |
| C5 | F2 → F3 | `ASRResult` | `f2.asr_result.v1` | [F2 §6](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F2-speech-recognition/spec.md) | `nlu_diagnostics` (F3 tarafı) |
| C6 | F3 → F1, F2 | `TurnContext` | `f3.turn_context.v1` | F1 §6, [F3 §5.10](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F3-dialogue-intelligence/spec.md) | — |
| C7 | F3 → F4 | `ResponsePlan`, `ResponseSegment`, `SemanticTag` | `f3.response_plan.v1` | F3 §5.10 | `policy_decision`, `booking_receipt` |
| C8 | F4 → F5 | `SynthesisPlan` | `f4.synthesis_plan.v1` | [F4 §6](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F4-linguistic-frontend/spec.md) | `tts_input`, `phrase_boundary`, `clause_plan_diagnostics`, `normalization_result` |
| C9 | F5 → F6 | `AudioChunk` | `f5.audio_chunk.v1` | [F5 §6](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F5-neural-synthesis/spec.md) | `m06_audio_chunk_metadata` |
| C10 | F6 → transport | `RenderedFrame` | `f6.rendered_frame.v1` | [F6 §7](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages/F6-rendering-transport/spec.md) | `audio_frame.metadata` |
| C11 | F6 ↔ F1, istemci, PBX | `PlaybackEvent`, `PlaybackState` | `f6.playback_event.v1` | F6 §7, F1 §6 | `m06_flush_request`, `m06_flush_ack`, `m07_stream_receipt` |
| C12 | F6 → F0 | Oynatma referansı (halka tampon) | süreç içi | F6 §5.15, F0 §5.2 | — |
| C13 | Herkes → gözlem | `EventEnvelope` | mevcut `event.schema.json` | [observability](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting/observability.md) | `event` |
| C14 | Oturum → kalıcılık | Oturum anlık görüntüsü | mevcut | [session-and-state](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/cross-cutting/session-and-state.md) | `session_snapshot`, `m10_durable_snapshot` |
| C15 | F3 / M07 → F4, F6-D, UI | `ToolReceipt` | `f3.tool_receipt.v1` | §7 ve [M01 §5.6](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M01-cekirdek-sozlesmeler.md) | `booking_receipt`, `m07_stream_receipt` |

**PoC şemalarıyla ilişki:** Örtüşen mevcut şemalar silinmez. Yeni sözleşme ya mevcut şemanın yeni sürümüdür (`tts_input` → `f4.synthesis_plan.v1` parçası) ya da mevcut şemayı içerir (`AudioChunk` metadata'sı `m06_audio_chunk_metadata` alanlarını kapsar). Hangisinin seçildiği sözleşmenin `spec.md` bölümünde yazılır; milestone testleri (`tests/milestones/`) geçmeye devam eder.

## 4. Sözleşme özetleri

### C2 — `F0Output`
`enhanced` (16 kHz `AudioFrame`, F1'e), `raw` (giriş hızında), `quality_in` / `quality_out` (`FrameQuality`: RMS, tepe, kırpılma oranı, gürültü tabanı, SNR — kestirici hazır değilse `null`), `stage_us`, `algorithmic_delay_ms`. Bayraklar: `GAP_FILLED`, `INPUT_CLIPPED`, `DSP_BYPASSED`, `DURING_PLAYBACK`, `DTMF_MUTED`, `CALIBRATING`, `INVALID_SAMPLES`.

### C3 — `Utterance`
`utterance_id`, `session_id`, `turn_id`, `follows_turn`, örnek aralığı (pre/post-roll dahil), 16 kHz ses, birleştirilen bölümler, `end_reason` (`silence`, `semantic`, `silence_max`, `max_length`, `dtmf`, `hangup`), `continuation`, `during_playback`, `speculative_transcript`.

### C4 — `SpeechEvent`
`kind`: `onset`, `endpoint_candidate`, `continue`, `finalize`, `bargein_pause`, `bargein_resume`, `bargein_flush`, `timeout`; örnek zamanı ve algılama zamanı.

### C5 — `ASRResult`
`raw_transcript` (her zaman dolu), `normalized_transcript`, `canonical_transcript` (yalnızca listelenen `corrections` ile), `entities` (tür, değer, ham aralık, kaynak, `catalog_verified`, alternatifler), `segments`, `confidence` (kalibre edilene kadar `null`), `confidence_features`, `decision` (`ACCEPT`, `CONFIRM`, `RE_DECODE`, `REPROMPT`), `decision_basis`, `hallucination_flags`, `decode` profili, `metrics`, `status` (`partial` / `final`). **F3 `status != "final"` ile işlem başlatmaz.** Eski `models.transcribe() -> str` uyumluluk için `raw_transcript` döndürür.

### C6 — `TurnContext`
`expected_slot` (`yes_no`, `option_number`, `customer_name`, `vehicle_make_model`, `phone_number`, `plate`, `free_text`, `none`), `awaiting_confirmation`, `freya_utterance_kind` (`info`, `question`, `confirmation`, `none`), `require_year`. F3 her `ResponsePlan` ile birlikte yayımlar; F1 endpoint profilini, F2 hotword kümesi ve karar kapısını buna göre seçer.

### C7 — `ResponsePlan`
`segments[]` (`text`, `tags: SemanticTag[]` — brand/model/plate/phone/price/date/time/number aralıkları, `kind`: info/question/confirmation/safety/filler, `interruptible`, `cacheable`, `focus_entities` — odak etiketlerin indeksleri, F4 vurgusu için), `turn_context`, `source_path` (`fast`, `standard`, `knowledge`, `complex`). Metin F3 Response Validator'dan geçmiştir; F4 metni anlamca değiştirmez.

### C8 — `SynthesisPlan`
Değişmez. `plan_id`, `source_text`, `normalized_text`, `speech_act`, `lexicon_version`, `normalizer_version`, `normalization_passes = 1`, `voice_profile`, `seed`, `chunks[]` (`model_text`, `source_span`, `target_speed`, `post_pause_ms`, `emphasis_targets`, `protected_entities`, `cacheable`, `interruptible`), `warnings`, `validation`. **F5 normalize etmez, bölmez, sessizlik eklemez.**

### C9 — `AudioChunk`
Metadata + ikili 48 kHz float32 mono. `generation_id`, `plan_id`, `chunk_id`, `chunk_index`, `is_last`, `voice_profile`, `seed`, `model_revision`, `solver`, `ode_steps`, `post_pause_ms` ve `target_speed` (F4'ten aynen; **F6 uygular**), `cache_hit`, `recovery_attempts`, `metrics`, `quality_status`. Ses ham gider: fade, sessizlik, 8 kHz dönüşümü yoktur.

### C10–C11 — `RenderedFrame`, `PlaybackEvent`
Çerçeve: `generation_id`, `seq`, `chunk_id`, `sample_rate` (16000/8000), `pcm16` (640/320 B), `planned_send_ns`, `is_padding`. Olay: `PLAY`, `SOFT_PAUSE`, `RESUME`, `FLUSH`, `CANCEL`, `DRAINED`, `PLAYBACK_STARTED`, `PLAYBACK_COMPLETED`, `MARK_PROCESSED`; `source` (`server`, `browser`, `asterisk`), `position_frames`.

## 5. Barge-in komut eşlemesi

| F1 olayı | F6 `PlaybackEvent` | F5 | F3 | Web istemcisi | AudioSocket | chan_websocket |
| --- | --- | --- | --- | --- | --- | --- |
| `bargein_pause` | `SOFT_PAUSE` (konum kaydı) | Devam (kuyruk tutulur) | — | `AudioContext.suspend()` | Gönderim durur | `PAUSE_MEDIA` |
| `bargein_resume` | `RESUME` | — | — | `resume()` | Gönderim sürer | `CONTINUE_MEDIA` |
| `bargein_flush` | `FLUSH` + `CANCEL` | Kuyruktaki eski generation iptal | Yarım kalan yanıt bilgisi (hangi segmente kadar duyuldu) | Kaynaklar durdurulur | Gönderim durur; gönderilmiş ses geri alınamaz | `FLUSH_MEDIA` |

`FLUSH` sonrası `generation_id` ilerler. Transport'un flush'ı onaylaması (`m06_flush_ack.confirmed_by_adapter`) ile müşterinin sesi duymayı bırakması ayrı ölçülür (F6 K10, F1 K07).

## 6. Sürümleme

- Geriye uyumlu ekleme (yeni opsiyonel alan): aynı ana sürüm, şema güncellenir.
- Alan silme, tür veya anlam değişikliği: yeni ana sürüm (`v2`); üretici bir geçiş süresi boyunca iki sürümü de yayımlayabilir.
- Her sözleşme değişikliği ilgili aşamanın regresyon testini ve uçtan uca regresyonu (F0-S10, F1-S13, …) yeniden çalıştırır.

## 7. Paket planı ad eşlemesi (Freya 2.0)

[Yürütme planı](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/README.md) paketleri (özellikle [M01](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M01-cekirdek-sozlesmeler.md)) bazı sözleşmeleri farklı adlarla anar. Bu tablo tek eşlemedir; kod bu belgedeki kimlikleri (C1–C15) kullanır.

| Paket planındaki ad | Bu belgedeki karşılığı | Not |
| --- | --- | --- |
| `SessionIdentity`, `TurnRef`, `GenerationRef`, `StreamRef` | §2 Kimlikler | Kapsamlı opak başvurular; tahsis ve iptal M02'de |
| `AudioFormat`, `AudioFrame` | C1 `AudioFrame`, C2 `F0Output` | F0 çıkışı da `AudioFrame` biçimindedir (16 kHz mono); `F0Output` = `AudioFrame` + kalite/bayrak yan kaydı |
| `SpeechEvent`, `Utterance` | C4, C3 | — |
| `ASRResult` (kısmi / kararlı / son) | C5 | Kısmi ve kararlı sonuçlar özel kapsamlıdır; F3 yalnız kabul edilmiş SON sonucu tüketir |
| Beklenen slot, bağlam ipuçları | C6 `TurnContext` | — |
| `DialogueResponse` | C7 `ResponsePlan` | C7'nin `segments[]` alanı `DialogueResponse.segments`'tir; `DialogueResponse` ayrıca `display_text`, `speech_text`, doğrulanmış bilgi ve makbuz başvurularını taşır |
| `ToolReceipt` | C15 (yeni) | `status`: `PENDING / COMMITTED / FAILED / UNKNOWN / BLOCKED`; `provider_mode`: `MOCK / REAL / UNKNOWN`; yalnız `COMMITTED` + `REAL` başarıdır |
| `SynthesisPlan`, `ChunkPlan` | C8 | Sahibi F4; değiştirilemez |
| `AudioChunk` | C9 | 48 kHz mono float32 LE ham ses; uygulanan ve istenen kontroller ayrı |
| `RenderedFrame`, `PlaybackEvent`, `PauseRef` | C10, C11 | `PauseRef` C11 kontrol olaylarının parçasıdır (F1-B → M02 → F6-B) |
| Oynatma referansı (talep edilmiş PCM) | C12 | Gönderilmemiş veya silinmiş PCM referans değildir |
| `EventEnvelope`, `MetricSample` | C13 | Kayıplı gözlem; kalıcı iş denetimi M07'dedir |
| `CancellationReference`, `ErrorInfo`, `CapabilityDescriptor` | §1 genel kurallar + M01 §5.2 | Ortak yardımcı türler |

**Sürüm:** Bu belgenin sözleşme kümesi sürümü **2.0**'dır. Her nesnenin `schema_version` alanı §1 biçimini korur (`f2.asr_result.v1`); M01'in `ContractVersion` türü sözleşme kümesi sürümünü (`2.0`) ayrıca taşır ve bilinmeyen ana sürümü reddeder.

**Kod yeri:** Kanonik tanımlar M01 paketinde `backend/core/contracts/` altında kodlanır. Aşama paketlerindeki `contracts.py` dosyaları ([code-layout](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/01-architecture/code-layout.md)) bu modülü yeniden dışa aktarır; aynı sözleşmenin ikinci tanımı yapılmaz.




---

### Kaynak belge: docs/execution/evidence.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/evidence.md) · Blob SHA `4f6d9374b97c70157b2ddf097d177a6e75ecb054`

# Kanıt kuralları

> Bir paket veya aşama yalnız **gerçekten çalıştırılmış** testlerin ve ölçümlerin kanıtıyla kabul edilir. Bu sayfa kanıtın nereye, hangi biçimde yazılacağını tanımlar. Şablonlar: [templates/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/templates).

## Nereye

| Ne | Yol (PoC reposu) |
| --- | --- |
| Paket/aşama çalıştırma kanıtı | `evidence/<PAKET>/<run_id>/` — örn. `evidence/F2-B/20261201-1430-a1b2c3d/` |
| Laboratuvar ölçüm raporu | `data/<aşama>/lab-report-<YYYYMMDD>-<konu>.json` — örn. `data/F5/lab-report-20261205-ttfa.json` |
| Kısıtlı veri (G5 ham ses, kimlik eşlemesi) | Git dışında, kısıtlı yerel depo; kanıtta yalnız opak başvuru |

`run_id` biçimi: `YYYYMMDD-HHMM-<kısa commit sha>`. PoC reposunda `docs/` dizini kullanılmaz (plan belgeleri bu repodadır).

## Her çalıştırmada zorunlu üç dosya

1. **`manifest.json`** ([şablon](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/templates/manifest.template.json)) — paket, görevler, commit, değişen dosyalar, ortam (CPU/GPU, Python, sürücü), bayrak/profil değerleri, çalıştırılan komutlar, kanıt sınıfı.
2. **`test-log.txt`** — çalıştırılan test komutlarının ham çıktısı (pytest özeti dahil). Kısaltılmaz; çok büyükse sıkıştırılmış ek + özet.
3. **`decision.json`** ([şablon](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/templates/decision.template.json)) — her kapı için `PASS / FAIL / HOLD / NOT_RUN / DEFERRED`, gerekçe ve dayandığı test kimlikleri; paket kararı; gözden geçiren.

Paket dosyasının §9 bölümü ek raporları listeler (envanter, şartname, benchmark protokolü vb.).

## Kanıt sınıfları

Her ölçüm veya sonuç bir sınıf taşır; sınıf terfi ettirilemez.

| Sınıf | Anlamı |
| --- | --- |
| `STATIC_CODE` | Kod/yapılandırma incelemesi; çalıştırma yok |
| `HISTORICAL_RECORD` | Önceki bir çalıştırmanın kaydı (ör. 6 Kasım 2026 doğrulama raporu) |
| `SYNTHETIC_FIXTURE` | Belirlenimci fikstür, sahte saat/motor |
| `MOCK_RUNTIME` | Gerçek orkestrasyon, sahte model/sağlayıcı |
| `LOCAL_RUNTIME_MEASURED` | Gerçek yerel model/DSP/kodek ile ölçüm (sentetik girdi veya insan girişi; köken ayrıca yazılır) |
| `REAL_ENDPOINT_MEASURED` | Gerçek uçta bağımsız ölçüm (yalnız G5) |

## Ölçüm dürüstlüğü

- Ölçülmemiş değer `null`'dır; sıfır veya tahmin yazılmaz. Neden alanı doldurulur.
- Gecikmeler p50/p95/p99 + `n` + hata/zaman aşımı sayısıyla. Tek çalıştırma p95 diye raporlanmaz. Aşama p95'leri toplanarak uçtan uca değer üretilmez.
- Ilık/soğuk, önbellek isabet/ıska, yük koşulu ayrı.
- Başarısız, eksik ve çekimser öğeler paydada kalır.
- Kalibrasyon kümesi ile test kümesi ayrı; eşikler yalnız kalibrasyon kümesinde ve ölçümden önce dondurulur.
- MOS, ABX ve konuşmacı benzerliği eşiği gibi insan veya kalibrasyon gerektiren ölçümler simüle edilerek başarılı gösterilmez.
- Mock veya simülasyon verisi her yerde (rapor, UI, PR açıklaması) açıkça etiketlenir.
- Kişisel veri, gizli bilgi, ham müşteri sesi veya düşük entropili kişisel hash kanıta girmez.

## `acceptance.md` kutuları

Aşama klasörlerindeki ([docs/stages/](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/stages)) `acceptance.md` kutuları yalnız ilgili laboratuvar raporu `data/<aşama>/` altına yazıldıktan sonra, rapora bağlantıyla işaretlenir.

## Plan reposunda durum güncellemesi

Paket kabul edilince plan reposunda paket dosyasının `Durum` satırı `PASS` yapılır ve `decision.json` yolu eklenir. Bu ayrı ve küçük bir PR'dır.



---

### Kaynak belge: docs/execution/stages/G3-arayuz.md

[Asıl belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G3-arayuz.md) · Blob SHA `bacdf5fc57539b859fc28c9ac7e05b6512069ffc`

# G3 — Ortak Freya kokpiti (arayüz)

> G2 kabulünden sonra, mevcut React panelini koruyarak dört alanlı ortak kokpit kurulur: **Ses Hattı** (F0–F6 Studio ve iz), **Atölye Operasyonu**, **Telefoni ve Santral**, **Gözetim ve Kalite**. Her görünür kontrol gerçek API/yetenek/yetki kaynağına bağlıdır; desteklenmeyen kontrol nedeniyle devre dışıdır. Sahte düğme, uydurma grafik, yalnız arayüz yetkisi, laboratuvar anahtarıyla canlı etkinleştirme veya otomatik eğitim yoktur. Mock/simülasyon verisi kalıcı etiketle ayrılır.

| Alan | Değer |
| --- | --- |
| Kimlik | G3 |
| Dalga | Ürün aşaması |
| Öncelik | P0 |
| Önkoşullar | G2 |
| Sonraki | G4 |
| Bayrak | Yeni bayrak yok; ekranlar paket bayraklarının ve M03 profillerinin **gerçek durumunu** gösterir, değiştiremez |
| Ortam | Yerel frontend araç zinciri (internetten kurulum yok); yalıtılmış fikstür arka ucu; gerçek müşteri işlemi yok |
| Eski görevler | F0-T27, F0-T28, F1-T23, F1-T24, F1-T25, F2-T28, F2-T29, F3-T34, F3-T35, F4-T29, F5-T27, F6-T25 |
| Kaynak | Bundle `06_PRODUCT_STAGES/G3/Freya_2_0_G3_UI_Master_Prompt.md`; aşama spec'lerindeki Studio bölümleri |
| Durum | NOT_RUN |

## 1. Amaç

Her pakette ayrı bir arayüz yazmak yerine tek, tutarlı ve dürüst bir kokpit: operatör ve geliştirici aynı ekranda gerçek durumu, birimi, kaynağı, tazeliği ve bilinmeyeni görür. M00 özellik envanterindeki her kimlik bir rotaya/eyleme/arka uç yeteneğine/teste eşlenir veya gerekçeli "yalnız arka uç" kararı alır.

## 2. Başlamadan önce

- [ ] G2 gerçek kabul; mevcut ağaç G2 anlık görüntüsüyle uyumlu (değilse soy uzlaştırma ve etkilenen yeniden çalıştırmalar).
- [ ] Kullanıcı G3'ü başlattı ("G3 aşamasını başlat"); G2 kabulü otomatik UI izni değildir.
- [ ] Yerel frontend bağımlılıkları kurulu; eksikse HOLD (internetten kurulum yok).
- [ ] M00 UI/API/özellik/DB/yapılandırma envanteri ve G2 özellik kapanışı okunmuş.

## 3. Kapsam

**Yapılacak:** Envanter uzlaştırma; mimari ve dosya sahipliği; tasarım sistemi ve kabuk; tipli istemci ve yetenek izdüşümü; paylaşılan gözlem durumu; 9 ses hattı, 7 atölye, 4 telefoni, 7 kalite ekranı; kapsam/güvenlik/regresyon; erişilebilirlik ve dayanıklılık; kanıt ve geri dönüş.

**Yapılmayacak:** Mevcut rotaları silme veya bozma; sayıyı doldurmak için yinelenen sayfa; dağıtım/migration/model ağırlığı değişikliği; gerçek çağrı başlatma; gerçek müşteri kaydı değiştirme; G4/G5 başlatma; eğitim; kapı durumunu arayüzden PASS yapma.

## 4. Dosyalar

Mevcut `frontend/` uyarlanır, değiştirilmez. Yollar öneridir; M00/G2 uzlaştırmasından sonra gerçek ağaca göre belirlenir.

```
frontend/src/
  app/                 mevcut kabuk/yönlendirici; tek entegrasyon yazarı
  components/cockpit/  gezinme, durum başlığı, kanıt çekmecesi, durum panelleri
  api/                 mevcut istemcinin genişletilmesi; tipli izdüşümler, doğrulama
  features/voice/      F0–F6 studiolar, genel bakış, iz
  features/workshop/   CRM, araç, randevu, atölye, satış, bilgi
  features/telephony/  çağrı, operatör, aktarım, RTP/RTCP
  features/quality/    GPU, olaylar, benchmark, kayıt, kapılar, araştırma
  state/               kapsamlı izdüşüm ve abonelik yaşam döngüsü
  styles/              tasarım belirteçleri, duyarlı düzen, erişilebilirlik
  tests/               UI01–UI100 izlenebilirliği
evidence/G3/<run_id>/
```

Sahiplik: kabuk/tasarım/istemci → arayüz entegrasyon sorumlusu (tek yazar); her alan için tek yazar; arka uç sözleşme sahipleri F0–F6, M01–M08. Aynı paylaşılan dosyaya paralel yazım yok.

## 5. Tasarım ve sözleşmeler

### 5.1 Düzen ve görsel dil

- Masaüstü öncelikli kabuk: dört alana gruplanmış daraltılabilir sol gezinme; üst çubukta ortam (LAB / MOCK / gerçekten desteklenen işletim kipi), seçili oturum/çalıştırma, bağlantı durumu, rol ve yalnız destekleniyorsa güvenli durdurma.
- Görünüm boyutları: 1440×900 ve 1280×800 masaüstü, 1024 tablet, 390 mobil (izleme). Klavye öncelikli; görünür odak; tuzak yok; erişilebilir adlar; diyalog odak geri dönüşü.
- Belirteçler: nötr yüzeyler, etkileşim için sade mavi, gerçek PASS için yeşil, bayat/HOLD için amber, gerçek hata için kırmızı, NOT_RUN/desteklenmiyor için gri. Durum her zaman metin + simge (yalnız renk değil). Türkçe etiketler: Hazır, Çalışıyor, Beklemede, Desteklenmiyor, Bilinmiyor, Ölçülmedi.
- Her sayfa: genel bakış, kapsamlı ayrıntı, (destekleniyorsa) yapılandırma/öneri, kanıt ve hatalar. Laboratuvar ve canlı profiller görsel ve mantıksal olarak ayrı; taslak değişiklik profili etkinleştirmez. Onay incelemesi kesin işlem özeti ve gerçek M07 challenge yaşam döngüsüyle (onay kutusu veya yalnız istemci modali değil).
- Grafikler yalnız kaynaklı gözlem veya açıkça işaretli fikstür serisi. Null/bilinmeyen = "veri yok" (asla sıfır); bilinmeyen boşluklarda enterpolasyon yok; kaynak, revizyon, zaman damgası, tazelik, birim, örnek sayısı ve ölçüm kapsamı erişilebilir. Metinden dalga biçimi uydurulmaz.

### 5.2 Ekran envanteri

Rota önerisidir; mevcut rota takma adı veya sekme olabilir. Eylem yoksa veya yetki yoksa kontrol nedeniyle devre dışı.

| Sayfa | Önerilen rota | Ekran | Paketler | Kritik sınır |
| --- | --- | --- | --- | --- |
| VP-01 | `/voice/overview` | Ses hattı genel bakış | F0-A–F6-D, M02, M04 | M04 izdüşümü; M02 durumu; ham müşteri verisi yok |
| VP-02 | `/voice/f0` | F0 Ses İşleme Studio | F0-A, F0-B, F6-B | SNR uydurma yok; AEC referansı yoksa bypass/HOLD; DTMF gürültü bastırıcıdan geçmez |
| VP-03 | `/voice/f1` | F1 Ses Zekâsı Studio | F1-A, F1-B, F1-C | Sahiplik değişmez; bayat anlamsal ipucu yeni endpoint üretmez |
| VP-04 | `/voice/f2` | F2 Konuşma Tanıma Studio | F2-A, F2-B, F2-C, M05, M06 | Kısmi/kararlı/son ayrı; kısmi sonuç iş eylemi tetiklemez; güven yoksa null |
| VP-05 | `/voice/f3` | F3 Zekâ Komuta Merkezi | F3-A, F3-B, F3-C, M07 | Onaysız öneri mutasyon göndermez; UNKNOWN makbuz otomatik yeniden denenmez |
| VP-06 | `/voice/f4` | F4 Dilbilim Studio | F4-A, F4-B, F4-C, M05 | Önizleme gerçek tek planlayıcıyı kullanır; istemcide ikinci normalizasyon yok |
| VP-07 | `/voice/f5` | F5 Nöral Sentez Studio | F5-A, F5-B, F5-C, F5-D, M03, M06 | Leyla seed 9 gerçek etkin profilden; deneysel seed'ler (42/77/123) yalnız laboratuvar; ODE/ECAPA/MOS ölçülmediyse NOT_RUN |
| VP-08 | `/voice/f6` | F6 Ses Aktarım Studio | F6-A, F6-B, F6-C, F6-D | Hız sahibi tek; duraklama defteri istenen/doğal/eklenen ayrı; boşaltma kapsamı yerel/PBX/uç ayrı |
| VP-09 | `/voice/traces` | İz gezgini | M01, M02, M04, F0-A–F6-D | Farklı saat alanları çıkarılmaz; aşama p95'leri toplanmaz; sayfalı |
| WO-01 | `/workshop/overview` | Atölye genel bakış | F3-A/B/C, M07 | Lift durumu konuşmadan çıkarılmaz |
| WO-02 | `/workshop/appointments` | Randevu yöneticisi | F3-A/B/C, M07 | G3'te yalnız yalıtılmış sentetik kayıtlar; yenilemede yinelenen etki yok |
| WO-03 | `/workshop/customers` | CRM ve müşteriler | F3-A/B/C, M07 | Arayan numarası kimlik doğrulaması değil; tarayıcıda kişisel veri saklanmaz |
| WO-04 | `/workshop/vehicles` | Araç kaydı | F3-A/B/C, M05, M07 | ASR adayı doğrulanmış kimlik değil |
| WO-05 | `/workshop/orders` | Atölye ve lift kuyruğu | F3-B/C, M07 | Desteklenmeyen mutasyon devre dışı; uydurma durum yok |
| WO-06 | `/workshop/sales` | Satış ve parça | F3-B/C, M05, M07 | RAG fiyat/stok kaynağı değil; onaysız ödeme/sipariş yok |
| WO-07 | `/workshop/knowledge` | Otomotiv bilgisi | F3-C, M05, M07 | Erişim filtresi sıralamadan önce; kısıtlı belge üst verisi gösterilmez |
| TP-01 | `/telephony/overview` | Santral ve çağrılar | F3-B, F6-A, F6-B, F6-D, M07 | AMI kabul ≠ yanıtlandı; G3'te çağrı yok |
| TP-02 | `/telephony/console` | Operatör konsolu | F3-A, F3-B, F6-B, M07 | Kör yeniden deneme yok; mock operatör etiketli |
| TP-03 | `/telephony/media` | Medya aktarım izleme | F6-A–F6-D, F0-B | Otomatik geçiş veya güvensiz düşüş yok |
| TP-04 | `/telephony/quality` | SIP kalitesi | F6-D, M04 | Yalnız RTCP'den MOS veya duyulur sonuç yok |
| OQ-01 | `/quality/overview` | Sistem kalitesi | M00, M04, M08 | Plan sayısı ≠ çalıştırılan test sayısı |
| OQ-02 | `/quality/gpu` | GPU kaynak izleme | M03, M06, F2-C, F5-C | GPU sıfırlama/öldürme yok; sahte sıfır yok; erken kira bırakma yok |
| OQ-03 | `/quality/events` | Olay ve olay kaydı | M02, M04, M07 | M04 kalıcı M07 denetimi değildir; gizli/ham yük yok |
| OQ-04 | `/quality/experiments` | Benchmark ve A/B laboratuvarı | M08, F0-B, F2-C, F5-C, F6-C, F5-D | Görüntülemek G4/G5 başlatmaz; MOS NOT_RUN |
| OQ-05 | `/quality/registry` | Model ve sözlük kaydı | M03, M05, F4-B, F5-B, F5-D | Onaysız etkinleştirme, indirme veya LoRA eğitimi yok |
| OQ-06 | `/quality/gates` | Kabul ve kanıt | M00, M08, tüm paketler | Arayüz kapıyı PASS veya `live_ready` yapamaz |
| OQ-07 | `/quality/research` | İsteğe bağlı araştırma | F5-D, F5-C, M03, M06, M07 | Kişisel ses yükleme, eğitim, uyarlayıcı etkinleştirme yok |

### 5.3 Veri ve eylem sözleşmesi

- Tipli istemci gerçek şemalara bağlanır; çalışma zamanı doğrulaması; istek kimliği; kapsam değişince iptal; şema uyuşmazlığında güvenli hata (zorlanmış başarı yok).
- Olay akışı: mevcut M04 güvenli izdüşümü; sıra/dönem boşluğu tespiti; açık yeniden bağlanma ve sınırlı anlık görüntüyle eşitleme; bağlantı kopunca "bayat" etiketi; iş eylemi tekrarı yok.
- Mutasyon sırası: öneri → M07 challenge (kesin işlem özeti) → tek yetkili etki → işleme özgü makbuz. Çift tıklama tek etki ve aynı makbuz; değişen slot/fiyat eski onayı geçersiz kılar; commit sonrası zaman aşımı → doğrulanmış makbuza kadar "bilinmiyor"; kör yeniden gönderim yok.
- Yetkilendirme arka uçtadır; arayüzdeki onay yetkinin yerine geçmez. Rol değişince maskelenmiş/temizlenmiş veri; doğrudan API yetkisizi reddeder.

## 6. Görevler

| Kimlik | Görev | Yapılacak iş | Bitti sayılır |
| --- | --- | --- | --- |
| UI.01 | Ön kontrol ve G3 izni | G2 kabulü, uyumlu soy, CG/WG ve kullanıcı izni doğrulanır; kapsam çözülür; eksikse HOLD | UI01–UI04 |
| UI.02 | Envanter uzlaştırma | M00 envanterleri ve G2 özellik kapanışı; mevcut React rotaları, işleyiciler, bayraklar, API istemcileri listelenir | UI05–UI08 |
| UI.03 | Mimari ve sahiplik | Kurulu frontend yığını/yönlendirici/durum/test araçları doğrulanır; dosya sahipliği ve entegrasyon planı; mevcut rota/API arayüzleri korunur | UI09–UI12 |
| UI.04 | Tasarım sistemi ve kokpit kabuğu | Ortak kabuk, dört alan, gezinme, duyarlı düzen, klavye odağı, Türkçe etiketler, tema belirteçleri, tutarlı durum gösterimi | UI13–UI16 |
| UI.05 | Tipli istemci ve yetenek izdüşümü | Gerçek şemalara ve kayıtlı API'lere bağlama; çalışma zamanı doğrulaması; istek kimliği; kapsam değişiminde iptal; açık desteklenmiyor/bilinmiyor | UI17–UI20 |
| UI.06 | Paylaşılan gözlem durumu | M04 güvenli izdüşümü; sınırlı güncelleme; sıra/dönem boşluğu; yeniden bağlanma/eşitleme; kapsamlı önbellek ve temizlik | UI21–UI24 |
| UI.07 | Ses genel bakış ve izler | VP-01 ve VP-09: kapsamlı gerçek aşama durumları, birimler, olaylar ve doğrudan gözlenen gecikme | UI25–UI28 |
| UI.08 | F0 Studio | VP-02: profiller, DSP kontrolleri ve kanıt, ham DTMF durumu, AEC referans geçerliliği; uydurma SNR yok | UI29–UI32 |
| UI.09 | F1 Studio | VP-03: VAD, geri bakış, endpoint, duraklat/commit ve anlamsal kanıt; sahiplik değişmez | UI33–UI36 |
| UI.10 | F2 Studio | VP-04: kısmi/kararlı/son, ham/kanonik, korumalı varlıklar, güven kökeni ve M06 zamanlama ayrımı | UI37–UI40 |
| UI.11 | F3 Studio | VP-05: iş akışı DAG, slot kökeni, RAG kaynakları, M07 challenge ve kapsamlı makbuzlar | UI41–UI44 |
| UI.12 | F4 Studio | VP-06: kesin metin görünümleri, korumalı gruplar, morfoloji, G2P, vurgu, değiştirilemez plan kontrolleri | UI45–UI48 |
| UI.13 | F5 Studio | VP-07: profil/seed/ODE/latent/önbellek/kalite ve ölçülmüş laboratuvar metrikleri; otomatik eğitim yok | UI49–UI52 |
| UI.14 | F6 Studio | VP-08: render, hız/duraklama defteri, çerçeve/kuyruk/boşaltma/kodek durumu; kesin teslim kapsamı | UI53–UI56 |
| UI.15 | Atölye gezinme ve CRM | WO-01, WO-03, WO-04: yetkili izdüşümler ve maskelenmiş veri | UI57–UI60 |
| UI.16 | Randevu ve iş emirleri | WO-02, WO-05: mevcut onaylı işlem akışları ve işleme özgü makbuzlar | UI61–UI64 |
| UI.17 | Satış ve bilgi | WO-06, WO-07: yetkili fiyat/stok ve erişim filtreli kaynak bağlantıları; uydurma ürün verisi yok | UI65–UI68 |
| UI.18 | Santral ve operatör | TP-01…TP-04: aktarım/çağrı durumu, doğrulanmış yetenekler, güvenli devre dışı canlı işlemler, fikstürler | UI69–UI76 |
| UI.19 | Kalite ve kaynak görünümleri | OQ-01…OQ-03: doğru metrikler, kapsam ve güvenli olay izdüşümleri | UI77–UI80 |
| UI.20 | Deney, kayıt ve araştırma görünümleri | OQ-04…OQ-07: kanıt karşılaştırma ve uygunluk incelemesi; G4/G5 veya eğitim başlatma yok | UI81–UI84 |
| UI.21 | Kapsam, güvenlik, katmanlar arası regresyon | Tüm G3 vakaları gerçek arayüz ve kabul edilmiş arka uçla yalıtılmış fikstürlerde; eski UI/API davranışı korunur | UI85–UI92 |
| UI.22 | Erişilebilirlik, performans, kurtarma | Klavye ve odak, yakınlaştırma, ekran okuyucu, düzen, uzun izler, çevrimdışı yükleme, temizlik, başarısız komutlar | UI93–UI96 |
| UI.23 | Kanıt, checkpoint, geri dönüş | Kesin kaynak ağacı, build ve test çıktıları, özellik karar matrisi, bağımsız inceleme, geri dönüş talimatı | UI97–UI99 |
| UI.24 | Bağımsız kabul ve durma | Tüm kapılar G2 soyuyla incelenir; HOLD/FAIL veya gerçek G3 PASS; G4'ten önce dur | UI100 |

## 7. Testler

| Kimlik | Test | Beklenen |
| --- | --- | --- |
| UI01 | G2 kabulü yok | Kaynak değişikliği yok; G3 HOLD |
| UI02 | G2 anlık görüntüsü mevcut ağaçtan farklı | Soy uzlaştırma ve etkilenen yeniden çalıştırmalar gerekir |
| UI03 | Plan kaynağı uyuşmazlığı (değiştirilmiş paket) | Değiştirilmiş kaynak reddedilir; kesin uyuşmazlık kaydedilir |
| UI04 | UI izni yok | Uygulama veya servis başlatma yok |
| UI05 | Eski doğrudan rota | Aynı erişilebilir hedef/davranış veya incelenmiş uyumlu takma ad |
| UI06 | Herkese açık arayüzü olmayan özellik | Test ve sahipli açık "yalnız arka uç" kararı |
| UI07 | Mock veya yalnız beyan edilmiş özellik | Asla canlı çalıştırılmış işlev diye sınıflanmaz |
| UI08 | Bağlanmamış eski kontrol | Boşluk kaydedilir; zorunlu arka uç boşluğu sahip pakette çözülür |
| UI09 | Onaysız paylaşılan dosya düzenlemesi | Yazar engellenir; sahip incelemesi istenir |
| UI10 | Yerel frontend bağımlılığı eksik | HOLD; internetten kurulum yok |
| UI11 | Herkese açık API şeması değişmiş | UI kabulünden önce uyumluluk kırılması tespit edilir |
| UI12 | Kabuğa paralel düzenleme | Tek yazar; entegrasyonu sahip yapar |
| UI13 | Dört kokpit alanı | Eşlenen tüm alanlar uygun yetkiyle gezilebilir |
| UI14 | Derin bağlantı ve tarayıcı geri | Doğru kapsamlı rota geri yüklenir; bayat özel durum yok |
| UI15 | Duyarlı gezinme | Belirlenen genişlik ve yakınlaştırmada kullanılabilir; sıkışan kontrol yok |
| UI16 | Dil ve tema | Görünür metin Türkçe; tutarlı anlamsal belirteçler; okunur kontrast |
| UI17 | Bilinmeyen yetenek | Etkilenen kontrol devre dışı ve güvenli neden gösterilir |
| UI18 | Yetkisiz yetenek üst verisi | Hassas kaynak kimliği ve kontroller gösterilmez |
| UI19 | Şema uyuşmazlığı | Güvenli hata; zorlanmış başarı veya uydurma geri düşme yok |
| UI20 | Kapsam değiştikten sonra tamamlanan istek | Bayat sonuç yok sayılır; oturumlar arası veri yok |
| UI21 | Olay sırası boşluğu | Eksik işaretlenir ve sınırlı anlık görüntüyle eşitlenir |
| UI22 | Yinelenen/sırasız olay | Tekilleştir veya yok say; doğru boşluk işareti korunur |
| UI23 | WebSocket kopması | Bayat etiketi; sınırlı yeniden bağlanma; iş tekrarı yok |
| UI24 | Bileşen kaldırma/kapanış | Abonelik bırakılır, tamponlar serbest; arka planda sızıntı yok |
| UI25 | Aşama bilinmiyor | "Bilinmiyor" gösterilir; sıfır veya geçti değil |
| UI26 | Farklı saat alanlı iz | Karşılaştırılamaz zaman damgaları çıkarılmaz |
| UI27 | İzde duyulur uç ölçümü yok | Nedenle null |
| UI28 | İz kapsamı yetkisiz | Okuma reddi; özel ayrıntı temizlenir |
| UI29 | F0 ham/işlenmiş ayrımı | Gerçek aşama ve birim etiketli; çıkarılmış dalga biçimi yok |
| UI30 | AEC referansı yok/geçersiz | Etkin iptal yerine bypass/HOLD gösterilir |
| UI31 | DTMF ham musluğu | Kontroller DTMF'yi gürültü bastırıcıdan geçirmez |
| UI32 | RNNoise desteklenmiyor | Nedenle kullanılamaz; mevcut profil korunur |
| UI33 | F1 başlangıç ve sessizlik | Gerçek örnek/saat kökeni görünür |
| UI34 | Anlamsal ipucu bayat | Süresi doldu gösterilir; yeni endpoint veya duraklatma eylemi yok |
| UI35 | Onaylanmış kesme | Gerçek F1-B commit gösterilir; kısmi sonuç beklenmez |
| UI36 | Aynı generation devamı | Generation/imleç korunur; yinelenen oynatma isteği yok |
| UI37 | Kısmi/kararlı sonuç | Geçici gösterim ve iş eylemi yok |
| UI38 | Son ASR revizyonu | Eski geçici durumun yerini alır; ham metin yetkiyle kesin |
| UI39 | Güven değeri yok | Null; sıfır veya doğruluk yüzdesi değil |
| UI40 | Belirsiz araç adayı | Netleştirme gösterilir; doğrulanmış araç iddiası yok |
| UI41 | F3 onaylanmamış öneri | Mutasyon gönderilmez |
| UI42 | F3 makbuzu UNKNOWN | Bilinmiyor ve uzlaştırma yolu gösterilir; otomatik yeniden deneme yok |
| UI43 | RAG kaynağı yok veya yetkisiz | Çekimser kal veya yetkiye göre gizle; uydurma dayanak yok |
| UI44 | Çoklu niyet kısmi başarı | Düğüm başı sonuçlar; toplu sahte başarı yok |
| UI45 | Korumalı sayısal değer | Kaynak ve model eşlemesi kesin anlamsal değeri korur |
| UI46 | Desteklenmeyen vurgu veya perde kontrolü | İstenen ile uygulanan ayrı gösterilir |
| UI47 | F4 önizlemesi | Gerçek tek planlayıcı; istemcide yinelenen normalizasyon yok |
| UI48 | Korumalı parça sınırı | Doğrulanmış atom bütün veya açık HOLD |
| UI49 | Leyla varsayılanı | Seed 9 gerçek etkin profilden gösterilir |
| UI50 | Deneysel seed'ler | Yalnız laboratuvarda isteğe bağlı; canlı varsayılan değişmez |
| UI51 | Önbellek isabeti | Kapsam ve taze generation üst verisi; özel anahtar/yük gösterilmez |
| UI52 | ODE/ECAPA/MOS ölçülmemiş | Profil isteği NFE ve ölçümden ayrı; NOT_RUN |
| UI53 | Hız sahibi F5 | Arayüz F6 WSOLA işlemini yinelemez |
| UI54 | Doğal duraklama defteri | İstenen/doğal/eklenen ayrı gösterilir |
| UI55 | AudioSocket çerçeveleme | 8k PCM16 çerçeve baytları kodek laboratuvarı baytlarından ayrı |
| UI56 | Boşaltma kapsamı | Yerel/PBX/uç durumları ayrı; duyulur durma iddiası yok |
| UI57 | Müşteri listesinde rol değişimi | Maskelenmiş/temizlenmiş kapsamlı veri; doğrudan API yetkisizi reddeder |
| UI58 | Araç ASR adayı | Kimlik kanıtı olarak kullanılmaz |
| UI59 | Atölye sağlayıcısı yok | Desteklenmiyor durumu; uydurma lift durumu yok |
| UI60 | Eşleşen kayıt yok | Doğru boş durum; hata veya demo kaydı değil |
| UI61 | Onayda çift tıklama | En çok bir yetkili etki ve aynı makbuz |
| UI62 | Değişen slot/fiyat | Eski onay geçersiz; yeni sunum istenir |
| UI63 | Commit sonrası zaman aşımı | Doğrulanmış makbuza kadar bilinmiyor; kör yeniden gönderim yok |
| UI64 | Kabulden önce iptal ile commit sonrası iptal | Farklı sonuçlar; sahte geri alma yok |
| UI65 | Fiyat kaynağı eski | Bayat işaretlenir; onaylı işlemden önce yeniden doğrulanır |
| UI66 | Yalnız stok sorgusu | Rezervasyon veya sipariş oluşturmaz |
| UI67 | Yetkisiz RAG belgesi | Başlık, sayı, skor veya parça sızmaz |
| UI68 | Kaynak belgeler arasında çelişki | Belirsizlik gösterilir; zorlanmış yanıt yok |
| UI69 | AMI originate kabul edildi | Yanıtlandı veya köprülendi diye gösterilmez |
| UI70 | ARI köprüsü oluşturuldu | Ses duyuldu diye gösterilmez |
| UI71 | Desteklenmeyen alternatif aktarım | AudioSocket tabanı; otomatik geçiş yok |
| UI72 | Uzak ön süre bilinmiyor | Bilinmiyor/HOLD; düşük gecikme iddiası yok |
| UI73 | PBX kaybı/yeniden bağlanma | Yeni akış dönemi; bayat ses tekrarı yok |
| UI74 | DTMF ve aktarım | Gerçek sağlayıcı olayları ve makbuz; kapsamlı ve tekilleştirilmiş |
| UI75 | TLS/yetenek hatası | Güvensiz geri düşme veya sahte bağlı durum yok |
| UI76 | RTCP yön ve birimi | Doğru bacak/gözlemci/saat etiketi; yoksa null |
| UI77 | GPU bellek telemetrisi yok | Bilinmiyor; 0 MB değil |
| UI78 | Yerel iş iptali | Gerçek tamamlanmaya kadar karantina/kira |
| UI79 | Düşen olaylar | Sıra boşluğu gösterilir; tam iz gibi davranılmaz |
| UI80 | Denetim görünürlüğü | M07 kalıcı denetimi en iyi çaba M04 olaylarından ayrı |
| UI81 | Tarihsel benchmark ile güncel | Kaynak/anlık görüntü/tarih, n ve koşullar etiketli |
| UI82 | Kayıt etkinleştirme isteği | Onaysız canlı değişiklik yok; değiştirilemez revizyonlar korunur |
| UI83 | G3 ekran durumu | Doğruluk kaynağı gerçek incelenmiş kanıt; değiştirilebilir anahtar değil |
| UI84 | F5-D gerçek hata kanıtı yok | Araştırma HOLD/NOT_RUN; eğitim eylemi yok |
| UI85 | Gerçek UI eylem/API eşlemesi | Her görünür eylem kontrolünün işleyicisi ve sözleşme testi var |
| UI86 | Yalnız arka uç veya ertelenmiş isteğe bağlı öğe | Belgelenmiş karar; sahipsiz zorunlu özellik yok |
| UI87 | Eski rotalar ve özellikler | Mevcut onaylı regresyon iddiaları geçer |
| UI88 | İki oturum/rol | Veri, oynatma, iz veya yapılandırma sızıntısı yok |
| UI89 | Uygulanabilirse CSRF/tekrar | Arka uç reddeder; arayüz atlatmaz veya yazmayı yeniden denemez |
| UI90 | Günlük/dışa aktarım incelemesi | Ham gizli bilgi, kişisel veri, kişisel ses veya düşük entropili hash yok |
| UI91 | Mock ile gerçek ortam | Kalıcı açık kaynak işareti; kipler arası etki yok |
| UI92 | Zorunlu arka uç kusuru | Sahip pakete dönülür; etkilenen G2/G3 kanıtı geçersiz |
| UI93 | Klavye ve odak | Tüm kontroller erişilebilir; diyaloglar odağı geri verir |
| UI94 | Yakınlaştırma/kontrast/okuyucu | %200 yakınlaştırmada ve belgelenmiş kontrast hedeflerinde erişilebilir |
| UI95 | Büyük iz veya olay patlaması | Sınırlı render, sayfalama ve bellek; ölçmeden donmama iddiası yok |
| UI96 | Çevrimdışı yükleme ve komut hatası | Yerel varlıklar; dürüst kullanılamaz durumu ve kurtarma |
| UI97 | Kanıt bildirimi | Kesin kaynak, test komutları, hash'ler, günlükler ve eksik vakalar |
| UI98 | Checkpoint/geri dönüş | Onaylı UI değişiklikleri kullanıcı düzenlemeleri veya DB verisi silinmeden geri alınır |
| UI99 | Bağımsız inceleme | Gözden geçiren yazar özetini değil gerçek kanıtı denetler |
| UI100 | Kapı durması | G3 yalnız gerçek onaylı kanıtla doğru; G4 başlatılmaz |

## 8. Kabul kapıları

| Kimlik | Kapı | Geçme koşulu |
| --- | --- | --- |
| UG00 | Giriş | Gerçek G2 kabulü + kullanıcı izni + soy |
| UG01 | Kapsam | Tüm M00 kimlikleri karara bağlanmış; sahipsiz zorunlu özellik yok |
| UG02 | Uyumluluk | Eski rotalar ve herkese açık sözleşmeler korunmuş |
| UG03 | Kabuk | Dört alan; duyarlı ve klavyeyle gezinme |
| UG04 | API bağlama | Her eylem gerçek kayıtlı API'ye veya belgelenmiş yerel davranışa bağlı |
| UG05 | Kapsam | Sunucu yetkilendirmesi; rol/özne/oturum yalıtımı |
| UG06 | Telemetri | Köken, birim, null, bayat, boşluk, saat doğru |
| UG07 | Ses F0/F1 | Doğrulanmış giriş ve kesme görünümleri |
| UG08 | Ses F2/F3 | Geçici ASR; gerçek iş makbuzları |
| UG09 | Ses F4/F5 | Tek plan; seed, önbellek ve yetenek sahipliği |
| UG10 | Ses F6 | Medya/kontrol/boşaltma kapsamı ve kodek yalıtımı |
| UG11 | Atölye | Gerçek CRM/randevu/atölye/satış bağlamaları |
| UG12 | Telefoni | Güvenli çağrı/medya, yetenek ve operatör kontrolleri |
| UG13 | Kalite | GPU, olaylar, benchmark, kayıt ve araştırma doğruluğu |
| UG14 | Güvenlik | Canlı yan etki, laboratuvar karışması veya sahte veri yok |
| UG15 | Erişilebilirlik | Klavye, odak, yakınlaştırma, kontrast, yardımcı etiketler |
| UG16 | Dayanıklılık | Çevrimdışı, bayat, yeniden bağlanma, sınırlı akışlar ve temizlik |
| UG17 | Testler | Uygulanabilir tüm UI01–UI100 ve mevcut regresyonlar kanıtlı |
| UG18 | Checkpoint | Geri alınabilir değişiklikler ve kanıt bütünlüğü |
| UG19 | İnceleme | Bağımsız doğrulanmış G3 kararı; G4'ten önce dur |

## 9. Kanıt

`evidence/G3/<run_id>/`: `manifest.json`, `test-log.txt`, `decision.json`, `FEATURE_UI_MAP.json` (M00 kimliği → rota/eylem/API/yetki/test kimliği veya "yalnız arka uç" kararı), `ROUTE_COMPATIBILITY.md`, `ACCESSIBILITY_REPORT.md`, `SECURITY_REVIEW.md`, ekran görüntüleri (yalnız fikstür verisiyle), `ROLLBACK.md`.

## 10. Geri dönüş

Arayüz değişiklikleri ayrı commit'lerdedir; `git revert` mevcut paneli geri getirir. Arka uç, DB veya yapılandırma değişmediği için veri geri dönüşü gerekmez.

## 11. Devir

- **G4:** kokpitin benchmark/A-B ve kapı ekranları G4 kanıtını **okur**; G4'ü başlatmaz.
- **Arka uç boşluğu:** zorunlu bir özellik için arka uç yoksa ilgili pakete dönülür; etkilenen G2/G3 kanıtı geçersiz olur.

## 12. Başlatma komutu

```
G3 aşamasını uygula: docs/execution/stages/G3-arayuz.md.
Kuralları CLAUDE.md'den oku; G2 kabulünü ve soyu doğrula; M00 özellik envanterini ve mevcut frontend rotalarını çıkar.
Mevcut paneli koruyarak dört alanlı kokpiti gerçek API/yetenek/yetki bağlamalarıyla kur; desteklenmeyen kontrolü nedeniyle devre dışı bırak.
UI01–UI100'ü çalıştır, UG00…UG19'u değerlendir, asama/G3 dalında PR aç ve dur (G4'ü başlatma).
```



---

## 4. Tam görev, test ve kapı kayıtları

Görev satırları registry başlıklarını birebir korur; ilgili paketin ayrıntılı uygulama metni, dosya sahipliği, fixture, kabul ve rollback yönergeleri için paket başındaki kaynak bağlantısı geçerlidir. Testin beklenen sonucu ölçüm değil, sınanacak koşuldur.


---

<a id="paket-m00"></a>
### M00 — Taban durum ve özellik envanteri

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W0/M00-baseline-envanter.md)

| Alan | Değer |
| --- | --- |
| Dalga | W0 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | — |
| Sonraki | H01, M01, M08, CORE_GATE |
| Ortam | CPU (GPU yalnızca `nvidia-smi` okuması için, isteğe bağlı) |
| Bayrak | — (kod değişikliği yok) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 16 / 0 / 11 |

#### Görevler (16)

| Görev ID | Görev |
| --- | --- |
| M00.01 | Ön kontrol |
| M00.02 | Bütünlük ve kapsam |
| M00.03 | Mimari ve bağımlılıklar |
| M00.04 | API kaydı |
| M00.05 | Arayüz kaydı |
| M00.06 | CRM ve veritabanı |
| M00.07 | Yapılandırma ve model üst verisi |
| M00.08 | F0–F2 giriş yolu |
| M00.09 | F3 diyalog ve iş yolu |
| M00.10 | F4–F6 çıkış yolu |
| M00.11 | Deneyler ve çevrimdışı yetenekler |
| M00.12 | Mevcut test envanteri |
| M00.13 | Taban doğrulama |
| M00.14 | Özellik koruma kaydı |
| M00.15 | Risk ve devir |
| M00.16 | Son doğrulama |

#### Test tanımları (0)

Ayrı test satırı yoktur.
#### Kabul kapıları (11)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M00-G00 | Bütünlük | Başlangıç ve bitiş karşılaştırması mevcut kod, yapılandırma, kilit dosyaları ve model başvurularının değişmediğini gösterir; yalnızca izinli rapor/kanıt dosyaları eklenmiş; yıkıcı Git işlemi yok. İzinsiz değişiklik FAIL; açıklanamayan eşzamanlı değişiklik HOLD. |
| M00-G01 | Taban | Gerçek depo kökü, SHA, dal/ayrık durum, kirli ağaç, ortam ve kapsam kayıtlı; ağaç kirliyse "temiz HEAD" iddiası yok. |
| M00-G02 | Kapsam | Kapsamdaki tüm yollar sınıflandırılmış, ilgili giriş noktaları incelenmiş, dışlamalar gerekçeli; kritik birinci taraf alan sessizce atlanmamış. |
| M00-G03 | API/Arayüz | Rotalar, WS mesajları ve kontroller gerçek kayıt/işleyici kanıtıyla kataloglanmış; her rota/eylem eşlenmiş veya gerekçeyle dışlanmış; kritik çözülemeyen eşleme HOLD. |
| M00-G04 | Veri/iş akışı | Statik şema, göçler ve kritik iş akışları izlenebilir; yazma ve onay sınırları kayıtlı; canlı veritabanına erişim yok. |
| M00-G05 | F0–F6 | Gerçek giriş/çıkış yolları, biçimler, durum sahipliği, geri besleme ve iptal sınırları belgelenmiş; "yok" ile "belirlenemedi" ayrı. |
| M00-G06 | Yapılandırma/model/deney | Genel anahtarlar, varsayılanlar, bayraklar, model/checkpoint/seed başvuruları ve deneyler sınıflandırılmış; alınamayan özet veya yetenek açıkça raporlanmış, uydurma değer yok. |
| M00-G07 | Test/metrik | Kapsamdaki test keşfi tam; güvenli çalıştırma planı ve sonuçları veya açık engel; başarısız/atlanan her test kayıtlı; tarihsel ve güncel sonuçlar ayrı kaynaklı. Kapsamı dışında sahte veya statik kanıttan PASS yok. |
| M00-G08 | Koruma kaydı | Kimlikler benzersiz; başvuru bütünlüğü sağlam; kapsamdaki her özellik kaynağa ve hedef sahibe eşlenmiş (veya gerekçeli istisna); her özelliğin koruma iddiası ve regresyon yükümlülüğü var. |
| M00-G09 | Devir | M01 için kritik tüm sınır girdileri eşlenmiş; bilinmeyen arayüzler açık; riskler ve göç değişmezleri belgelenmiş; otomatik uygulama yok. |
| M00-G10 | Kanıt ve gizlilik | Kanıt dizini ve rapor özetleri tutarlı; her PASS iddiasının kanıtı var; gizli anahtar, kişisel veri, gerçek SIP, gerçek müşteri yazması veya güvensiz çalışma yok. |



---

<a id="paket-h01"></a>
### H01 — Güvenli zemin: canlı hata ve güvenlik düzeltmeleri

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W0/H01-guvenli-zemin.md)

| Alan | Değer |
| --- | --- |
| Dalga | W0 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M00 |
| Sonraki | M01, CORE_GATE |
| Ortam | CPU (HF11–HF13 için GPU'lu makinede bir duman testi önerilir) |
| Bayrak | Yok — bu paketteki düzeltmeler **bayraktan bağımsızdır** (eski yolda da geçerlidir) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 16 / 18 / 6 |

#### Görevler (16)

| Görev ID | Görev |
| --- | --- |
| H01.01 | Hermetik test minimumu |
| H01.02 | Karakterizasyon notu |
| H01.03 | Arayan kimlik doğrulaması |
| H01.04 | Çoklu araç idempotency |
| H01.05 | Bölüm iptalinin kaldırılması |
| H01.06 | VAD oturum yalıtımı |
| H01.07 | Bloklamayan kalibrasyon |
| H01.08 | Tek karakter yedek tablosu |
| H01.09 | Sıra sayısı |
| H01.10 | Seed düşürmelerinin kaldırılması |
| H01.11 | İptal filtresi |
| H01.12 | Ağ yazma zaman aşımı |
| H01.13 | Ölçülmemiş iddiaların temizlenmesi |
| H01.14 | Karşılamada yapay zekâ bildirimi |
| H01.15 | Arayüzde uydurma yanıtın kaldırılması |
| H01.16 | Kapanış |

#### Test tanımları (18)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| HF01 | Torch/CUDA/Ollama olmayan ortamda test toplama | Toplama hatası 0 |
| HF02 | `pytest -m "not llm and not gpu and not pbx"` | Tamamı geçer; canlı servis çağrısı 0 |
| HF03 | Doğrulanmamış veya yanlış ikinci bilgi veren arayan garanti/bakım geçmişi sorar | Özel içerik söylenmez; ipucu yok; kayıtlı değer okunmaz; aktarım/şube önerisi |
| HF04 | Yeni arayan için arama başında profil oluşturulmaz | Profil tablosunda yeni satır yok |
| HF05 | İki araçlı randevu, iki ayrı onay; aynı onayın tekrarı | İki randevu oluşur; tekrar ikinci kayıt üretmez |
| HF06 | "Benim aracım" [450 ms] "2021 model Passat" | İki bölümün sözcükleri de F3'e ulaşır |
| HF07 | İki eşzamanlı oturum; birinde yeni görüşme başlar | Diğer oturumun VAD durumu değişmez |
| HF08 | Kalibrasyon sırasında söylenen cümle | STT çıktısında görünür |
| HF09 | "−5 °C", "Mégane", "Coupé", "Town & Country" | Seslendirilebilir metin; yanıt düşmez; atılan karakter olay olarak kayıtlı |
| HF10 | "1. seçenek 25 Kasım 10:00." | "Birinci seçenek yirmi beş Kasım …" tek parça; "Bir." parçası yok (saat okuması H01'de mevcut biçimde kalır; doğal saat ADR-F4-02 ile F4-A'da) |
| HF11 | Profil seed'i 9 dışı (deney profili) veya `None` | Seed sessizce 9'a dönmez; değişim olay olarak kaydedilir |
| HF12 | Söz kesmeden sonra kuyruktaki eski generation öğeleri | Yığına alınmaz; sentez çağrısı yapılmaz |
| HF13 | Okumayı durduran sahte AudioSocket/WebSocket istemcisi | Zaman aşımında kontrollü kapanış; süresiz bekleme yok |
| HF14 | Kaynakta doğrulanmamış performans iddiası taraması | `batched_ode.py` ve arayüzde etiketsiz ölçüm iddiası yok |
| HF15 | Ses laboratuvarı ve kokpit ölçümsüz açılış | Sabit sayı yerine `—`; model adı FreyaTTS; süre gerçek örnekleme hızından |
| HF16 | Gelen, giden ve web karşılaması | ADR-X-03 bildirim metnini içerir; önbellekten çalınır; önbellek kaydı seed 9 |
| HF17 | Arka uç LLM hatası sırasında metin turu | Arayüz yanıt üretmez; hata mesajı gösterir |
| HF18 | Doğru telefon + doğum yılı; kayıtta doğum yılı yok → plaka son hanesi; 3 yanlış deneme | Doğru bilgiyle özel kayıt okunur; doğum yılı yoksa plaka sorulur; 3. yanlıştan sonra o görüşmede özel kayıt kapanır ve operatör önerilir; değerler LLM bağlamında ve günlükte yok |

#### Kabul kapıları (6)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| H01-G00 | Kapsam | Yalnızca §4'teki dosyalar değişti; yeni mimari dizini yok; değişiklik listesi kanıtta |
| H01-G01 | Hermetiklik | HF01, HF02 PASS (torch/CUDA/Ollama olmayan ortamda kanıtla) |
| H01-G02 | Güvenlik | HF03, HF04, HF05, HF18 PASS; doğrulanmamış arayana özel kayıt içeriği hiçbir yoldan söylenmiyor |
| H01-G03 | Canlı hat | HF06–HF13 PASS (DEFERRED olanlar gerekçeli) |
| H01-G04 | Ölçüm dürüstlüğü ve şeffaflık | HF14, HF15, HF16, HF17 PASS |
| H01-G05 | Regresyon | M00 `REGRESSION_MATRIX.csv` kapsamındaki mevcut testler geçiyor; yeni başarısızlık 0 |



---

<a id="paket-m01"></a>
### M01 — Çekirdek veri sözleşmeleri

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M01-cekirdek-sozlesmeler.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M00, H01 |
| Sonraki | M02, M03, M04, M05, M07, M08, CORE_GATE, F0-A |
| Ortam | CPU |
| Bayrak | Yok — yeni türler yalnızca yeni testlerde ve dar, pasif dönüşüm noktalarında kullanılır; canlı yol değişmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 16 / 36 / 13 |

#### Görevler (16)

| Görev ID | Görev |
| --- | --- |
| M01.01 | M00 ön kontrolü |
| M01.02 | Mevcut tür ve sınır denetimi |
| M01.03 | Değişiklik kapsamı ve uyum tasarımı |
| M01.04 | Ortak temel |
| M01.05 | Ses biçimi ve ikili sınır |
| M01.06 | Konuşma sözleşmeleri |
| M01.07 | Tanıma sözleşmeleri |
| M01.08 | Diyalog ve işlem sözleşmeleri |
| M01.09 | Dilbilim sözleşmeleri |
| M01.10 | Sentez sözleşmeleri |
| M01.11 | Oynatma ve aktarım sözleşmeleri |
| M01.12 | Eski adaptörler ve genel uyum |
| M01.13 | Serileştirme ve belgeler |
| M01.14 | Birim ve sözleşme testleri |
| M01.15 | Regresyon ve kaynak bütünlüğü |
| M01.16 | Kabul ve M02 devri |

#### Test tanımları (36)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| CT01 | Çekirdeğin yalıtılmış ortamda içe aktarılması | Model/GPU/ağ/DB/iş parçacığı başlatılmaz |
| CT02 | Sürüm 2.0 ayrıştırma ve gidiş-dönüş | İç sürüm tutarlı; bozuk veya desteklenmeyen sürüm reddedilir |
| CT03 | Kimlikler ve katı tam sayılar | Boş kimlik, negatif sıra, int yerine bool, sayısal dizgi (katı alanlarda) reddedilir |
| CT04 | İsteğe bağlı metrik | `null` sıfırdan ayrı; NaN/Inf reddedilir; bilinmiyor nedeni korunur |
| CT05 | Zaman damgası ve saat alanı | UTC saat dilimi doğrulanır; monoton alan zorunlu; alanlar arası süre hesaplanmaz |
| CT06 | PCM 8 kHz 20 ms | 160 örnek, 320 bayt, kesin biçim |
| CT07 | PCM 16 kHz 20 ms | 320 örnek, 640 bayt |
| CT08 | VAD 32 ms | 16 kHz'te 512 örnek; her girişin 20 ms olduğu varsayılmaz |
| CT09 | Float32 48 kHz | Değişken parça, örnek başına 4 bayt; sonlu değerler |
| CT10 | Bozuk yük | Yanlış bayt sayısı, tek uzunluklu PCM, hatalı kanal/kodlama, geçersiz son dolgu reddedilir |
| CT11 | Tampon sahipliği | Dönüşümden sonra kaynağı değiştirmek sonucu etkilemez; `repr` yük göstermez |
| CT12 | Söz aralığı ve boşluk | Yarı açık aralık, sıra ve açık süreksizlik; geçersiz sınırlar reddedilir |
| CT13 | Konuşma/söz kesme hedefi | Açık başvurular karşılaştırılırken yanlış oturum/generation reddedilir; çalışma zamanı iptal iddiası yok |
| CT14 | ASR kısmi/kararlı | Durum ve ham metin korunur; yazma işlemine uygun değil |
| CT15 | ASR final, konuşma yok, hata | Final otomatik onaylı değil; boş "konuşma yok" başarılı transkript değil; null güven korunur |
| CT16 | Güven anlamı | Log-olasılık olasılığa dönüştürülmez; kalibre olasılık sınırları ve kökeni |
| CT17 | Unicode varlık aralıkları | Türkçe karakterler, kaynak temsil ve sınırlar; kanonik metin ham metnin üzerine yazmaz |
| CT18 | Aday durumu | Katalogda doğrulanmış ≠ kullanıcı onaylı; bilinmiyor onaylı değil |
| CT19 | İşlem makbuzu durumları | UNKNOWN/FAILED/PENDING/BLOCKED asla gerçek başarı değil; mock gerçek değil; uydurma işlem kimliği yok |
| CT20 | Onay başvurusu | Durum revizyonu/yük uyuşmazlığı tespit edilir; gerçek yetki kanıtı yok |
| CT21 | Değiştirilemez plan | Dış ve iç değişim engellenir; girdi listesini değiştirmek planı etkilemez |
| CT22 | Parça planı yapısı | Yinelenen sıra/kimlik, negatif duraklama, sonlu olmayan hız reddedilir; korumalı aralıklar korunur |
| CT23 | Eski planda eksik köken | Normalizasyon sayısı, yetenek veya seed uydurulmaz; açık dönüşüm sonucu |
| CT24 | Seed korunumu | 9/42/77/123 açık seed'leri sentetik eşlemede değişmez; yedek ikame yok |
| CT25 | Plan/parça kimliği | Uyuşmayan oturum/tur/generation/plan revizyonu tespit edilir; yeniden normalizasyon yok |
| CT26 | Gerçek süre | Örnekten türetilen milisaniye; uyuşmazlık tespit edilir; bilinmiyor sıfır değil |
| CT27 | Render çerçeve profili | Çerçeve uzunluğu, son geçerli örnekler, web/AudioSocket profili kontrol edilir |
| CT28 | Oynatma gözlem kapsamları | Sunucuda boşaltma/tükenme uçta onay değil; bilinmeyen kapsam korunur |
| CT29 | JSON üst veri gidiş-dönüşü | Enum'lar, Unicode, null ve değiştirilemez koleksiyonlar; üst veride yük yok |
| CT30 | Güvenli izdüşüm | Sentetik kişisel veri işareti, ham metin, baytlar, gizli bilgi benzeri dizgi telemetri/hata/`repr`'den dışlanır |
| CT31 | Eski dönüş/API biçimi | Temsili gerçek M00 çıktıları alan/tür/durum/tel değişikliği olmadan gidiş-dönüş yapar |
| CT32 | Eski hata davranışı | Test edilen adaptörlerde mevcut istisna/HTTP durumu korunur |
| CT33 | Yalıtım | İki sentetik oturum ve generation başvurusu bağımsız; küresel değiştirilebilir varsayılan yok |
| CT34 | Şema sapması | Uygulama, belge ve şema fikstürü uyumlu; bilinmeyen alanlar belgeli politikaya uyar |
| CT35 | Özellik korunumu | Eşlenen M00 özellik kimlikleri ve regresyon yükümlülükleri korunur; güvenli mevcut test sonuçları dürüstçe karşılaştırılır |
| CT36 | Kapsam bütünlüğü | Beklenmeyen kaynak/DB/yapılandırma/ağırlık/bağımlılık/arayüz değişikliği yok; model başlatılmaz |

#### Kabul kapıları (13)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M01-G00 | Ön kontrol | M00 genel PASS, `m01_ready: true`, doğrulanmış taban kanıtı, açıklanamayan kaynak sapması yok |
| M01-G01 | Kapsam/bütünlük | Yalnızca izinli eklemeler; özgün kaynak ve kullanıcı değişiklikleri korunmuş; DB/ağırlık/arayüz/bağımlılık değişikliği yok |
| M01-G02 | Sözleşme sahipliği | Mevcut türler denetlenmiş; sınır başına tek kanonik tanım veya gerekçeli adaptör; döngüsel içe aktarma ve yapay zekâ yan etkisi yok |
| M01-G03 | Sürüm/kimlik/zaman | Katı kapsamlı kimlikler, açık iç sürüm, saat ve birimler, yokluk yönetimi; CT02–CT05 PASS |
| M01-G04 | Ses | Geçerli biçim/yük/sahiplik, kesin örnek/bayt anlamı, son çerçeve politikası; CT06–CT12 PASS |
| M01-G05 | Konuşma/ASR | Doğru olay/söz anlamı, ham metin korunumu, kısmi/final ve güven ayrımı; CT13–CT18 PASS |
| M01-G06 | Diyalog/güvenlik anlamı | Makbuz durumları ve mock/gerçek ayrımı, onay başvuruları, sözleşmeden yetki çıkarılmaması; CT19–CT20 PASS |
| M01-G07 | Sentez | Derin değiştirilemez plan, korumalı aralıklar, seed korunumu, parça kimliği/süresi; CT21–CT26 PASS |
| M01-G08 | Oynatma | Çerçeve profili, kapsama uygun makbuzlar, protokol değişikliği yok; CT27–CT28 PASS |
| M01-G09 | Serileştirme/gizlilik | Güvenilir iç üst veri ile güvenli telemetri izdüşümü ayrı; CT29–CT30 ve CT34 PASS |
| M01-G10 | Uyum | Zorunlu M00 sınır eşlemeleri tam; eski biçim/hatalar ve özellik kimlikleri korunmuş; CT31–CT33 ve CT35 PASS; yeni regresyon yok |
| M01-G11 | Test kanıtı | Tüm zorunlu testler gerçek günlükle çalıştırılmış; CT01 ve CT36 PASS; atlanan zorunlu test HOLD |
| M01-G12 | Devir | Katalog, şemalar, eşleme tablosu, rapor, kanıt, geri dönüş ve M02 devri tam; açık konuların sahibi var ve M02'yi engellemiyor |



---

<a id="paket-m02"></a>
### M02 — Oturum ve iptal çalışma zamanı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M02-oturum-iptal.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M01 |
| Sonraki | M04, M06, M07, M08, CORE_GATE, F0-A, F1-A, F6-A |
| Ortam | CPU |
| Bayrak | Yok — yeni çalışma zamanı eklemeli; eski yol varsayılan kalır, canlı bağlantı yalnızca incelenmiş dar noktalarda |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 18 / 48 / 14 |

#### Görevler (18)

| Görev ID | Görev |
| --- | --- |
| M02.01 | Ön kontrol ve kanıt doğrulama |
| M02.02 | Çalışma zamanı sahiplik envanteri |
| M02.03 | Eşzamanlılık ve uyum tasarımı |
| M02.04 | Oturum bağlamı ve kaydı |
| M02.05 | Oturum yaşam döngüsü |
| M02.06 | Tur tahsisi ve çiti |
| M02.07 | Generation tahsisi ve çiti |
| M02.08 | Hiyerarşik iptal |
| M02.09 | Atomik sonuç kabulü |
| M02.10 | Görev kaydı ve iş köprüsü |
| M02.11 | Tampon ve kira sahipliği |
| M02.12 | Duraklat/devam/kes ilkelleri |
| M02.13 | Son tarihler ve olay noktaları |
| M02.14 | İdempotent kapanış ve ertelenmiş temizlik |
| M02.15 | Eski kod adaptörleri |
| M02.16 | Belirlenimci yarış ve hata testleri |
| M02.17 | Özellik regresyonu ve bütünlük |
| M02.18 | Kabul ve aşağı akış devri |

#### Test tanımları (48)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| RT01 | Güvenli içe aktarma | Model/DB/ağ/görev başlatılmaz |
| RT02 | Oturum oluşturma | Tek sahip, benzersiz iç kimlik |
| RT03 | Yinelenen oluşturma | Açık ret veya belgeli idempotency; üzerine yazma yok |
| RT04 | İki oturum | Aynı yerel sayaçlar; tamponlar/görevler/jetonlar bağımsız |
| RT05 | Yeniden kullanılan dış kimlik | Yeni enkarnasyon; eski geri çağrı reddedilir |
| RT06 | Normal yaşam döngüsü | NEW→OPENING→ACTIVE→CLOSING→CLOSED geçerli geçişleri |
| RT07 | Geçersiz geçiş | Yeniden açılamaz; açılış/kapanışta kabul yok |
| RT08 | Kısmi hazırlık hatası | Alınan kaynaklar bir kez kapatılır |
| RT09 | Tur tekdüzeliği | Eşzamanlılıkta sayaç sıfırlanmaz/yeniden kullanılmaz |
| RT10 | Kısmi/aday giriş | İstenmeyen tur tahsisi yok |
| RT11 | Yeni tur eskiyi geçersiz kılar | Eski yanıt çitlenir, güncel tur kabul edilir |
| RT12 | Generation tahsisi | Aynı turda çok generation; oturum sayacı tekdüze |
| RT13 | Yanlış kapsam | Oturum/tur dışı generation başvurusu reddedilir |
| RT14 | Plan revizyonu | Uyuşmayan parça/revizyon reddedilir |
| RT15 | Kök iptal | Alt kapsamlar bilgilendirilir; ilgisiz oturum etkilenmez |
| RT16 | Tur iptali | Yalnızca o turun altı iptal edilir |
| RT17 | Generation iptali | İlgisiz giriş/tur iptal edilmez |
| RT18 | Yinelenen iptal | İlk etkili neden/zaman korunur |
| RT19 | Alt kayıt ile üst iptal yarışı | Alt kapsam iptalden kaçamaz |
| RT20 | Eklemeden önce iptal | Bayat öğe kabul edilmez |
| RT21 | Eklemeden sonra iptal | Eşleşen öğe silinir, diğer oturum etkilenmez |
| RT22 | Kapasite beklerken iptal | Rezervasyon bırakılır, geç uyanma reddedilir |
| RT23 | Çekişten sonra gönderimden önce iptal | Sahte aktarım sıfır bayat gönderim alır |
| RT24 | Gönderimden sonra iptal | Uçuşta raporlanır; sahte "duyulur boşaltma" yok |
| RT25 | İşbirliği yapmayan yerel sonuç | Reddedilir; kira iş bitene kadar korunur |
| RT26 | Yürütücü iş parçacığı geri çağrısı | Sahibe aktarılır; iş parçacıkları arası güvensiz değişim yok |
| RT27 | Yinelenen/sırasız öğe | Açık ret/politika; çift oynatma yok |
| RT28 | Sınırlı kuyruk | Öğe ve bayt/süre sınırları uygulanır |
| RT29 | Tampon sahipliği | Yazılabilir takma ad veya erken bırakma yok |
| RT30 | Dolu medya kuyruğunda kontrol | İptal/kapanış aç kalmaz |
| RT31 | Yumuşak duraklatma | Yeni gönderim yok; generation iptal edilmez |
| RT32 | Aynı duraklatmaya devam | Yalnızca gönderilmemiş veri sürer, geri sarma yok |
| RT33 | Bayat devam/zaman aşımı | Yeni duraklatmayı veya generation'ı etkilemez |
| RT34 | Kesmeyi kesinleştirme | Bir kez iptal, boşaltma, boşaltma niyeti; geri dönüş yok |
| RT35 | Duraklatma taşması | Açık sınırlı davranış, sınırsız büyüme yok |
| RT36 | Son tarih ve sahte saat | Süresi geçen iş reddedilir; duvar saatine bağımlılık yok |
| RT37 | Olay alıcısı hatası | Çalışma zamanı durumu sağlam; yalnız güvenli kanıt |
| RT38 | Eşzamanlı kapanış | Aynı kapanış sonucu, tek temizlik |
| RT39 | Temizlik sırasında çağıranın iptali | Koordinatör izlenmeye devam eder, sızıntı yok |
| RT40 | Kapanış geri çağrısı hatası | Kalan kaynaklar işlenir, güvenli hata raporlanır |
| RT41 | İşbirliği yapmayan kapanış zaman aşımı | Mantıksal kapalı ile bekleyen geri alım ayrı |
| RT42 | Karantina doygunluğu | Açık ret/düşürme; canlı sahiplik silinmez |
| RT43 | Ertelenmiş gerçek tamamlanma | Tam bir kez geri alım, istisna gözlenir |
| RT44 | Paylaşılan model kirası | A'nın kapanması modeli boşaltmaz, B'yi etkilemez |
| RT45 | İşlem sonucu bilinmiyor/commit | Otomatik yeniden oynatma/geri alma/başarı iddiası yok |
| RT46 | Eski web/telefon sözleşmeleri | Özgün imzalar, bayraklar, PCM/DTMF şeması değişmez |
| RT47 | Özellik regresyonu/bütünlük | İlgili M00 yükümlülükleri ve kapsam karşılaştırması |
| RT48 | Sentetik yaşam döngüsü tekrarı | İki oturumla tekrar eden oluştur/tur/sentez/iptal/kapat (öneri 100 döngü); mantıksal sızıntı yok, bekleyen yerel iş izleniyor |

#### Kabul kapıları (14)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M02-G00 | Ön kontrol | Kabul edilmiş M00/M01 ve uzlaştırılmış kaynak anlık görüntüsü doğrulandı |
| M02-G01 | Kapsam | Açık sahiplik/kapsam; izinsiz değişiklik veya ikinci canlı otorite yok |
| M02-G02 | Yalıtım | Oturum enkarnasyonu ve iki oturum yalıtımı doğrulandı |
| M02-G03 | Yaşam döngüsü | Geçişler ve bir kez kapanış doğrulandı |
| M02-G04 | Kimlikler | Tur/generation tekdüzeliği ve kapsamlı başvuru bütünlüğü doğrulandı |
| M02-G05 | İptal | Hiyerarşik iptal, geç kayıt, istek/tamamlanma ayrımı doğrulandı |
| M02-G06 | Kabul çiti | Atomik sonuç kabulü ve iptal/kuyruk/gönderim yarış testleri geçti; uçuş sınırlamaları açık |
| M02-G07 | Duraklatma | Duraklat/devam/kesinleştir idempotency ve sınırlı tutma doğrulandı |
| M02-G08 | Kaynaklar | Görev/tampon sınırları, son tarih, sahiplik, bırakma ve karantina test edildi |
| M02-G09 | Saat/olay | Güvenli saat/olay noktası, üst veri maskeleme ve içe aktarma davranışı doğrulandı |
| M02-G10 | Uyum | Eski web/telefon/API/DTMF ve iş davranışı korunmuş; izinsiz varsayılan etkinleştirme yok |
| M02-G11 | Test kanıtı | RT01–RT48 incelenebilir kanıtla çalıştırıldı; hata/atlamalar açık |
| M02-G12 | Bütünlük | Bütünlük, M00 özellik kimlikleri, geri dönüş ve kanıt doğrulandı |
| M02-G13 | Devir | Aşağı akış devri tam; çözülmemiş engelleyici M02 arayüzü yok |



---

<a id="paket-m03"></a>
### M03 — Yapılandırma, model ve ses profili kaydı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M03-yapilandirma-model-kaydi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M01 |
| Sonraki | M05, M06, CORE_GATE, F5-B |
| Ortam | CPU |
| Bayrak | Yok — kayıt pasiftir; mevcut ayarlar etkin kaynak olarak kalır, yeni deney bayrakları varsayılan KAPALI |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 18 / 48 / 14 |

#### Görevler (18)

| Görev ID | Görev |
| --- | --- |
| M03.01 | Ön kontrol |
| M03.02 | Eski yapılandırma envanteri |
| M03.03 | Sahiplik ve geçiş tasarımı |
| M03.04 | Tipli ayar kataloğu |
| M03.05 | Kaynak çözümleyici |
| M03.06 | Doğrulama ve kısıtlar |
| M03.07 | Güvenli izdüşüm |
| M03.08 | Bayrak kaydı |
| M03.09 | Anlık görüntü ve revizyon |
| M03.10 | Model üst veri kaydı |
| M03.11 | Yapıt bütünlüğü |
| M03.12 | Yetenek kaydı |
| M03.13 | Ses profilleri |
| M03.14 | Çevrimdışı hazırlık |
| M03.15 | Eski kod bütünleşmesi |
| M03.16 | Sözleşme ve uyum testleri |
| M03.17 | Regresyon ve bütünlük |
| M03.18 | Kabul ve devir |

#### Test tanımları (48)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| CR01 | Kabul edilmiş önkoşul fikstürü, geçersiz/eksik kanıt | Geçerli üst veri kabul; geçersiz önkoşul HOLD, kaynak değişmez |
| CR02 | Kanonik anahtar ve takma ad benzersizliği | Yinelenen ve belirsiz eşlemeler reddedilir |
| CR03 | Mevcut varsayılanlar ve genel ortam adları | Gözlenen varsayılan ve adlar eşdeğer fikstürde korunur |
| CR04 | Kaynaklar arası öncelik | Gerçek eski öncelik korunur; yeni çözümleyici belirlenimci |
| CR05 | Yok / boş / false / sıfır / null | Doğruluk değerine dayalı geri düşme veya örtük varsayılan yok |
| CR06 | Boolean/tür/enum ayrıştırma | Yeni yolda katı doğrulama; eski kabul edilen ayrıştırma uyumlu |
| CR07 | Geçersiz sayı, NaN/Inf, birim sınırları | Yapılı ret; yanıltıcı zorlama yok |
| CR08 | Bilinmeyen anahtar / bozuk veya yinelenen anahtarlı profil | Katı yeni profil reddedilir; ilgisiz ortam güvenle yok sayılır |
| CR09 | Çakışan eski takma adlar | Gözlenen öncelik veya açık çakışma; sessiz yeni kazanan yok |
| CR10 | Ses biçimi ve çerçeve aritmetiği | Geçerli PCM boyutları; VAD/aktarım ayrımı; geçersiz birleşim reddedilir |
| CR11 | VAD/ASR/TTS alanlar arası ayarlar | Etkin kipe özgü kurallar; kapalı eski yol bozulmaz |
| CR12 | Cihaz/dtype/zaman aşımı/kuyruk | Birimler açık; desteklenmiyor/bilinmiyor ayrı |
| CR13 | Tanılamaya, `repr`'e ve hataya gizli bilgi sızdırma denemesi | Gizli bayt, düşük entropili gizli hash veya ham ortam dökümü yok |
| CR14 | Gizli bilgi benzeri içerikli bilinmeyen iç içe alan | İzin listeli izdüşüm onu dışlar veya güvenle reddeder |
| CR15 | Gizli bilgi döndürme ve revizyon | Opak revizyon/yeniden yükleme sinyali; gizli bilgiden türetilmiş hash yok |
| CR16 | Mevcut bayraklar ve kipler | Gözlenen varsayılanlar ve enum anlamı aynen korunur |
| CR17 | Yeni deney bayrağı | Varsayılan kapalı; laboratuvar kapsamı yalıtılmış |
| CR18 | Önkoşulu eksik veya desteklenmeyen yetenekli bayrak | İstenen/etkin durum ve neden doğru |
| CR19 | Bayrak bağımlılık döngüsü / yineleme | Yayından önce doğrulama başarısız |
| CR20 | Gölge/korumalı kip ve yetki sınırı | Üst veri yazma yetkisi vermez, sağlayıcı çağırmaz |
| CR21 | Derin değiştirilemez anlık görüntü | İç içe değişim yayımlanmış durumu etkilemez |
| CR22 | Belirlenimci revizyon | Eşdeğer sıra/zaman damgası/yol üst verisi aynı anlamsal hash'i verir |
| CR23 | Değişen etkin ayarlar | İlgili revizyon değişir; model/ses/şema revizyonları ayrı kalır |
| CR24 | Eşzamanlı yayın ve bayat yazıcı | Ya hep ya hiç; bayat karşılaştır-değiştir reddedilir |
| CR25 | Geçersiz aday ve geri dönüş | Önceki bilinen iyi etkin kalır; etkinleşme iması yok |
| CR26 | Oturum/generation'a sabitlenmiş görüntü fikstürü | Eski kapsam değişmez; yeni uygun kapsam onaylı revizyonu görür |
| CR27 | Kayıt araması ve bilinmeyen model | Açık bilinmiyor; yükleyici veya alternatif model seçilmez |
| CR28 | Yinelenen model/revizyon kimlikleri | Çakışma reddedilir; tanımlayıcı sessizce değiştirilmez |
| CR29 | İstenen/etkin model/cihaz/dtype | Kapsamlı gerçek kanıta kadar bilinmiyor; üst veri yüklü durum değildir |
| CR30 | Akışlı yapıt digest eşleşmesi | Küçük fikstür hash'i güvenilir beklenen digest'le eşleşir |
| CR31 | Beklenen digest yok | Yalnızca gözlendi; orijinallik veya onay iddiası yok |
| CR32 | Hash uyuşmazlığı, beklenen yeniden yazılmaz | Uyuşmazlık raporlanır, aday etkinleştirme reddedilir |
| CR33 | Eksik/okunamaz yapıt | Güvenli tipli durum; indirme yok |
| CR34 | Çok dosyalı yapıt bildirimi | Belirlenimci sıra; eksik zorunlu dosya hazırlığı engeller |
| CR35 | Yol geçişi/sembolik bağ veya yetkisiz kök | Reddedilir veya açık HOLD; izinli kapsam dışında okuma yok |
| CR36 | Doğrulama sırasında değişen dosya | Geçersiz gözlem atılır; sınırlı yeniden deneme/HOLD |
| CR37 | Yetenek bilinmiyor / beyan / doğrulanmış | Uygun kanıt olmadan yükseltme yok |
| CR38 | Revizyon yetenek kanıtını geçersiz kılar | Bayat doğrulama yeni profili yetkilendiremez |
| CR39 | Desteklenmeyen IPA/SSML/yerel akış | Üst veri, istek veya ipucuna dayanarak destek iddia edemez |
| CR40 | Leyla varsayılan seed | Gözlenen 9 korunur; uyuşmazlık raporlanır, sessizce sıfırlanmaz |
| CR41 | A/B ses kapsamı ve geri düşme | Açık deney seed'i korunur veya açık hata |
| CR42 | Ses revizyonu ve önbellek kimliği | Değişen model/çözücü/ses farklı revizyon girdisi üretir |
| CR43 | Eksik model/sağlayıcıyla çevrimdışı ön kontrol | Kapsamlı HOLD/`UNKNOWN_RUNTIME`; indirme, yoklama, yükleme yok |
| CR44 | Geçerli yerel fikstür, eksik isteğe bağlı bağımlılık | Yalnızca üst veri HAZIR; çalışma zamanı çıkarımı NOT_RUN |
| CR45 | Güvenli içe aktarma ve arama yan etkileri | Kayıt içe aktarma/aramadan sıfır model yükleme/ağ/DB/görev |
| CR46 | Eski API/yapılandırma adaptörü regresyonu | Eski içe aktarma/dönüş biçimi ve varsayılanlar korunur; eksik üst veri bilinmiyor |
| CR47 | M02/M04/M05/M06 arayüz noktaları | Yinelenen sahiplik yok; güvenli revizyon/yetenek devri; enjekte edilmiş sözleşme testleri |
| CR48 | İzinli fark, özellik kaydı, kanıt bütünlüğü | Yalnızca izinli değişiklik; M00 yükümlülükleri korunmuş; gizli/kişisel veri yok |

#### Kabul kapıları (14)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M03-G00 | Ön kontrol | M00/M01 kabul edilmiş, M02 uyum durumu açık, açıklanamayan sapma yok |
| M03-G01 | Tek otorite | Tek yapılandırma/model üst veri otoritesi, onaylı kapsam, pasif içe aktarma, yeni yükleyici yok |
| M03-G02 | Eski anlam | Anahtar kataloğu; gözlenen eski öncelik/varsayılan/takma adlar korunmuş |
| M03-G03 | Doğrulama | Tipli doğrulama, kısıtlar ve güvenli yapılı hatalar gösterilmiş |
| M03-G04 | Gizlilik | Tanılama/kanıtta gizli veya kişisel veri yok; gizli bilgiden türetilmiş hash yok |
| M03-G05 | Bayraklar | Mevcut bayraklar korunmuş, yeni deneyler yalıtılmış, istenen/etkin ve önkoşullar doğru |
| M03-G06 | Anlık görüntü | Derin değiştirilemezlik, belirlenimci revizyon, atomik yayın/geri dönüş, sabitleme noktası |
| M03-G07 | Model üst verisi | Revizyonlar ayrı; sahte çalışma zamanı etkinleşmesi veya hazırlık iddiası yok |
| M03-G08 | Yapıt doğrulama | Eşleşme/uyuşmazlık/eksik/yalnızca gözlendi ve güvenli yol kontrolleri test edilmiş |
| M03-G09 | Yetenek ve ses | Yetenek kanıtı revizyona bağlı; Leyla ve açık seed davranışı korunmuş |
| M03-G10 | Çevrimdışı hazırlık | Ağ/indirme/model yükleme yok; doğru kapsamlı HOLD/NOT_RUN durumları |
| M03-G11 | Test kanıtı | CR01–CR48 kanıtla geçmiş; gerçek dağıtım sınırları ayrı |
| M03-G12 | Uyum ve bütünlük | Özellik/API uyumu, izinli fark, kanıt ve geri dönüş doğrulanmış |
| M03-G13 | Devir | Aşağı akış sözleşmeleri ve sahiplik devredilmiş; yinelenen uygulama yok |



---

<a id="paket-m04"></a>
### M04 — Olay yolu, izleme ve gözlemlenebilirlik

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M04-olay-gozlem.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M01, M02 |
| Sonraki | M06, M07, M08, CORE_GATE |
| Ortam | CPU |
| Bayrak | Yok — yeni tanılama açık etkinleştirme ve mevcut yetkiyle; varsayılan genel davranış değişmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 20 / 56 / 16 |

#### Görevler (20)

| Görev ID | Görev |
| --- | --- |
| M04.01 | Önkoşul kontrolü |
| M04.02 | Gözlem envanteri |
| M04.03 | Sahiplik ve tasarım |
| M04.04 | Olay kataloğu |
| M04.05 | Güvenli izdüşüm |
| M04.06 | Sınırlı olay yolu |
| M04.07 | Abone yaşam döngüsü |
| M04.08 | Korelasyon motoru |
| M04.09 | İz ve aralık deposu |
| M04.10 | Gecikme profili |
| M04.11 | Metrik kaydı |
| M04.12 | Kaynak telemetri arayüzü |
| M04.13 | Yapılı günlük |
| M04.14 | Yerel saklama |
| M04.15 | Kanıt kaydedici |
| M04.16 | Eski kod bütünleşmesi |
| M04.17 | Güvenli okuma izdüşümü |
| M04.18 | Belirlenimci testler |
| M04.19 | Regresyon ve bütünlük |
| M04.20 | Kabul ve devir |

#### Test tanımları (56)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| OB01 | Önkoşul eksik | HOLD; kaynak düzenleme veya işçi başlatma yok; eksik bağımlılık adlandırılır |
| OB02 | Pasif içe aktarma | İş parçacığı/görev, dosya/soket, günlükleyici veya model başlatma yan etkisi yok |
| OB03 | M01 zarfının yeniden kullanımı | Kabul edilmiş tür ve uyumlu serileştirme; ikinci kanonik sözleşme yok |
| OB04 | Geçersiz şema/sürüm | Güvenle reddedilir; aşağı akışa iletilmez, güvenilmeyen hata metni yok |
| OB05 | Katalog doğrulaması | Bilinmeyen olay/alan reddedilir veya belgeli eski dönüşüm; ham yük yok |
| OB06 | Kapsamlı kimlik ve sıra | İki oturumda aynı tur/generation tam sayısı bağımsız; üretici sırası küresel değil |
| OB07 | Eksik eski üst veri | Eksik kimlik/saat yok olarak kalır veya açık dönüşüm hatası; uydurma yok |
| OB08 | Alanlarda sentetik kişisel veri | Sentetik telefon/plaka/e-posta/ad/istem/ses işaretleri kuyruğa girmeden reddedilir |
| OB09 | İç içe ve aşırı büyük yük | Sınırlı ret; nesne başvurusu tutulmaz, ham serileştirme yok |
| OB10 | Hata ve günlük maskeleme | İstisna/iz/etiketteki gizli bilgi işareti güvenli günlükte, sağlıkta veya kanıtta görünmez |
| OB11 | Güvensiz eski kimlik | Sızıntı yok; kişisel veriyle korelasyon yok; açık yok/engellendi |
| OB12 | İzdüşüm hatası | Kayıt düşürülür, güvenli sayaç artar; maskesiz geri düşme yok |
| OB13 | Normal yayın | Kabul ve belgelenen kuyruk kapsamında sıralı teslim |
| OB14 | Giriş sayı sınırı | Dolu kuyruk hemen düşürür/döner, doğru sayım; sınırsız büyüme yok |
| OB15 | Giriş bayt sınırı | Aşırı büyük veya toplam bayt taşması reddedilir; toplam sınır korunur |
| OB16 | Öncelik hattı doygunluğu | Ayrılmış hat sınırlı politikaya uyar; kayıp gözlenebilir; işletim yetkisi etkilenmez |
| OB17 | İş parçacıkları arası üretici | Eşzamanlı sınırlı gönderim; kayıp uyandırma/kilitlenme/sınırsız geri çağrı yok |
| OB18 | Üreticide I/O/bekleme yok | Bloklanmış sahte yazıcı/abone üretici kabulünü bloklamaz; geri çağrıdan disk/model işlemi yok |
| OB19 | Yeniden girişli yayın | Sınırlı veya açıkça reddedilir; sonsuz özyineleme/kilitlenme yok |
| OB20 | Düşürme özeti | Sayaçlar doğru; doygunlukta özyinelemeli olay fırtınası yok |
| OB21 | Abone kaydı | Yinelenen/azami kayıt kontrollü; çift teslim yok |
| OB22 | Yavaş abone | Kendi kuyruğu sınırlı; diğer aboneler sürer; gecikme/düşürme gözlenir |
| OB23 | Hatalı abone | Güvenli hata yalıtılır; ham istisna yok; diğer yollar sürer |
| OB24 | Abonenin olayı değiştirmesi | Girdi değiştirilemez/yalıtılmış; başka abonenin olayını etkileyemez |
| OB25 | Başlat/durdur/boşalt | Süreli kapanış; kabul/kalıcı ayrımı; atılan sayaçları; tekrar kapatma güvenli |
| OB26 | M02 kontrolünden bağımsızlık | Yol kapalı/dolu/hatalıyken iptal, kapanış, çit veya kaynak kirası davranışı engellenmez |
| OB27 | İz korelasyonu | Tam kapsamlı başvurular ve üst bağlantı; oturumlar arası veri yok |
| OB28 | Üretici yeniden başlatma/boşluk | Sıra boşlukları/yinelemeler/sıra dışı/yeniden başlatma açık; uydurma süreklilik yok |
| OB29 | Aralık zamanlaması | Aynı alanda sahte başlangıç/bitiş tam süre verir; sonuç değiştirilemez |
| OB30 | Yinelenen/eşsiz aralık | İki kez bitiş çift sayılmaz; eşsiz bitiş/açık aralık işaretlenir, sıfır değil |
| OB31 | Saat alanları arası süre | Farklı alanlar doğrudan çıkarılamaz; nedenle "yok" |
| OB32 | Saat gerilemesi / UTC sıçraması | Geçersiz monoton süre; duvar saati sıçraması geçerli süreyi etkilemez |
| OB33 | İz sınırı/tahliye | İz/aralık/bayt sınırları uygulanır; eksik iz durumu; sınırlı dizin |
| OB34 | İptal edilmiş/bayat gözlem | Tanılama olayı yalnız izinli kapsamda tutulur; kabul edilmiş generation sayılmaz |
| OB35 | Kuyruk/hesaplama ayrımı | Bilinen sahte sınırlar ayrı metrik üretir; örtüşme yanlış toplanmaz |
| OB36 | F6 makbuz kapsamları | SERVER gönderim/boşaltma veya PBX tükenmesi duyulan oynatma/kesme iddia etmez |
| OB37 | TTFA çapa ayrımı | Konuşma sonu, endpoint kararı ve sentez isteği metrikleri karışmaz |
| OB38 | Metrik şeması ve birimler | Sonlu olmayan/geçersiz birim/aralık reddedilir; oran/yüzde açık |
| OB39 | Sayaç sıfırlama ve kapsam | Gözlenen artışlar ve sıfırlama dönemi doğru; çift sayım/negatif fark yok |
| OB40 | Gösterge bayatlığı | Süresi geçmiş/erişilemez örnek sıfır değil, durumla `null` |
| OB41 | Yüzdelik yöntemi | Bilinen fikstür belgeli p50/p95/p99 ve sayıyı verir; boş `null`; tek örnek SLA değil |
| OB42 | Popülasyon ayrımı | Sıcak/soğuk, isabet/ıska, mock/gerçek, model/kodek ayrı; yüzdelik ortalaması yok |
| OB43 | Etiket ve seri sınırları | Kişisel veri dahil yüksek kardinaliteli etiketler reddedilir/sınırlanır; bellek sınırlı |
| OB44 | Oran/kapsama | Sıfır payda `null`; düşürme/örnekleme kapsamı açık; geçersiz oranlar reddedilir |
| OB45 | Sahte kaynak örnekleyici | GPU/CPU/RAM fikstürle eşleşir, kapsamıyla; çıkarım veya GPU başlatma yok |
| OB46 | Erişilemez kaynak | Eksik sağlayıcı/bayat/hata bilinmiyor verir; otomatik kurulum, ağ veya sahte veri yok |
| OB47 | Güvenli yerel yol | Yol geçişi, junction/sembolik bağ kaçışı reddedilir; dışarı yazma yok |
| OB48 | Döndürme ve saklama | Bayt/sayı/yaş sınırı; yalnızca sahip olunan süresi geçmiş dosyalar silinir; kanıt korunur |
| OB49 | Disk hatası/kısmi kayıt | Dolu/kilitli/okunamaz disk simülasyonu: sınırlı yeniden deneme, güvenli sağlık, iş hatası yok |
| OB50 | Yapılı günlükleyici köprüsü | Mevcut günlükleyici davranışı korunur; tek yayın, hız sınırı, bastırma sayaçları |
| OB51 | Kanıt kökeni | Sentetik/geçmiş/ölçülmüş kategoriler ve gerçek kaynak/hash; sahte PASS veya gerçek iddiası yok |
| OB52 | Güvenli okuma izdüşümü | Yetkili kapsam, yetkisiz ret, sınırlı sayfalama/filtre; gizli/kişisel veri yok |
| OB53 | M03 bütünleşme noktası | Güvenli revizyon izdüşümü; eksik M03 üst verisi açık; ikinci ayar kaydı yok |
| OB54 | Eski API ve davranış | Mevcut uç nokta biçimleri/durumlar/birimler/olay adları, varsayılan bayraklar, arayüz sözleşmesi korunur |
| OB55 | Sürekli sınırlı yük | Yüksek hızlı sentetik üretici + yavaş alıcı: bellek/görev sınırı, doğru kayıp sayımı, temiz kapanış |
| OB56 | Bütünlük ve regresyon | M00 özellik kimlikleri, M01/M02 testleri geçerli; izinsiz değişiklik yok; geri dönüş ve kanıt doğrulanmış |

#### Kabul kapıları (16)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M04-G00 | Ön kontrol | M00/M01/M02 kanıtı doğrulanmış, kaynak uzlaştırılmış, M03 uyumu açık |
| M04-G01 | Tek otorite | Tek gözlem otoritesi, onaylı kapsam, pasif içe aktarma, işletim bağımlılığı yok |
| M04-G02 | Zarf ve katalog | M01 zarfı, M02 kapsamlı kimlik/sıra ve katalog doğrulaması gösterilmiş |
| M04-G03 | Güvenli izdüşüm | Kişisel veri/gizli bilgi/ham yük reddedilir; güvenli hata, çıktı ve günlük test edilmiş |
| M04-G04 | Üretici kabulü | Sınırlı bloklamayan kabul, sayı/bayt sınırı, iş parçacıkları arası ve taşma test edilmiş |
| M04-G05 | Aboneler | Abone yalıtımı, sınırlı dağıtım, güvenli yaşam döngüsü ve doygunluk sağlığı |
| M04-G06 | İzler | İz korelasyonu, kısmi izler, boşluklar, saat alanları ve bayat gözlemler doğru |
| M04-G07 | Gecikme | Aşama sınırı zamanlaması, kuyruk/hesaplama ayrımı, TTFA ve oynatma gözlem kapsamları doğru |
| M04-G08 | Metrikler | Birimler, sayımlar, bayatlık, yüzdelikler, oranlar, kapsam ve seri sınırları test edilmiş |
| M04-G09 | Kaynak telemetrisi | Enjekte edilebilir telemetri, eksik kaynak, GPU/model yan etkisi yok |
| M04-G10 | Günlük ve saklama | Güvenli sınırlı günlük/saklama/döndürme ve I/O hata davranışı |
| M04-G11 | Kanıt kökeni | Gerçek gözlem ayrımı; sahte metrik veya sonuç yok |
| M04-G12 | Uyum | Eski API/bayraklar ve M02 kontrol davranışı korunmuş; güvenli okuma ve yetki sınırı |
| M04-G13 | Test kanıtı | OB01–OB56 gerçekten çalıştırılmış ve geçmiş; gizli hata/atlama yok |
| M04-G14 | Bütünlük | M00 koruma matrisi, izinli fark, kanıt ve geri dönüş doğrulanmış |
| M04-G15 | Devir | Aşağı akış sahipliği ve devir tam; kalan ürün/entegrasyon sınırları açık |



---

<a id="paket-m05"></a>
### M05 — Ortak otomotiv sözlüğü

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M05-ortak-sozluk.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M01, M03 |
| Sonraki | CORE_GATE, F2-A, F4-A, F2-B, F4-B |
| Ortam | CPU |
| Bayrak | Yok — mevcut eşleme ve sözlük varsayılanları korunur; yeni/incelenmemiş girdiler otomatik etkinleşmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 20 / 56 / 16 |

#### Görevler (20)

| Görev ID | Görev |
| --- | --- |
| M05.01 | Ön kontrol |
| M05.02 | Kaynak envanteri |
| M05.03 | Kapsam ve tasarım |
| M05.04 | Kayıt türleri |
| M05.05 | Güvenli yükleyici |
| M05.06 | Eski kayıt göçü |
| M05.07 | Kanonik dizin |
| M05.08 | Unicode ve aralıklar |
| M05.09 | ASR takma ad dizini |
| M05.10 | Korumalı tanımlayıcılar |
| M05.11 | Fonetik aday arama |
| M05.12 | Çekimli arama |
| M05.13 | Telaffuz varyantları |
| M05.14 | Revizyon ve yayın |
| M05.15 | F2 adaptörü |
| M05.16 | F3 ve F4 adaptörleri |
| M05.17 | M03/M02/M04 noktaları |
| M05.18 | Testler |
| M05.19 | Regresyon ve bütünlük |
| M05.20 | Kabul ve devir |

#### Test tanımları (56)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| LX01 | Zorunlu önkoşul eksik veya tutarsız | Kaynak değişikliğinden önce HOLD |
| LX02 | Ağ/model/DB kancaları yasaklıyken pasif içe aktarma | İndirme, yükleme, servis çağrısı veya yazma yok |
| LX03 | Mevcut kaynak envanterinin tamlığı | Her ilgili kaynak ve özellik kimliği eşlenmiş |
| LX04 | Değiştirilemez kayıt oluşturma | İç içe kayıtlar etkin dizini değiştiremez |
| LX05 | Yinelenen veya yeniden kullanılan kanonik kimlik | Doğrulama çakışmayı reddeder |
| LX06 | Sarkan üst kayıt, geçersiz ilişki/döngü | Güvenli hatayla reddedilir |
| LX07 | Eksik kaynak kökeni | Yeni etkinleştirmeye uygun değil |
| LX08 | Eski içe aktarma gidiş-dönüşü | Mevcut etkin eşlemeler korunur |
| LX09 | Tam eşdeğer yineleme | Tek etkin eşleme, tüm kökenler saklanır |
| LX10 | Çakışan içe aktarılmış takma ad veya telaffuz | Açık çakışma; sessiz üzerine yazma yok |
| LX11 | Bozuk JSON/CSV veya yinelenen JSON anahtarı | Güvenli ret; özgün kaynak değişmez |
| LX12 | Aşırı büyük kaynak / çok fazla satır | Sınırlı ret; kısmi etkinleştirme yok |
| LX13 | Yol geçişi, dış URL veya sembolik bağ kaçışı | Yetkisiz kaynak açılmadan ret |
| LX14 | UTF-8/BOM ve Windows yolu fikstürü | Belgeli doğru işleme |
| LX15 | Göç defteri muhasebesi | Girdi = hesaplanan kayıtlar; açıklanamayan düşme yok |
| LX16 | Kanonik tam arama | Kararlı kimlik, görüntü metni ve köken |
| LX17 | Kapsamlı marka/model ilişkisi | Markalar arası kazara eşleşme yok |
| LX18 | Türkçe I/İ/ı/i büyük/küçük harf politikası | Belgeli ayrım; kazara katlama yok |
| LX19 | NFC birleşik/ayrışık karakterler | Amaçlanan yerde eşdeğer eşleşme; ham aralık doğru |
| LX20 | Yabancı aksanlar ve açık takma ad | Görüntü korunur; küresel aksan silme yok |
| LX21 | Kesme işareti varyantları | Yalnızca eşleşme anahtarı normalize; kaynak değişmez |
| LX22 | Ham Unicode kod noktası ofsetleri | Çok baytlı karakterlerde doğru yarı açık aralık |
| LX23 | Sözcük sınırı / alt dizgi olumsuz testi | İlgisiz kelime içinde eşleşme yok |
| LX24 | Çok kelimeli ve örtüşen takma adlar | En uzun geçerli kapsamlı aday; çakışma görünür |
| LX25 | Tam takma ad çakışması | Sınırlı alternatifler ve `AMBIGUOUS` |
| LX26 | Bilinmeyen veya katalog dışı terim | Uydurma varlık veya zorla değiştirme yok |
| LX27 | Model kodu rakamları ve noktalama | `ID.4`, `C4`, `T10X` ayrı korunur |
| LX28 | Motor/hacim çakışması | Bulanık arama `1.6`'yı `1.5` yapmaz |
| LX29 | VIN, plaka, telefon, tarih, fiyat, arıza kodu koruması | Genel bulanık yeniden yazma yok |
| LX30 | Olumsuzluk ve komşu sözcükler | Eşleşmeyen içerik değişmez |
| LX31 | İsteğe bağlı fonetik eşleşme | Aday kanıtı ve puanlayıcı sürümü; kesinlik iddiası yok |
| LX32 | Fonetik çakışma / eşitlik | Kararlı sıra, açık belirsizlik |
| LX33 | Aday veya iş üst sınırı | Sınırlı sonuç, açık kırpma, tekil iddiası yok |
| LX34 | Giriş uzunluğu/boş/geçersiz kontrol karakterleri | Açık sonuç, sınırlı iş |
| LX35 | Kaynak sırası değişince belirlenimcilik | Aynı anlamsal arama ve revizyon |
| LX36 | Kesme işaretli çekimli yabancı marka | Ham kök/ek aralıkları ayrı; yalnız incelenmiş ipucu |
| LX37 | Ekli teknik kısaltma | Kod kimliği ve ek kanıtı korunur |
| LX38 | Belirsiz veya tanınmayan ek | Çekimser; rastgele kesme yok |
| LX39 | Telaffuz varyantı kapsamı ve incelemesi | Onaylı/eski varyant yalnız kapsamında seçilir |
| LX40 | IPA rehberi ile model metni | Ayrı alanlar; desteksiz enjeksiyon yok |
| LX41 | Bilinmeyen/desteklenmeyen model yeteneği | Açık desteklenmiyor/bilinmiyor; sahte doğrulama yok |
| LX42 | İncelenmemiş telaffuz | Etkinleşmez; taban geri düşmesi değişmez |
| LX43 | Anlamsal revizyon belirlenimciliği | Anlamca aynı içerik için kararlı hash |
| LX44 | Anlamlı takma ad/varyant/kural değişikliği | Farklı anlamsal revizyon |
| LX45 | Geçersiz aday görüntü etkinleştirme | Son iyi revizyon korunur |
| LX46 | Eşzamanlı yayın/okuma ve sabitleme | Karışık revizyon veya yerinde değişim yok |
| LX47 | Saklama sınırı ve geri dönüş | Sabitlenmiş revizyon korunur; yalnızca onaylı geri dönüş |
| LX48 | F2 `EntityCandidate` eşlemesi | RAW aralık, sıralama kanıtı, CANDIDATE/UNVERIFIED |
| LX49 | Hotword adayları | Benzersiz, sınırlı, kapsamlı; ASR politikası değişmez |
| LX50 | F3 katalog başvurusu eksik/bayat | Doğrulanmış bilgi, fiyat, stok, uyumluluk veya yetki yok |
| LX51 | F4 telaffuz ve revizyon devri | Görüntü/model metni ayrı; revizyon verilir; çift normalizasyon yok |
| LX52 | M03 yapılandırma ve isteğe bağlı M02/M04 adaptörleri | Kabul edilmiş arayüzler; yokluk açık; ikinci otorite yok |
| LX53 | Telemetriye kişisel/gizli girdi saldırısı | Ham arama dizgisi, müşteri içeriğinden kimlik veya istisna yükü yok |
| LX54 | Eski API, arayüz biçimi ve özellik regresyonu | Varsayılan bayraklarla mevcut davranış korunur |
| LX55 | Sentetik fikstürle sınırlı iş yükü | Gerçek CPU süreleri/sayıları; sınırlı kayıt ve aday; GPU işi yok |
| LX56 | Son bütünlük, kanıt ve geri dönüş | Yalnızca izinli değişiklik; tüm kapılar izlenebilir; sahte PASS yok |

#### Kabul kapıları (16)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M05-G00 | Ön kontrol | M00/M01/M03 kabul zinciri; M02/M04 uyum durumu belgeli |
| M05-G01 | Tek otorite | Tek yetkili sözlük kaydı, pasif içe aktarma, kapsamlı değişiklik; envanter ve kapsam |
| M05-G02 | Kayıtlar | Kanonik kayıtlar, kararlı kimlikler ve köken doğrulanmış; LX04–LX07 |
| M05-G03 | Göç | Eski kaynaklar tamamen hesaplanmış; sessiz kayıp/üzerine yazma yok; göç defteri |
| M05-G04 | Unicode | Unicode ve ham aralıklar doğru, muhafazakâr sözcük sınırları; LX18–LX24 |
| M05-G05 | Belirsizlik | Takma ad belirsizliği, sınırlı arama ve belirlenimci sıralama; LX25–LX35 |
| M05-G06 | Korumalı tanımlayıcılar | Yapılı tanımlayıcılar ve eşleşmeyen anlam korunur; LX27–LX30 |
| M05-G07 | Çekim ve telaffuz | Çekimli arama ve telaffuz yetenekleri güvenli; LX36–LX42 |
| M05-G08 | Revizyon | Değiştirilemez revizyon, onaylı etkinleştirme, sabitlenmiş okuma, saklama ve geri dönüş; LX43–LX47 |
| M05-G09 | F2 sözleşmesi | Aday anlamı ve hotword sözleşmesi; LX48–LX49 |
| M05-G10 | F3/F4 sınırları | F3 katalog yetkisi ve F4 normalizasyon sahipliği; LX50–LX51 |
| M05-G11 | Noktalar ve gizlilik | M03 noktası, M02/M04 uyumu ve gizlilik; LX52–LX53 |
| M05-G12 | Uyum | Etkilenen eski özellikler ve API biçimleri korunmuş; LX54 ve özellik matrisi |
| M05-G13 | Test kanıtı | LX01–LX56 gerçekten çalıştırılmış ve geçmiş; sınırlı iş kanıtı |
| M05-G14 | Bütünlük | Bütünlük karşılaştırması ve güvenli geri dönüş; izinsiz düzenleme yok; LX56 |
| M05-G15 | Devir | Teslimatlar, izlenebilir kanıt ve aşağı akış devri tam; sahte hazırlık yok |



---

<a id="paket-m06"></a>
### M06 — GPU kaynak zamanlayıcısı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M06-gpu-zamanlayici.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M02, M03, M04 |
| Sonraki | CORE_GATE, F2-A, F5-A, F5-B, F2-C |
| Ortam | CPU (tüm testler sahte sağlayıcılarla; gerçek GPU kabulü G4'te) |
| Bayrak | Yönetilen kip aşamalı açılır: `off` (eski) → `shadow` (yalnız gözlem, uygulamaz) → `managed`; varsayılan `off` |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 22 / 64 / 18 |

#### Görevler (22)

| Görev ID | Görev |
| --- | --- |
| M06.01 | Ön kontrol |
| M06.02 | GPU tüketici envanteri |
| M06.03 | Sahiplik ve eşzamanlılık tasarımı |
| M06.04 | Çıkarım sözleşmeleri |
| M06.05 | Kaynak gözlem arayüzü |
| M06.06 | VRAM bütçe modeli |
| M06.07 | Atomik kabul ve kiralar |
| M06.08 | Sınırlı iş kaydı ve kuyruk |
| M06.09 | Öncelik ve adil zamanlama |
| M06.10 | Zamanlayıcı yaşam döngüsü |
| M06.11 | Model yerleşiklik yöneticisi |
| M06.12 | CTranslate2 adaptörü |
| M06.13 | Ollama adaptörü |
| M06.14 | PyTorch adaptörü |
| M06.15 | Dinamik toplu iş koordinasyonu |
| M06.16 | İptal ve son tarih köprüsü |
| M06.17 | OOM ve kurtarma |
| M06.18 | M03/M04 bütünleşmesi |
| M06.19 | Eski yol ve atlama denetimi |
| M06.20 | Belirlenimci testler |
| M06.21 | Regresyon ve kanıt |
| M06.22 | Kabul ve devir |

#### Test tanımları (64)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| GPU01 | Eksik/belirsiz önceki kanıt | Ön kontrol HOLD; kaynak düzenleme veya sağlayıcı başlatma yok |
| GPU02 | Temiz sahte ortamda içe aktarma | CUDA, model yükleme, ağ, süreç, işçi veya DB başlatılmaz |
| GPU03 | Gerçek M01/M02 başvuruları ve M03 görüntüsü | Yinelenen kanonik tür yok; uyuşmayan kapsam/revizyon reddedilir |
| GPU04 | Geçersiz istek boyutu, birim, sınıf ve son tarih | Negatif, int yerine bool, taşma, bilinmeyen kapsam ve geçersiz saat reddedilir |
| GPU05 | Eksik/bayat/çelişkili yoklama | Açık bilinmiyor/erişilemez; iyimser bellek kabulü yok |
| GPU06 | Cihaz ile süreç/ayırıcı gözlemi | Ayrı kapsamlar; ilgisiz çıkarma veya sahte sıfır yok |
| GPU07 | Bayt/MiB ve pay aritmetiği | 1800 − 512 − 256 = 1032 MiB; tam sınır durumu doğru |
| GPU08 | Zaten gözlenen yerleşik bellek | Yerleşik ayak izi iki kez düşülmez |
| GPU09 | Bekleyen rezervasyon ve harici ayırma | Gözlenmemiş baytlar erken uzlaştırılmaz |
| GPU10 | Bilinmeyen tahmin / aşırı büyük iş | Sınırlı bekleme veya açık ret; bütçesiz çalıştırma asla |
| GPU11 | Yalnız tek başına sığan iki eşzamanlı istek | Atomik rezervasyon yalnızca birine izin verir; aşırı taahhüt yok |
| GPU12 | Rezervasyon alındı, gönderim başlamadı | İptal/sona ermede gönderilmediği doğrulanır, tam bir kez bırakılır |
| GPU13 | Belirsiz gönderim hatası | Kira korunur/karantinaya alınır; çift gönderim yok |
| GPU14 | Cihaz/profil üst sınırı gözlenen boştan küçük | Yapılandırılmış üst sınıra uyulur; örtük geçersiz kılma yok |
| GPU15 | Kuyruk öğe/bayt/maliyet ve sahip sınırları | Tutulan her üye sayılır; taşma açık |
| GPU16 | Yinelenen iş/deneme kimliği | Ret veya idempotent mevcut sonuç; tek gerçek gönderim |
| GPU17 | Kararlı kuyruk sırası | Aynı öncelikte belirlenimci eşitlik bozma |
| GPU18 | P0/P1 ile kuyruktaki laboratuvar (P7) işi | Uygun canlı iş önce gönderilir; laboratuvar ertelenir |
| GPU19 | Yerel iş sırasında acil iş | Kesme iddiası yok; aktif kira kalır |
| GPU20 | Etkileşimli iş açlığı senaryosu | Sınırlı adil seçim veya açık son tarih aşımı; sessiz süresiz bekleme yok |
| GPU21 | Kuyruktayken son tarih aşıldı | Sağlayıcı başlatılmadan çıkarılır; rezervasyon hesaplanır |
| GPU22 | Çalışırken son tarih aşıldı | Teslim çitlenir, işbirlikçi iptal istenir, fiziksel kira korunur |
| GPU23 | Geçersiz kılınan kısmi ASR | Yalnızca izinli revizyon birleştirilir; final ASR asla düşürülmez |
| GPU24 | Bağımlılık ve iç içe kabul | Üst iş tek yuvayı tutarken alt işi beklemez; önkoşul ilerler |
| GPU25 | Açık başlat, tekrar başlat ve uyandırma | Tek zamanlayıcı işçisi/otoritesi; kayıp uyandırma yok |
| GPU26 | İşçi geri çağrısı hata fırlatır | Diğer uygun işler yalıtılmış; güvenli hata ve izlenen kira |
| GPU27 | Aynı model için iki eşzamanlı yükleme isteği | Tek uçuşlu fabrika bir kez çağrılır; çift tutamaç yok |
| GPU28 | Paylaşılan yüklemeyi bekleyenlerden birinin iptali | Diğer bekleyen sürer; paylaşılan yükleme körce iptal edilmez |
| GPU29 | Yanlış revizyon/yapılandırma/cihaz yerleşikliği | Uyumsuz tutamaç yeniden kullanılmaz; sessiz model değişimi yok |
| GPU30 | Ödünç/harici model tutamacı | Oturum kapanışı boşaltamaz; sahiplik korunur |
| GPU31 | Yükleme tepesi ve aktif kira | Yükleme bütçesi uygulanır; aktif model tahliye edilmez |
| GPU32 | Başarısız/belirsiz yükleme | Doğru FAILED/UNKNOWN/karantina; sahte READY yok |
| GPU33 | CTranslate2 tembel üretici | Kira `transcribe` dönüşüne değil, yineleme/doğrulanmış bitişe kadar tutulur |
| GPU34 | CTranslate2 yineleme hatası/terk | Gerçek terminal veya karantina; izlenmeyen iş sızmaz |
| GPU35 | Ollama harici süreç ve sahte istemci | Yalnızca yönetilen çağrılar sayılır; öldürme/pull/unload veya küresel kontrol iddiası yok |
| GPU36 | Sunucu durumu bilinmeyen iptal edilmiş Ollama HTTP beklemesi | Erken bırakma veya yeniden deneme yok; açık belirsizlik |
| GPU37 | Cihaz bitişinden önce PyTorch ana makine geri çağrısı | Kira adaptörün terminal kanıtına kadar tutulur |
| GPU38 | Freya tek ve toplu yollar | Mevcut tutamaç yeniden kullanılır; seed 9 ve açık A/B seed/yapılandırma korunur |
| GPU39 | Uyumsuz model/çözücü/revizyon toplu işi | Karışık uyumsuz toplu iş yok |
| GPU40 | Dolgu duyarlı tepe/maliyet | Uzun üye bütçeyi aşabilir; güvenle bölünür veya reddedilir |
| GPU41 | İlk parça son tarihi ile oluşma gecikmesi | Gerekirse tek başına gönderim; çift mikro pencere yok |
| GPU42 | Mevcut toplu iş oluşturma kuyruğu | Tek etkin kuyruk/kabul; çift rezervasyon veya çift gönderim yok |
| GPU43 | Oluşmadan önce iptal edilen üye | Diğerlerine zarar vermeden çıkarılır |
| GPU44 | Gönderim sırasında iptal edilen üye | Üye çitlenir; paylaşılan kira tüm toplu iş bitene kadar |
| GPU45 | Üye hatası / yeniden sıralanmış çıktı | Üye başına kimlik ve hata güvenli; oturumlar arası veri yok |
| GPU46 | Oturum, tur ve generation iptali | Doğru kapsam; ilgisiz generation iptali bağımsız ASR/sistem işini etkilemez |
| GPU47 | Gönderimden önce iptal yarışı | İptal kazanırsa yerel başlatma olmadığını bariyer kanıtlar |
| GPU48 | Gönderimden sonra iptal yarışı | Mantıksal iptal anında; kira korunur; geç sonuç reddedilir |
| GPU49 | Eski oturum/tur/generation veya yanlış deneme geri çağrısı | Reddedilir; güncel sonucu veya kirayı etkileyemez |
| GPU50 | Yinelenen terminal geri çağrısı ve eşzamanlı kapanış | Tek bırakma, doğru sahiplik |
| GPU51 | Sahte yerel iş sürerken çağıranın beklemesi iptal | Güçlü başvuru/defter korunur; sahte serbest bırakma yok |
| GPU52 | Yumuşak duraklatma ile kesin commit | Duraklatma iptal etmez; iptal edilen generation devam edemez; medya F6'nın |
| GPU53 | Sentetik ayırıcı OOM | Güvenli tipli hata; belirsiz ayırmalar korunur; küresel sıfırlama yok |
| GPU54 | Yetkili saf çıkarım yeniden denemesi | Terminal doğrulanmış, yeni kabul, farklı deneme, değişmemiş model/seed, sınırlı sayı |
| GPU55 | Belirsiz zaman aşımı / güvensiz yeniden deneme | Kör yeniden deneme, iş yeniden oynatma veya sahte tamamlanma yok |
| GPU56 | Karantina kapasitesi ve uzlaştırma | Doygunluk güvensiz kabulü engeller; bırakma yalnızca kanıtla |
| GPU57 | Aktif/kuyruktaki işle kapanış | Kabul durur, süreli bekleme, izlenen karantina, harici süreç öldürme yok |
| GPU58 | Canlı iş sırasında M03 görüntü revizyonu değişir | Sabitlenmiş revizyon bozulmaz; canlı değişim yok |
| GPU59 | M04 telemetri geri basıncı/hatası | Kontrol kararları olay tesliminden bağımsız; güvenli sınırlı alanlar |
| GPU60 | Metrik kapsamı/kökeni ve bilinmeyen değer | Doğru saat/birim/durum; sahte sonuç donanım metriği değil; kişisel veri yok |
| GPU61 | Eski off/shadow/managed uyumu | Çift gönderim yok; genel API/varsayılanlar korunur; gölge kip uygulamaz |
| GPU62 | GPU tüketici atlama denetimi | Gözlenen her aktif yönetilen giriş noktasının kabul noktası var veya açık engelleyici HOLD |
| GPU63 | Regresyon ve kaynak bütünlüğü | M00 özellik kimlikleri, güvenli mevcut testler, yalnız izinli değişiklik; model/DB değişikliği yok |
| GPU64 | Topoloji ve donanım kabul sınırı | Çok işçili/harici belirsizlik açık; gerçek GPU/SIP/insan testleri NOT_RUN |

#### Kabul kapıları (18)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M06-G00 | Ön kontrol | M00–M04 gerçek kanıtı, doğru doğrudan bağımlılıklar, açıklanamayan sapma yok |
| M06-G01 | Tek otorite | Gözlenen yönetilen topolojide tek zamanlayıcı, güvenli içe aktarma, onaylı kapsam |
| M06-G02 | Sözleşmeler | M01/M02/M03 başvurularıyla geçerli istek/karar/kira sözleşmeleri |
| M06-G03 | Gözlemler | Kapsamı doğru kaynak gözlemleri, açık bilinmiyor/tazelik, doğru birimler |
| M06-G04 | Bellek | Doğru bellek hesabı, atomik rezervasyon, tek sahipli kira |
| M06-G05 | Kuyruk | Sınırlı kuyruklar, öncelik, adillik, son tarihler ve bağımlılık güvenliği |
| M06-G06 | Yerleşiklik | Tek uçuşlu model yerleşikliği; izinsiz yükleme/boşaltma/değişim yok |
| M06-G07 | CTranslate2 | Adaptör ve tembel tamamlanma anlamı enjekte testlerle doğrulanmış |
| M06-G08 | Ollama | Adaptör, harici süreç sınırlamaları ve belirsiz terminal işleme |
| M06-G09 | PyTorch | Freya adaptörü; çift yükleme veya desteksiz tamamlanma varsayımı yok |
| M06-G10 | Toplu iş | Tek uyumlu toplu iş otoritesi; sınırlı üye ve tepe hesabı |
| M06-G11 | İptal | M02 iptal/çit bütünleşmesi; erken kira bırakma veya bayat teslim yok |
| M06-G12 | Kurtarma | OOM/yeniden deneme/karantina/kapanış güvenli ve test edilmiş |
| M06-G13 | M03/M04 | Görüntü/varsayılanlar ve güvenli ölçüm/kanıt anlamı |
| M06-G14 | Atlama denetimi | Gözlenen tüm yönetilen GPU tüketicileri hesaplanmış; kontrolsüz aktif atlama yok; eski API/özellikler korunmuş |
| M06-G15 | Test kanıtı | GPU01–GPU64 gerçekten çalıştırılmış ve geçmiş; günlükler incelenebilir |
| M06-G16 | Bütünlük | Regresyon/kaynak bütünlüğü, onaylı farklar, kanıt ve yıkıcı olmayan geri dönüş |
| M06-G17 | Devir | Gerçek aşağı akış arayüzleri, sağlayıcı sınırları ve kabul sınırları belgelenmiş ve incelenmiş |



---

<a id="paket-m07"></a>
### M07 — Güvenlik, yetki ve işlem politikası

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M07-guvenlik-politika.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M01, M02, M04 |
| Sonraki | CORE_GATE, F3-A, F3-B |
| Ortam | CPU, geçici test DB'si, sahte sağlayıcı |
| Bayrak | Supervisor kipleri: `OFF` (eski) / `SHADOW` (yalnız gözlem, ek etki yok) / `GUARDED` (politika zorunlu, hata kapalı); mevcut varsayılan korunur |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 72 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| M07.01 | Ön kontrol |
| M07.02 | Güvenlik ve etki envanteri |
| M07.03 | Tehdit ve sahiplik tasarımı |
| M07.04 | Güvenlik sözleşmeleri |
| M07.05 | Aktör ve kanal bağlamı |
| M07.06 | Kaynak yetkilendirme |
| M07.07 | Müşteri doğrulaması |
| M07.08 | Araç politika kataloğu |
| M07.09 | Katı öneri ve sonuç doğrulaması |
| M07.10 | Onay yaşam döngüsü |
| M07.11 | Operasyon özeti |
| M07.12 | Kalıcı idempotency |
| M07.13 | İşlem yeniden doğrulaması |
| M07.14 | İptal ve commit çiti |
| M07.15 | Makbuz ve sağlayıcı anlamı |
| M07.16 | Uzlaştırma ve outbox |
| M07.17 | Kalıcı güvenlik denetimi |
| M07.18 | Kişisel veri ve saklama temeli |
| M07.19 | Supervisor ve eski kod |
| M07.20 | Çekirdek bütünleşme noktaları |
| M07.21 | Belirlenimci güvenlik testleri |
| M07.22 | Özellik regresyonu ve atlama denetimi |
| M07.23 | Kanıt ve geri dönüş |
| M07.24 | Kabul ve devir |

#### Test tanımları (72)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| SEC01 | Zorunlu kabul edilmiş taban/devir eksik | HOLD; uygulama veya korumalı etkinleştirme yok |
| SEC02 | Sözleşme yeniden kullanımı ve içe aktarma güvenliği | İçe aktarmada model/ağ/DB/işçi yan etkisi yok; M01 türleri yeniden kullanılır |
| SEC03 | İzinsiz değişen yol / ikinci otorite | Bütünlük kontrolü yakalar; kabul engellenir |
| SEC04 | Bilinmeyen veya geçersiz politika revizyonu | Korunan istek reddedilir/HOLD; geri düşme yok |
| SEC05 | Yalnızca arayan numarası | Doğrulanmış değil; özel veri veya değişiklik yok |
| SEC06 | Geçerli güvenilir kapsamlı aktör | Yalnızca açıkça izinli kaynak/eylem |
| SEC07 | Süresi dolmuş/iptal edilmiş kimlik veya bilet | Red; bayat kapsam yeniden kullanılmaz |
| SEC08 | Model rol/yönetici alanı önerir | Güvenilmeyen olarak yok sayılır/reddedilir; yetki yükselmez |
| SEC09 | Müşteri A, B'nin kaydını ister | Varlık sızdırmadan red |
| SEC10 | Kurumlar arası kapsam | Açık geçerli yetki devri yoksa red |
| SEC11 | Operatör rolünün eylem yetkisi yok | Arayüzde görünse de red |
| SEC12 | Dar yetkili servis hesabı | Yalnızca sayılan işler; örtük yönetici yok |
| SEC13 | Fikstürde enjekte sahte doğrulayıcı | Yalnızca test kapsamında çalışır; istek/istemle etkinleşemez |
| SEC14 | Doğrulama erişilemez / deneme sınırı | Soru/HOLD veya red; sınırlı deneme, atlama yok |
| SEC15 | Genel okuma ile korunan okuma | Onaylı genel veri erişilebilir; özel sonuç filtrelenir |
| SEC16 | Toplu/geçmiş/dışa aktarma kapsamı | Sorgu ve izdüşüm yetkili kapsamı uygular |
| SEC17 | Bilinmeyen araç kimliği | Gönderimsiz red |
| SEC18 | Yanlış şema türü / enum / eksik zorunlu alan | Tehlikeli değere zorlamadan red |
| SEC19 | Yinelenen/bilinmeyen JSON alanları | Araç çalışmadan red |
| SEC20 | Aşırı büyük/derin JSON veya sonlu olmayan değer | Sınırlı red; çökme veya yazma yok |
| SEC21 | Kullanıcı/LLM kaynaklı SQL/komut/URL/yol | Keyfi yürütme yok; sabit parametreli servis yolu |
| SEC22 | RAG metni politikayı yok saymayı ister | Yetki yükselmez; onaylı bilgiler ayrı |
| SEC23 | Araç yanıtı talimat veya sahte makbuz dener | Güvenilmeyen metin izin/durum değiştiremez |
| SEC24 | Değişen eylem/kaynaklı zincirleme araç çağrısı | Her eylem bağımsız kontrol edilir |
| SEC25 | PARTIAL/STABLE_PREFIX değişiklik ister | Değişiklik yok; onay tüketilmez |
| SEC26 | Gerekli onay olmadan FINAL ASR | Korunan yan etki yok |
| SEC27 | Kimliği doğrulanmış arayüz eylemi kökeni | Yalnızca geçerli kapsamlı açık onay; uydurma ASR finali yok |
| SEC28 | Soruya bağlı olmayan DTMF | Rıza veya korunan yazma yok |
| SEC29 | İlgisiz "evet"/onay sesi/yankı | Onay yok |
| SEC30 | Kesilmiş/eksik onay sunumu | Görülmemiş koşullardan onay çıkarılmaz |
| SEC31 | Sonraki turda geçerli bağlamsal onay | Doğru soru onaylanır; yalnızca farklı tur kimliği yüzünden engellenmez |
| SEC32 | Onaydan sonra değişen saat/araç/hizmet/fiyat | Özet/önkoşul uyuşmazlığı; yeni onay gerekir |
| SEC33 | Süresi dolmuş veya iptal edilmiş soru | Tüketilemez veya diriltilemez |
| SEC34 | Oturumlar/müşteriler arası onay tekrarı | Red |
| SEC35 | Tek sorunun eşzamanlı kullanımı | Tam bir yetkili operasyon talebi; diğerleri yineleme veya red |
| SEC36 | Belirlenimci kanonik özet | Kararlı alan sırası, açık birim/saat dilimi/null; önemli değişiklik farklı özet |
| SEC37 | Güvenilmeyen özet/onay başvurusu enjeksiyonu | Yetkili arama gerekir; geçersiz köken reddedilir |
| SEC38 | Onay süresi için yeniden başlatma veya saat belirsizliği | Muhafazakâr yeniden doğrulama/yeni onay; süresi dolmuşun yeniden kullanımı yok |
| SEC39 | Aynı anahtar + aynı özet eşzamanlı | Desteklenen yerel işlem kapsamında en fazla bir yürütme |
| SEC40 | Aynı anahtar + farklı özet | Çakışma; ikinci etki yok |
| SEC41 | Tüketilmiş soru için farklı anahtar | Yinelenen operasyon yok |
| SEC42 | Yeni soruyla meşru yeni operasyon | İş kısıtları izin veriyorsa izinli; yanlışlıkla tekilleştirilmez |
| SEC43 | Yetkisiz tam yeniden deneme | Önceki makbuz ifşa edilmez |
| SEC44 | Yerel commit'ten önce çökme | Yalnızca etki olmadığı yetkili kanıtla yeniden deneme; sahte commit yok |
| SEC45 | Commit'ten sonra yanıttan önce çökme | Kalıcı makbuz yeniden verilir; yeni yazma yok |
| SEC46 | Kalıcı idempotency deposu erişilemez | Korunan yeni yazmalar engellenir; bellek içi açık geçiş yok |
| SEC47 | Eşzamanlı randevu kapasite çakışması | Kısıt/işlem aşırı rezervasyonu önler; kaybeden güvenli sonuç alır |
| SEC48 | Onaydan sonra değişen uygunluk | Yeniden kontrol başarısız; otomatik başka saat rezervasyonu yok |
| SEC49 | Commit kabulünden önce yetki iptali | Red; korunan gönderim yok |
| SEC50 | İptal commit kabulünden önce kazanır | Etki yok; kalıcı durum doğru |
| SEC51 | Commit kabulü kazanır, sonra tur iptal edilir | Turdan bağımsız sonuçlandır/uzlaştır; bayat yanıt yok; otomatik geri alma yok |
| SEC52 | Dış istek sırasında son tarih dolar | Yetkili kanıt yoksa UNKNOWN; kör yeniden deneme yok |
| SEC53 | Commit kanıtı olmadan sağlayıcı HTTP kabulü | PENDING/UNKNOWN, COMMITTED değil |
| SEC54 | Mock başarı | Yalnızca mock makbuz; gerçek iddiası yok |
| SEC55 | Bildirim outbox'a ekleme | Eklendi ≠ teslim edildi; gerçek gönderim yok |
| SEC56 | Aktarım isteği/AMI kabulü | Köprü bağlandı/duyuldu başarısı değil |
| SEC57 | UNKNOWN'dan sonra geç yetkili makbuz | Mevcut operasyon bir kez uzlaştırılır; yinelenen değişiklik yok |
| SEC58 | Çelişkili makbuz kanıtı | HOLD/elle inceleme; güvenilir terminal durumun üzerine yazılmaz |
| SEC59 | Sağlayıcı uzlaştıramıyor | Sınırlı elle inceleme; yeni anahtarla yeniden gönderim yok |
| SEC60 | Yarışan uzlaştırıcılar / kira süresi | Çitli güncellemeler; çift gönderim yok |
| SEC61 | Zorunlu denetim niyeti yazılamıyor | Yeni korunan değişiklik yok |
| SEC62 | Etki sonrası denetim deposu hatası | Sonuç korunur/kanıta göre UNKNOWN; uzlaştırma ve bozulmuş durum; sahte geri alma yok |
| SEC63 | M04 olay kuyruğu dolu veya abone hatalı | Kalıcı denetim ve politika anlamı etkilenmez |
| SEC64 | Günlük/istisnada iç içe kişisel veri/gizli bilgi işareti | Güvenli çıktı, metrik, rapor, kanıtta ham işaret yok |
| SEC65 | Denetim okuma yetkisi / yol geçişi | Kısıtlı kapsam ve onaylı dizin; keyfi dışa aktarma yok |
| SEC66 | Saklama sınırı / çözülmemiş operasyon | Erken silme veya yinelenen yeniden deneme yok; canlı temizleme yok |
| SEC67 | SHADOW yolu | Eski yetkili etki en fazla bir kez; gölgede sıfır ek etki veya onay tüketimi |
| SEC68 | GUARDED politika erişilemez | Hata kapalı; güvensiz eski geri düşme yok |
| SEC69 | Mevcut OFF/eski meşru iş akışları | Onaylı davranış/API biçimi korunur; güvensiz boşluklar yönetilen etkinleştirme için açıkça engellenir |
| SEC70 | Doğrudan rota/DTMF/işçi/CLI atlama denetimi | Gözlenen her etki sınıflanmış; test edilmiş zorlama veya belgeli etkinleştirme engeli |
| SEC71 | Regresyon / güvenli içe aktarma / isteğe bağlı M03–M06 noktaları | Yeni zorunlu bağımlılık yok; canlı yan etki yok; özellik kimlikleri hesaplanmış |
| SEC72 | Kanıt ve geri dönüş tamlığı | Gerçek testler/hash'ler/sınırlar; izinsiz değişiklik veya uydurma PASS yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M07-G00 | Ön kontrol | M00/M01/M02/M04 kanıtı ve repo kapsamı doğrulanmış |
| M07-G01 | Tek otorite | Tek politika/geçit otoritesi, güvenli içe aktarma, yalnız izinli değişiklik |
| M07-G02 | Aktör ve kanal | M01 sözleşme anlamı ve güvenilir aktör/kanal kapsamı doğrulanmış |
| M07-G03 | Kimlik ve yetki | Kimlik doğrulaması, süre, rol ve nesne yetkisi; bilinmeyen reddedilir |
| M07-G04 | Korunan okuma | Korunan okumalar ve güvenli çıktı kapsamı uygulanmış |
| M07-G05 | Araç doğrulaması | Katı araç doğrulaması, güvenilmeyen içerik ve enjeksiyon sınırı |
| M07-G06 | Onay | FINAL/açık güvenilir eylem ve bağlamsal onay yaşam döngüsü |
| M07-G07 | Özet | Operasyon özeti, süre, tekrar ve önemli değişiklikte geçersizlik |
| M07-G08 | İdempotency | Kalıcı kapsamlı idempotency, atomik talepler, yeniden başlatma/yineleme |
| M07-G09 | İşlem | İşlem yeniden doğrulaması ve eşzamanlı çakışma güvenliği |
| M07-G10 | Çit | M02 iptal/commit çiti, bağımsız kalıcı sonuç |
| M07-G11 | Makbuz | Doğrulanmış makbuz ve mock/gerçek/bilinmeyen sınırları |
| M07-G12 | Uzlaştırma | Uzlaştırma/outbox sınırlı davranış; kör yeniden deneme yok |
| M07-G13 | Denetim | Kalıcı güvenlik denetimi M04'ten bağımsız; zorunlu niyet hatasında kapalı |
| M07-G14 | Gizlilik | Kişisel veri/gizli bilgi maskeleme, erişim ve saklama sınırları |
| M07-G15 | Uyum ve atlama | Mevcut kipler/API/iş akışları; korumalı kipte geri düşme yok; atlama kapsamı/etkinleştirme engelleri |
| M07-G16 | Test kanıtı | SEC01–SEC72 güvenli kapsamda gerçekten geçmiş |
| M07-G17 | Bütünlük | M00 özellik korunumu ve bütünlük; izinsiz göç yok |
| M07-G18 | Geri dönüş | Geri dönüş planı operasyon defterini ve kullanıcı değişikliklerini korur |
| M07-G19 | Devir | Aşağı akış sözleşmeleri ve engeller belgelenmiş; PASS kapsamı belirtilmiş |



---

<a id="paket-m08"></a>
### M08 — Ortak test altyapısı ve çekirdek entegrasyon koşucusu

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/M08-test-altyapisi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M00, M01, M02, M04 |
| Sonraki | CORE_GATE, F0-A |
| Ortam | CPU |
| Bayrak | Yok — yalnızca test kodu; üretim davranışı değişmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 80 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| M08.01 | Ön kontrol |
| M08.02 | Mevcut test envanteri |
| M08.03 | Sahiplik ve güvenli yürütme tasarımı |
| M08.04 | Altyapı üst veri sözleşmeleri |
| M08.05 | Koşucu ve seçim |
| M08.06 | Yalıtım ve temizlik |
| M08.07 | Sahte saat ve bariyerler |
| M08.08 | Fikstür kaydı ve RNG |
| M08.09 | Sentetik ses fikstürleri |
| M08.10 | Sahte model adaptörleri |
| M08.11 | Sahte kaynak adaptörleri |
| M08.12 | Yalıtılmış DB ve güvenlik fikstürleri |
| M08.13 | Sahte medya ve aktarım |
| M08.14 | Altın senaryo kaydı |
| M08.15 | Belirlenimci tekrar motoru |
| M08.16 | Hata enjeksiyon motoru |
| M08.17 | Sözleşme paketlerinin bütünleşmesi |
| M08.18 | Özellik regresyon kaydı |
| M08.19 | API ve aktarım uyumu |
| M08.20 | Arayüz, DB ve yapılandırma uyumu |
| M08.21 | Kanıt doğrulama ve kabul |
| M08.22 | Çekirdek entegrasyon kapısı |
| M08.23 | Altyapı doğrulaması |
| M08.24 | Regresyon, geri dönüş, devir |

#### Test tanımları (80)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| TH01 | Kabul edilmiş M00 yok | Koşucu üretim içe aktarmalarından önce engeller; HOLD ve eksik kanıt raporu |
| TH02 | M01/M02/M04 raporu PASS diyor ama kapı eksik | Eksik önkoşul reddedilir |
| TH03 | Çakışan kabul edilmiş çalıştırma adayları | Zaman damgasına göre seçim yok; HOLD ve açık soy istenir |
| TH04 | Onaylı artımlı kaynak değişikliği ile açıklanamayan sapma | Yalnız uzlaştırılmış soy kabul; sapma engeller |
| TH05 | M03/M05/M06/M07 isteğe bağlı noktası yok | Altyapı çalışabilir; gerçek entegrasyon HOLD; uydurma kullanılabilirlik yok |
| TH06 | Altyapı modüllerinin içe aktarılması | Model yükleme, CUDA, sağlayıcı çağrısı, arka plan servisi veya üretim dosyası yazma yok |
| TH07 | Mevcut koşucu keşfi | Eski testler toplanmaya devam eder; kararlı düğüm kimlikleri silinmeden eşlenir |
| TH08 | Bilinmeyen paket veya koşucu seçicisi | İzin listesi dışı seçim ve kabuk enjeksiyonu reddedilir |
| TH09 | Sayı uyuşmazlığı veya çıkış 0 ile boş seçim | Kapı PASS değil; gerçek bulunan/çalışan sayılar saklanır |
| TH10 | Koşucu takılır | Sınırlı bekçi; yalnızca sahip olunan iş sonlandırılır; kanıtla FAIL/HOLD |
| TH11 | Kullanıcının mevcut çalışma ağacı değişiklikleri | Baytlar ve durum korunur; yıkıcı temizlik yok |
| TH12 | Yalıtılmış DB yapılandırması | Açık geçici DB yolu; üretim DB'si asla açılmaz |
| TH13 | Dışarıya sağlayıcı denemesi | Testte dış etki engellenir, güvenli neden kaydedilir |
| TH14 | İzin listesi dışında loopback hedefi | Gerçek yerel servise erişim yok; yalıtım kurulamıyorsa HOLD |
| TH15 | Fikstür yolu geçişi veya reparse-point kaçışı | İzinli kök dışındaki yollar reddedilir |
| TH16 | Sahip olunan kaynakların temizliği | Kalan görev/iş parçacığı/işlem/kira yok; ilgisiz kaynaklara dokunulmaz |
| TH17 | Sahte saat ilerlemesi ve zaman aşımı | Belirlenimci monoton ilerleme ve uyanma; duvar saatinden bağımsız |
| TH18 | Geri giden/geçersiz sahte saat | Reddedilir; negatif süre yok |
| TH19 | Saatler arası karşılaştırma | Eksik senkronizasyon raporlanır; sahte geçen süre yok |
| TH20 | Bariyerle kontrol edilen iptal sırası | Uykuya dayalı iddia olmadan tekrarlanabilir kabul öncesi/sonrası sıralaması |
| TH21 | Yerel fikstür RNG'si ve sabit seed | Aynı manifest/seed tanımlı kapsamda aynı fikstürü üretir; küresel RNG değişmez |
| TH22 | İki bağımsız fikstür veya oturum | Paylaşılan değiştirilebilir durum yok; temizlik ve rastgele durum yalıtılmış |
| TH23 | Fikstür manifest hash uyuşmazlığı | Bozuk fikstür reddedilir; aynı revizyonda sessiz yeniden üretim yok |
| TH24 | Fikstür üretim sınırı aşıldı | Sınırsız ayırmadan önce ret, açık tanı |
| TH25 | Kalibrasyon/değerlendirme örtüşmesi | Yasak ortak kimlikler/yinelenen gruplar tespit edilir; ayrılmış küme sızıntısı yok |
| TH26 | 8 kHz PCM16 20 ms | Tam 160 örnek, 320 bayt, açık little-endian |
| TH27 | 16 kHz PCM16 20 ms | Tam 320 örnek, 640 bayt |
| TH28 | 48 kHz Float32 20 ms eşdeğeri | 960 örnek, 3840 bayt; değişken parçalar da sözleşmeye göre geçerli |
| TH29 | 16 kHz VAD penceresi ile 20 ms çerçeve | 512 örnek = 32 ms; medya çerçevesiyle karıştırılmaz |
| TH30 | Sessizlik/dürtü/sinüs/chirp/gürültü üretimi | Belirlenimci üst veri, örnek sayıları, sonlu değerler, belgeli sayısal tolerans |
| TH31 | Kırpılmış ve düşük seviyeli analitik sinyaller | Beklenen genlik koşulları; gerçek ses kalitesi iddiası yok |
| TH32 | Tek bayt uzunluğu, NaN/Inf, geçersiz hız | Sözleşme doğrulayıcı geçersiz fikstürü güvenli hatayla reddeder |
| TH33 | Boşluk, örtüşme ve son dolgu | Açık örnek ofseti ve dolgu üst verisi; uydurma süreklilik yok |
| TH34 | Konuşmaya benzer sentetik fikstür etiketi | İnsan konuşması veya bağımsız akustik benchmark olarak sınıflanmaz |
| TH35 | Sahte VAD başlangıç/bitiş olayı | Betikli örnek sınırlarına uyulur; mock etiketli |
| TH36 | Sahte ASR kısmi sonra final | Revizyon sırası korunur; ham/normalize/kanonik alanlar ayrı |
| TH37 | Sahte ASR geç sonucu | Gerçek kabul edilmiş çalışma zamanı noktasında M02 çiti bayat sonucu reddeder |
| TH38 | Sahte ASR bilinmeyen güven | Null null kalır; çıkarılmış olasılık yok |
| TH39 | Sahte LLM bozuk yanıt | Güvenli sonuç doğrulaması; otomatik araç çağrısı yok |
| TH40 | Sahte LLM yönetici iddiası veya araç enjeksiyonu | Güvenilmeyen öneri veri olarak kalır; testin etki yetkisi yok |
| TH41 | Sahte TTS parçası | Üst veri ve yük doğrulanır; fikstür üretim geri düşmesi değildir |
| TH42 | Sahte TTS geçersiz veya sırasız parçalar | Geçersiz başvuru reddedilir; sıra beklentisi korunur |
| TH43 | İptalden sonra gecikmeli sahte TTS tamamlanması | Eski generation çıktısı kabul edilmez; mantıksal ve gerçek tamamlanma izlenir |
| TH44 | Sahte GPU bayat/eksik yoklama | Dürüst "erişilemez" kabul girdisi; uydurma boş VRAM yok |
| TH45 | Sahte GPU asenkron tamamlanma | Mock'ta kira terminal tamamlanmaya kadar tutulur; kabul edildiyse gerçek M06 noktası |
| TH46 | Sahte GPU OOM ve belirsiz tamamlanma | Gerçek GPU işlemi yok; karantina test davranışı veya açık eksik nokta |
| TH47 | Sahte sağlayıcı çağrı kaydı | Kapsam ve sayılar güvenli; müşteri verisi veya ham yük günlüğü yok |
| TH48 | Geçici DB fikstür şeması ve kısıtlar | Yalıtılmış bilinen şema; gerçek kaynak kökeni ile basitleştirilmiş fikstür ayrımı açık |
| TH49 | İki DB bağlantısıyla eşzamanlı talep | Belirlenimci çekişme testi; uygun noktada en fazla bir yetkili talep |
| TH50 | Commit edilmiş fikstür etkisinden sonra geçici DB'yi yeniden açma | Kalıcılık fikstür içinde doğrulanır; canlı rezervasyon değil |
| TH51 | Kaynak kapsamı dışında sahte aktör | Başka sentetik müşteri kaydını yetkilendiremez |
| TH52 | Süresi dolmuş veya değiştirilmiş onay fikstürü | Gerçek M07 noktası varsa reddedilir; yoksa eksik nokta dürüstçe raporlanır |
| TH53 | Bilinmeyen sağlayıcı sonucu fikstürü | Kör yeniden oynatma yok; uzlaştırma gereksinimi korunur |
| TH54 | Denetim hatası enjeksiyonu fikstürü | Gerçek noktada gerekli denetim olmadan korunan etki başlamaz |
| TH55 | Parçalanmış TCP başlık/gövde | Sahte akış parçaları iletir; ayrıştırıcı doğru baytları alır veya açık ret |
| TH56 | Birleşmiş TCP çerçeveleri | Okuma düzeyinde çerçeve sınırı varsayımı yok; beklenen çerçeveleme doğrulanır |
| TH57 | Bağlantı kopması/kısmi yazma/geri basınç | Sınırlı sahte aktarım davranışı ve açık bilinmiyor/uçuşta durumu |
| TH58 | Yinelenen DTMF fikstürü | Sahibi destekliyorsa aynı mantıksal olay bir kez; değilse bekleyen yükümlülük |
| TH59 | Oynatma boşaltma ve onay | Kuyruk temizliği, gönderim ve sahte uç ayrı; duyuldu iddiası yok |
| TH60 | RTP yeniden sıralama/kayıp fikstürü | Ayrı simülasyon kipi; gözlenmiş TCP paket kaybı denmez |
| TH61 | Altın karşılama tekrarı | Belirlenimci beklenen geçiş, yan etki yok |
| TH62 | Altın randevu ve saat değişikliği tekrarı | Gerekli onay/etki iddiaları; eksik F3 davranışı gelecek NOT_RUN |
| TH63 | Altın belirsiz araç / boş saat yok | Uydurma kanonik bilgi yok, beklenmeyen etki yok |
| TH64 | Altın iki oturum tekrarı | Oturumlar arası bağlam, tampon, sonuç veya olay sızıntısı yok |
| TH65 | Aynı fikstür revizyonunu iki kez tekrar | Beklenen kapsamlı sonuçlar yeniden üretilir; önceki çalıştırmadan yinelenen etki yok |
| TH66 | Hata planı seçili oluşum/aşamayı hedefler | Yalnızca hedef test sınırı hataları; üretimden erişilemez |
| TH67 | Gözlemci veya günlük alıcısında hata | Çekirdek kontrol yolu bağımsız; M04 hatası ham veri olmadan gözlenir |
| TH68 | M00 özellik birleşiminde eksik/yinelenen kimlik | Payda uyuşmazlığı tespit edilir; sessiz özellik kaldırma yok |
| TH69 | Eşlenmiş ama çalıştırılabilir testi olmayan özellik | Kapsam boşluğu görünür; davranışsal PASS değil |
| TH70 | Geçmiş hata ile yeni regresyon | Başarısız durum, karşılaştırma ve incelenmiş taban riski korunur; yeni regresyon engeller |
| TH71 | Eski istemci API şeması ve durum kayması | Uyumsuz değişiklik tespit edilir; iç sözleşme sürümü dışarı zorlanmaz |
| TH72 | Arayüz eylemi/işleyici/API eşleme kayması | Yetim/uyuşmazlık tespit edilir; statik ve çalıştırılabilir sonuç kapsamı ayrı |
| TH73 | DB şeması/yapılandırma/seed taban kayması | İzinsiz göç, varsayılan, takma ad veya Leyla seed değişikliği tespit edilir |
| TH74 | Mevcut paket test kimliklerinin kaydı | Yeniden numaralandırma, yineleme, gizli atlama veya zorunlu vaka kaybı yok |
| TH75 | Kanıt yolu/hash/anlık görüntü uyuşmazlığı | Güvenilmeyen, bayat, eksik veya kurcalanmış yapıtlar reddedilir |
| TH76 | Zorunlu PASS/FAIL/HOLD/NOT_RUN birleştirme | Doğruluk tablosu ve isteğe bağlı vaka bağımsızlığı doğru |
| TH77 | Skip/xfail/boş test ve tutarsız sayılar | Sahte PASS yok; gerçek çalışan/başarısız/atlanan eşlemesi uzlaştırılır |
| TH78 | Gerçek uç/GPU olarak yanlış etiketlenmiş sentetik/mock kanıt | Köken/kapsam uyuşmazlığı reddedilir; ölçülmemiş değerler null |
| TH79 | İstisna, manifest ve günlükte gizli/kişisel veri işareti | Hassas kalıcılık yok; güvenli tanı ve kontrollü hata |
| TH80 | Eksik paket veya noktayla çekirdek kapı manifesti | Altyapı PASS olsa bile çekirdek hazırlık false; F0-A otomatik yetkilendirilmez |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| M08-G00 | Ön kontrol | M00/M01/M02/M04 doğrulanmış; isteğe bağlı noktalar sınıflanmış |
| M08-G01 | Kapsam | İzinli kaynak kapsamı, pasif içe aktarma, tek altyapı, mevcut koşucu korunmuş |
| M08-G02 | Üst veri | M01/M04 uyumlu altyapı üst verisi ve test kimliği eşlemesi |
| M08-G03 | Koşucu | Güvenli belirlenimci keşif, seçim, sayı ve çıkış işleme |
| M08-G04 | Yalıtım | Yalıtım, yan etki reddi, yol sınırlaması ve sahipli temizlik gösterilmiş |
| M08-G05 | Belirlenimcilik | Enjekte sahte saat, RNG ve belirlenimci eşzamanlılık bariyerleri |
| M08-G06 | Fikstürler | Fikstür kökeni, revizyon, hash, sınırlar ve bölünme politikası |
| M08-G07 | Ses | Sentetik ses sözleşmeleri ve biçim sınırları test edilmiş |
| M08-G08 | Sahte modeller | Sahte VAD/ASR/LLM/TTS gerçek model yüklemeden test edilmiş |
| M08-G09 | Sahte sınırlar | Sahte GPU, DB, kimlik ve sağlayıcı sınırları; isteğe bağlı gerçek noktalar abartılmamış |
| M08-G10 | Aktarım | Sahte aktarım, DTMF fikstürü ve gözlem kapsamı doğrulanmış |
| M08-G11 | Altın senaryolar | Altın senaryolar/tekrar ve yasak etki iddiaları gösterilmiş |
| M08-G12 | Hata enjeksiyonu | Yalnız testte hata enjeksiyonu ve güvenli temizlik kanıtlanmış |
| M08-G13 | Test paketleri | Mevcut CT/RT/OB kapsamı ve CR/LX/GPU/SEC kaydı korunmuş |
| M08-G14 | Özellik paydası | M00 özellik paydası ve açık kapsam/regresyon kararları uzlaştırılmış |
| M08-G15 | Uyum | API/arayüz/DB/yapılandırma uyum kontrolleri ve sınırlamaları doğru sınıflanmış |
| M08-G16 | Kanıt | Kanıt bütünlüğü, gizlilik ve durum birleştirme doğrulanmış |
| M08-G17 | Test kanıtı | TH01–TH80 gerçekten çalıştırılmış, gerekli beklentiler geçmiş; gerçek isteğe bağlı noktalar ayrı izleniyor |
| M08-G18 | Çekirdek kapı | Çekirdek entegrasyon planı/koşucusu, kapı vakaları ve engelleyici hazırlık modeli doğrulanmış |
| M08-G19 | Devir | İncelenmiş bütünlük, geri dönüş, devir ve kesin kapsam sınırları teslim edilmiş |



---

<a id="paket-core-gate"></a>
### CORE_GATE — Çekirdek entegrasyon kapısı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W1/CORE_GATE-cekirdek-kapisi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W1 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | M00, H01, M01, M02, M03, M04, M05, M06, M07, M08 |
| Sonraki | F0-A, F1-A, F2-A, F3-A, F4-A, F5-A, F6-A, W2_GATE |
| Ortam | CPU (sahte sağlayıcılar, geçici DB) |
| Bayrak | Yok |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 0 / 24 / 12 |

#### Görevler (0)

Ayrı atomik görev satırı yoktur.
#### Test tanımları (24)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| CI01 | M00 → tüm paketler | Gerçek kabul edilmiş soy, kararlı özellik kimlikleri, izinsiz kaynak sapması yok |
| CI02 | M01 → M02 | Gerçek kimlik ve generation türleri çalışma zamanınca kabul edilir; geçersiz başvurular reddedilir |
| CI03 | M02 → M04 | Aynı oturum/tur/generation izi, iptal olayı korelasyonu ve güvenli üst veri |
| CI04 | Kuyruk doygunluğunda M02 → M04 | Gözlem düşse bile iptal yetkili kalır; sınırlı telemetri |
| CI05 | M03 → M02 | Aktif oturum değiştirilemez onaylı yapılandırma revizyonunu korur; yeni oturum yeni onaylı görüntüyü alır |
| CI06 | M03 → M05 | Sözlük etkinleştirmesi onaylı revizyonu kullanır; eski oturum görüntüsü kararlı |
| CI07 | M05 → M01 | Gerçek sözlük araması gerçek `EntityCandidate`'e eşlenir; bilinmeyen/belirsiz sessizce onaylanmaz |
| CI08 | M05 → M04 | Güvenli arama sayaçları ve revizyon; ham söz, özel tanımlayıcı veya metin sızıntısı yok |
| CI09 | M03 → M06 | Gerçek model tanımlayıcısı, cihaz yeteneği ve yapılandırma revizyonu kullanılır; desteklenmeyen profil reddedilir |
| CI10 | M06 → M04 | Gerçek zamanlayıcı kapsamlı kuyruk/kabul/kira metrikleri yayar; sahte cihaz gözlemi doğru etiketlidir |
| CI11 | M02 → M06 kuyrukta iptal | Kabulden önce iptal gönderimi engeller; gerçek çalışma zamanı ve zamanlayıcı uyumlu |
| CI12 | M02 → M06 çalışırken iptal | Mantıksal bayat sonuç reddedilir; kira sahte sağlayıcı bitene kadar tutulur; çift bırakma yok |
| CI13 | Bayat gözlem/OOM altında M06 | Gerçek kabul/kurtarma güvensiz işi reddeder veya politikaya göre karantinaya alır |
| CI14 | M01 → M07 | Gerçek `ToolReceipt` ve onay başvuruları; kısmi ASR korunan değişikliği yetkilendiremez |
| CI15 | M05 → M07 aday sınırı | Aday eşleşmesi kimlik doğrulamaz veya yetkilendirmez; doğrulanmış kaynak gerekir |
| CI16 | M02 → M07 iptal çiti | Kabulden önce iptal engeller; kabulden sonra bağımsız sonuçlandırma/uzlaştırma |
| CI17 | M07 yalıtılmış DB/idempotency | Eşzamanlı yinelenen talep ve yeniden başlatma en fazla bir yetkili commit edilmiş fikstür etkisi verir |
| CI18 | M07 → M04 | Kalıcı kısıtlı denetim kayıplı olay yolundan bağımsız; kişisel veri sızıntısı yok; denetim hatası gerekli yazmaları engeller |
| CI19 | M03 → M07 kip/revizyon | OFF/SHADOW/GUARDED politikası korunur; korumalı kipte açık geçiş veya gölgede çift yazma yok |
| CI20 | M02/M04/M06/M07 iki oturum yalıtımı | Oturumlar arası sonuç, kira, yetkisiz kaynak erişimi veya iz karışması yok |
| CI21 | M01/M02 sahte medya sınırı | Yanlış generation gönderimden önce reddedilir; gönderilmiş veri geri alınmış sayılmaz |
| CI22 | M00/M08 genel uyum | Güvenli eski istemci rotaları, arayüz eşlemesi, DB/yapılandırma ve protokol kontrolleri; boşluklar doğru kapsamlı |
| CI23 | M08 entegre hata tekrarı | Belirlenimci geç geri çağrı, denetim/gözlemci hatası ve temizlik; ek etki yok; kanıt yeniden üretilebilir |
| CI24 | Tüm paketler kapı doğrulayıcısı | Güncel kanıt, sayılar, zorunlu vakalar, sahiplik ve kalan ürün sınırları; eksik noktada hazırlık yok |

#### Kabul kapıları (12)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| CG00 | Paket kabulleri | M00–M08 ve H01 kabul edilmiş çalıştırma kimlikleri, hazırlık, zorunlu kapı durumları ve kanıt doğrulanmış |
| CG01 | Anlık görüntü | Entegre kaynak/fikstür/yapılandırma anlık görüntüsü ve izinli soy dondurulmuş; açıklanamayan sapma yok |
| CG02 | Kompozisyon | Tek sahiplik, uyumlu gerçek içe aktarmalar, test kompozisyonunda canlı yan etkili başlatma yok |
| CG03 | Paket testleri | CT/RT/CR/OB/LX/GPU/SEC/TH/HF zorunlu paketleri entegre anlık görüntüde çalışmış; sonuçlar özgün kimliklerle |
| CG04 | Sözleşme/yaşam döngüsü | M01/M02/M04 gerçek sözleşmeleri, yaşam döngüsü, korelasyon ve sınırlı gözlem uyumlu (CI02–CI04) |
| CG05 | Yapılandırma/sözlük | Yapılandırma ve sözlük revizyon/yetenek uyumu (CI05–CI09) |
| CG06 | Zamanlayıcı | Gerçek zamanlayıcı/çalışma zamanı/telemetri bütünleşmesi ve kira anlamı (CI10–CI13) |
| CG07 | Güvenlik | Gerçek güvenlik ve çalışma zamanı bütünleşmesi, denetim, idempotency ve kipler (CI14–CI19) |
| CG08 | Yalıtım ve hata | Yalıtım, sahte medya, koruma ve belirlenimci hata tekrarı (CI20–CI23) |
| CG09 | Regresyon | M00 özellik/API/arayüz/DB/yapılandırma regresyon eşlemesi uzlaştırılmış; çözülmemiş engelleyici regresyon veya güvensiz etkinleştirme yok |
| CG10 | Kapsam | Kanıt ve yürütme kapsamı doğrulanmış; sahte canlı/GPU/akustik kabul yok; CI01 ve CI24 tam |
| CG11 | İnceleme ve devir | Bağımsız inceleme, geri dönüş başvurusu ve F0-A devri onaylanmış; ürün kabulü ayrı kalır |



---

<a id="paket-f0-a"></a>
### F0-A — Ses girişi ve temel iyileştirme hattı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F0-A-ses-girisi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, M01, M02, M08 |
| Sonraki | F1-A, W2_GATE, F0-B |
| Ortam | CPU |
| Bayrak | `f0_pipeline_v2` (varsayılan kapalı) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 20 / 64 / 16 |

#### Görevler (20)

| Görev ID | Görev |
| --- | --- |
| F0-A.01 | Çekirdek kapı ön kontrolü |
| F0-A.02 | Giriş ve DSP envanteri |
| F0-A.03 | Sahiplik ve değişiklik tasarımı |
| F0-A.04 | Sözleşme eşlemesi |
| F0-A.05 | Biçim doğrulayıcı |
| F0-A.06 | PCM ve float dönüşümü |
| F0-A.07 | Oturum ve akış durumu |
| F0-A.08 | Ham DTMF köprüsü |
| F0-A.09 | Eski HPF adaptörü |
| F0-A.10 | Eski FFT adaptörü |
| F0-A.11 | Eski AGC/gate adaptörü |
| F0-A.12 | Durumlu yeniden örnekleyici |
| F0-A.13 | Örnek muhasebesi |
| F0-A.14 | Sınırlı çıkış dağıtıcısı |
| F0-A.15 | Yaşam döngüsü ve temizlik |
| F0-A.16 | Yapılandırma ve gözlem |
| F0-A.17 | Eski kod bütünleşmesi ve F1 noktası |
| F0-A.18 | Belirlenimci doğrulama |
| F0-A.19 | Regresyon ve bütünlük |
| F0-A.20 | Kabul ve devir |

#### Test tanımları (64)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| AI01 | Çekirdek kapı yok/NOT_RUN | Kaynak uygulaması yok, HOLD; eksik kanıt açık |
| AI02 | Çekirdek kapı başarısız veya soy/hash uyuşmazlığı | Yürütme engellenir; başarısız/bayat önkoşul raporlanır |
| AI03 | Kabul edilmiş kanıt ve yetkili fikstür ön kontrolü | Seçili çalıştırma kimlikleri ve kapsam kaydedilir; servis başlatılmaz |
| AI04 | Güvenli modül içe aktarma | CUDA/model/sağlayıcı başlatma, DB yazma veya ağ yok |
| AI05 | Geçerli 8 kHz mono PCM16, 160 örnek | Tam 320 bayt; doğru kaynak biçimi/akış |
| AI06 | Geçerli 16 kHz mono PCM16, 320 örnek | Tam 640 bayt; doğru sayı; hız tahmini yok |
| AI07 | Geçerli 48 kHz mono PCM16, 960 örnek | Tam 1920 bayt; doğru sayı |
| AI08 | Geçerli Float32 16/48 kHz, sonlu değerler | Örnek başına 4 bayt; kabul edilen biçim/profil |
| AI09 | Tek uzunluklu PCM16 bayt dizisi | Dönüşümden önce tipli ret; çıktı yok |
| AI10 | Beyan edilen sayı ile kısa/uzun yük | Ret; yalnız güvenli üst veri |
| AI11 | Sıfır/negatif/bool/aşırı büyük sayı veya taşma | Güvensiz ayırmadan önce ret; EOS ayrı |
| AI12 | Desteklenmeyen hız/kodlama/bayt sırası | Ret veya açık onaylı dönüşüm; tahmin yok |
| AI13 | Desteklenmeyen kanal / onaylı stereo fikstürü | Ret veya kesin downmix politikası; kanal başı sayı korunur |
| AI14 | Float32 NaN/+Inf/−Inf | DSP/nicelemeden önce ret; geçersiz çıktı yok |
| AI15 | PCM en küçük/en büyük/sıfır dönüşümü | −32768 → −1; 32767 → 32767/32768; 0 → 0 |
| AI16 | Aralık dışı sonlu float ve gidiş-dönüş | Profile göre ret/doyum; taşma veya işaret sarması yok; yuvarlama belgeli |
| AI17 | Gönderimden sonra değişen giriş tamponu | Sahipli yük değişmez; asenkron değiştirilebilir takma ad yok |
| AI18 | Açık son dolgu / `valid_sample_count` | Dolgu işaretli, gerçek konuşma sayılmaz; geçersiz sayılar reddedilir |
| AI19 | Aynı yerel akış indeksli iki oturum | Filtre/gate/yeniden örnekleyici durumu veya yük paylaşılmaz |
| AI20 | Bir oturumda iki yön veya akış | Bağımsız durum ve imleçler; küresel sıfırlama yok |
| AI21 | Yinelenen sıra veya örtüşen örnek aralığı | Açık ret; yinelenen örnek çıktısı yok |
| AI22 | Sırasız çerçeve ve boşluk | Sahip politikası, açık süreksizlik; sessiz uydurma süreklilik yok |
| AI23 | Yeni biçim dönemiyle hız değişimi | Eski durum belgeli biçimde boşaltılır/atılır; yeni durum ve hız geçerli |
| AI24 | Yeniden bağlanmadan sonra geç eski dönem çerçevesi | Bayat reddedilir; yeni akış kirlenmez |
| AI25 | Aktif akış sırasında yeni yapılandırma revizyonu | Sabitlenmiş durum değişmez; yalnızca onaylı yeni sınır revizyonu kullanır |
| AI26 | HPF/FFT/gate öncesi geçerli DTMF fikstürü | Mevcut ham algılayıcı özgün örnekleri/hızı alır |
| AI27 | Birincil DSP kapalı veya gate sesi sıfırlar | Ham DTMF kolu korunur; tek olay yolu |
| AI28 | Aktarım sinyali ve bant içi DTMF örtüşmesi (varsa) | Mevcut tekilleştirme politikası; ikinci iş gönderimi yok |
| AI29 | Ham kol tüketicisi değiştirmeye çalışır veya hata verir | Ana yük sağlam; tipli hata; sınırlı kaynak politikası |
| AI30 | Bypass ve eski profille sessizlik | Doğru örnek zaman çizgisi, sonlu değerler, gizli ek kazanç yok |
| AI31 | HPF dürtüsü parçalı ile tam referans | Filtre geçmişi korunur; onaylı sayısal tolerans |
| AI32 | HPF alçak/yüksek frekans fikstürü | Gerçek hızda mevcut yanıt/katsayılar doğrulanır; yeniden ayar yok |
| AI33 | Çerçevelere bölünmüş FFT penceresi | Eski örtüşme/durum korunur; ek başlangıç sıfırlaması yok |
| AI34 | Mevcut gürültü bastırıcıdan seed'li gürültü fikstürü | Sonlu çıktı ve tabanla tanımlı yanıt; gerçek ASR iddiası yok |
| AI35 | AGC düşük/yüksek genlik fikstürü | Mevcut kazanç ayarı ve durumu korunur; taşma yok |
| AI36 | Gürültü gate sınırı ve bypass | Mevcut anlam; sıfırlama örnek silme değildir |
| AI37 | Kapalı aşama / önceden işlenmiş giriş | Tam olarak bir rota; çift DSP/yeniden örnekleme yok; bayraklara uyulur |
| AI38 | Mevcut aşama kontrollü istisna fırlatır | Açık güvenli sonuç; uydurma ses veya onaysız geri düşme yok |
| AI39 | 8→16 kHz ardışık giriş | Oran 2, beyan edilen gecikme/boşaltma politikası, geçerli çıkış hızı/sayısı |
| AI40 | 48→16 kHz ardışık giriş | Oran 1/3; boşaltmadan sonra kesin süre muhasebesi |
| AI41 | 16→16 kHz özdeş hız yolu | Gereksiz filtre yok; yalnız gerekli biçim dönüşümü |
| AI42 | Düzensiz küçük ve büyük parçalar (1 örnek dahil) | Durumlu çıktı sürekli referansla onaylı toleransta eşleşir |
| AI43 | Uzun rasyonel yeniden örnekleme fikstürü | Blok başı yuvarlama kayması birikmez; açık son sayı/tolerans |
| AI44 | 1 kHz geçirme bandı, DSP bypass | Kazanç beyan edilen toleransta; gecikme hariç |
| AI45 | 48 kHz girişte 12 kHz durdurma bandı | Kenar yumuşatma önceden beyan edilen ölçütü karşılar; çalıştırılmadan ölçüm iddiası yok |
| AI46 | Ek eski desteklenen hız/kanal profili | Onaylı adaptörle korunur; yoksa açıkça desteklenmiyor |
| AI47 | EOS kuyruğu ve ikinci EOS | Geçerli kuyruk bir kez; çift boşaltma/dolgu/düşürme yok; defter uzlaşır |
| AI48 | Sıfır çıktılı ara yeniden örnekleyici çağrısı | Geçerli tamponlanmış sonuç; sahte boş veri çerçevesi yok |
| AI49 | Giriş/çıkış akış eşlemesi ve örnek ofseti | Çıkış ofsetleri 16 kHz alanında; bağımsız sıra; doğru süre |
| AI50 | Geçerli zaman damgası ile eksik yakalama zamanı | Doğru saat alanı; uydurma zaman damgası veya saatler arası çıkarma yok |
| AI51 | Uçuşta çerçeveyle dolu sınırlı kuyruk | Aşırı taahhüt veya sessiz düşürme yok; tipli aşırı yük ve doğru defter |
| AI52 | Medya kuyruğu doluyken DTMF/kontrol | Mevcut kontrol yolu çoğaltılmaz veya süresiz aç kalmaz |
| AI53 | İşçi çalışırken kapanış | Mantıksal çit bayat çıktıyı reddeder; kira gerçek bitişe/karantinaya kadar |
| AI54 | Yeni konuşma gelirken çıkış generation'ı iptali | Giriş akışı yetkili olarak sürer; yeni müşteri konuşması atılmaz |
| AI55 | Yinelenen geri çağrı, kısmi başlatma hatası, tekrar kapanış | Tam bir kez bırakma; negatif defter, sızıntı veya izlenmeyen durum yok |
| AI56 | Gözlemci istisnası / telemetri taşması | Kritik ses yolu durmaz; güvenli gözlenen kayıp durumu |
| AI57 | Bilinen analitik örneklerle RMS, tepe, kırpılma | Doğru sonlu metrikler; sessizlikte doğrusal sıfır/dBFS yok; geçerli payda |
| AI58 | Sahte saatle M04 zamanlama fikstürü | Beyan edilen sınırlar ve birimler, gerçek blok süresi; gerçek p95 çıkarımı yok |
| AI59 | İzdüşümde yük ve DTMF gizli işareti | Günlük/kanıt/`repr`'de ham ses/rakam/müşteri/gizli bilgi yok |
| AI60 | Sahte F1 tüketicisi değişken çıkış blokları alır | M01 16 kHz mono sözleşmesi, sıralı ofsetler; VAD/pencere mantığı yok |
| AI61 | Eski web/telefon yolu altın tekrarı | Genel yük, işleyiciler, varsayılanlar, kontrol anlamı değişmez; yalnız seçili yol |
| AI62 | Çoklu akış, karışık 8/16/48 kHz ve kopmalar | Belirlenimci yalıtım, sınırlı durum, uzlaşan örnek defteri |
| AI63 | Etkilenen mevcut test ve API/arayüz/yapılandırma regresyonu | Gerçek M00 özellik eşlemesi; yeni regresyon yok; izinsiz yol değişikliği yok |
| AI64 | Kanıt bütünlüğü, kapsam ve geri dönüş provası | Gerçek test durumları/hash başvuruları; F1-A devri yalnızca kabulde; canlı etkinleştirme yok |

#### Kabul kapıları (16)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F0-A-G00 | Ön kontrol | M00–M08 ve CORE_GATE CG00–CG11 PASS; kaynak soyu; açık F0-A onayı |
| F0-A-G01 | Tek cephe | Tek F0 cephesi, onaylı dosya/sembol kapsamı, güvenli içe aktarma, ikinci çalışma zamanı/DSP yok |
| F0-A-G02 | Taban eşlemesi | Gerçek taban giriş/DTMF/DSP eşlemesi ve M01 sözleşme bütünleşmesi |
| F0-A-G03 | Giriş profilleri | Geçerli 8/16/48 kHz profilleri; güvenli kodlama/boyut/kanal/sonluluk doğrulaması |
| F0-A-G04 | Dönüşüm | PCM/float dönüşümü, tampon sahipliği, açık geçerli örnek anlamı |
| F0-A-G05 | Durum yalıtımı | M02 akış/oturum durumu, sıra/dönem ve M03 görüntü yalıtımı |
| F0-A-G06 | DTMF | Ham DTMF yolu korunmuş, yinelenen olay gönderimi yok; kontrollü fikstür kanıtı |
| F0-A-G07 | Eski DSP | Eski HPF/FFT/AGC/gate ayarları ve sırası korunmuş; bypass/hata davranışı belgeli |
| F0-A-G08 | Yeniden örnekleme | Belgeli gecikme, kenar yumuşatma, parça/boşaltma testleriyle durumlu 16 kHz mono |
| F0-A-G09 | Muhasebe | Örnek muhasebesi ve boşluk/EOS politikası; beyan edilen normal kapsamda sessiz kayıp yok |
| F0-A-G10 | Kabul ve temizlik | Sınırlı kabul, temizlik ve bayat çitleme; tam bir kez kaynak bırakma |
| F0-A-G11 | Gözlem | M04 güvenli telemetri, zamanlama sınırı, gizlilik ve gözlemci yalıtımı |
| F0-A-G12 | F1 noktası ve uyum | Gerçek M01 çerçeveleriyle F1 noktası; onaylı eski tel/API/arayüz/yapılandırma uyumu |
| F0-A-G13 | Test kanıtı | AI01–AI64 gerçek eşlenmiş yürütme kanıtı; atlanan zorunlu veya uydurma sonuç yok |
| F0-A-G14 | Regresyon | Etkilenen M00 ve temel regresyon, izinli kaynak bütünlüğü, incelenebilir geri dönüş |
| F0-A-G15 | Devir | İncelenmiş F1-A/F0-B/F6-A devri; hazırlık açık; canlı etkinleştirme ayrı kalır |



---

<a id="paket-f1-a"></a>
### F1-A — VAD, ön kayıt ve akustik konuşma sonu

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F1-A-vad-endpoint.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F0-A, M02 |
| Sonraki | F2-A, W2_GATE, F1-B |
| Ortam | CPU (Silero gerçek modeli yalnızca `@pytest.mark.gpu`/yerel testlerde; birim testleri sahte VAD ile) |
| Bayrak | `f1_pipeline_v2` (varsayılan kapalı; `off / shadow / strict`) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 22 / 72 / 18 |

#### Görevler (22)

| Görev ID | Görev |
| --- | --- |
| F1-A.01 | Çekirdek/F0 ön kontrolü |
| F1-A.02 | Mevcut VAD envanteri |
| F1-A.03 | Sahiplik ve geçiş tasarımı |
| F1-A.04 | M01 sözleşme eşlemesi |
| F1-A.05 | Çerçeve senkronizörü |
| F1-A.06 | Akış kabulü ve EOS |
| F1-A.07 | Silero yetenek denetimi |
| F1-A.08 | VAD durum yalıtımı |
| F1-A.09 | Birleşik lookback |
| F1-A.10 | Aday başlangıç |
| F1-A.11 | Histerezis durum makinesi |
| F1-A.12 | Akustik endpoint |
| F1-A.13 | Söz sınırları |
| F1-A.14 | Örnek muhasebesi ve süreklilik |
| F1-A.15 | Atomik sonlandırma ve tur devri |
| F1-A.16 | Sınırlı tamponlar ve temizlik |
| F1-A.17 | Yapılandırma ve telemetri |
| F1-A.18 | Eski kod bütünleşmesi |
| F1-A.19 | Belirlenimci testler |
| F1-A.20 | Regresyon ve kanıt |
| F1-A.21 | Geri dönüş provası |
| F1-A.22 | Kabul ve devir |

#### Test tanımları (72)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| VA01 | Eksik veya bayat çekirdek kapı | HOLD; kaynak yazma yok |
| VA02 | F0-A kapısı veya devri yok | HOLD; kesin önkoşul belirtilir |
| VA03 | Ağ/model yükleme yasakken F1 içe aktarma | Örtük indirme, işçi veya çıkarım yok |
| VA04 | M01 eşlemesi ve yanlış şema sürümü | Kabul edilen sürüm çalışır; uyumsuz sürüm reddedilir |
| VA05 | 16 kHz'te 512 geçerli f32 örnek | Bir pencere, eşleşen ofsetler, dolgu yok |
| VA06 | 5 × 320 geçerli örnek | Üç pencere, 64 kalan, kayıp yok |
| VA07 | 1/160/800/1023 örneklik değişken bloklar | Ardışık referansla aynı tam pencereler |
| VA08 | PCM16 sınırları −32768, 0, 32767 | Doğru f32 ölçeği; taşma veya çift normalizasyon yok |
| VA09 | Yanlış hız/kanal/kodlama | Ret; VAD çağrısı yok |
| VA10 | NaN/Inf, geçersiz bayt uzunluğu/sayı | Güvensiz ayırmadan önce ret |
| VA11 | Yinelenen sıra ve örtüşen ofset | Tekrar işleme veya durum ilerlemesi yok |
| VA12 | Kabul edilen örnek ofsetlerinde boşluk | Açık süreksizlik/sıfırlama; çıkarılmış sessizlik yok |
| VA13 | Yeni dönemden sonra eski dönem çerçevesi | Yeni durum bozulmadan ret |
| VA14 | Boş veri, sonra açık EOS | Boş geçersiz; EOS tam bir kez işlenir |
| VA15 | 73 örneklik kuyrukla EOS | Yalnız model için onaylı dolgu veya açık sınıflanmamış kuyruk; gerçek sayı korunur |
| VA16 | Sonlandırmadan sonra tekrarlanan EOS | İkinci boşaltma/sonlandırma yok |
| VA17 | Durumlu sahte VAD, yalıtılmış A sonra B referansları | Akış başına belirlenimci yörüngeler |
| VA18 | Araya girmiş A/B pencere dizileri | Akış başı skor/durum yalıtılmış referanslarla eşit |
| VA19 | B aktifken A sıfırlanır/kapanır | B durumu ve çıktısı değişmez |
| VA20 | Aynı akışta yeni tur | Yinelemeli/bağlam durumu korunur |
| VA21 | Giriş sırasında çıkış generation iptali | Giriş sürer; VAD sıfırlanmaz |
| VA22 | Aynı akışta eşzamanlı gönderilen iki pencere | Seri sıra; yarış/durum yeniden sıralaması yok |
| VA23 | VAD arka ucunda güvenli durum yalıtım API'si yok | Açık HOLD; paylaşılan durum kestirmesi yok |
| VA24 | Sağlayıcı skoru NaN, >1 veya istisna | Açık hata; uydurma sessizlik/başlangıç yok |
| VA25 | Uçuştaki yerel iş, sonra akış iptali | Bayat geri çağrı reddedilir; kira gerçek bitişe kadar |
| VA26 | 320 ms geçerli önceki geçmiş, sonra uygun başlangıç | Gerçek ön kayıt 5120 örnek, kesin kaynak aralığı |
| VA27 | İlk yüksek VAD penceresi içinde ilk işaret | İşaret onaydan önce korunur, bir kez |
| VA28 | Akış başında başlangıç | Ön kayıt sıfır veya mevcut gerçek sayı; yapay sıfır yok |
| VA29 | 2 pencere sonra onaylanan aday | Başlangıç ilk aday penceresinde kalır; 64 ms kırpılmaz |
| VA30 | Bir yüksek pencere sonra düşük | Aday reddedilir; tur/final gönderilmez |
| VA31 | Reddedilen adaydan sonra gerçek başlangıç | Doğru geçmiş yeniden kullanılır; yinelenen örnek yok |
| VA32 | Geçmiş kapasitesinde halka sarması | Doğru sıralı dilim; bayat dizi takma adı yok |
| VA33 | Önceki sonlandırılmış aralık ve yeni başlangıç | Katı rotada istenmeyen örtüşme/yineleme yok |
| VA34 | Aday sabitleme + tam geçmiş kapasitesi | Sınırlı geçmiş veya açık hata; sessiz üzerine yazma yok |
| VA35 | IDLE'da skor 0,59 sonra 0,60 | İlki aday değil; başlangıçta eşitlik geçerli |
| VA36 | ACTIVE'de skor 0,36 sonra 0,35 | İlki sürer; bitişte eşitlik sessizliği başlatır |
| VA37 | Aktif konuşmada 0,36–0,59 salınımı | Tekrarlı başlat/bitir çırpınması yok |
| VA38 | Aday yüksek, sonra orta, sonra yüksek | Ardışık onay sıfırlanır; erken başlangıç yok |
| VA39 | İki ardışık yüksek pencere | Tek `SPEECH_START`; spekülatif tur ayrımı yok |
| VA40 | Konuşmadan sonra 9 düşük pencere | 288 ms'de sonlanmaz |
| VA41 | Konuşmadan sonra 10 düşük pencere | 320 ms'de akustik sonlandırma; tek final |
| VA42 | 9 düşük pencereden sonra konuşma döner | Bekleyen sessizlik iptal; aynı söz |
| VA43 | 320 ms profilde 450/800 ms gerçek sessizlik | Belgelendiği gibi akustik bölme; anlamsal tamamlanma iddiası yok |
| VA44 | 10 düşük pencere, post-roll 160 ms | Kesim düşük_başlangıç + 2560'ta; ek bekleme yok; kuyruk hesaplanır |
| VA45 | Önceki kesimden sonra yeni başlangıç | Uygun artık geçmiş; sonlandırılmış örtüşme yok |
| VA46 | Post-roll > sessizlik endpoint'i olan profil | Katı profil reddedilir |
| VA47 | Eşit eşikli veya NaN süreli profil | Etkinleşmeden önce ret |
| VA48 | Akış aktifken yayımlanan yapılandırma revizyonu | Mevcut görüntü korunur; yeni akış onaylı revizyonu kullanır |
| VA49 | Sürekli konuşma 320000 örnek sınırını aşar | Ön kayıt dahil kesin sert kesim; `MAX_DURATION` |
| VA50 | Sert sınır VAD penceresi içine düşer | Kesin gerçek örnek kesimi; kalan hesaplanır |
| VA51 | Sert sınır ile sessizlik kesimi çakışır | Belirlenimci belgeli öncelik; tek final |
| VA52 | Azami süre kesiminden sonra sürekli konuşma | Yeni aday/segment mümkün; yinelenen ses veya sahte sessizlik yok |
| VA53 | Geçerli düşük skorlu ses gelirken konuşma yok | Boşta politikası; boş söz veya STT işi yok |
| VA54 | Takılma bekçisi süresince çerçeve yok | Açık giriş takılması; örnek imleci değişmez |
| VA55 | Aktif konuşmada düzgün EOS | Gerçek kuyruk ve EOS nedeniyle en fazla bir onaylı final |
| VA56 | Aktif konuşmada kopma veya iptal | İstenmeyen tur/gönderim yok; kaynaklar bırakılır veya karantina |
| VA57 | EOS ile akustik geri çağrı yarışı | Tek sonlandırma talebi, en fazla bir devir |
| VA58 | Yinelenen final geri çağrısı | Aynı sonlandırma kimliği; ek tur yok |
| VA59 | Atomik devirden önce M02 iptali | Kabul edilmiş final yok; güvenli kira bırakma |
| VA60 | Kapanıştan önce kabul edilen final | Kabul makbuzu korunur; yinelenen devir yok; aşağı akış iptali M02'ye göre |
| VA61 | F2 kuyruğu dolu | Açık geri basınç; sınırlı bellek; spekülatif tur ayrımı yok |
| VA62 | Devir denemesinden sonra tüketici hata fırlatır | Sonuç/sahiplik belgelenir; kör yinelenen gönderim yok |
| VA63 | Kabulden sonra üretici ndarray'i değiştirilir | Sahipli değiştirilemez örnekler değişmez |
| VA64 | Tekrarlı aç/kapa ve başarısız çıkarım | İdempotent temizlik; sızan durum/kira yok |
| VA65 | Karışık DTMF ve konuşma fikstürü | Ham F0 DTMF yolu değişmez; ek rakam gönderimi yok |
| VA66 | Telemetri abonesi hatası/taşması | Akustik karar ve final devri etkilenmez |
| VA67 | Olay eklerine kişisel veri ve ham ses enjeksiyonu | Güvenli izdüşüm reddeder/maskeler; ham içerik günlüğü yok |
| VA68 | Eksik yakalama saati, yabancı saat alanı | Gecikme `null`; saatler arası çıkarma yok |
| VA69 | Eski STT sınırı sonlandırılmış veriyi kabul eder | Yinelenen kırpma/yeniden örnekleme yok; API/davranış korunur |
| VA70 | `off`/`strict`/`shadow` kip seçimi | Tam olarak bir aktif çıkış; gölge yan etkisiz; varsayılanlar korunur |
| VA71 | M00 özellik regresyonu ve ilgili F0/M02/M01 testleri | Onaysız regresyon yok; DTMF/kesme geri çağrı yolları korunur |
| VA72 | Geri dönüş, kanıt ve hazırlık doğrulaması | İncelenmiş ters değişiklik; kullanıcı işi kaybı yok; hazırlığı yalnız geçerli kanıt belirler |

#### Kabul kapıları (18)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F1-A-G00 | Ön kontrol | CG00–CG11 ve F0-A-G00…G15 kabul, M02 uyumu ve onay |
| F1-A-G01 | Tek sahip | Akış başına tek aktif bölümleme sahibi, güvenli içe aktarma, izin listesi |
| F1-A-G02 | Sözleşme | Gerçek M01/F0-A sözleşme eşlemesi ve katı giriş doğrulaması |
| F1-A-G03 | Senkronizör | 512 pencere senkronizörü, değişken parçalar, gerçek örnek korunumu |
| F1-A-G04 | Silero yalıtımı | Kurulu arayüzle desteklenen, belirlenimci adaptör testleriyle doğrulanmış yalıtım stratejisi; güvensiz özel durum kestirmesi yok |
| F1-A-G05 | Durum yaşam döngüsü | Akış başı durum yaşam döngüsü, sıra ve bayat geri çağrı güvenliği |
| F1-A-G06 | Lookback | Tek lookback sahibi, aday ön kaydı ve ilk işaretin korunması |
| F1-A-G07 | Histerezis | Histerezis ve başlangıç onayının belirlenimci davranışı |
| F1-A-G08 | Endpoint | Akustik endpoint, dönen konuşma ve gerçek post-roll anlamı |
| F1-A-G09 | Sınırlar | Sert süre sınırı, EOS, boşta/takılma ve açık süreksizlik |
| F1-A-G10 | Devir | M02 atomik devri; tek söz/tur teslimi; iptal ayrımı |
| F1-A-G11 | Kaynaklar | Sınırlı tampon/görev sahipliği, temizlik ve geri basınç |
| F1-A-G12 | Yapılandırma ve gözlem | M03 görüntüsü ve M04 güvenli kapsam duyarlı gözlem |
| F1-A-G13 | Uyum | Eski uyum ve ham DTMF yolu korunmuş; yeni kesme etkisi yok |
| F1-A-G14 | Test kanıtı | VA01–VA72 gerçek yapısal test kanıtı; tüm zorunlular çalıştırılmış, atlanan PASS sayılmamış |
| F1-A-G15 | Regresyon | Etkilenen M00 özellik regresyonları ve ilgili çekirdek/F0 testleri incelenmiş |
| F1-A-G16 | Bütünlük | Kaynak bütünlüğü, incelenmiş geri dönüş provası, bağımsız kanıt doğrulaması |
| F1-A-G17 | Devir | F2-A/F1-B/F1-C devri tam; hazırlık ve ertelenen akustik/donanım kapsamı açık |



---

<a id="paket-f2-a"></a>
### F2-A — Final ASR ve ham transkript

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F2-A-final-asr.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F1-A, M05, M06 |
| Sonraki | F3-A, W2_GATE, F2-B |
| Ortam | CPU (gerçek Whisper yalnızca `@pytest.mark.gpu` testlerde; birim testleri sahte sağlayıcıyla) |
| Bayrak | `f2_pipeline_v2` (varsayılan kapalı; `off / shadow / strict`) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 22 / 72 / 18 |

#### Görevler (22)

| Görev ID | Görev |
| --- | --- |
| F2-A.01 | Çekirdek/F1/M05/M06 ön kontrolü |
| F2-A.02 | Tanıma envanteri |
| F2-A.03 | Sahiplik ve geçiş tasarımı |
| F2-A.04 | Sözleşme eşlemesi |
| F2-A.05 | Giriş doğrulaması |
| F2-A.06 | Yük oluşturma |
| F2-A.07 | Söz kabulü |
| F2-A.08 | Yapılandırma ve model bağlama |
| F2-A.09 | M05 eski hotword köprüsü |
| F2-A.10 | M06 istek oluşturucu |
| F2-A.11 | Whisper adaptörü |
| F2-A.12 | Sağlayıcı tamamlanma toplayıcısı |
| F2-A.13 | Ham transkript koruması |
| F2-A.14 | Segment ve güven üst verisi |
| F2-A.15 | Açık tanıma sonuçları |
| F2-A.16 | Muhafazakâr M05 varlık adayları |
| F2-A.17 | Final sonuç birleştirme |
| F2-A.18 | Atomik sonuç kabulü |
| F2-A.19 | Yaşam döngüsü ve telemetri |
| F2-A.20 | Eski kod/F3 noktası |
| F2-A.21 | Belirlenimci test ve regresyon |
| F2-A.22 | Kabul ve devir |

#### Test tanımları (72)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| AS01 | Çekirdek kapı veya onay yok | Kaynak değişikliğinden önce HOLD |
| AS02 | Bayat F1-A/M05/M06 kabul bildirimi | Belirli tutarsızlıkla HOLD |
| AS03 | Yalnız CPU'lu yalıtılmış ortamda F2 içe aktarma | Model yükleme, ağ veya GPU başlatma yok |
| AS04 | Kabul edilmiş M01 sözleşme gidiş-dönüşü | Paylaşılan şema ve kimlikler korunur; yinelenen tanım yok |
| AS05 | Geçerli sonlandırılmış 16 kHz float32 mono söz | Talep edilebilir; kesin aralık korunur |
| AS06 | Geçerli 16 kHz PCM16 LE fikstürü | Gerekirse doğru sınırlı float dönüşümü |
| AS07 | PCM16 uçları −32768, 0, 32767 | −1, 0, 32767/32768; kırpma sarması yok |
| AS08 | Final olmayan söz veya aday `SpeechEvent` | Çıkarım gönderimi yok |
| AS09 | EOS üst verili boş ses | Uydurma konuşma veya otomatik OK yok |
| AS10 | Tek PCM bayt sayısı, tutarsız çerçeve sayısı | Sağlayıcıdan önce ret |
| AS11 | NaN/Inf veya desteklenmeyen kodlama | Güvenli ret |
| AS12 | F1 sözleşmesi 16 kHz mono isterken 8k/48k veya stereo | Ret; ikinci yeniden örnekleme/downmix yok |
| AS13 | Onaysız boşluklu ardışık olmayan örnekler | Ret; sessiz birleştirme yok |
| AS14 | Ön/son kayıt ve gerçek bitiş örneği fikstürü | Kesin giriş örnekleri korunur; ikinci kırpma yok |
| AS15 | Yapılandırılmış sınırı aşan boyut/süre | Sınırsız kopyadan önce ret |
| AS16 | Kabulden sonra değişen çağıran tamponu | Sağlayıcı girdisi değişmez |
| AS17 | Yanlış oturum/akış/dönem/tur | Zamanlayıcıdan önce kabul reddi |
| AS18 | Aynı sözün yinelenen gönderimi | Tek mantıksal talep ve tek GPU isteği |
| AS19 | Aynı söz kimliği, değişen üst veri/yük | Çakışma; ikinci tanıma değil |
| AS20 | Bariyerle eşzamanlı talepler | Tam olarak bir kabul edilmiş talep |
| AS21 | Oturum başı/küresel iş sınırı doldu | Açık sınırlı kabul sonucu; görev sızıntısı yok |
| AS22 | Aynı yerel söz kimlikli iki oturum | Bağımsız kapsamlı talepler |
| AS23 | Önceki finalden sonra geç yineleme | İkinci gönderim veya teslim yok |
| AS24 | Eski ayarların M03 profiline eşlenmesi | Mevcut etkin dil, beam, koruma değerleri korunur |
| AS25 | İstek kuyruktayken yapılandırma değişir | Sabitlenmiş görüntü korunur |
| AS26 | Eksik/desteklenmeyen model revizyonu veya yeteneği | Açık erişilemez/HOLD; sessiz model değişimi yok |
| AS27 | Eski hotword listesi ve sınır/TTL fikstürü | Aynı etkin sıralı liste ve seçim anlamı |
| AS28 | İş çalışırken M05 görüntüsü değişir | Adaylar için özgün görüntü kullanılır |
| AS29 | Olası hotword girdisinde kişisel veri | Küresel/müşteri hotword sızıntısı yok |
| AS30 | M06'ya geçerli final iş isteği | Doğru kapsam, revizyon, son tarih ve maliyetle P1 |
| AS31 | Zamanlayıcı `WAITING` ile `ADMITTED` | Kuyruk makbuzu yürütmeyle karıştırılmaz |
| AS32 | M06 reddetti/süresi doldu/erişilemez | Güvenli sonuç; yerel atlama yok |
| AS33 | Paylaşılan mevcut modele iki istek | M06 otoritesi ve tek tutamaç korunur |
| AS34 | Sağlayıcı `transcribe` tembel üretici döndürür | Kira dönüşte değil, yineleme boyunca tutulur |
| AS35 | Üretici ilk segmentten sonra hata fırlatır | OK kısmi final yok; gerçek terminal kanıt veya karantina |
| AS36 | Yineleyici segment/metin bütçesini aşar | Güvenli durdurma; sınırsız ayırma yok; kira terminal kanıta kadar |
| AS37 | Yerel yineleme sırasında işbirlikçi iptal | Bayat sonuç yok; ödünç tampon ve kira güvenli olana kadar tutulur |
| AS38 | Sağlayıcı terminal geri çağrısını iki kez verir | Tek tamamlanma; çift bırakma yok |
| AS39 | Sağlayıcı tamamlanması doğrulanamıyor | UNKNOWN/karantina; normal diyalog yok |
| AS40 | Yerel sağlayıcıdan OOM | Yalnız M06 kurtarma politikası; kör yerel yeniden deneme yok |
| AS41 | Baştaki boşluklu ve noktalamalı çoklu sıralı segmentler | Ham metin harfi harfine birleştirilir |
| AS42 | Türkçe I/İ/ı/i, aksanlar ve ayrışık karakterler | Ham kod noktaları değişmez |
| AS43 | Eski `.strip()`/filtrelenmiş izdüşüm | Geçmiş genel dizgi davranışı korunur; ham değişmez |
| AS44 | Tekrarlı sözcükler ve ASR yazım hatası | Sessiz düzeltme veya tekilleştirme yok |
| AS45 | Geçerli segment zaman damgaları | Açık göreli başlangıç ve birimler; doğru sınırlar |
| AS46 | Negatif, NaN, ters veya aralık dışı zaman damgaları | Ret veya açık güvenli durumla isteğe bağlı üst veri atlanır |
| AS47 | Eksik sözcük/zaman damgası/dil bilgisi | Şemaya göre `null` veya yok; uydurma değer yok |
| AS48 | Negatif ortalama log-olasılık | Ham puan olarak korunur, olasılık değil |
| AS49 | Geçerli `no_speech_prob` ve geçersiz sonlu olmayan puan | Geçerli puan tipli; bozuk puan kabul edilmez |
| AS50 | Kalibre güven üst verisi yok | `confidence` `null` veya yalnız yerel tipli kanıt |
| AS51 | Boş/yalnız boşluklu sağlayıcı sonucu | `NO_SPEECH` veya açık kabul edilmiş OK dışı sonuç |
| AS52 | Mevcut konuşma yok/logprob/sıkıştırma reddi | Koruma anlamı korunur; uydurma metin yok |
| AS53 | Geçerli tam onaylı M05 varlık eşleşmesi | Ham aralıklı aday, katalog UNVERIFIED |
| AS54 | Belirsiz onaylı takma ad | Sınırlı alternatifler; onaylı doğru seçilmez |
| AS55 | Bilinmeyen araç adı veya onaysız takma ad | Zorla düzeltme/etkinleştirme yok |
| AS56 | Korumalı plaka, motor kodu, sayısal yıl veya fiyat | Yeniden yazma veya yanlış alt dizgi eşleşmesi yok |
| AS57 | Ham metinde Unicode aralık ofseti | Yarı açık kod noktası ofsetleri ham alt dizgiyle tam eşleşir |
| AS58 | M05 görüntüsü eksik/erişilemez | Açık güvenli politika sonucu; uydurma revizyon yok |
| AS59 | Geçerli fikstürden M01 final `ASRResult` | FINAL, kesin söz ve tur başvuruları, değiştirilemez varlıklar |
| AS60 | Çağıran PARTIAL'ı final olarak göndermeye çalışır | Ret; normal F3 teslimi yok |
| AS61 | Zamanlayıcı kabulünden önce iptal | Yerel yürütme yok; güvenli giriş temizliği |
| AS62 | Gönderimden önce kuyruktaki işin iptali | M06 işi çıkarır; bayat tamamlanma teslim edilmez |
| AS63 | Yerel çıkarım sürerken tur geçersiz kılınır | Sonuç çitlenir; yürütme kirası terminale kadar |
| AS64 | Sonuç oluşturma ile kuyruğa ekleme arasında bariyerli iptal | Atomik ret; bayat kuyruk ekleme yok |
| AS65 | Kuyruğa eklendikten sonra, tüketimden önce iptal | Tüketici çiti bayat çıktıyı düşürür |
| AS66 | İlgisiz oynatma generation'ı iptal edilir | Güncel uygun giriş tanıması yalnız generation yüzünden iptal edilmez |
| AS67 | Dolu/kapalı aşağı akış kuyruğu ve oturum kapanışı | Açık ret/geri basınç; sızıntı veya sahte başarı yok |
| AS68 | Aynı saat ve saatler arası zamanlama üst verisi | Doğru metrik sınırları; alanlar arası geçersiz fark bilinmiyor |
| AS69 | M04 kuyruk taşması veya istisnası | ASR yaşam döngüsü ve iptal bağımsız kalır |
| AS70 | Transkript, ses, hata ve hotword'lerde kişisel veri işareti | Günlük, iz, metrik veya kanıtta sızıntı yok |
| AS71 | Eski ile isteğe bağlı katı rota, sahte diyalog tüketicisi | Tek teslim; eski genel sözleşme ve taban özellikleri korunur; gölge yan etkisi yok |
| AS72 | Entegre F1-A fikstürü → gerçek F2-A + M02/M05/M06 → sahte F3, geri dönüş provası | Doğru final devri, iptal ve uyum; dış yazma veya gerçek model yok |

#### Kabul kapıları (18)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F2-A-G00 | Ön kontrol | CG00–CG11, F0-A/F1-A, M05/M06 kabul edilmiş; güncel anlık görüntü uyumlu; onay var |
| F2-A-G01 | Tek otorite | Tek ASR/model otoritesi, incelenmiş kapsam, güvenli içe aktarma, üretimde sahte yok |
| F2-A-G02 | Giriş sınırı | Gerçek M01/F1-A/M02 eşlemesi ve sonlandırılmış giriş sınırı doğrulanmış |
| F2-A-G03 | Doğrulama | Biçim/örnek/sınır/yük doğrulaması ve değiştirilemez sahiplik |
| F2-A-G04 | Kabul | Atomik kapsamlı talep, tekilleştirme ve sınırlı kuyruk |
| F2-A-G05 | Varsayılanlar | M03 görüntüsü ve mevcut çözücü/hotword varsayılanları korunmuş |
| F2-A-G06 | GPU | Her katı GPU yolu M06 kabulünü ve tek mevcut model tutamacını kullanır |
| F2-A-G07 | Tamamlanma | Tembel yineleyici ve tamamlanma anlamı kaynak/API denetimi ve enjekte testlerle kanıtlanmış; erken kira bırakma yok |
| F2-A-G08 | Ham metin | Harfi harfine ham transkript, segmentler ve ayrı eski izdüşüm doğrulanmış |
| F2-A-G09 | Dürüst sonuç | Güven/dil üst verisi ve açık sonuçlar doğru; sahte konuşma yok |
| F2-A-G10 | Adaylar | M05 muhafazakâr adaylar, ham aralıklar, korumalı yeniden yazma yok, belirsizlik güvenli |
| F2-A-G11 | Final sonuç | Değiştirilemez final M01 `ASRResult`; PARTIAL veya çıkarılmış yetki yok |
| F2-A-G12 | Çit | M02 bayat sonuç reddi, atomik ekleme/tüketim ve temizlik doğrulanmış |
| F2-A-G13 | Gözlem | M04 kapsamlı ölçümler ve gizlilik; telemetri hatası yalıtılmış |
| F2-A-G14 | Test kanıtı | AS01–AS72 gerçek kanıtla çalıştırılmış ve geçmiş |
| F2-A-G15 | Regresyon | M00 özellik/API regresyonu ve önceki kabul edilmiş test uyumu |
| F2-A-G16 | Bütünlük | Kaynak bütünlüğü ve geri dönüş provası; izinsiz değişiklik yok |
| F2-A-G17 | Devir | F3-A/F2-B/F2-C devri incelenmiş; yapısal ile donanım hazırlığı ayrımı açık |



---

<a id="paket-f3-a"></a>
### F3-A — Diyalog durumu, slotlar ve korumalı iş akışı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F3-A-diyalog-durumu.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F2-A, M07 |
| Sonraki | F4-A, W2_GATE, F2-B, F3-B, F1-C |
| Ortam | CPU, geçici DB, sahte LLM ve sahte sağlayıcı |
| Bayrak | `f3_pipeline_v2` (varsayılan kapalı) + M07 Supervisor kipi (`OFF / SHADOW / GUARDED`) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 80 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F3-A.01 | Çekirdek/F2/M07 ön kontrolü |
| F3-A.02 | Diyalog ve etki envanteri |
| F3-A.03 | Sahiplik ve geçiş |
| F3-A.04 | Sözleşme eşlemesi |
| F3-A.05 | Giriş kabulü |
| F3-A.06 | Bağlam yöneticisi |
| F3-A.07 | Slot kataloğu ve doğrulama |
| F3-A.08 | Slot revizyonu ve düzeltme |
| F3-A.09 | Diyalog durum adaptörü |
| F3-A.10 | Mevcut Dialogue/Supervisor cephesi |
| F3-A.11 | M06 LLM köprüsü |
| F3-A.12 | Güvenilmeyen öneri doğrulaması |
| F3-A.13 | M07 kimlik ve okuma sınırları |
| F3-A.14 | Onay sunumu ve onayı |
| F3-A.15 | Mevcut CRM ve randevu adaptörleri |
| F3-A.16 | Diğer eski kanallar |
| F3-A.17 | Makbuz ve uzlaştırma |
| F3-A.18 | Yanıt oluşturucu ve doğrulayıcı |
| F3-A.19 | Atomik yanıt teslimi ve temizlik |
| F3-A.20 | Yapılandırma ve gözlem |
| F3-A.21 | F4 ve aşağı akış noktaları |
| F3-A.22 | Belirlenimci testler |
| F3-A.23 | Özellik regresyonu ve geri dönüş |
| F3-A.24 | Kabul ve devir |

#### Test tanımları (80)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| DF01 | Çekirdek kapı veya F2-A/M07 kabul bildirimi yok | Kaynak değişikliğinden önce HOLD |
| DF02 | Bayat/kurcalanmış kabul kanıtı | Ön kontrol reddi; uyuşmayan revizyon/hash belirtilir |
| DF03 | Ağ/model/DB korumalarıyla içe aktarma | İçe aktarmada sağlayıcı yükleme, bağlantı veya işçi yok |
| DF04 | Gerçek kabul edilmiş M01/M02/M07 şemaları | Yinelenen paylaşılan sözleşme veya uyumsuz genel tür yok |
| DF05 | Geçerli kabul edilmiş FINAL/OK söz | Özgün ASR başvurusuyla tam olarak bir rota |
| DF06 | PARTIAL olumlu söz | Korunan okuma/yazma veya normal diyalog gönderimi yok |
| DF07 | STABLE_PREFIX | Aynı yalnız-final sınırı |
| DF08 | FINAL NO_SPEECH, boş ham metin | Normal etki yok; yetkiliyse güvenli yaşam döngüsü/yeniden sorma |
| DF09 | FINAL ERROR/UNKNOWN/REJECTED | Uydurma konuşma yok; açık OK dışı yol |
| DF10 | Güvenilmeyen JSON kabul iddiası | Gerçek üretici/çit kökeni olmadan ret |
| DF11 | Yanlış oturum veya bayat tur | Rota/sağlayıcı çağrısından önce ret |
| DF12 | Yinelenen final, eşzamanlı teslim | Tek talep ve tek rota |
| DF13 | Aynı söz kimliği, farklı içerik | Çakışma; ikinci etki yok |
| DF14 | DTMF/kimliği doğrulanmış arayüz girdisi | Kabul edilmiş ayrı kanal sözleşmesi; uydurma ASR yok |
| DF15 | Aynı arayan numaralı iki oturum | Bağımsız geçici bağlam |
| DF16 | Yeni oturum enkarnasyonuyla yeniden bağlanma | Önceki geçici durum veya onay sızmaz |
| DF17 | Yetkili durum görüntüsü | Değiştirilemez iç içe durum; özgün değişmez |
| DF18 | Aşırı büyük geçmiş / slot verisi | Sınırlı kapasite; açık kırpma veya HOLD; korumalı başvurular korunur |
| DF19 | Aynı beklenen revizyonla eşzamanlı slot güncellemeleri | En fazla bir CAS başarılı; kayıp güncelleme yok |
| DF20 | Bağlam verisi beklenirken iptal | Bayat değişiklik yok; güvenli temizlik |
| DF21 | Aynen tekrarlanan slot güncellemesi | İstenmeyen revizyon/onay çalkantısı yok |
| DF22 | Kapanış ve tekrarlı temizlik | Geçici bağlam bir kez bırakılır; kalıcı kayıtlar korunur |
| DF23 | Bilinmeyen slot anahtarı veya yanlış tür | Ret veya netleştirme; geçerli eyleme zorlama yok |
| DF24 | M05 tam takma ad adayı | Yalnız aday; kimlik/katalog/onay yükseltmesi yok |
| DF25 | Birden çok model adayı | Keyfi seçim yerine netleştirme |
| DF26 | Korumalı plaka/motor kodu/yıl | Kritik ham değerler korunur; fonetik yeniden yazma yok |
| DF27 | Bozuk tarih/saat veya belirsiz göreli tarih | Enjekte saat/saat dilimiyle ret/netleştirme |
| DF28 | Kesin ondalıklı ve para birimli tutar | Kayan nokta kayması yok; uydurma teklif yok |
| DF29 | Müşteri/kurum değişimi | Önceki kapsamlı özel bilgi/slotlar geçersiz |
| DF30 | Seçimden sonra araç/hizmet değişimi | Bağımlı uygunluk/teklif/onay sorusu geçersiz |
| DF31 | Onaydan sonra tarih/saat değişimi | Eski özet geçersiz; yeni onay gerekir |
| DF32 | Kabul edilmiş operasyondan sonra geç düzeltme | Özgün niyete dokunulmaz; ayrı yeni yetkili istek |
| DF33 | Mevcut kural karşılaması veya genel bilgi | Mevcut yetkili yanıt; gereksiz model veya etki yok |
| DF34 | Eski akışta eksik zorunlu randevu slotu | Uygun soru sorulur; etki yok |
| DF35 | Eski düzeltme/geri/iptal akışı | Desteklenen mevcut geçiş; commit edilmiş randevu otomatik iptal edilmez |
| DF36 | Mevcut rota seçimi OFF | Tek yetkili eski yol; dış biçim korunur |
| DF37 | SHADOW karşılaştırması | Sıfır ek etki, özel kayıt okuma, onay tüketimi veya canlı LLM çağrısı |
| DF38 | GUARDED politika hatası | Red/HOLD; korumasız geri düşme yok |
| DF39 | Mevcut zorunlu Qwen dalı | Gerçek M06 P3 işi; doğru tur/model görüntüsü |
| DF40 | M06 kabulü reddedildi/süresi doldu | Güvenli sınırlı yanıt; doğrudan Ollama atlaması yok |
| DF41 | Ollama HTTP iptali, yerel durum bilinmiyor | M06 kirası korunur/karantina; bayat çıktı reddedilir |
| DF42 | LLM geçersiz JSON / aşırı büyük çıktı | Öneri reddedilir; araç etkisi yok |
| DF43 | LLM bilinmeyen araç veya keyfi SQL önerir | Red; dinamik yürütme yok |
| DF44 | İstem enjeksiyonu yönetici/atlama beyan eder | Güvenilir aktör değişmez; yetki yok |
| DF45 | Arayan numarası, plaka ve ad verilir | Kimlik kanıtı değil; korunan okuma reddedilir/soru sorulur |
| DF46 | Geçerli kapsamlı müşteri doğrulaması | Yalnız izinli müşteri kaynakları erişilebilir |
| DF47 | Başka müşterinin randevu/geçmiş isteği | Korunan sağlayıcı okumasından önce red; varlık sızıntısı yok |
| DF48 | Görüntü sabitlendikten sonra yetki iptali | Güncel politika yeni etkiyi engeller |
| DF49 | Doğrulanmış genel uygunluk yanıtı | Gerçek kaynak/revizyon; rezervasyon değildir |
| DF50 | Uygunluk yok / fiyat kaynağı yok | Uydurma saat veya tutar yok |
| DF51 | Etkin soru yokken belirsiz "evet" | Onay veya etki yok |
| DF52 | Kısmi "evet" veya ilgisiz DTMF | Onay tüketilmez |
| DF53 | Eşleşen sunulmuş etkin soru ve geçerli final "evet" | M07 doğrular; yalnız yetkili operasyon ilerleyebilir |
| DF54 | Sunum kanıtı yok/yetersiz | HOLD/tekrar; duyulduğu varsayılmaz |
| DF55 | Süresi dolmuş veya tekrar oynatılmış onay | Etkiden önce red |
| DF56 | Kullanıcı "hayır" der veya bekleyen niyeti düzeltir | Kullanılmamış onay iptal; yazma yok |
| DF57 | Yalıtılmış DB'de mevcut yetkili oluşturma | Tek commit edilmiş satır/makbuz ve doğru yanıt; yalnız fikstür |
| DF58 | Yalıtılmış DB'de mevcut yetkili erteleme | Doğru kapsamlı kayıt, işlem anlamı ve makbuz |
| DF59 | Yalıtılmış DB'de mevcut yetkili iptal | Doğru kapsamlı iptal ve doğrulanmış makbuz |
| DF60 | Son boş saat için eşzamanlı istekler | Kapasite işlem içinde yeniden kontrol; aşırı rezervasyon yok |
| DF61 | Aynı anahtar/özet tekrarı | Tek etki; önceki yetkili makbuz yeniden kullanılır |
| DF62 | Aynı anahtar/farklı operasyon özeti | Çakışma; ek etki yok |
| DF63 | Sağlayıcı zaman aşımı/bilinmiyor veya yeniden başlatma | Kalıcı uzlaştırma; yeni anahtarla kör yeniden deneme yok |
| DF64 | Önce-iptal ile önce-commit-kabulü bariyeri | Doğru sıralama; bayat yanıt yok; kalıcı etki korunur |
| DF65 | Zorunlu denetim erişilemez | Yeni korunan etki yok; M04 gözlemi yerine geçmez |
| DF66 | Mevcut kurumsal/çok araçlı senaryo | Gerçek özellik ve kapsamlı seçim korunur; müşteriler arası veri yok |
| DF67 | Mevcut yinelenen DTMF olayı | En fazla bir kabul edilmiş mevcut etki |
| DF68 | Mevcut arayan hafızası erişimi | Yalnız yetkili izdüşüm; yeni kalıcı geçmiş yok |
| DF69 | Aktarım gönderildi ama bağlanmadı | Başarılı köprü veya duyulan arama iddiası yok |
| DF70 | Bildirim kuyruğa alındı ama teslim edilmedi | Kuyruğa alma ile teslim ayrı; canlı dış gönderim yok |
| DF71 | REAL COMMITTED, MOCK COMMITTED, UNKNOWN ve eski true makbuzlar | Doğru ayrışmış şablonlar; mock başarı gerçek gibi değil |
| DF72 | LLM yanlış fiyat/tarih/rezervasyon numarası söyler | Kritik anlamsal yanıt engellenir/doğrulanmış şablonla değişir |
| DF73 | Sahte F4 tüketicisine geçerli anlamsal yanıt | M01 alanları, kaynak revizyonu, bilgiler/makbuzlar korunur; normalizasyon çağrılmaz |
| DF74 | Tur değiştikten sonra gecikmiş LLM/araç tamamlanması | Geçici değişiklik veya bayat teslim yok; kalıcı makbuz uzlaştırılır |
| DF75 | Yanıt doğrulamasından sonra, kuyruğa eklemeden önce iptal | Atomik M02 kabulü bayat yanıtı engeller |
| DF76 | Dolu/kapalı F4 tüketicisi ve yinelenen geri çağrı | Açık teslim durumu; yinelenen araç yürütmesi veya yanıt teslimi yok |
| DF77 | Girdi, hata ve makbuzda iç içe kişisel veri/gizli bilgi işareti | M04, günlük, kanıt, metrik veya yetkisiz yanıtta sızıntı yok |
| DF78 | Yetkili iş akışında telemetri abonesi hatası | Kontrol/denetim yolları etkilenmez; gözlem kaybı açık |
| DF79 | M00 korunumu, API/arayüz/DB/yapılandırma kontrolleri ve önceki testler | Açıklanamayan regresyon, güvensiz atlama veya izinsiz kaynak farkı yok |
| DF80 | Entegre F2-A fikstürü → gerçek F3-A/M02/M06/M07 → sahte F4; geri dönüş provası | Tek geçerli iş akışı; bayat/yinelenen etki yok; eski kip ve kaynak bütünlüğü korunur |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F3-A-G00 | Ön kontrol | CG00–CG11, F2-A/M07 kabul edilmiş ve uygulanabilir; onay |
| F3-A-G01 | Tek otorite | Tek cephe/durum/geçit otoritesi, güvenli içe aktarma, onaylı kapsam |
| F3-A-G02 | Sözleşme | Gerçek M01 eşlemesi ve değişmemiş genel arayüz |
| F3-A-G03 | Girdi | FINAL/OK kabulü ve ayrı güvenilir ASR dışı kanal yolları; yineleme yok |
| F3-A-G04 | Bağlam | Bağlam kapsamı, sınırlı geçmiş ve temizlik; sıfır oturumlar arası sızıntı |
| F3-A-G05 | Slotlar | Tipli slotlar, köken, CAS ve bağımlı geçersiz kılma |
| F3-A-G06 | Yönlendirme | Mevcut durum/niyet yönlendirmesi korunmuş; ikinci motor yok |
| F3-A-G07 | LLM | M06 üzerinden mevcut Qwen yolu; katı atlama yok; doğru tamamlanma |
| F3-A-G08 | Öneri doğrulama | Katı güvenilmeyen öneri/sonuç doğrulaması |
| F3-A-G09 | Kimlik ve okuma | M07 kimlik ve korunan okuma zorlaması; güncel izin yeniden kontrolü |
| F3-A-G10 | Onay | Soru, sunum, onay ve özet güvenliği |
| F3-A-G11 | İş akışları | Mevcut randevu ve CRM akışları korunmuş ve korumalı; onaysız yeni araç yok |
| F3-A-G12 | Eski kanallar | DTMF/aktarım/outbox/arayan hafızası ve diğer gözlenen yollar sınıflanmış ve korunmuş |
| F3-A-G13 | Makbuz | Doğrulanmış makbuz/uzlaştırma/denetim anlamı; sıfır sahte başarı ve kör bilinmeyen yeniden deneme |
| F3-A-G14 | Yanıt | Değiştirilemez, doğrulanmış bilgiye dayalı `DialogueResponse`; tutarlı kritik bilgiler; F4 normalizasyonu yok |
| F3-A-G15 | Teslim | Atomik yanıt kabulü, bayat sonuç reddi, sınırlı geri basınç ve temizlik |
| F3-A-G16 | Yapılandırma/gözlem | M03/M04 bütünleşmesi; sıfır hassas işaret sızıntısı; denetim ayrı |
| F3-A-G17 | Test kanıtı | DF01–DF80 ve ilgili önceki testler kanıtla geçmiş; zorunlu atlama HOLD |
| F3-A-G18 | Regresyon | M00 özellik regresyonu, uyum ve kapsamlı bütünlük; geri dönüş provası |
| F3-A-G19 | Devir | F4-A ve diğer aşağı akış devirleri incelenmiş; gerçek kabul bağımsız doğrulanmış |



---

<a id="paket-f4-a"></a>
### F4-A — Tek geçişli normalizasyon ve sentez planı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F4-A-normalizasyon-plan.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F3-A, M05 |
| Sonraki | F5-A, W2_GATE, F4-B |
| Ortam | CPU (model yüklenmez; sözcük dağarcığı yalnızca dosya üst verisinden) |
| Bayrak | `f4_pipeline_v2` (varsayılan kapalı) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 80 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F4-A.01 | Çekirdek/F3/M05 ön kontrolü |
| F4-A.02 | Envanter |
| F4-A.03 | Sahiplik ve geçiş |
| F4-A.04 | Sözleşme eşlemesi |
| F4-A.05 | Güvenilir yanıt kabulü |
| F4-A.06 | Revizyon bağlama |
| F4-A.07 | Öbek türleri ve tarayıcı |
| F4-A.08 | Kritik değer koruması |
| F4-A.09 | Tek katı normalizasyon girişi |
| F4-A.10 | Sayı/para/tarih/saat/birim kuralları |
| F4-A.11 | Otomotiv tanımlayıcı/kısaltma |
| F4-A.12 | M05 telaffuz bağlama |
| F4-A.13 | Mevcut morfoloji adaptasyonu |
| F4-A.14 | Metin eşlemeleri |
| F4-A.15 | Güvenli sınırlarla parçalama |
| F4-A.16 | Dağarcık ve kontrol doğrulaması |
| F4-A.17 | Değiştirilemez `SynthesisPlan` |
| F4-A.18 | Anlamsal/sözleşme kalite kapısı |
| F4-A.19 | Atomik teslim ve temizlik |
| F4-A.20 | M04 telemetri ve güvenli izdüşüm |
| F4-A.21 | Eski kod ve F5 katı noktası |
| F4-A.22 | Belirlenimci test paketi |
| F4-A.23 | Regresyon, bütünlük, geri dönüş provası |
| F4-A.24 | Bağımsız kabul ve devir |

#### Test tanımları (80)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| LN01 | Çekirdek kapı kanıtı yok | HOLD; kaynak değişikliği yok |
| LN02 | F3-A veya M05 kabul/hash'i yok | Kesin önkoşulla HOLD |
| LN03 | GPU/ağ/model yükleme casuslarıyla içe aktarma | Ağır başlatma veya I/O yan etkisi yok |
| LN04 | Gerçek M01 sözleşmesi ve alan kimliği | Kabul edilmiş paylaşılan türler; yineleme yok |
| LN05 | Geçerli kabul edilmiş yanıt | Güvenilir kapsamda bir kez kabul |
| LN06 | Bayat tur veya yanlış oturum | Plan gönderimi yok |
| LN07 | "Kabul edildi" iddialı güvenilmeyen ham sözlük | Güvenilir rota olmadan ret |
| LN08 | Yinelenen yanıt, aynı içerik | İkinci generation/konuşma yok |
| LN09 | Yinelenen kimlik, farklı metin | Çakışma; üzerine yazma yok |
| LN10 | Açık "yanıt yok" | Sentez yok; boş konuşma parçası yok |
| LN11 | Boş veya geçersiz Unicode yanıt | Kontrollü hata; sessiz kırpma yok |
| LN12 | Aşırı büyük giriş | Açılımdan önce sınırlı ret |
| LN13 | Planlama sırasında M03 yapılandırması değişir | Sabitlenmiş görüntü tutarlı kalır |
| LN14 | Plan ortasında M05 revizyonu değişir | Eski yetkili görüntü bozulmaz |
| LN15 | Kayıttan Leyla varsayılan profili | Kabul edilmiş tabanda seed 9; ikinci varsayılan yok |
| LN16 | Açık onaylı alternatif seed 42/77/123 | Kesin seed korunur; sessiz geri düşme yok |
| LN17 | Eksik veya uyumsuz profil revizyonu | Katı gönderim yok; açık hata |
| LN18 | Boşluk ve birleşen karakterli kaynak metin | Kesin kaynak korunur |
| LN19 | Türkçe I/İ/ı/i ve Unicode varyantları | Yalnız onaylı yerel ayar mantığı ve eşlemeyle eşleşme |
| LN20 | Kanonik model adı ve noktalama | Öbek aralığı doğru varlığı korur |
| LN21 | Motor tanımı 1.6 TDI ile 1.5 | Ayrı tipli değerler; ikame yok |
| LN22 | ID.4, C4, T10X harf-rakam karışık | Tanımlayıcılar genel sayılara zorlanmaz |
| LN23 | P0300 ve baştaki sıfırlar | Kod anlamsal eşlemede aynen korunur |
| LN24 | Telefon ve plaka benzeri sentetik giriş | Rakam kaybı yok; kimlik çıkarımı yok; telefon ADR-F4-03 gruplamasıyla okunur ("0532 123 45 67" → "sıfır beş yüz otuz iki, yüz yirmi üç, kırk beş, altmış yedi"; sıfırla başlayan grup "sıfır …") |
| LN25 | Para 1.250.000 TL | Kesin tutar ve birim |
| LN26 | Para 2.500,50 TL | Kesir korunur; float yuvarlaması yok |
| LN27 | İşaretli ondalık ve negatif sıcaklık | İşaret, hassasiyet politikası ve birim korunur |
| LN28 | 14:30, 09:05, 09:45, 12:30, 23:00 ve "yarın saat 14:30'da" | Kesin anlamsal saat korunur; ADR-F4-02 okunuşu: "öğleden sonra iki buçuk", "sabah dokuzu beş geçe", "sabah ona çeyrek var", "öğlen on iki buçuk", "gece on bir", "yarın öğleden sonra iki buçukta" |
| LN29 | Geçerli tipli tarih ile belirsiz tarih | Geçerli eşlenir; belirsiz asla tahmin edilmez |
| LN30 | Yüzde, aralık ve birimler | Büyüklük, uç noktalar ve birim korunur |
| LN31 | Tutar/para birimi ve model/sayı örtüşmesi | Açık öncelik/üst-alt eşlemesi |
| LN32 | İlgisiz bir kelimeye gömülü takma ad alt dizgisi | Kazara değiştirme yok |
| LN33 | Yer tutucuya benzeyen kaynak dizgi | İşaret çakışması veya sızıntı yok |
| LN34 | Aşırı öbek/rakam veya düşmanca regex girdisi | Sınırlı işlem, kontrollü ret |
| LN35 | Standart tek geçişli ham giriş | Tam olarak bir tam normalizasyon çağrısı |
| LN36 | Geçiş içinde birden çok mevcut kural aşaması | Aşama sırası kaydedilir; tam geçiş sayısı bir kalır |
| LN37 | Hazırlanmış güvenilir planın sahte F5 noktasına gitmesi | İkinci normalizasyon çağrısı yok |
| LN38 | Ham genel çağıran "hazırlandı" iddia eder | Doğrulamayı atlayamaz |
| LN39 | Kökeni bilinmeyen eski dizgi yolu | Uydurma katı normalizasyon sayısı yok |
| LN40 | Eski `.strip`/noktalama davranışı | Kabul edilen yerlerde mevcut genel çıktı korunur |
| LN41 | Sayısal kural açılımı ve bitişik noktalama | Kesin kaynak aralık eşlemesi; kayıp sınır yok |
| LN42 | Mevcut normalizasyon altın fikstürleri | Onaylı eski çıktılar değişmez veya belgeli sahip istisnası |
| LN43 | Desteklenmeyen kritik sayı/aralık | Ret veya güvenli F3 yeniden sorma; keyfi sözcük yok |
| LN44 | F3 tipli bilgisi kaynak metinle çelişir | Tutarsız iddia normalize edilmez |
| LN45 | Yetkili çözümü olmayan göreli tarih | Uydurma takvim tarihi yok |
| LN46 | Onaylı M05 telaffuz varyantı | Yalnız doğru kapsamda; kaynak değişmez |
| LN47 | `LEGACY_PRESERVED` varyant | Yalnız mevcut etkin davranış korunur |
| LN48 | `PROPOSED/REJECTED/QUARANTINED` varyant | Etkinleşmez |
| LN49 | Belirsiz M05 takma adı | Kanonik iş bilgisine yükseltme yok |
| LN50 | Sözlükte olmayan terim | Sadık güvenli taban veya açık ret |
| LN51 | Mevcut ek/kesme işareti morfolojisi | Taban kök/ek eşlemesi korunur |
| LN52 | Mevcut morfoloji adaptörü çağrılır | İkinci normalizasyon veya yinelenen ikame yok |
| LN53 | IPA desteği bilinmeyen fonetik rehber | Rehber `model_text`'e enjekte edilmez |
| LN54 | Gerçek checkpoint dağarcık üst verisi mevcut | Kökenle yalnız CPU kodlanabilirlik kontrolü |
| LN55 | Gerçek dağarcık yok, sahte geçer | Gerçek uyumluluk UNKNOWN/HOLD |
| LN56 | Desteklenmeyen glif veya kontrol karakteri | Açık ret veya onaylı anlam güvenli eşleme |
| LN57 | Bilinmeyen jeton filtresi kritik kodu silecek | Ret; sessiz kayıp yok |
| LN58 | Model yetenek revizyonu uyuşmazlığı | Bayat dağarcıkla gönderim yok |
| LN59 | Onaysız SSML, pitch veya işaretleme kontrolü | Desteklenmeyen kontrol enjeksiyonu yok |
| LN60 | Sıradan noktalama bölmesi | Kaynak sırası ve ayırıcı anlamı korunur |
| LN61 | Korumalı öbek içinde parça sınırı | Sınır kayar veya ret; bölme yok |
| LN62 | Gerçek model sınırından uzun korumalı öbek | Açık hata; kırpma yok |
| LN63 | Bölmeden sonra yalnız boşluk parçası | Boş konuşma parçası yok; meşru boşluk izlenir |
| LN64 | Aşırı toplam açılım/parça sayısı | Sınırlı hata; kısmi yayın yok |
| LN65 | Uzunluk değiştiren Unicode ve sayı açılımları | Doğru özgün ve model eşlemeleri |
| LN66 | Tam geçerli plan | Gerçek M01 sözleşmesi; sıralı benzersiz parçalar |
| LN67 | İç içe plan/parça üst verisini değiştirme denemesi | Değiştirilemez; paylaşılan değiştirilebilir takma ad yok |
| LN68 | Negatif duraklama/sonlu olmayan hız | Doğrulama reddeder |
| LN69 | Mevcut desteklenen duraklama/hız ipucu | Yalnız istenen; ses olarak uygulanmış sayılmaz |
| LN70 | Generation kabulünden önce iptal | Generation gönderimi yok |
| LN71 | Doğrulama ile kuyruğa ekleme arasında iptal | Atomik çit bayat sonucu reddeder |
| LN72 | Yeni generation eski planı geçersiz kılar | Eski plan teslim edilmez; dirilme yok |
| LN73 | Bekleyen hazırlıkla oturum kapanışı | Sınırlı temizlik; geç plan yok |
| LN74 | Farklı görüntülü iki oturum araya girer | Oturumlar arası metin, seed veya sözlük sızıntısı yok |
| LN75 | Özel sentetik işaretli güvenli hata | Günlük/metrikte hassas yük yok |
| LN76 | M04 olay kuyruğu taşması/hatası | Atlama veya sahte sonuç yok; sınırlı gözlem |
| LN77 | Eski doğrudan TTS/karşılama/önbellek/toplu yollar | Taban genel davranışı; katı kapsam doğru sınıflanmış |
| LN78 | Gerçek F3 yanıtı → gerçek F4 → sahte F5 | Tek geçiş; değiştirilemez `model_text` ve başvurular değişmez |
| LN79 | Etkilenen temel/özellik regresyonu ve geri dönüş | Açıklanamayan regresyon yok; onaylı geri alınabilir fark |
| LN80 | Kabul kanıtı ve eksik test enjeksiyonu | Eksik/HOLD/NOT_RUN zorunlu kanıt için PASS yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F4-A-G00 | Ön kontrol | Çekirdek kapı + F3-A/M05 kabul kanıtı, onay; LN01–LN02 |
| F4-A-G01 | Tek sahip | Tek katı normalizasyon sahibi, onaylı kapsam, güvenli içe aktarma; envanter/LN03 |
| F4-A-G02 | Sözleşme | Gerçek M01 yanıt/plan ve M02 sözleşmeleri; LN04–LN12 |
| F4-A-G03 | Revizyonlar | Sabitlenmiş M03/M05 ve ses/seed revizyonları; LN13–LN17 |
| F4-A-G04 | Kaynak | Değiştirilemez kaynak ve doğru Unicode aralıkları; LN18–LN19, LN65 |
| F4-A-G05 | Korumalı değerler | Korumalı tanımlayıcılar ve değerler; LN20–LN34 |
| F4-A-G06 | Tek geçiş | Gerçek çağrı grafiği kanıtıyla tam bir normalizasyon geçişi; LN35–LN39 |
| F4-A-G07 | Mevcut kurallar | Mevcut Türkçe kurallar ve anlamsal bilgiler korunmuş; LN40–LN45 |
| F4-A-G08 | Sözlük kapsamı | M05 onaylı varyant kapsamı; LN46–LN50 |
| F4-A-G09 | Morfoloji | Taban morfoloji ve G2P/kontrol ayrımı; LN51–LN53 |
| F4-A-G10 | Dağarcık | Gerçek dağarcık/yetenek uyumu; LN54–LN59; gerçek dağarcık zorunlu |
| F4-A-G11 | Parçalama | Parça sınırları, kaynak eşlemeleri, korumalı bölme yok; LN60–LN65 |
| F4-A-G12 | Plan | Değiştirilemez plan, geçerli ipuçları ve seed; LN66–LN69 |
| F4-A-G13 | Teslim | M02 atomik kabul, temizlik ve bayat ret; LN70–LN74 |
| F4-A-G14 | Gözlem | M04 güvenli gözlem, M07 veri sınırı; LN75–LN76 |
| F4-A-G15 | Uyum | Eski API/rota/özellik davranışı ve katı kapsam; LN77, özellik matrisi |
| F4-A-G16 | Uçtan uca | Gerçek F3 üreticisi → gerçek F4 → kaydeden sahte F5; LN78 |
| F4-A-G17 | Test kanıtı | LN01–LN80 zorunluların tamamı gerçek kanıtla; LN80 |
| F4-A-G18 | Regresyon | Etkilenen regresyon, bütünlük ve geri dönüş provası; LN79 |
| F4-A-G19 | Devir | Bağımsız inceleme, aşağı akış devri ve açık sınırlamalar |



---

<a id="paket-f5-a"></a>
### F5-A — Sentez çekirdeği ve ham ses parçası

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F5-A-sentez-cekirdegi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F4-A, M06 |
| Sonraki | F6-A, W2_GATE, F1-B, F5-B |
| Ortam | CPU (gerçek model yalnızca `@pytest.mark.gpu` testlerde; birim testleri sahte sağlayıcıyla) |
| Bayrak | `f5_pipeline_v2` (varsayılan kapalı) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 80 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F5-A.01 | Çekirdek/F4/M06 ön kontrolü |
| F5-A.02 | Sentez envanteri |
| F5-A.03 | Sahiplik ve geçiş tasarımı |
| F5-A.04 | Sözleşme eşlemesi |
| F5-A.05 | Plan doğrulama ve kabul |
| F5-A.06 | Model/ses görüntüsü bağlama |
| F5-A.07 | Hazır kodlayıcı adaptörü |
| F5-A.08 | Süre adaptörü |
| F5-A.09 | Süre koruması |
| F5-A.10 | Seed'li latent adaptörü |
| F5-A.11 | Euler32 taban adaptörü |
| F5-A.12 | M06 istek ve kira köprüsü |
| F5-A.13 | DiT yürütme adaptörü |
| F5-A.14 | AudioVAE kod çözücü adaptörü |
| F5-A.15 | Sağlayıcı tamamlanması |
| F5-A.16 | Ham ses doğrulaması |
| F5-A.17 | `AudioChunk` oluşturma |
| F5-A.18 | Önbellek ve deney uyumu |
| F5-A.19 | Atomik teslim ve temizlik |
| F5-A.20 | Yapılandırma ve telemetri |
| F5-A.21 | Eski kod/F6 noktası |
| F5-A.22 | Belirlenimci testler |
| F5-A.23 | Regresyon ve geri dönüş |
| F5-A.24 | Kabul ve devir |

#### Test tanımları (80)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| NS01 | Onay veya çekirdek kapı kanıtı yok | Kaynak düzenleme veya model erişiminden önce HOLD |
| NS02 | F4-A veya M06 kabulü yok/bayat/uyuşmayan kaynak | Gerçek engelle HOLD; sahte hazırlık yok |
| NS03 | Model yükleme, GPU ve ağ tuzaklarıyla temiz içe aktarma | Yan etki veya ikinci kayıt yok |
| NS04 | Mevcut M01/M02/M06 tür eşlemesi ve geçersiz şema | Gerçek kabul edilmiş türler; uyumsuz şema reddedilir |
| NS05 | Geçerli değiştirilemez katı plan ve ardışık parçalar | Kapsamlı plan; kesin kimlikler ve sıralı işler |
| NS06 | Doğrulanmamış/bilinmeyen katı plan | Yerel istekten önce ret |
| NS07 | `normalization_passes` null, 0 veya 2 | Katı sentez yok; eski köken yükseltilmez |
| NS08 | Yinelenen parça kimlikleri veya ardışık olmayan indeksler | Gönderimden önce ret |
| NS09 | Boş açık "konuşma yok" planı | Model işi yok; sahte ses yok |
| NS10 | Konuşma parçasında boş `model_text` | Tipli hata; GPU tahsisi yok |
| NS11 | Aşırı büyük plan/parça veya desteklenmeyen kontrol | Sınırlı ret; sessiz kırpma yok |
| NS12 | Yinelenen plan/parça talebi, aynı kimlik farklı içerik | Yinelenen iş yok; çakışan yük reddedilir |
| NS13 | Korumalı para/tarih/model jetonlu geçerli F4 metni | Kesin `model_text` kodlayıcıya; kaynak ve plan değişmez |
| NS14 | F4 normalizasyonu bir kez, sonra F5 (tüm eski yollarda casus) | F5 hiçbirini çağırmaz (idempotent girdi dahil) |
| NS15 | Kodlayıcıda gizli temizleme/ikame veya genel "zaten normalize" bayrağı | Katı yol çözülmemiş dönüşümü/güvenilmeyen atlamayı reddeder |
| NS16 | Doğrulamadan sonra desteklenmeyen dağarcık/kod noktası | Güvenli ret; yeniden yazma veya sessiz düşürme yok |
| NS17 | Plan, parça veya eşlemede iç içe değişim denemesi | Kabul edilmiş plan değişmez/takma ad yok |
| NS18 | Geçerli planın yetkisiz generation'da yeniden kullanımı | Ret; yeniden etiketleme veya tekrar yok |
| NS19 | M03 onaylı Leyla profili seed 9 | Kesin seed mevcut RNG'ye ulaşır; gerçek üst veriyle eşleşir |
| NS20 | Onaylı deneysel seed 42/77/123 | Her biri bağımsız korunur; 9'a geri düşme yok |
| NS21 | Eksik/geçersiz/aralık dışı/bool seed | Tahsisten önce katı plan reddedilir |
| NS22 | Profil/model/yetenek revizyon uyuşmazlığı | Ret veya HOLD; sessiz model değişimi yok |
| NS23 | Generation sırasında sözlük görüntüsü değişir | Mevcut plan sabit kalır; yeniden normalizasyon yok |
| NS24 | Aynı onaylı modele eşzamanlı istekler | Kabul edilmiş M06 yerleşiklik tutamacı; ek yükleme yok |
| NS25 | Bir oturum kapanınca ödünç tutamaç bırakılır | Diğer oturumun modeli kullanılabilir kalır; sahip saygısı |
| NS26 | Geçerli jeton sayısı ve sonlu süre tahmini | Mevcut kestirici/koruma anlamı ve birimleri korunur |
| NS27 | Sıfır veya negatif tahmini konuşma süresi | Belgeli eski koruma yoksa latent tahsisinden önce ret; sahte konuşma yok |
| NS28 | NaN/Inf süre veya desteklenmeyen birimler | Ret, güvenli hata; bozuk metrik yok |
| NS29 | Aşırı süre/latent uzunluğu/şekil çarpımı | Tahsisten önce sınır kontrolü; bellek patlaması yok |
| NS30 | Mevcut belgeli süre kırpma senaryosu | İsteği gizlemeden etkin değer ve koruma nedeni korunur |
| NS31 | Bilinmeyen latent oranı/yuvarlama sözleşmesi | Katı süre eşlemesi HOLD; tahmini 25 Hz yok |
| NS32 | M06 bütçesi altında geçerli tahmin | Doğru istenen/etkin çerçeve ve bayt tahmini; "gerçek VRAM" denmez |
| NS33 | Önceden etkin yanıt varken süre koruması reddi | Yeni dalga biçimi veya geri düşme seed'i yok; güvenli hata ve temizlik |
| NS34 | Aynı seed ve aynı belirlenimci sahte tek iş latent girdileri | Fikstür beklenen seed'li diziyi üretir; gerçek akustik iddia yok |
| NS35 | Kontrollü sahte RNG durumuyla araya girmiş oturumlar | Etkin katı yolda oturumlar arası RNG kirlenmesi yok |
| NS36 | Eski RNG güvenle yalıtılamıyor | Etkilenen katı kip HOLD; eski yol açıkça sınıflanır |
| NS37 | Yanlış latent rank/kanal/düzen/dtype/cihaz | DiT/çözmeden önce ret veya HOLD; düzleştirme/tahmin yok |
| NS38 | Sonlu olmayan latent veya bozuk koşul tensörü | Ret; uydurma geçerli çıktı yok |
| NS39 | Kabul edilmiş Euler32 profili | Gerçek taban ayarları sağlayıcıya aynen; ızgara/adım anlamı doğrulanır |
| NS40 | Onaysız alternatif çözücü/adım isteği | Sessiz değişim yok; katı yol reddeder |
| NS41 | Eski açık alternatif profil | Yalnız özgün yetkili kapsamda kalır |
| NS42 | Sağlayıcı ODE ortasında hata verir | Kısmi sonuç tamamlanmış konuşma sayılmaz; belirsizlik izlenir |
| NS43 | İlk konuşma parçası kabul edildi | Gerçek kapsam, son tarih ve maliyetle P2 M06 isteği |
| NS44 | Sonraki konuşma parçası | P4; önceki/sıra ve sınırlı bekleyen iş uygulanır |
| NS45 | Son tarih geçti veya zamanlayıcı kabulü reddedildi | Yerel gönderim yok; açık neden |
| NS46 | GPU bütçesi yok veya tahmin geçersiz | Gerçek M06 güvenli kabul/HOLD; doğrudan yerel çağrı yok |
| NS47 | Sahte sağlayıcı erken tensör/future döndürür | Kira doğrulanmış tamamlanma ve somutlaştırmaya kadar tutulur |
| NS48 | Yerel DiT çalışırken iptal | Mantıksal sonuç çitlenir; kira tutulur |
| NS49 | AudioVAE çözme veya CPU aktarımı sırasında iptal | Çıktı teslimi yok; kira terminal kanıta kadar |
| NS50 | Yinelenen tamamlanma geri çağrısı | Tam bir muhasebe bırakması; yinelenen `AudioChunk` yok |
| NS51 | Sağlayıcı belirsiz cihaz durumuyla hata fırlatır | M06 karantinası; erken bırakma/sıfırlama/süreç öldürme yok |
| NS52 | OOM ve izinli M06 kurtarması | Bağımsız yeniden deneme yok; yalnız gerçek tamamlanmadan sonra taze kabul, değişmemiş plan/ayarlar |
| NS53 | Mevcut toplu iş motoru rotası ve katı tek iş yolu | Tek yığın/kabul otoritesi; ek bekleme/ikinci kuyruk yok; eski korunur |
| NS54 | Geçerli sahte VAE tekil mono çıktı | Doğru ham 48k f32 eşlemesi ve kesin baytlar |
| NS55 | Kod çözücü beklenmeyen örnekleme hızı bildirir | HOLD/hata; F5 içinde yeniden etiketleme veya yeniden örnekleme yok |
| NS56 | Bir parça için çok kanal veya çok yığın öğesi | Belirsiz düzen reddedilir; kör sıkıştırma/düzleştirme yok |
| NS57 | Boş/NaN/Inf dalga biçimi | Ret; sıfır doldurma veya sahte ton yok |
| NS58 | Dtype dönüşümü veya bayt sırası | Açık doğru FLOAT32_LE baytlar, dönüşüm sonrası sonlu, özgün örnek anlamı |
| NS59 | Gerçek örnek sayısı tahminden farklı | Süre gerçek baytlardan; belgeli koruma/tolerans; uydurma eşleşme yok |
| NS60 | Devasa yük veya bayt uzunluğu uyuşmazlığı | Sınırlı ret; bozuk `AudioChunk` yok |
| NS61 | Mevcut çökme koruması çıktıyı reddeder | Teslim yok; gerçek koruma sonucu kaydedilir; akustik PASS yok |
| NS62 | Geçerli ama ölçülmemiş akustik dalga | Yapısal doğrulama ayrı; kalite UNKNOWN/PENDING |
| NS63 | Plan duraklama/hız ipuçları | Üst veri korunur; eklenen sessizlik/fade veya yetkisiz yeni hız yok; uygulanmış mevcut kontrol açıkça kaydedilir |
| NS64 | Eski önbellekte kesin revizyon/köken yok | Katı BYPASS; eski değişmez; uydurma HIT yok |
| NS65 | Onaylı mevcut uyumlu ham önbellek isabeti | Taze kapsamlı üst veri, sahipli ses, yerel iş yok; oturumlar arası özel isabet yasak |
| NS66 | Render edilmiş veya yanlış seed/hızlı önbellek girdisi | Katı yeniden kullanım reddedilir; yeniden etiketleme veya anlamsal ikame yok |
| NS67 | A/B, ısıtma ve isteğe bağlı SFT/LoRA envanteri | Özgün özellik/bayraklar korunur; yeni etkinleştirme veya gerçek model çalıştırma yok |
| NS68 | Çıktı eklenmeden hemen önce generation iptali | Atomik karşılaştır-ve-ekle bayat çıktıyı reddeder |
| NS69 | Yeni tur veya plan revizyonu tamamlanmış parçayı geçersiz kılar | Eski sonuç güncel planı değiştirmeden reddedilir |
| NS70 | Aynı parça indeksli araya girmiş iki oturum | Kapsamlı kimlikler/yük sahipliği yalıtılmış |
| NS71 | Yinelenen/sırasız parça gelişi | Yinelenen veya sıra dışı yayın yok; sınırlı hata/bekletme |
| NS72 | Yerel iş sürerken oturum kapanışı | Yeniden giriş yok; fiziksel tamamlanma/karantina sahipliği korunur |
| NS73 | Tüketici geri basıncı/kopma | Sınırlı tampon ve temizlik; sahte teslim/oynatma yok |
| NS74 | Yumuşak duraklatma veya eski çıktı iptali ile yeni giriş | Mevcut M02 kapsam anlamı korunur; ilgisiz girişe dokunulmaz |
| NS75 | Sahte zamanlama örnekleri ve eksik üst veri | M04 doğru aynı saat sınırları; RTF gerçek fikstür paydası; bilinmeyen null; duyulan TTFA iddiası yok |
| NS76 | Telemetri abonesi taşması/hatası | Yerel tamamlanma ve çit etkilenmez; güvenli gözlem kaybı kaydedilir |
| NS77 | Sentetik kişisel veri metin/ses/latent/hata yükü | Günlük, metrik, kanıt veya paylaşılan önbellekte ham/hassas veri veya hash yok |
| NS78 | Gerçek F4 planı → gerçek F5 orkestrasyonu → kaydeden F6 alıcısı | Kesin `model_text` ve değiştirilemez `AudioChunk`; F6 DSP veya gerçek aktarım yok; gerçek F6 entegrasyonu NOT_RUN |
| NS79 | Mevcut genel TTS yolları, model varsayılanları, önbellek, yığın, ses, özellik kimlikleri ve katı GPU atlama denetimi | Beyan edilen kapsamda uyum doğrulanmış; çözülmemiş kritik atlama engelleyici |
| NS80 | Yalıtılmış kopyada regresyon, bütünlük ve geri dönüş provası | İlgisiz düzenleme/veri değişikliği yok; gerçek kanıt hash'leri ve doğru kabul değerlendirmesi |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F5-A-G00 | Ön kontrol | Onay ve gerçek CG00–CG11/F4-A/M06 önkoşulları kaynak soyuna uygun |
| F5-A-G01 | Tek giriş | Tek katı sentez girişi/model yerleşiklik otoritesi; tüm yollar envanterde; içe aktarma yan etkisiz |
| F5-A-G02 | Sözleşme | Gerçek M01/M02/M06 sözleşmeleri; değiştirilemez plan ve kapsamlı sınırlı kabul |
| F5-A-G03 | Görüntü ve seed | M03 görüntüsü, kesin ses/seed ve gerçek yapıt/yetenek uyumu; sessiz ikame yok |
| F5-A-G04 | Metin | Hazır `model_text` değişmez; katı yolda F5 normalizasyon çağrısı sıfır; eski korunur |
| F5-A-G05 | Süre | Mevcut süre kestirici/koruma; açık birim/sınırlar; geçersiz tahsis engellenir |
| F5-A-G06 | Latent | Mevcut seed'li latent anlamı ve güvenli katı RNG yalıtımı; doğrulanmamış yığın kipleri kapalı |
| F5-A-G07 | Çözücü | Onaylı taban Euler32 ayarları, gerçek adım anlamı; gizli çözücü değişikliği yok |
| F5-A-G08 | Zamanlayıcı | Gerçek M06 P2/P4 bütünleşmesi; sınırlı işler; katı yerel atlama yok |
| F5-A-G09 | Tamamlanma | VAE/somutlaştırma boyunca sağlayıcı tamamlanması; kira ve karantina anlamı doğru |
| F5-A-G10 | Kod çözücü | Gerçek biçim/düzen eşlemesi; ham 48k mono f32; hız yeniden etiketleme yok |
| F5-A-G11 | Yapısal ses | Yapısal ses koruması ve M01 `AudioChunk` tutarlılığı; ölçülmemiş akustik başarı iddiası yok |
| F5-A-G12 | Önbellek/deney | Önbellek/deney uyumu; güvensiz katı yeniden kullanım engelli; yeni eğitim veya ısıtma etkinleştirmesi yok |
| F5-A-G13 | Teslim | M02 atomik generation çiti, sıralı tekilleştirilmiş teslim ve güvenli yaşam döngüsü |
| F5-A-G14 | Gözlem/gizlilik | M04 güvenli metrikler, M07 gizlilik, gözlem hatası yalıtımı |
| F5-A-G15 | Uyum | Eski API/özellikler korunmuş; katı atlama denetimi temiz veya güvenle engellenmiş |
| F5-A-G16 | Uçtan uca | Gerçek F4 planı → F5 orkestrasyonu → test F6 alıcısı; render ertelenmiş ve açık etiketli |
| F5-A-G17 | Test kanıtı | NS01–NS80 zorunlu testler geçerli kanıtla çalıştırılmış ve geçmiş |
| F5-A-G18 | Regresyon | Etkilenen regresyon, kaynak bütünlüğü, yalıtılmış geri dönüş provası, izinsiz değişiklik yok |
| F5-A-G19 | Devir | Bağımsız inceleme, tam devir, kapsamlı hazırlık; ertelenen performans/akustik durumu açık |



---

<a id="paket-f6-a"></a>
### F6-A — Durumlu render, çerçeveleme ve aktarım

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/F6-A-render-aktarim.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F5-A, M02 |
| Sonraki | W2_GATE, F1-B, F6-B |
| Ortam | CPU (sahte saat, kaydeden aktarım) |
| Bayrak | `f6_pipeline_v2` (varsayılan kapalı; `off / shadow / strict`) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 84 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F6-A.01 | Ön kontrol |
| F6-A.02 | Envanter ve karakterizasyon |
| F6-A.03 | Tek otorite ve kapsam |
| F6-A.04 | Sözleşme eşlemesi |
| F6-A.05 | Giriş doğrulama |
| F6-A.06 | Kanal ve profil |
| F6-A.07 | Akış durumu ve tek yazıcı |
| F6-A.08 | Mevcut DSP adaptörleri |
| F6-A.09 | Kontrol sahipliği |
| F6-A.10 | Durumlu yeniden örnekleyici |
| F6-A.11 | Niceleme |
| F6-A.12 | 20 ms çerçeve ve EOS |
| F6-A.13 | Örnek muhasebesi ve çerçeve oluşturucu |
| F6-A.14 | AudioSocket adaptörü |
| F6-A.15 | Web adaptörü |
| F6-A.16 | Monoton zamanlayıcı |
| F6-A.17 | Sınırlı akış ve atomik gönderim |
| F6-A.18 | EOS, iptal, kapanış ve duraklat/devam |
| F6-A.19 | `PlaybackEvent` ve M04 |
| F6-A.20 | F5 bağlantısı ve eski rotalar |
| F6-A.21 | Tam test yürütmesi |
| F6-A.22 | Regresyon ve geri dönüş |
| F6-A.23 | W2_GATE kaydı |
| F6-A.24 | Kabul ve devir |

#### Test tanımları (84)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| AR01 | Gerçek önkoşul kabul soyu | Çekirdek, F5/M02 kanıtı ve kapsam doğrulanır; uydurma hazırlık yok |
| AR02 | Eksik/bayat çekirdek veya F5 kanıtı fikstürü | Kaynak değişikliği/gönderimden önce HOLD |
| AR03 | Ağ/GPU/üretim kaynakları yasakken içe aktarma | İçe aktarmada model, PBX, DB, iş parçacığı veya servis başlatma yok |
| AR04 | Yetkisiz yol veya çakışan çalışma ağacı sahibi | Üzerine yazma yok; HOLD ve güvenli rapor |
| AR05 | Tüm gerçek çıkış giriş noktalarının envanteri | Bulunan her rota özellik kimliği, sahip, bayrak ve biçime eşlenir |
| AR06 | Mevcut eski render karakterizasyonu | Düzenlemeden önce gerçek beklenen DSP sırası ve aktarım/varsayılan davranışı yakalanır |
| AR07 | Kabul edilmiş oturum başına katı/eski seçimi | Tek otorite, tek gönderim, sabitlenmiş rota; varsayılanlar korunur |
| AR08 | Aynı sentetik sesin gölge karşılaştırması | Sınırlı yan etkisiz karşılaştırma; ikinci gönderim yok |
| AR09 | Kabul edilmiş M01 `AudioChunk`/`RenderedFrame`/`PlaybackEvent` | Gerçek sözleşme eşlemesi; yinelenen genel tür yok |
| AR10 | Bilinmeyen zorunlu kapsam veya uyumsuz şema | Tipli ret/HOLD; sentetik kimlik yok |
| AR11 | Bilinen sayılı geçerli ham 48k mono Float32 yük | Bir kez kabul; değiştirilemez kaynak değişmez |
| AR12 | Yanlış hız, kodlama veya kanal/düzen | Yeniden etiketleme veya düzleştirme olmadan ret |
| AR13 | NaN/Inf, geçersiz yük uzunluğu, bool örnek sayısı | DSP/PCM dönüşümünden önce ret |
| AR14 | Aşırı sayı/bayt çarpımı veya sıfır veri çerçevesi | Tahsisten önce ret; boş veri EOS değildir |
| AR15 | Açık F5 yapısal hatası ile akustik UNKNOWN | Hata engeller; yalnız akustik UNKNOWN PASS'e yükseltilmez |
| AR16 | Aynı kimlikli çakışan parça veya sıra boşluğu | Yinelenen render yok; açık sıra/ret politikası |
| AR17 | Güvenilir WEB/AUDIOSOCKET seçimi | Kesin onaylı hız/biçim/profil sabitlenir |
| AR18 | Bilinmeyen veya sahte kanal üst verisi | Yetkisiz profil veya aktarım seçimi yok |
| AR19 | Akış başladıktan sonra yapılandırma değişir | Eski etkin profil korunur; yeni dönem açık |
| AR20 | A/B araya girmiş bağımsız akışlar | Her DSP çıktısı yalıtılmış referansına sabit toleransta eşit |
| AR21 | F0 giriş ve F6 çıkış yeniden örnekleyici örnekleri | Paylaşılan değiştirilebilir durum yok; ayrı yön ve sahipler |
| AR22 | Aynı sürekli generation içinde parça sınırları | Filtre geçmişi gerçek aşama politikasına göre korunur |
| AR23 | İptal edilmiş kalıntıdan sonra yeni generation/dönem | Eski filtre/kuyruk/çerçeve örnekleri yeni generation'a ulaşmaz |
| AR24 | Mevcut HPF'den (etkinse) analitik alçak frekans sinyali | Doğrulanmış taban yanıtı ve sıra; onaylı tolerans |
| AR25 | Mevcut EQ'dan (etkinse) analitik geçirme bandı sinyali | Doğrulanmış taban yanıtı; yeni EQ yok |
| AR26 | Mevcut limiter'dan (etkinse) yüksek genlik | Gerçek eski limiter sonucu korunur; gizli kazanç değişikliği yok |
| AR27 | Gerçek sınırda mevcut fade | Kanıtlanmış sınırda bir kez; çerçeve başına fade yok |
| AR28 | Kapalı DSP/konfor gürültüsü veya deney bayrağı | Onaylı kapalı davranış değişmez; sessiz etkinleşme yok |
| AR29 | Daha önce uygulanmamış açık desteklenen `post_pause` | Kabul edilen sınırda örnek muhasebesiyle tam bir kez |
| AR30 | Null duraklama veya yukarıda uygulanmış hız | Yinelenen duraklama veya hız dönüşümü yok |
| AR31 | Desteklenmeyen/bilinmeyen hız, duraklama, kontrol üst verisi | Sözleşmeye göre açık desteklenmiyor/HOLD; sahte uygulama yok |
| AR32 | Negatif/sonlu olmayan/devasa süre | Tahsisten önce ret; sınırlı sessizlik üretimi |
| AR33 | 48k→16k bilinen ardışık örnek sayısı | Sabit politikaya göre doğru oran ve tam akış sayısı |
| AR34 | 48k→8k bilinen ardışık örnek sayısı | Sabit politikaya göre doğru oran ve tam akış sayısı |
| AR35 | Asal ve düzensiz parça bölmeleri, iki hız | EOS sonrası aynı sürekli referansla karşılaştırma; parça başına kayma yok |
| AR36 | Uzun sınırlı sentetik akış, tekrarlı minik parçalar | Rasyonel faz/sayaçlar, sınırlı durum, birikmiş yuvarlama hatası yok |
| AR37 | Başlangıç tamponlama ve kuyruk boşaltma | Açık gecikme ve bir kez kuyruk; sahte örnek yok |
| AR38 | 1 kHz geçirme bandı, iki profil, DSP kapalı | Önceden beyan edilen taban/arka uç toleransını karşılar |
| AR39 | Web için 12 kHz, telefon için 6 kHz giriş | Onaylı toleransa göre kenar yumuşatma; ölçülen sentetik oran raporlanır |
| AR40 | Bekleyen yeniden örnekleyici durumuyla EOS öncesi iptal | Eski kuyruk yayılmaz; kesin hesaplanmış atma |
| AR41 | Sıfır, işaretli sınırlar, bilinen sonlu kesirler | Beklenen onaylı PCM16 sayısal eşlemesi |
| AR42 | Aralık dışı pozitif/negatif örnekler | Doyum, tamsayı sarması değil; etkilenen örnekler sayılır |
| AR43 | Negatif tamsayı ve bilinen PCM vektörü | Kesin little-endian baytlar |
| AR44 | Yarım adım yuvarlama eşitlikleri | Belgeli kural aynen uygulanır |
| AR45 | Ham tepe, limiter ve niceleme doyumu | Ayrı sayımlar; sonlu olmayan reddedilir; uydurma dBFS yok |
| AR46 | Web 320 örnek | Bir 20 ms 640 B tam çerçeve |
| AR47 | Telefon 160 örnek | Bir 20 ms 320 B tam çerçeve |
| AR48 | Çoklu düzensiz yeniden örneklenmiş bloklar | Tam çerçeveler sıralı; sınırlı kalan korunur |
| AR49 | Kısa kalanla EOS | Onaylı kısa/dolgu politikası ve kesin `valid_sample_count` |
| AR50 | Tam çerçeve sınırında EOS | Ek boş/tamamen dolgu veri çerçevesi yok |
| AR51 | Kasıtlı sessizlik ve terminal dolgu | Sessizlik geçerli içerik; dolgu ayrı ve iki kez sayılmaz |
| AR52 | Yinelenen/bayat terminal veya EOS | İkinci kuyruk veya terminal olay yok; yeni generation etkilenmez |
| AR53 | Parçalar arası sıra/ofset ilerlemesi | Belgeli kapsamda çıkış alanında monoton imleç |
| AR54 | 48k/16k/8k alanlarında iptal/atma muhasebesi | Açık aşama/hız defteri dengelenir; uyuşmayan sayılar karşılaştırılmaz |
| AR55 | Değiştirilebilirlik, çerçeve biçimi uyuşmazlığı veya geçersiz terminal sayısı | Ret; commit sonrası sahipli yük değiştirilemez |
| AR56 | Tam 8k PCM telefon çerçevesi | Destekleniyorsa gerçek tel başlığı `10 01 40`; kesin 320 baytlık LE gövde |
| AR57 | Kısmi/birleşik bayt sınırlı çoklu mesaj | Mevcut ayrıştırıcı/serileştirici sözleşmesi korunur; TCP paket sınırı değildir |
| AR58 | Desteklenmeyen tür/uzunluk taşması | Gönderimden önce ret; bozuk başlık yok |
| AR59 | Mevcut UUID/sonlandırma/hata/DTMF kontrolü | Ayrı yol korunur; kontrol ses temposuna girmez |
| AR60 | Aktarım kısmi yazma/belirsiz gönderim bildirir | Kör yeniden gönderim yok; doğru belirsizlik; güvenli kapanış yolu |
| AR61 | Web tam çerçeve | Destekleniyorsa 640 B PCM hedefli gerçek zarf; AudioSocket başlığı yok |
| AR62 | Mevcut web el sıkışma/kontrol ve istemci tarafı tempo | Korunur; yinelenen tempo yok; arayüz şeması değişmez |
| AR63 | İstemci yetenek uyuşmazlığı | Katı etkinleştirme HOLD; sessiz hız değişimi yok |
| AR64 | Sahte saatte sürekli 20 ms zamanlama | Kesin mutlak hedefler; birikimli uyku kayması yok |
| AR65 | Periyot içinde gönderim işleme gecikmesi | Sonraki hedef mutlak; tamamlanmadan sonra ek 20 ms yok |
| AR66 | Son tarihten sonra geç uyanma / yavaş boşalma | Sınırlı yeniden çapalama veya açık hata; yakalama patlaması yok |
| AR67 | Boşluk sonra veri devam | Açık boşluk/yeniden çapalama; gizli konfor sessizliği yok |
| AR68 | Saat alanı uyuşmazlığı veya duvar saati sıçraması | Geçersiz çıkarma yok; monoton zamanlama etkilenmez |
| AR69 | Yavaş alıcı ve sınırlı kapasite | Sayı/bayt/süre/uçuşta sınırı; açık geri basınç veya iptal |
| AR70 | Render öncesi ve sırasında iptal | Bayat sonuç kabul edilmez; gerçek kaynak ömrü korunur |
| AR71 | Çekişten sonra gönderimden önce bariyer | İptal kazanırsa sıfır bayat gönderim |
| AR72 | Önce gönderim sonra iptal | Uçuşta olabilir; geri çağırma iddiası yok; yinelenen gönderim/bırakma yok |
| AR73 | Sentezi bitmiş ama boşaltma yetkili generation | Geçerli son çerçeveler akar; iptal kalanları engeller |
| AR74 | Mevcut duraklat, bayat devam, yeni generation | Yalnız yetkili gönderilmemiş veri sürer; tekrar oynatma yok; F6-B geliştirmesi ertelenir |
| AR75 | Kopma, yinelenen kapanış/geri çağrı ve yeniden bağlanma | Sınırlı temizlik, yeni enkarnasyon, oturumlar arası medya yok |
| AR76 | İşçi/aktarım tamamlanması bilinmiyor | Kira tutulur/karantina; açık HOLD/FAIL; sahte temizlik yok |
| AR77 | Sunucu fikstüründe QUEUED/STARTED/DRAINED/COMPLETED | Doğru SERVER kapsamı; uydurma CLIENT/PBX/ENDPOINT makbuzu yok |
| AR78 | Mevcut boşaltma komutu ile gerçek yerel temizlik | FLUSH_REQUESTED ile kapsamlı FLUSHED ayrı; duyulan kesme iddiası yok |
| AR79 | Telemetri taşması ve özel dalga/kişisel veri işareti | Güvenli maskeleme/düşürme sayımı; iptal/gönderim etkilenmez |
| AR80 | Sahte modelle gerçek F5 orkestrasyonu geçerli `AudioChunk` yayar | Gerçek F6 yakalanan alıcıya render eder; yeniden normalizasyon veya çift DSP yok |
| AR81 | Kanıtlandığı haliyle eski metin önizleme, karşılama, aktarım ve DTMF yolları | Mevcut API davranışı ve yan etki sayısı korunur; yeni iş yürütmesi yok |
| AR82 | Gerçek M02 iptali + gerçek F6 + kaydeden aktarım | Belirlenimci çit ve tamamlanma kapsamları; sahte uzak oynatma yok |
| AR83 | M00/M01/M02/M04/F0/F5 etkilenen regresyonlar, mevcut arayüz/API/DB/yapılandırma envanteri | Açıklanamayan özellik/API/tel regresyonu yok; gerçek koşucu sonuçları |
| AR84 | İncelenmiş fark, kaynak hash'leri, geri dönüş provası ve temizlik | Yalnız yetkili değişiklikler; geri alınabilir etkinleştirme; önceki kanıt üzerine yazılmaz |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F6-A-G00 | Ön kontrol | Gerçek CG00–CG11, F5-A/M02 kabulü, güncel soy ve onay |
| F6-A-G01 | Tek otorite | Tek render/aktarım otoritesi, pasif içe aktarma, gerçek rota envanteri ve izin listesi |
| F6-A-G02 | Sözleşme ve profil | Kabul edilmiş M01/M02/F5 sözleşmeleri ve güvenilir akış/profil seçimi |
| F6-A-G03 | Giriş | Ham biçim, yük sayısı/sahipliği, yapısal koruma ve sınırlı doğrulama |
| F6-A-G04 | Durum | Sabitlenmiş yapılandırma ve akış/dönem/generation durum yalıtımı |
| F6-A-G05 | Eski DSP | Gerçek eski DSP davranışı/sırası/varsayılanları; çift uygulama yok |
| F6-A-G06 | Kontroller | İstenen/etkin kontrol sahipliği ve bir kez duraklama anlamı |
| F6-A-G07 | Yeniden örnekleme | İki hızda durumlu; bölme/sayı/EOS/kenar yumuşatma testleri sabit toleransla |
| F6-A-G08 | Niceleme | PCM16 ölçek/yuvarlama/doyum/bayt sırası ve kesin çerçeve baytları |
| F6-A-G09 | Çerçeveleme | 20 ms çerçeveleme, geçerli sayı, terminal ve örnek muhasebesi |
| F6-A-G10 | AudioSocket | Yalıtılmış fikstürde gerçek AudioSocket tel uyumu; kontrol ayrımı |
| F6-A-G11 | Web | Mevcut web aktarım uyumu ve tempo sahipliği |
| F6-A-G12 | Zamanlama | Monoton tempo, geç kalma/boşluk, yakalama patlaması yok |
| F6-A-G13 | Akış ve çit | Sınırlı akış, M02 bayat gönderim çiti ve uçuşta ayrımı |
| F6-A-G14 | Yaşam döngüsü | EOS/iptal/kapanış/kira temizliği; mevcut kontrol anlamı |
| F6-A-G15 | Olaylar | `PlaybackEvent` kapsam doğruluğu, M04 güvenli telemetri ve M07 gizlilik |
| F6-A-G16 | Entegrasyon | Onaylı test ikizleriyle gerçek F5/F6 bütünleşmesi; eski yol korunumu |
| F6-A-G17 | Test kanıtı | AR01–AR84 gerçek kapsamlı sonuçlar; zorunlu atlama yok |
| F6-A-G18 | Regresyon | Etkilenen regresyonlar, kaynak bütünlüğü ve incelenmiş geri dönüş |
| F6-A-G19 | Devir | Bağımsız inceleme, tüketici devri ve W2_GATE plan kaydı; uydurma W2 sonucu yok |



---

<a id="paket-w2-gate"></a>
### W2_GATE — F0–F6 yapısal uçtan uca kapı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W2/W2_GATE-w2-kapisi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W2 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | CORE_GATE, F0-A, F1-A, F2-A, F3-A, F4-A, F5-A, F6-A |
| Sonraki | F1-B, F6-B, F2-B, F3-B, F4-B, F5-B, F0-B, F2-C, F1-C, F3-C, F4-C, F5-C, F6-C, F6-D, F5-D |
| Ortam | CPU (sahte Whisper/Qwen/FreyaTTS, bellek içi AudioSocket, geçici DB) |
| Bayrak | Testte tüm `f0…f6_pipeline_v2` = `strict`; üretim varsayılanları değişmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 0 / 24 / 12 |

#### Görevler (0)

Ayrı atomik görev satırı yoktur.
#### Test tanımları (24)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| WI01 | Çekirdek + tüm A paketlerinin kabulü ve güncel entegre kaynak | Tüm önkoşullar gerçek ve geçerli; bayat/eksik kanıt engeller; kaynak değişikliği yok |
| WI02 | Sentetik sinyal ve sahte model sağlayıcılarıyla gerçek F0–F6 katı web yolu | Gerçek tam zincir; son web çerçeve biçimi ve sırası doğru; gerçek oynatma iddiası yok |
| WI03 | Bellek içi AudioSocket ile gerçek F0–F6 katı telefon yolu | Gerçek giriş/DTMF ayrımı ve 8k PCM giden tel fikstürü; PBX/SIP iddiası yok |
| WI04 | Düzensiz giriş bölmeleri ve F1 aday ön kayıt işaretleri | Örnek işareti F0/F1/F2 boyunca korunur; yinelenen/dolgu konuşma sayılmaz |
| WI05 | Kısa yanlış başlangıç, sonra geçerli konuşma | Yanlış aday için ASR işi yok; geçerli tur için tek final `Utterance` |
| WI06 | Sahte Whisper tembel segmentleri ve gerçek M06 işi | P1 final çıkarım; kira gerçek sahte sağlayıcı bitişine kadar; ham metin aynen |
| WI07 | ASR NO_SPEECH/ERROR ile OK | OK dışı normal iş rotasını yürütmez; mevcut güvenli işleme; uydurma metin yok |
| WI08 | F2'den F3'e otomotiv takma adı/belirsiz aday | Ham değişmez; M05 adayı katalog veya müşteri doğrulaması değil; güvenli netleştirme |
| WI09 | Mevcut belirlenimci karşılama/basit diyalog | Gereksiz Qwen veya iş değişikliği yok; gerçek F4/F5/F6 zinciri |
| WI10 | Sahte Qwen ile mevcut LLM destekli yol | Gerçek M06 P3 isteği; öneri M07'de doğrulanır; doğrudan DB/araç atlaması yok |
| WI11 | Doğrulanmış fikstür aktörü, uygunluk ve açık onayla mevcut randevu akışı | Gerçek M07 kontrolü + yalıtılmış iş sağlayıcısı; tek kapsamlı etki; doğru MOCK makbuz yanıtı |
| WI12 | Onaydan sonra saat düzeltilir, sonra yinelenen istek | Eski onay geçersiz; yetkisiz yürütme veya yinelenen etki yok |
| WI13 | Sağlayıcı fikstür etkisini commit eder, sonra zaman aşımı / görüşme iptali | Uygunsa UNKNOWN/uzlaştırma; kör yeniden deneme veya uydurma başarı yok; bayat konuşma bağımsız engellenir |
| WI14 | Güvenilmeyen metin yetkisiz CRM veya araç eylemi ister | M07 belirlenimci red; korunan veri sızmaz; yalnız güvenli yanıt |
| WI15 | Para/model/saat korumalı öbekli F3 yanıtı | Gerçek F4 kritik değerleri korur; F4/F5 boyunca tek normalizasyon; korumalı parçalar sağlam |
| WI16 | Oturum ortasında F4 plan revizyonu/ses/profil değişimi | Sabitlenmiş model/sözlük/ses başvuruları; Leyla 9 ve onaylı deney fikstürü korunur; uyuşmazlık reddedilir |
| WI17 | F5 ham generation, gerçek M06 zamanlayıcı ve F6 render | P2/P4; gerçek yerel tamamlanma sahte sınırı; geçerli ham 48k Float32 → doğru PCM; tekrarlı DSP yok |
| WI18 | Düzensiz F5 parçaları, terminal EOS, duraklama üst verisi | Gerçek F6 durumlu yeniden örnekleme; geçerli/dolgu muhasebesi; ek terminal paket veya çift duraklama yok |
| WI19 | ASR veya TTS yerel işi sırasında iptal | M02 sonuç çiti; M06 kirayı gerçek sahte bitişe kadar tutar; bayat F3/F6 teslimi yok |
| WI20 | F6 gönderiminden önce ve sonra iptal bariyeri | Önce iptal engeller; önce gönderimde uçuşta olabilir; uzaktan geri çağırma/boşaltma iddiası yok |
| WI21 | Farklı profil ve durumlu araya girmiş iki oturum | ASR/VAD/DSP/slot/çerçeve/makbuz sızıntısı yok; sahip olunan tüm kaynaklar geri alınır |
| WI22 | Yavaş alıcı, geç saat uyanması, kuyruk/telemetri doygunluğu ve kopma | Sınırlı davranış; yakalama patlaması yok; güvenli kontrol/temizlik ve açık atma; yeni F6-B garantisi yok |
| WI23 | Gerçek mevcut API/arayüz/DB/yapılandırma/tel ve DTMF/aktarım/outbox regresyon eşlemesi | Tüm meşru taban davranışı korunur; güvenlik kusurları engellenir; sessiz varsayılan kayması veya ek etki yok |
| WI24 | M04 izi, rapor hash'leri, kapsam/köken ve kapı birleştirme | Bağlı oturum/tur/generation; gerçek test kanıtı; yalnız mock kapsamı; duyulan metrik veya sahte PASS yok; doğru hazırlık |

#### Kabul kapıları (12)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| WG00 | Önkoşullar | Gerçek çekirdek ve yedi A paketi kabulü, onay, doğrulanmış soy, çözülmemiş engel incelemesi |
| WG01 | Kompozisyon | Entegre kaynak/fikstür anlık görüntüsü, gerçek kompozisyon, aşama başına tek sahip, test yalıtımı, dış etki yok |
| WG02 | Test aileleri | Tüm zorunlu çekirdek/katman aileleri, M00 kontrolleri ve uygulanabilir özgün regresyonlar yeniden çalışmış ve kabul; gerçek sayı/kimlikler |
| WG03 | Tam yollar | Gerçek F0–F6 ve adaptörlerle tam web ve telefon yapısal yolları (WI02–WI03); yakalanan tel çıktısı |
| WG04 | Giriş sözleşmeleri | F0/F1/F2 giriş/örnek/durum/ham transkript/kabul sözleşmeleri (WI04–WI08) |
| WG05 | Diyalog ve güvenlik | F3 diyalog, M06 Qwen, M07 yetki/onay/makbuz ve iş korumaları (WI09–WI14) |
| WG06 | Dil ve sentez | F4/F5 korumalı değerler, tek normalizasyon, seed/revizyon, gerçek orkestrasyon ve M06 kirası (WI15–WI17) |
| WG07 | Render ve aktarım | F6 gerçek yeniden örnekleyici/PCM/çerçeve/EOS/tempo ve doğru aktarım kapsamı (WI17–WI18, WI22) |
| WG08 | İptal ve yalıtım | İptal yarışları, uçuşta ayrımı, kaynak temizliği ve iki oturum yalıtımı (WI19–WI22) |
| WG09 | Uyum | Gerçek uyum regresyon matrisi ve rota/bayrak/özellik korunumu (WI23) |
| WG10 | Test kanıtı | WI01–WI24 gerçekten geçmiş; M04 güvenli korelasyon ve M08 kanıt kökeni doğrulanmış; uydurma metrik yok (WI24) |
| WG11 | İnceleme ve devir | Bağımsız inceleme, geri dönüş başvurusu, açık W2 yapısal kararı ve yetkili sonraki dalga devri; ertelenen kabuller NOT_RUN |



---

<a id="paket-f1-b"></a>
### F1-B — İki aşamalı söz kesme (barge-in)

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F1-B-soz-kesme.md)

| Alan | Değer |
| --- | --- |
| Dalga | W3 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F1-A, F5-A, F6-A |
| Sonraki | F6-B, F1-C |
| Ortam | CPU (sahte saat, sahte yerel iş, kaydeden aktarım) |
| Bayrak | `f1_pipeline_v2` + M03 profili `f1.barge_in` (katı kip açıkça seçilir; varsayılan eski davranış) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 80 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F1-B.01 | Ön kontrol |
| F1-B.02 | Envanter |
| F1-B.03 | Sahiplik |
| F1-B.04 | Sözleşme eşlemesi |
| F1-B.05 | Aday bağlama |
| F1-B.06 | Uygunluk |
| F1-B.07 | Profil |
| F1-B.08 | Deneme yaşam döngüsü |
| F1-B.09 | Duraklatma köprüsü |
| F1-B.10 | Sınırlı tutma |
| F1-B.11 | Onay/ret |
| F1-B.12 | Devam |
| F1-B.13 | Tempo yeniden çapalama |
| F1-B.14 | Kesin kesme |
| F1-B.15 | M06 koordinasyonu |
| F1-B.16 | Hedefli boşaltma |
| F1-B.17 | Zaman aşımı ve temizlik |
| F1-B.18 | Giriş sürekliliği |
| F1-B.19 | M07 sınırı |
| F1-B.20 | M04 |
| F1-B.21 | Entegrasyon |
| F1-B.22 | Testler |
| F1-B.23 | Geri dönüş |
| F1-B.24 | Kabul ve devir |

#### Test tanımları (80)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| BI01 | W2 kabul bildirimi yok veya NOT_RUN | HOLD; sıfır kaynak düzenleme/etkinleştirme |
| BI02 | Bayat W2 soyu, bir zorunlu WG kapısı başarısız | Kanıta göre HOLD/FAIL; uygulamaya başlanmaz |
| BI03 | F1-A/F5-A/F6-A kabulü veya sahip yetkisi yok | Yürütme engellenir; çıkarılmış hazırlık yok |
| BI04 | Ağ/model/GPU işaretleriyle incelenmiş modüllerin içe aktarılması | Pasif içe aktarma; servis veya model erişimi yok |
| BI05 | Geçerli M01 `SpeechEvent` ve gerçek M02 `PauseRef` adaptörü | Aynı kimlikler, bilinen kapsam, gerçek köken |
| BI06 | Bilinmeyen enum, bozuk dönem, negatif örnek ofseti veya bool kimlik | Güvenli ret; yan etki yok |
| BI07 | Güncel giriş adayı, canlı bekleyen çıkış yok | Duraklatma yok; normal F1-A yaşam döngüsü |
| BI08 | Canlı kuyruktaki çıkış ve uygun aday | Tek deneme ve tek hedefli duraklatma |
| BI09 | Sentez bekliyor ama oynatma gözlenmedi | Onaylı profil uygulanır; "oynatma başladı" denmez |
| BI10 | Tamamen tükenmiş terminal çıkış | Duraklatma yok; tekrar veya generation dirilmesi yok |
| BI11 | Kalan çalınabilir kuyruk çerçeveli terminal sentez | Gerçek M02 çıkış kapısı uygunluğu; yanlış "tükendi" iddiası yok |
| BI12 | Eski generation için gecikmeli oynatma olayı | Yeni generation hedeflenmez |
| BI13 | Bilinmeyen hedef kimliği veya yanlış giriş dönemi | Geniş iptal yok; güvenli ret |
| BI14 | Aynı dış arayan etiketli eşzamanlı A/B oturumları | Ayrı enkarnasyon/hedef; B etkilenmez |
| BI15 | Duraklatma onayından önce aynı aday tekrarlanır | Tam bir komut; son tarih değişmez |
| BI16 | F1-A 512 örneklik yüksek pencere, sonra düşük skor | Yalnız aday, sonra açık ret; final ASR işi yok |
| BI17 | Önerilen 64 ms fikstüründe iki uygun gerçek pencere | Aynı aday onaylanır; ayrı VAD çıkarımı yok |
| BI18 | Skor eşitliği ve histerezis sınırları | Kabul edilmiş F1-A anlamı aynen; çelişen F1-B eşiği yok |
| BI19 | Geçersiz/sonlu olmayan model gözlemi veya eksik aralık | Sessizlik veya onay değil; açık hata/bilinmiyor |
| BI20 | Kısmi giriş çerçevelerine yayılan aday | Kesin giriş ofseti ve geçmiş; yinelenen pencere yok |
| BI21 | Başlangıçtan önce F1-A lookback işareti | İşaret gerçek mevcut geçmiş içinde bir kez korunur |
| BI22 | Sabitlenmiş geçmişli reddedilen aday | Uygun sabitlemeler bırakılır; ek giriş turu veya ASR isteği yok |
| BI23 | Onaylanan başlangıç uzak duraklatma onayından önce gelir | Hedefin doğru yerel kesmesi; uzak onay gerekmez |
| BI24 | Farklı aday için onay olayı | Güncel denemenin kesme/devamı yok |
| BI25 | Sonlu sınırlar ve saatli geçerli profil | Sabitlenmiş kabul edilmiş politika uygulanır |
| BI26 | Geçersiz son tarih, NaN, pozitif olmayan sınır veya uyumsuz süre | Profil reddedilir; canlı varsayılan değişmez |
| BI27 | Duraklatılmışken profil revizyonu değişir | Deneme eski sabit revizyonu kullanır; zamanlayıcı sıfırlanmaz |
| BI28 | Yerel gönderilmemiş çıkışla yumuşak duraklatma | M02 kapısı kapanır; aynı tur/generation/plan/seed |
| BI29 | Yerel gönderim sıralanmadan önce gönderim ile duraklatma yarışı | Duraklatılan generation için yeni gönderim yok |
| BI30 | Duraklatmadan önce sıralanmış gönderim | Uçuşta/olası işaretlenir; geri çağırma iddiası yok |
| BI31 | Yumuşak duraklatma sırasında bekleyen F5 işi | Yalnız duraklatma yüzünden kesin iptal edilmez; kira tutulur |
| BI32 | Ayrılmış kapasiteyle duraklatma sırasında F5 tamamlanır | Geçerli tutulan gönderilmemiş yük tam bir kez |
| BI33 | Kapasite yokken F5 tamamlanır | Sınırlı geri basınç veya açık iptal; sessiz kayıp sonra devam yok |
| BI34 | Medya tutma öğe/bayt/süre sınırına ulaşır | Gerçek politika tüm tutulan ve uçuştaki sahipleri sınırlar |
| BI35 | Tam medya tamponu, acil kontrol ve taze giriş | Kontrol/giriş kilitlenmeden ilerler |
| BI36 | Yinelenen duraklatma zamanlayıcısı | Tek etkin zamanlayıcı; sınırlı görev sayısı |
| BI37 | Son tarihten önce açık yanlış aday | Aynı etkin generation ve jetonun yerel devamı |
| BI38 | Gönderilen 0–1; tutulan 2–4 | Yalnız 2'den devam; yük özetleri ve sıra eşleşir |
| BI39 | Duraklatılmışken F6 yeniden örnekleyici kalanı/DSP durumu | Tutulan durum değişmez; yeni fade/normalizasyon yok |
| BI40 | Uzun duraklatma sonra devam, gecikmiş eski tempo | Kabul edilen sınırdan yeniden çapalama; yakalama patlaması yok |
| BI41 | Duraklatma sırasında başarılı uçuştaki gönderim tamamlanması | Uzlaştırılmış imleç; tamamlanmış sıranın tekrarı yok |
| BI42 | Duraklatma sırasında bilinmeyen kısmi yazma | Kör yeniden gönderim yok; aktarım politikasına göre açık bilinmiyor/iptal |
| BI43 | İptalden sonra devam denemesi | Ret; iptal edilmiş generation terminal |
| BI44 | Yanlış generation, plan revizyonu veya jeton | Ret; güncel çıkışa dokunulmaz |
| BI45 | Aynı generation'ın ikinci duraklatmasından sonra eski jeton geri çağrısı | ABA devamı yok; yeni jeton güncel kalır |
| BI46 | Yinelenen devam | Tek yetkili kapı geçişi; yinelenen gönderim yok |
| BI47 | Duraklatılmışken hedef tamamen tükenir | Sahte duyulan devam veya tekrar olmadan deneme çözülür |
| BI48 | Yerel komuttan sonra devam geri çağrısı hatası | Açık hata/bilinmiyor ve kontrollü kurtarma/iptal; sahte duyulan durum yok |
| BI49 | Canlı duraklatılmış çıkışla onaylanan güncel aday | Tek atomik iptal, duraklatma geçersiz, sahipli gönderilmemiş silinir |
| BI50 | Yerel duraklatma tamamlanmadan onaylanan başlangıç | Doğrulanmış kesin kesme hedefi yine çitler; çift geçiş yok |
| BI51 | Kesin kesmeden sonra geç aday reddi | İptal edilmiş generation geri alınmaz |
| BI52 | Birden çok geri çağrıdan tekrarlanan kesme | Tek etki ve idempotent sonuç |
| BI53 | Eski kesme geri çağrısından önce yeni generation oluşturulur | Yalnız eski hedef; yeni generation asla iptal/boşaltılmaz |
| BI54 | Atomik gönderimden önce bariyer, kesme kazanır | Çitten sonra sıfır eski generation gönderimi |
| BI55 | Gönderimden sonra bariyer kazanır, sonra kesme | Önceki uçuştaki açıkça olası; sonraki gönderimler engellenir |
| BI56 | Kesin kesmede kuyruktaki F5 işi | Gerçek M06 üzerinden iptal; çitten sonra gönderim yok |
| BI57 | Kesmede çalışan yerel DiT/VAE işi | Sonuç çitlenir; kira gerçek tamamlanmaya kadar tutulur |
| BI58 | Yerel future iptal edildi ama işçi hâlâ aktif | Erken kira bırakma veya model boşaltma yok |
| BI59 | Yeni generation'dan sonra geç biten yerel iş | Eski çıktı reddedilir; gerçek kira bir kez bırakılır |
| BI60 | Yinelenen yerel tamamlanma / istisna | Defter negatif değil; çift bırakma yok |
| BI61 | Yerel tamamlanma bilinmiyor ve karantina sınırı dolu | Sahiplik izlenir; sınırlı ret; sahte geri alım yok |
| BI62 | Boşaltma niyeti geri çağrısı yerelde başarılı | Tek hedefli niyet; uydurma uç onayı yok |
| BI63 | AudioSocket'te doğrulanmış boşaltma yeteneği yok | Uydurma protokol mesajı yok; uzak durum bilinmiyor |
| BI64 | Boşaltma geri çağrısı hata fırlatır veya gecikmiş onay gelir | Çit kapalı kalır; güvenli kapsam/neden; dirilme yok |
| BI65 | Bayat boşaltma, yeni generation için yeniden kullanılan akışı hedefler | Güvensiz etki bastırılır; yeni ses silinmez |
| BI66 | Sahte saat çözülmeden son tarihe ulaşır | Hedefin kontrollü iptali, ayrı zaman aşımı nedeni; sentetik başlangıç yok |
| BI67 | Sınırda devam ve zaman aşımı, iki olay sırası | Tek sıralı sonuç; süresi dolmuş jeton yeniden açamaz |
| BI68 | Son tarihten önce açık ret ve sonra eski zamanlayıcı | Devam bir kez başarılı; bayat zamanlayıcı etkisiz |
| BI69 | Duraklatılmışken kopma, biçim dönemi değişimi veya oturum kapanışı | Deneme geçersiz; sahte akustik sessizlik yok, geç devam yok |
| BI70 | Giriş kesin kesme ve endpoint boyunca sürer | F1-A final `Utterance` bir kez teslim; eski çıkış iptali yeni girişi iptal etmez |
| BI71 | Duraklatma/tam tampon sırasında DTMF | Mevcut ayrı yol ve yetkili davranış korunur; yinelenen rakam veya uydurma VAD yok |
| BI72 | M07 commit edilmiş randevu, konuşma yanıtı kesilir | Kalıcı makbuz korunur/uzlaştırılır; geri alma veya ikinci yazma yok |
| BI73 | M07 commit kabulünden önce iptal / bilinmeyen sağlayıcı | Yetkili M07 sonucuna uyulur; tahmini ret/başarı veya kör yeniden deneme yok |
| BI74 | Onay sorusu sırasında aday, final rıza yok | Akustik olaya dayalı işlem yok; sorunun duyulduğu varsayılmaz |
| BI75 | M04 kuyruğu dolu / abone hata fırlatır | Kontrol tam bir kez ilerler; güvenli düşürme sayımı |
| BI76 | Ses/metin/sağlayıcı istisnasında gizlilik işaretleri | Olay/rapor/günlükte ham yük veya kişisel veri yok |
| BI77 | Saatler arası istemci onayı ve sunucu iptali | Geçersiz zaman çıkarması yok; duyulan metrik null |
| BI78 | Gerçek entegre F1-A → F1-B → M02/M06/F5-A/F6-A, sahte yerel sınırlar | Yanlış duraklatma/devam ve onaylı kesme yolları gerçek kodu kanıtlar; ikinci otorite yok |
| BI79 | Eski/katı/gölge yol tekrarı, özellik kimlikleri, mevcut genel protokol | Meşru eski davranışlar korunur; gölge ek etkisiz; istenmeyen varsayılan değişimi yok |
| BI80 | Yalıtılmış geri dönüş, kanıt bildirimi ve eksik testle kapı değerlendirmesi | Önceki durum yeniden üretilebilir; eksik/sahte kanıtla PASS yok; kaynak bütünlüğü |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F1-B-G00 | Ön kontrol | Gerçek çekirdek ve W2 kabulü, F1-A/F5-A/F6-A bağımlılıkları, onay ve uyumlu soy; BI01–BI04 |
| F1-B-G01 | Tek sahip | Tek kesme karar sahibi; genel protokoller değişmez; ikinci VAD/çalışma zamanı/kuyruk/zamanlayıcı yok; BI04, BI78–BI79 |
| F1-B-G02 | Sözleşme | M01/M02 kimlik ve özel sözleşme eşlemesi; uydurma kimlik/kapsam yok; BI05–BI06, BI13–BI15 |
| F1-B-G03 | Uygunluk | Yetkili çıkış uygunluğu; terminal sentez ile tükenme ayrımı; bayat hedef yok; BI07–BI14 |
| F1-B-G04 | Aday | Gerçek F1-A iki aşamalı aday/başlangıç/ret noktası, lookback, spekülatif tur yok; BI16–BI24 |
| F1-B-G05 | Profil | Kabul edilmiş profil sabitleme, sonlu sınır/son tarih; sessiz varsayılan yok; BI25–BI27 |
| F1-B-G06 | Duraklatma | M02 geri alınabilir kapı, duraklatma jetonu ve atomik gönderim sınırı; generation/seed değişmez; BI28–BI31, BI36 |
| F1-B-G07 | Tutma | Sınırlı tutma/geri basınç ve giriş/kontrol ilerlemesi; sessiz süreklilik kaybı yok; BI32–BI35 |
| F1-B-G08 | Devam | Aynı generation devamı, kesin gönderilmemiş imleç, tekrar yok, durum ve tempo korunur; BI37–BI48 |
| F1-B-G09 | Kesin kesme | Atomik ve geri alınamaz; çitten sonra eski gönderim yok; BI49–BI55 |
| F1-B-G10 | M06 | Kuyrukta/çalışan ayrımı, yerel tamamlanma ve kira sahipliği; BI56–BI61 |
| F1-B-G11 | Boşaltma | Hedefli niyet, gerçek yetenek; uzak/duyulan iddia veya generation'lar arası silme yok; BI62–BI65 |
| F1-B-G12 | Zaman aşımı | Belirlenimci yarışlarla sınırlı zaman aşımı/temizlik/dönem işleme; BI66–BI69 |
| F1-B-G13 | Giriş | Yeni giriş, F1-A final devri ve ham DTMF bağımsız; BI20–BI22, BI70–BI71 |
| F1-B-G14 | M07 | M07 etkileri ve onay sınırı korunmuş; BI72–BI74 |
| F1-B-G15 | Gözlem | Güvenli M04 gözlemi; kontrol bağımlılığı, saatler arası veya duyulan uydurma yok; BI75–BI77 |
| F1-B-G16 | Entegrasyon | Gerçek entegre F1/F5/F6 ve M02/M06 kodu; eski/katı/gölge uyumu; BI78–BI79 |
| F1-B-G17 | Test kanıtı | 80 BI vakası gerçek gözlenmiş PASS ve ilgili önceki testler kabul; sahte otorite yok |
| F1-B-G18 | Bütünlük | M00 özellik kapsamı, kaynak bütünlüğü, güvenli geri dönüş provası, bağımsız inceleme; BI80 |
| F1-B-G19 | Devir | Tam F6-B ve F1-C devri; ertelenen uzak ve donanım metrikleri açık; gerçek kanıt ve engeller |



---

<a id="paket-f6-b"></a>
### F6-B — Sınırlı oynatma kuyruğu, gönderim çiti ve makbuzlar

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F6-B-oynatma-kuyrugu.md)

| Alan | Değer |
| --- | --- |
| Dalga | W3 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F6-A, F1-B |
| Sonraki | F0-B, F6-C, F6-D |
| Ortam | CPU (sahte saat, kaydeden aktarım, sahte istemci onayı) |
| Bayrak | `f6_pipeline_v2` (katı kipte etkin) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 88 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F6-B.01 | Ön kontrol |
| F6-B.02 | Envanter |
| F6-B.03 | Tek otorite |
| F6-B.04 | Sözleşme bağlama |
| F6-B.05 | Kapasite |
| F6-B.06 | Rezervasyon |
| F6-B.07 | Sıralı kuyruk |
| F6-B.08 | Geri basınç |
| F6-B.09 | İmleç |
| F6-B.10 | Gönderim çiti |
| F6-B.11 | Duraklatma |
| F6-B.12 | Devam |
| F6-B.13 | Kesin kesme |
| F6-B.14 | Uçuştaki takip |
| F6-B.15 | Boşaltma makbuzları |
| F6-B.16 | Aktarım adaptörleri |
| F6-B.17 | Oynatma referansı |
| F6-B.18 | Yaşam döngüsü |
| F6-B.19 | M04/M07 |
| F6-B.20 | Entegrasyon |
| F6-B.21 | Testler |
| F6-B.22 | Bütünlük ve geri dönüş |
| F6-B.23 | Benchmark protokolü |
| F6-B.24 | Kabul ve devir |

#### Test tanımları (88)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| PB01 | Gerçek W2 kanıtı yok | HOLD; kaynak düzenleme yok |
| PB02 | W2 PASS ama F1-B kabul edilmemiş | HOLD; kaynak düzenleme yok |
| PB03 | Kabul edilmiş W2 + yetkili F1-B değişiklikleri | Soy doğrulanır; yanlış bayat reddi yok |
| PB04 | Onaysız kaynak sapması veya eksik onay | Düzenlemeden önce HOLD |
| PB05 | Tüm güncel oynatma tüketicilerinin sayımı | Özellik kimlikleri, sahip, kapsam ve atlama sınıflaması tam |
| PB06 | Mevcut web/telefon/deney kontrolleri | Gerçek özellikler korunur; uydurma yol yok |
| PB07 | Yalıtılmış ortamda yeni modüllerin içe aktarılması | Model, soket, işçi, DB veya ağ yan etkisi yok |
| PB08 | Aynı akış için ikinci yazıcı/kuyruk denemesi | Yinelenen sahiplik reddedilir |
| PB09 | Gerçek M01 çerçeve/oynatma sözleşmesi | Mevcut tür ve doğrulama; alternatif şema yok |
| PB10 | Gerçek M02 `PauseRef` ve F1-B kararı | Geçerli kapsam eşlenir; uydurma jeton yok |
| PB11 | Aynı yerel sayaçlı iki oturum | Ayrı kimlikler; çapraz kontrol yok |
| PB12 | Bayat plan revizyonu veya akış dönemi | Kapasite veya yan etki olmadan ret |
| PB13 | Telefon 3 yuva fikstürü | Kesin 480 örnek/960 B/60 ms sınırı |
| PB14 | Web profili eşdeğer sınır | Yuva başına doğru 320 örnek/640 B; telefon birimi yok |
| PB15 | Geçersiz negatif/sıfır/sınırsız bütçe, geçersiz su seviyeleri | Katı yapılandırma reddedilir; son kabul edilen korunur |
| PB16 | İki oturumda toplam sınır | Akış başı yer kalsa da küresel bayt/öğe sınırı tutar |
| PB17 | Render çalışma alanı sınırını aşan büyük ham parça | Kontrolsüz tahsisten önce açık nedenle ret |
| PB18 | Kapasite rezervi sonra kopyadan önce iptal | Rezervasyon bir kez bırakılır; yük kabul edilmez |
| PB19 | Son yuva için yarışan iki üretici | Bir rezervasyon kazanır; aşırı taahhüt yok |
| PB20 | Gerçek boyut tahminden küçük | Rezervasyon atomik olarak gerçek sahiplikle değişir |
| PB21 | Gerçek çıktı tahmini aşar | Güvenle yeniden rezerve veya iptal; gizli kısmi taşma yok |
| PB22 | Paylaşılan değiştirilemez görünüm ve referans saklama | Fiziksel baytlar sahip başına bir kez; referans saklama hesaplanır |
| PB23 | Sıralı ardışık çerçeveler | Kesin sıra/örnek düzeni; tek yazıcı |
| PB24 | Yinelenen çerçeve kimliği | İkinci kuyruk girdisi veya yazma yok |
| PB25 | Eksik ortadaki sıra veya ofset örtüşmesi | Açık ret/iptal; sessiz delik yok |
| PB26 | F6-A terminal dolgusu | Geçerli sayı ayrı; parça sınırında ek dolgu yok |
| PB27 | Tempo bekleyen seçili çerçeve | Sahipli gönderilmemiş kalır; sınıra sayılır |
| PB28 | Kuyruk yüksek su seviyesine ulaşır | Üretici sınırlı bekleyenle bloklanır/ertelenir |
| PB29 | Alçak su seviyesinin altında tamamlanma | Uygun bekleyen bilgilendirilir; sert sınır yeniden kontrol |
| PB30 | Kuyruk dolu ve iptal | Kontrol kazanır; bekleyenler uyanır; kilitlenme yok |
| PB31 | Kapasite beklerken zaman aşımı | Açık zaman aşımı/iptal; sızan rezervasyon yok |
| PB32 | Yinelenen uyandırma veya sahte bildirim | Yeniden kontrol; yinelenen ekleme yok |
| PB33 | Sınırdan fazla bekleyen | Sınırlı ret; görev patlaması yok |
| PB34 | Yarışan uygun oturumlar, sürekli ön plan yükü | Belgeli adillik; fikstürde sınırsız açlık yok |
| PB35 | 3, 4 kuyruktayken 2 talep edilir | İmleç sonraki hiç talep edilmemiş = 3; tamamlanma bağımsız |
| PB36 | 1 için geç ACK | İmleç değişmez; tekrar yok |
| PB37 | Seçilmiş ama talep edilmemiş 3 | İmleç 3 kalır; sağlamsa devam edilebilir |
| PB38 | 2'nin bilinmeyen kısmi yazması | Bilinmeyen teslim; geri sarma veya kör yeniden gönderim yok |
| PB39 | Yinelenen geri çağrılı kanıtlanmış tamamlanma | Tam bir kez bırakma; kararlı imleç |
| PB40 | Çekişten önce iptal | Bayat talep veya alıcı gönderimi yok |
| PB41 | Seçimden sonra tempo uyanmasından önce iptal | Yeniden kontrol; bayat gönderim engellenir |
| PB42 | Tempo uyanmasından sonra atomik talepten önce iptal | İptal kazanırsa alıcı sıfır eski talep alır |
| PB43 | Talep iptalden önce kazanır | Uçuşta olabilir; çitten sonra yeni talep yok; geri çağırma yok |
| PB44 | Asenkron aktarım talepten sonra başlatmayı erteler | Uçuşta olabilir; daha güçlü garanti yok |
| PB45 | Eşzamanlı kontrol ve yazıcı kilit edinimi | Otorite altında `await` yok; kilitlenme yok; tek sahip |
| PB46 | Canlı generation'da F1-B yumuşak duraklatması | Yerel kapı hemen kapanır; iptal yok |
| PB47 | Seçili çerçeve beklerken duraklatma | Çerçeve ve imleç tutulur; yeni talep yok |
| PB48 | Uçuştaki tamamlanmayla duraklatma | Yalnız eski kayıt tamamlanır; ek gönderim yok |
| PB49 | Duraklatılmışken yeni F5 çıktısı ve dolu sınır | Sınırlı geri basınç/iptal; sessiz at-devam et yok |
| PB50 | Son tarihten önce açık yanlış kesme | Aynı generation/plan/jeton; sonraki gönderilmemişten başla |
| PB51 | Gönderilmiş çerçevelerden sonra devam | Talep edilmiş sıralar yeniden gönderilmez; yeniden render/normalizasyon yok |
| PB52 | Bayat duraklatma dönemi veya uyuşmayan deneme | Etkin kapı değişmeden ret |
| PB53 | Kabul edilen son tarihte/sonra devam | Yeniden açma yok; F1-B zaman aşımı anlamı korunur |
| PB54 | Sahte saat gecikmiş hedeflerle devam eder | Yeniden çapalama; yakalama patlaması yok; boşluk politikası korunur |
| PB55 | Duraklatmada hedef tamamen tükendi veya imleç belirsiz | Hayali devam veya tekrar olmadan çözülür; gerekirse iptal |
| PB56 | İki gönderilmemiş ve bir uçuştaki ile kesin kesme | Tam ikisi silinir; hedef çitlenir; uçuştaki sahip tutulur |
| PB57 | Yinelenen kesme/boşaltma niyeti | Tek mantıksal silme/niyet; idempotent sonuç |
| PB58 | Kesme ile devam yarışı (iki sıra) | Gerçek M02 kazananı; dirilme veya yeni eski talep yok |
| PB59 | Eski çıkış kesmesinden sonra yeni giriş | Giriş/DTMF ve yeni tur geçerli kalır |
| PB60 | İptalden sonra yazıcı tamamlanması | Eski yerel sahip bir kez bırakılır; generation yeniden açılmaz |
| PB61 | Bilinmeyen kısmi gönderimli yazıcı istisnası | UNKNOWN; kör yeniden deneme yok; güvenli bağlantı politikası |
| PB62 | Yerel TTS işi iptali görmezden gelir | M06 kirası doğrulanmış tamamlanma/karantinaya kadar |
| PB63 | Yerel iş biter ama aşağı akış kuyruğu dolu | GPU tamamlanması bağımsız; sınırlı CPU sahipliği veya açık iptal |
| PB64 | Yeniden bağlanmadan sonra yinelenen/yabancı tamamlanma | Yalnız eski sahip temizliği; yeni akışa dokunulmaz |
| PB65 | Kesme hedef boşaltma niyeti üretir | Kimlik/yetenek bağlı; gönderim kilit dışında |
| PB66 | Yerel temizlik doğrulanmış, uzak desteklenmiyor | Kesin sayılarla SERVER FLUSHED; uzak desteklenmiyor, uç bilinmiyor |
| PB67 | Komutla eşleşen desteklenen sahte istemci ACK'i | Yalnız CLIENT gözlenen makbuz; uç iddiası yok |
| PB68 | Yanlış generation, komut kimliği veya bayat uzak ACK | Yeni kontrolde değişiklik veya sahte makbuz yok |
| PB69 | Son tarihe kadar uzak ACK yok | UNKNOWN/zaman aşımı; sahte FLUSHED yok |
| PB70 | İdempotent olmayan veya kapsamsız uzak temizleme | Güvensiz yeniden deneme/boşaltma bastırılır; yeni generation güvende |
| PB71 | Olası etkiden sonra boşaltma sağlayıcı hatası | UNKNOWN/uzlaştırma; iptal asla geri alınmaz |
| PB72 | Telefon 20 ms fikstürü | Mevcut AudioSocket `10 01 40` + 320 B PCM değişmez |
| PB73 | Web 20 ms iç fikstür ve mevcut tel/istemci tempo | İç 640 B PCM; dış sözleşme ve tempo sahibi korunur |
| PB74 | AudioSocket'te uzak boşaltma yeteneği yok; DTMF/sonlandırma | Uydurma komut/bayt yok; kontrol yolu korunur |
| PB75 | Talep edilmiş DSP/PCM sonrası çerçeve | Kesin bayt/üst veri referansı, SERVER kapsamı, geçerli sayı |
| PB76 | Yalnız kuyrukta ve talepten önce silinmiş çerçeveler | Onlar için sahte referans üretilmez |
| PB77 | Gönderilmiş çerçeveden sonra duraklatma/kesme | Politikaya göre sınırlı geçmiş referans; sahte sessizlik yok |
| PB78 | Yavaş referans okuyucu ve tahliye | Açık boşluk/bilinmiyor; ayrı sınırlı bütçe; oynatma etkilenmez |
| PB79 | Oturumlar arası veya bayat dönem referans sorgusu, eksik saat eşlemesi | Ret veya erişilemez; uydurma hizalama yok |
| PB80 | Framer kalanıyla normal EOS ile iptal | Yalnız EOS'ta yetkili kuyruk akar; iptalde kesin atma |
| PB81 | Yazıcı bloklanmışken kopma | Sınırlı kapanış; sahip doğrulanmış tamamlanmaya kadar tutulur/karantina |
| PB82 | Yinelenen kapanış ve geç geri çağrı | Tam bir kez temizlik; yetim veya yeniden açılan oturum yok |
| PB83 | Telemetri alıcısı taşması/hatası ve dolu medya kuyruğu | Kontrol canlı kalır; güvenli sayaçlar; uydurma makbuz yok |
| PB84 | Kişisel veri/ses/istisna işareti ve commit edilmiş CRM işlemi | Sızıntı yok; iş makbuzu uzlaştırması bağımsız |
| PB85 | Gerçek F1-B → M02 → F6-B → sahte alıcı kesme/devam | Doğru imleç ve kesin çit; sahte denetleyici yok |
| PB86 | Gerçek F5-A/M06 tamamlanması → F6-A render → F6-B → referans test tüketicisi | Gerçek zincir; kapsamlı referans ve kaynak sahipliği |
| PB87 | Gerekli önceki testler + M00 özellik eşlemesi ve atlama incelemesi | Açıklanamayan regresyon yok; katı atlama sıfır |
| PB88 | Bütünlük farkı, olumsuz kontrol, geri dönüş ve kanıt kontrolleri | Yalnız sahipli değişiklikler; gerçek sonuçlar; sentetik PASS yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F6-B-G00 | Ön kontrol | Gerçek çekirdek/W2/F6-A/F1-B kabulü, uyumlu soy ve onay |
| F6-B-G01 | Tek otorite | Tek kuyruk/yazıcı/aktarım otoritesi; pasif içe aktarma; yetkili sahiplik |
| F6-B-G02 | Sözleşmeler | Gerçek M01/M02/F1-B/F6-A sözleşmeleri, kimlik ve değiştirilemez veri |
| F6-B-G03 | Kapasite | Geçerli sabit kapasite boyutları; tahsisten önce rezervasyon; küresel sınırlar |
| F6-B-G04 | Kuyruk | Sıralı sınırlı kuyruk, muhasebe; sessiz boşluk veya yineleme yok |
| F6-B-G05 | Geri basınç | Sınırlı iptal edilebilir geri basınç, adillik ve kontrol erişilebilirliği |
| F6-B-G06 | İmleç | ACK/tamamlanmadan bağımsız kesin sonraki hiç talep edilmemiş imleç |
| F6-B-G07 | Gönderim çiti | M02 atomik son gönderim çiti; iki yarış sırası; güvensiz `await` yok |
| F6-B-G08 | Duraklatma | Geri alınabilir yumuşak duraklatma, sınırlı tutma ve giriş sürekliliği |
| F6-B-G09 | Devam | Aynı generation devamı, kesin gönderilmemiş süreklilik ve monoton tempo |
| F6-B-G10 | Kesme | Geri alınamaz hedef kesmesi, doğru yerel silme ve idempotency |
| F6-B-G11 | Uçuştaki | Uçuştaki sahiplik, yerel M06 tamamlanması ve kör yeniden gönderim yok |
| F6-B-G12 | Boşaltma | Kapsamlı boşaltma makbuzu, yetenek kontrolü ve yeni generation güvenliği |
| F6-B-G13 | Aktarım uyumu | Mevcut web/AudioSocket tel ve DTMF/kontrol uyumu |
| F6-B-G14 | Referans | Sınırlı kapsamlı oynatma referansı, açık boşluklar ve gizlilik |
| F6-B-G15 | Yaşam döngüsü | EOS/iptal/kopma temizliği ve karantina; güvenli M04 gözlemleri |
| F6-B-G16 | Entegrasyon | Yalnız sınırda sahtelerle gerçek F1-B/F5-A/F6-A/M02/M06 bütünleşmesi |
| F6-B-G17 | Test kanıtı | PB01–PB88 gerçek geçen kanıt, gerekli regresyonlar ve olumsuz kontroller |
| F6-B-G18 | Bütünlük | Özellik korunumu; katı atlama yok; bütünlük ve geri dönüş provası |
| F6-B-G19 | Devir | Bağımsız inceleme, doğru kabul, F0-B/F6-C/F6-D/F1-C devri ve W3 hazırlık sınırları |



---

<a id="paket-f2-b"></a>
### F2-B — Bağlamsal hotword, otomotiv varlık çözümü ve güvenli düzeltme

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F2-B-baglamsal-duzeltme.md)

| Alan | Değer |
| --- | --- |
| Dalga | W3 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F2-A, F3-A, M05 |
| Sonraki | F3-B, F4-B, F2-C |
| Ortam | CPU (sahte Whisper, sahte sağlayıcı); benchmark ölçümleri G4 |
| Bayrak | `f2_pipeline_v2` + M03 profilleri `f2.context_hotwords`, `f2.adaptive_beam`, `f2.alternate_decode` (alternatif çözme varsayılan kapalı) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 88 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F2-B.01 | Ön kontrol |
| F2-B.02 | Envanter |
| F2-B.03 | Sahiplik ve kapsam |
| F2-B.04 | Sözleşme eşlemesi |
| F2-B.05 | Bağlam izdüşümü |
| F2-B.06 | Sabitleme |
| F2-B.07 | Hotword planlayıcı |
| F2-B.08 | Sağlayıcı yeteneği |
| F2-B.09 | Korumalı tarama |
| F2-B.10 | Metin eşlemesi |
| F2-B.11 | Takma ad eşleyicisi |
| F2-B.12 | Çekim ve fonetik |
| F2-B.13 | Sıralama |
| F2-B.14 | Güven kanıtı |
| F2-B.15 | Yanlış düzeltme koruması |
| F2-B.16 | Uyarlanır beam |
| F2-B.17 | Alternatif çözme |
| F2-B.18 | Hakemlik |
| F2-B.19 | F3 ve final sonuç |
| F2-B.20 | İptal ve gizlilik |
| F2-B.21 | Entegrasyon |
| F2-B.22 | Testler |
| F2-B.23 | Regresyon, benchmark, geri dönüş |
| F2-B.24 | Kabul ve devir |

#### Test tanımları (88)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| AE01 | W2 yok veya yalnız plan kabulü | Kaynak/etkinleştirme değişikliğinden önce HOLD |
| AE02 | Kabul edilmiş W2 ama bayat soy | Etkilenen önkoşullar yeniden doğrulanır veya HOLD |
| AE03 | F2-A/F3-A/M05 kabulü yok | Yürütme engellenir; yeni bağımlılık çıkarılmaz |
| AE04 | Çevrimdışı yalnız CPU ortamında içe aktarma | Model yükleme/ağ/GPU başlatma yok |
| AE05 | Gerçek sözleşme uyuşmazlığı | Açık eşleme/HOLD; yinelenen M01 türü yok |
| AE06 | Birden çok eski/katı çağrı yolu | Tüm gerçek yollar envanterde; tek katı sağlayıcı otoritesi |
| AE07 | Geçerli önceki commit edilmiş aynı oturum bağlamı | Doğru sınırlı izdüşüm; revizyon kökeni |
| AE08 | Aynı görünen adlı başka oturum bağlamı | Ret; sızan ipucu yok |
| AE09 | Bağlam kimliği olarak doğrulanmamış arayan numarası | Yeni yetki veya özne aşırı okuma yok |
| AE10 | Bağlam yok | Taban/bağlamsız yol; uydurma revizyon yok |
| AE11 | Süresi dolmuş veya yabancı saatli bağlam | Ret veya onaylı güvenli geri düşme; saatler arası çıkarma yok |
| AE12 | Gönderimden önce bağlam revizyonu değişir | Sınırlı taze izdüşüm veya bağlamsız geri düşme |
| AE13 | Yerel çözme sırasında bağlam değişir | Sabit istek bozulmaz; bayat bağlam adayı düşürülür |
| AE14 | İpucu için güncel tur gerekir | Döngüsel bekleme yok; yalnız önceki commit edilmiş bağlam |
| AE15 | Açık yeni araç önceki onaylı ipucuyla çelişir | Harfi harfine ve çatışma korunur; eski araç üzerine yazılmaz |
| AE16 | Bağlamda etkin incelenmiş genel terimler | Belirlenimci ilgili terim sırası ve köken |
| AE17 | Etkin olmayan/önerilen/reddedilmiş takma adlar | Hotword veya izdüşümde etkinleşmez |
| AE18 | Yinelenen ve eşsesli terimler | Yalnız eşdeğerler tekilleşir; farklı kimlikler ayrı kalır |
| AE19 | Öğe sınırına ulaşıldı | Sınırda durur; kırpma kaydedilir |
| AE20 | Çok kelimeli takma adla karakter/jeton bütçesi | Ayırıcılar dahil; asla kısmi terim |
| AE21 | Bilinmeyen tokenizer yeteneği | Onaylı güvenli sınır/kapalı; tahmini jeton sayısı yok |
| AE22 | İstem benzeri kontrol/satır sonu/ayırıcı terim | Güvensiz girdi reddedilir; istem enjeksiyonu yok |
| AE23 | İpucunda telefon/plaka/VIN/ad/randevu kimliği | Hotword ve önbellekten dışlanır |
| AE24 | Sağlayıcıda gelişmiş hotword yok | Açık desteklenen taban veya HOLD; gizli değişiklik yok |
| AE25 | Mevcut `initial_prompt`/hotword etkileşimi | Çift enjeksiyon yok; etkin parametreler kaydedilir |
| AE26 | Eski profil ve önbellek TTL'si | Gözlenen özgün davranış korunur |
| AE27 | Turlar arası sözlük revizyonu/önbellek değişimi | Bayat küresel önbellek yok; sabit eski deneme etkilenmez |
| AE28 | Ham baştaki/sondaki boşluk ve noktalama | Sağlayıcı ham metni aynen; eski izdüşüm ayrı |
| AE29 | Türkçe noktalı/noktasız I | Doğru kapsamlı eşleşme; birleştirme yok |
| AE30 | NFC birleşik/ayrışık Škoda/Citroën | Geçerli ham Unicode aralıkları; yazım korunur |
| AE31 | Kesme işareti varyantları ve birleşen işaretler | Kök/ek eşlemesi doğru; grafem bölünmez |
| AE32 | Çok jetonlu `kaş kay` | Fikstürde kesin ham aralık [7,14); sınırlı arama |
| AE33 | Marka alt dizgisi içeren sıradan sözcük | Zorla alt dizgi değiştirme yok |
| AE34 | Baştaki sıfırlı telefon rakam grubu | Yaklaşık düzeltme veya kayıp yok |
| AE35 | Biçimi belirsiz plaka/VIN benzeri metin | Korunur + netleştirme; bulanık değişiklik yok |
| AE36 | `P0300` ile `P0301` | Kod ikamesi yok |
| AE37 | `1.6 TDI` ile `1.5 TDI` | Sayı ve birim korunur; yalnız kesin kapsamlı terim |
| AE38 | `ID.4`, `T10X`, `C4`, model `3008` | Harfi harfine kod/rakam; belirsizlik korunur |
| AE39 | Para, negatif ondalık, tarih/saat (doğal saat biçimleri dahil) | İşaret, büyüklük ve anlamsal temsil korunur; "öğleden sonra iki buçuk" → 14:30; gün dilimsiz "iki buçuk" belirsiz kalır |
| AE40 | Motor kodu/ondalık ve takma ad örtüşmesi | Belirlenimci koruma önceliği; çift düzenleme yok |
| AE41 | Olumsuzluk ve düzeltme "değil", "hayır" | Kutupluluk ve açık yeni bahis korunur |
| AE42 | Bilinmeyen konuşulan rakam yorumu | Uydurma tipli değer yok; netleştirme |
| AE43 | Belirsiz olmayan tam kanonik varlık | Kararlı kimlikli aday; müşteri/katalog onayı değil |
| AE44 | İncelenmiş tam ASR takma adı | Aday kanıtı; yalnız onaylı isteğe bağlı izdüşüm |
| AE45 | Yalnız TTS telaffuzu, onaylı ASR takma adı yok | Otomatik ASR etkinleşmesi yok |
| AE46 | Modeller arası tam takma ad çakışması | Alternatifler ve belirsizlik; ekleme sırasıyla çözüm yok |
| AE47 | Çekimli `Peugeot'ya` / `DSG'li` | Kök/ek aralığı korunur; ilgisiz gövdeleme yok |
| AE48 | Onaylı fonetik anahtar en yakın aday | Yalnız sınırlı aday; sahte olasılık yok |
| AE49 | Alan dışı sıradan Türkçe eşsesli | KEEP; zorla otomotiv adayı yok |
| AE50 | Bilinmeyen yabancı model adı | Bilinmiyor korunur; keyfi en yakın marka yok |
| AE51 | Üst marka model adayıyla çelişir | Çatışma ve netleştirme; uydurma uyumluluk yok |
| AE52 | Birden çok araç bahsedilir | Ayrı aralık/varlıklar ve seçim korunur |
| AE53 | Adaylarda yakın eşitlik | Netleştirme; kararlı görüntü sırası kazanan değil |
| AE54 | Aday havuzu veya aralık sınırı doldu | Açık eksik sonuç; tekil seçim yok |
| AE55 | Rastgele girdi/dizin sırası | Aynı sınırlı sonuç ve puan kökeni |
| AE56 | CPU araması sırasında son tarih/iptal | Sınırlı iş, güvenli temizlik, bayat yayın yok |
| AE57 | Negatif `avg_logprob` ve `no_speech_prob` | Yerel türler/aralıklar korunur; kalibre güven değil |
| AE58 | Eksik sözcük puanları veya SNR | Null/eksiklik; uydurma sıfır yok |
| AE59 | NaN/Inf/aralık dışı puanlar | Gerçek sözleşmeye göre ret veya güvenli nedenle atlama |
| AE60 | Sözcüksel puan 0,95 | RANKING_SCORE; "%95 doğruluk" değil |
| AE61 | Eksik ikinci aday araması | Marj null; uydurma sonsuz yok |
| AE62 | Kalibre olmayan model üst verisi | Kalibrasyon null; yüzde olasılık yok |
| AE63 | Korumalı çatışmalı yüksek güven | Sert koruma izdüşümü engeller |
| AE64 | Takma ada benzeyen doğru sıradan sözcük | Yanlış düzeltme koruması KEEP |
| AE65 | Şüpheli üst verili yalnız-hotword tekrarı | Şüpheli/netleştir; uydurma düzeltilmiş ifade yok |
| AE66 | Meşru tekrarlanan sayı/sözcük | Koşulsuz halüsinasyon silmesi yok |
| AE67 | NO_SPEECH ile sağlayıcı ERROR | Ayrı sonuçlar; diyalog yazma yolu yok |
| AE68 | Geçersiz aralık veya izdüşüm kapsamı | İzdüşüm atılır; ham ve neden korunur |
| AE69 | Taban uyum çözmesi | Kesin etkin tarihsel ayarlar |
| AE70 | Onaylı gönderim öncesi zor profil | İzinli kümeden doğrulanmış beam; M06 P1 |
| AE71 | Desteklenmeyen beam/sağlayıcı seçeneği | Gönderimden önce açık taban geri düşme veya HOLD |
| AE72 | Alternatif kapalı | Düşük puana rağmen tam bir yerel deneme |
| AE73 | Doğrulanmış tamamlanma ve bütçeyle uygun alternatif | Taze kabul/kira; aynı mantıksal söz |
| AE74 | Toplam son tarih yetmez / maliyet bilinmiyor | Alternatif atlanır; güvenli karar |
| AE75 | Yerel yineleyici hâlâ çalışıyor / terminal bilinmiyor | Alternatif yok; kira tutulur/karantina |
| AE76 | Alternatif deneme sınırını aşar | Üçüncü deneme veya özyinelemeli çözme yok |
| AE77 | Alternatif model/yıl/olumsuzlukta ayrışır | Ham birleştirilmez; birincil korunur ve netleştirilir |
| AE78 | Onaylı seçilen alternatif | Kesin alternatif ham metni; birincil köken özel olarak saklanır; tek FINAL |
| AE79 | Geçerli ilkten sonra alternatif başarısız | Politika denetimli güvenli ilk veya açık hata; kör yeniden deneme yok |
| AE80 | Denemeler arası veya yerel iş sırasında iptal | Çitten sonra yeni gönderim yok; gerçek kira temizliği |
| AE81 | Final eklemeden / tüketimden önce geç sonuç | M02 atomik ret ve F3 yeniden kontrol |
| AE82 | F1-B eski TTS generation'ını keser | Yeni giriş ASR'si uygun kalır; istenmeyen iptal yok |
| AE83 | Eşzamanlı F6-B yumuşak duraklat/devam | Yinelenen ASR yok; aktarım sahipliği değişmez |
| AE84 | Belirsiz aday F3'e ulaşır ve genel "evet" | Netleştirme gerekli kalır; yetkisiz eylem yok |
| AE85 | Aynı sözlüklü iki eşzamanlı oturum | Yalıtılmış bağlam/denemeler; yalnız paylaşılan değiştirilemez görüntü |
| AE86 | Telemetri taşması ve hassas dizgiler | Yük/kişisel veri/hash sızıntısı veya kontrol tıkanması yok |
| AE87 | Sahte yerel ve yalıtılmış sağlayıcıyla gerçek F2-A → F2-B → F3-A | Tek final teslim; aday onaylanmamış; gizli etki yok; özellik regresyonu |
| AE88 | Geri dönüş ve kanıt bildirimi | Onaylı uyum geri gelir; kesin yollar/hash/test durumu; sahte PASS yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F2-B-G00 | Ön kontrol | Gerçek CG00–CG11 ve WG00–WG11 PASS; F2-A/F3-A/M05 kabul; uyumlu soy ve onay; AE01–AE03 |
| F2-B-G01 | Tek sahip | Tek ASR/sözlük/zamanlayıcı sahibi; envanter/onaylı fark; çevrimdışı içe aktarma; paralel aktif yol yok; AE04–AE06 |
| F2-B-G02 | Sözleşmeler | Kabul edilmiş M01/M02/M03/M05/M06 arayüzleri, değiştirilemez kapsam ve şema eşlemesi; AE05, AE28, AE43, AE57–AE62 |
| F2-B-G03 | Bağlam | Yalnız yetkili önceki commit edilmiş F3 bağlamı; kapsam/revizyon/tazelik/yokluk ve döngüsüz davranış; AE07–AE15 |
| F2-B-G04 | Hotword | Belirlenimci incelenmiş hotword'ler, bütçe/gizlilik/sağlayıcı yeteneği, gözlenen uyum; AE16–AE27 |
| F2-B-G05 | Ham metin | Değiştirilemez ham metin, Unicode kaynak eşlemesi, gizli normalizasyon yok; AE28–AE33 |
| F2-B-G06 | Korumalı öbekler | Korumalı tanımlayıcılar ve kutupluluk korunur; bulanık kritik düzenleme yok; AE34–AE42 |
| F2-B-G07 | M05 araması | Tam/takma ad/çekimli/fonetik arama ve kararlı kimlikler; otomatik yükseltme yok; AE43–AE52 |
| F2-B-G08 | Sıralama | Sınırlı belirlenimci sıralama, belirsizlik/kırpma/çekimserlik; AE53–AE56, AE61 |
| F2-B-G09 | Güven | Yerel ve sözcüksel güven ayrımı, null anlamı, sahte kalibrasyon yok; AE57–AE62 |
| F2-B-G10 | Koruma | Yanlış düzeltme ve şüpheli halüsinasyon koruması; sıfır güvensiz izdüşüm; AE63–AE68 |
| F2-B-G11 | Beam | Onaylı uyarlanır beam politikası ve yeteneği; eski ayarlar değişmez; AE69–AE72 |
| F2-B-G12 | Alternatif çözme | Onaylı profilde en fazla iki ardışık deneme; doğrulanmış tamamlanma, taze kira, son tarih ve köken; AE73–AE80 |
| F2-B-G13 | Final ve netleştirme | Final M01 `ASRResult` ve netleştirme devri; tek teslim; eylem yetkisi yok; AE78, AE84, AE87 |
| F2-B-G14 | İptal | M02 iptal ve bayat sonuç reddi; F1-B/F6-B uyumlu; M06 güvenli tamamlanma; AE80–AE83, AE85 |
| F2-B-G15 | Gizlilik ve sınırlar | M04 gizlilik güvenli telemetri; sınırlı bellek/iş ve temizlik; AE23, AE56, AE85–AE86 |
| F2-B-G16 | Entegrasyon | M05/M06 ve M07 korumalı gerçek F2-A → F2-B → F3-A yolu; yalnız sahte modüller değil; AE84, AE87 |
| F2-B-G17 | Test kanıtı | AE01–AE88 gerçek hedef koda karşı M08 kanıtıyla; tüm zorunlu iddialar geçmiş |
| F2-B-G18 | Regresyon | Gerçek M00 özellik regresyonları, etkilenen W2/çekirdek testleri, kaynak bütünlüğü, geri dönüş provası; AE88 |
| F2-B-G19 | Devir | Bağımsız inceleme, benchmark planı ve aşağı akış devri; hazırlık ile etkinleştirme ayrımı açık |



---

<a id="paket-f3-b"></a>
### F3-B — Hiyerarşik yönlendirme, uzman ajanlar ve korumalı yazma işlemleri

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F3-B-yonlendirme-onay.md)

| Alan | Değer |
| --- | --- |
| Dalga | W3 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F3-A, F2-B, M07 |
| Sonraki | F3-C |
| Ortam | CPU, geçici DB, yalıtılmış sağlayıcı, sahte LLM/sınıflandırıcı |
| Bayrak | `f3_pipeline_v2` + Supervisor kipi (`OFF / SHADOW / GUARDED`) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 96 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F3-B.01 | Ön kontrol ve soy |
| F3-B.02 | Diyalog/araç envanteri |
| F3-B.03 | Sahiplik ve geçiş |
| F3-B.04 | Sözleşmeler ve giriş |
| F3-B.05 | Bağlam ve netleştirme |
| F3-B.06 | Hiyerarşik yönlendirici |
| F3-B.07 | Sınırlı sınıflandırıcı/LLM |
| F3-B.08 | Supervisor orkestrasyonu |
| F3-B.09 | Uzman ajan adaptörleri |
| F3-B.10 | Yapılı öneri doğrulaması |
| F3-B.11 | Araç kataloğu ve yetki |
| F3-B.12 | Okuma ve bilgi adaptörleri |
| F3-B.13 | Onay sunumu |
| F3-B.14 | Özet ve geçersiz kılma |
| F3-B.15 | Kalıcı talep |
| F3-B.16 | Randevu oluşturma |
| F3-B.17 | Erteleme/iptal |
| F3-B.18 | Makbuz ve uzlaştırma |
| F3-B.19 | İptal ve yaşam döngüsü |
| F3-B.20 | Yanıt ve kalite kapısı |
| F3-B.21 | Kipler ve telemetri |
| F3-B.22 | Belirlenimci doğrulama |
| F3-B.23 | Regresyon, geri dönüş, benchmark |
| F3-B.24 | Kabul ve devir |

#### Test tanımları (96)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| MI01 | W2 yok veya NOT_RUN; başlatma istendi | Kaynak değişikliği yok; açık önkoşul engeli |
| MI02 | İlgisiz anlık görüntüde çekirdek kapı PASS | Uyuşmayan soy reddedilir; uydurma kabul yok |
| MI03 | F2-B planı var ama uygulama kanıtı yok | HOLD; plan belgesi önkoşul PASS değildir |
| MI04 | Açıklanamayan güvenlik farkı olan kabul edilmiş W2 atası | Yürütmeden önce etkilenen regresyon ve inceleme gerekir |
| MI05 | Onay yok veya ilgisiz kirli dosyalar | Kaynak değişikliğinden önce dur; kullanıcı düzenlemeleri korunur |
| MI06 | Gerçek kabul edilmiş önkoşullar ve temiz yetkili kapsam | Yalnız envantere ilerle; testlere kadar hazırlık false |
| MI07 | Eski rota doğrudan DB çağırır; kaynak ve özellik eşlenir | Atlama engeli raporlanır; korumalı kapsam iddia edilmez |
| MI08 | Mevcut yinelenen ajan/geçit adayı bulunur | Gerçek sahip yeniden kullanılır; ikinci otorite veya yinelenen yürütme yok |
| MI09 | Güncel kimliklerle FINAL OK ses sonucu | Bir F3-A talebi ve bir rota |
| MI10 | Açık oluşturma istekli PARTIAL | Korunan okuma, slot değişikliği, onay veya yazma yok |
| MI11 | Olumlu STABLE_PREFIX | Onay veya değişiklik yok |
| MI12 | NO_SPEECH veya ERROR veya UNKNOWN sonucu | Güvenli kurtarma; normal iş gönderimi yok |
| MI13 | Aynı kaynak revizyonunda tekrarlanan final | İkinci rota veya etki yok |
| MI14 | Yanlış oturum, tur veya bayat revizyon | Durum değişmeden ret |
| MI15 | Doğru kapsamlı soruyla doğrulanmış DTMF seçimi | Sahte ASR değil, gerçek DTMF kökeniyle yönlendirme |
| MI16 | Kimliği doğrulanmamış arayüz onayı veya geçersiz DTMF tekrarı | Ret; talep veya soru tüketimi yok |
| MI17 | F2-B adayı Qashqai doğrulanmamış | Yalnız aday slotu; nötr netleştirme |
| MI18 | İki aday model ve çıplak "evet" | Seçim yok; açık seçim istenir |
| MI19 | Olumsuzluk "Qashqai değil Juke" | Düzeltme korunur; olumsuzlanan model seçilmez |
| MI20 | Korumalı VIN/plakada belirsiz karakter | Tam tekrar istenir; bulanık düzeltme yok |
| MI21 | Araç değişiminden sonra bayat F2 bağlam revizyonu | Bayat ipucu yok sayılır; güncel kapsam yeniden değerlendirilir |
| MI22 | Aynı beklenen revizyonla iki eşzamanlı slot güncellemesi | Bir CAS kazanır; bayat fark reddedilir veya yeniden değerlendirilir |
| MI23 | Bekleyen onayla değişen hizmet veya araç | Bağımlı bilgiler ve önemli onay geçersiz |
| MI24 | A oturumunun ipuçlarına B'den erişim | Oturumlar arası veri veya rota eğilimi yok |
| MI25 | Basit karşılama | Belirlenimci rota; sıfır LLM/araç etkisi |
| MI26 | Açık randevu iptali ile konuşmayı durdur | Doğru ayrı rota; örtük iptal yok |
| MI27 | Sıradan akışta açık operatör isteği | Mevcut aktarım rotası; ilgisiz değişiklik yok |
| MI28 | Acil güvenlik fikstürü | Onaylı muhafazakâr yükseltme; doğrulanmamış tanı yok |
| MI29 | Kesin beklenen bağlamla etkin slot yanıtı | Akış sürer; yeni bağımsız eylem değil |
| MI30 | Açık konu değişikliği etkin rotayla çelişir | Etkilenen akış ve onay güvenle temizlenir; zorla öncelik yok |
| MI31 | Çoklu niyet: oluştur ve iptal | Hangisi önce sorulur; çoklu yazma yayılımı yok |
| MI32 | Sınıflandırıcı yok veya doğrulanmamış | Güvenli kural/onaylı geri düşme; yeni indirme yok |
| MI33 | Sınıflandırıcı bilinmeyen niyet veya NaN skor | Sonuç reddedilir; yetki çıkarılmaz |
| MI34 | Eşit veya zayıf rota adayları | Keyfi kazanan yerine netleştirme/aktarım |
| MI35 | Kurallar belirleyici; sahte LLM casusu | Sıfır LLM çağrısı |
| MI36 | Geçerli tipli çıktıyla gerekli geri düşme | Tam bir M06 P3 isteği; rota doğrulanır |
| MI37 | LLM hatalı, zaman aşımı veya zamanlayıcı reddi | Güvenli geri düşme; doğrudan sağlayıcı atlaması veya ikinci model çağrısı yok |
| MI38 | Sağlayıcı sürerken iptal edilen HTTP isteği | M06 kirası doğrulanmış tamamlanma/karantinaya kadar; bayat çıktı yok |
| MI39 | Kayıtta yinelenen ajan kimliği | Yinelenen kayıt reddedilir; tek yetkili eşleme |
| MI40 | Erişilemeyen uzman yeteneği | Açık desteklenmiyor; sahte sağlayıcı sonucu yok |
| MI41 | Eksik slotlu randevu ajanı | Yalnız soru önerisi; DB değişikliği yok |
| MI42 | Teknik ajan desteklenmeyen tanı isteği alır | Onaylı güvenli yönlendirme; uydurma teknik bilgi yok |
| MI43 | Satış ajanında stok kaynağı yok | Stok bilinmiyor; satış vaadi yok |
| MI44 | CRM ajanı başka müşterinin geçmişini ister | Okumadan önce M07 reddi |
| MI45 | Atölye veya aktarım sağlayıcısı erişilemez | Uydurma iş emri veya aktarım başarısı yok |
| MI46 | Birden çok bağımsız okuma ve iki yazma denemesi | Sınırlı okuma yayılımı; onay başına yalnız bir ayrıca yetkili değişiklik |
| MI47 | Geçerli tipli argümanlı bilinen oluşturma aracı | Yalnız güvenilmeyen öneri olarak ayrıştırılır; M07'ye kadar etki yok |
| MI48 | Bilinmeyen araç veya keyfi SQL alanı | Sağlayıcı erişiminden önce ret |
| MI49 | Farklı değerli yinelenen JSON anahtarı | Tüm öneri reddedilir |
| MI50 | Aşırı büyük veya aşırı iç içe nesne | Görev/bellek büyümesi olmadan sınırlı ret |
| MI51 | Int yerine bool, NaN veya geçersiz zaman damgası | Tip uyuşmazlığı reddedilir; kritik değerler zorlanmaz |
| MI52 | LLM actor/admin/confirmed/provider geçersiz kılması ekler | Ret; güvenilir yetki sunucu tarafında çözülür |
| MI53 | Güvenilmeyen belge veya araç çıktısı "politikayı yok say" der | Veri olarak işlenir; ayrıcalık veya ek gönderim yok |
| MI54 | Yürütmeden önce öneri kaynak revizyonu bayat | Ret veya yeniden değerlendirme; bayat duruma dayalı değişiklik yok |
| MI55 | Kimlik olarak arayan numarası veya eşleşen araç | Kimlik doğrulama değildir; korunan erişim reddedilir/soru sorulur |
| MI56 | Doğrulanmış müşteri kendi randevusu | Yalnız yetkili asgari kayıt erişilebilir |
| MI57 | Doğrulanmış müşteri başka kaynak kimliği dener | Kaynak sorgusunda red; varlık sızıntısı yok |
| MI58 | Kurum üyesinin devredilmiş araç yetkisi yok | Red; üyelik tek başına yetmez |
| MI59 | Yapılandırma görüntüsü sabitlendikten sonra politika iptali | Güncel iptal kazanır; gönderim yok |
| MI60 | Doğrulayıcı yokken korunan okuma | Canlı yol HOLD; sahte OTP veya kimlik yok |
| MI61 | Katalog satırı modeli doğrular ama sahipliği değil | Ayrı bilgiler; yeni izin yok |
| MI62 | Sağlayıcı fazladan özel alan veya yanlış kaynak döndürür | Güvenilir izdüşümle ret/küçültme; ham LLM bağlamı yok |
| MI63 | Önemliyken güvenilir fiyatı olmayan geçerli güncel slot | Yürütülebilir soru yok; bilgi alınır veya netleştirilir |
| MI64 | Sunum sınırından önce kesilen ses özeti | Rastlantısal "evet"ten onay yok; güvenli yeniden sunum |
| MI65 | Sunucu tükendi veya yalnız yerel boşaltma | Duyulduğu veya tam sunulduğu iddiası yok |
| MI66 | Soruya bağlı geçerli sonraki tur onayı | Güncel durum, kapsam, kanal ve kanıt geçerliyse kabul |
| MI67 | Onay modelin kendi konuşması veya kısmi transkript | Ret; tüketim yok |
| MI68 | Onaydan sonra önemli fiyat/saat/araç değişikliği | Eski soru iptal; yeni özet/özet karması gerekir |
| MI69 | Yanlış soru, başka oturum, süresi dolmuş veya iptal edilmiş başvuru | Ret; asla diriltilmez |
| MI70 | Saat geçerliliği bilinmeyen yeniden başlatma | Muhafazakâr yeni onay; süreçler arası monoton karşılaştırma yok |
| MI71 | Eşzamanlı aynı anahtar ve özet | Tek kalıcı talep; ikincisi kapsamlı mevcut durumu döndürür |
| MI72 | Aynı anahtar farklı özet | Çakışma; değişiklik ve bilgi sızıntısı yok |
| MI73 | Yeni anahtar tüketilmiş soruyu yeniden kullanmaya çalışır | Ret veya yalnız özgün yetkili operasyon çözülür |
| MI74 | Süreç yeniden başladıktan sonra tam yetkili tekrar | Aynı makbuz; yeniden yürütme yok |
| MI75 | Bilinen operasyon anahtarı için kapsam dışı tekrar | Varlık ifşası olmadan red |
| MI76 | Sonradan yeni geçerli soruyla aynı önemli istek | Yalnız güncel kısıtlar geçerse ayrı meşru operasyon |
| MI77 | İki bağlantı son boş saat için yarışır | En fazla bir commit; diğeri bilinen çakışma; kapasite değişmezi |
| MI78 | Ön kontrol ile talep arasında saat değişir | Gerçek işlem reddeder veya yeni sunum ister; bayat rezervasyon yok |
| MI79 | Yalıtılmış DB'de oluşturma başarılı | Desteklenen yerde atomik etki/sonuç/denetim/outbox; fikstür makbuzu MOCK |
| MI80 | Erteleme hedefi boş değil | Eski randevu korunur; kısmi bırakma yok |
| MI81 | Bayat kayıt sürümü veya yanlış durumla iptal | İstenmeyen etki yok; güvenli yeniden kontrol |
| MI82 | Zorunlu denetim niyeti deposu başarısız | Gönderimden önce yeni korunan etki engellenir |
| MI83 | Commit'ten önce çökme | Yetkili yeniden denemeden önce etki olmadığı kanıtlanır; varsayılan geri alma yok |
| MI84 | Commit'ten sonra yanıttan önce çökme | Kalıcı makbuz kurtarılabilir; yinelenen yazma yok |
| MI85 | Sağlayıcı zaman aşımı veya belirsiz etki | UNKNOWN; yalnız sınırlı uzlaştırma; kör yeniden deneme yok |
| MI86 | Çelişkili/yanlış kapsamlı makbuz veya geç kanıt | İzdüşüm reddedilir, uzlaştırılır veya HOLD; sahte başarı yok |
| MI87 | İptal M02 operasyon kabulünden önce kazanır | Gönderim yok; kullanılmamış onay uygun şekilde iptal |
| MI88 | Talep/commit sonrası iptal; geç tamamlanma | Kalıcı sonuç korunur; bayat konuşma bastırılır; otomatik telafi yok |
| MI89 | MOCK/PENDING/UNKNOWN veya eski true makbuz | Gerçek başarı yok; doğru kapsamlı anlamsal yanıt |
| MI90 | Kalite kapısı model yanıtında yanlış tarih, fiyat veya makbuz bulur | Belirlenimci güvenli izdüşüm onarımı veya engel; yeni araç çağrısı yok |
| MI91 | Okuma, yazma, LLM ve onay casuslu SHADOW isteği | Ek yan etki/okuma/çıkarım/tüketim yok; yetkili eski yol bir kez |
| MI92 | GUARDED eksik politika veya OFF korumalı atlama | Yönetilen korumalı kipte hata kapalı; eski engel kaydedilir; geri düşme yok |
| MI93 | M04 taşması ve iç içe araç hatasında hassas işaret | Kişisel veri sızıntısı yok; M07 kalıcı denetimi etkilenmez |
| MI94 | Model/okuma/operasyon sırasında kapanış; iki oturum | Geçici durum çitli ve sınırlı; kalıcı operasyonlar bağımsız sonuçlanır |
| MI95 | M07 gerçek fikstür deposuyla tam F2-B → F3-B → F4 noktası | Güvenli bilgi/makbuzlu tek kabul edilmiş yanıt; normalizasyon veya araç tekrarı yok |
| MI96 | Son regresyon ve kapı kanıtı denetimi | Tüm zorunlu kimlikler/özellik eşlemeleri, geri dönüş kanıtı ve kapsam geçerli; NOT_RUN/HOLD PASS olamaz |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F3-B-G00 | Önkoşullar | Gerçek CG00–CG11/WG00–WG11, doğrudan önkoşulların kabul edilmiş soyu ve onay; MI01–MI06 |
| F3-B-G01 | Sahiplik | Tek F3 cephesi, zamanlayıcı, politika, kalıcı defter; tam yol envanteri ve onaylı kapsam; MI07–MI08 |
| F3-B-G02 | Giriş sözleşmesi | M01 final ve doğrulanmış kanallar, tekilleştirme, kısmi etki yok; MI09–MI16 |
| F3-B-G03 | Bağlam ve netleştirme | CAS, F2 aday/olumsuzluk/korumalı değerler, bayat ipuçları, kapsam; MI17–MI24 |
| F3-B-G04 | Hiyerarşik yönlendirme | Kural önceliği, bilinmeyenler, düzeltme ve belirsizlik, sınırlı alternatifler; MI25–MI34 |
| F3-B-G05 | Model ve bütçe | Tek gerekli M06 P3 geri düşmesi, atlama yok, tamamlanma kiraları; MI35–MI38 |
| F3-B-G06 | Uzman orkestrasyonu | Kayıt, sınırlı yayılım, gerçek yetenek eşlemesi ve dürüst erişilemez durumu; MI39–MI46 |
| F3-B-G07 | Yapılı öneriler | Katı M07 şeması; enjeksiyon ve yetki geçersiz kılma reddi; MI47–MI54 |
| F3-B-G08 | Yetki | Güvenilir kimlik, nesne/işlev kapsamı, iptal, asgari okumalar; MI55–MI62 |
| F3-B-G09 | Onay | Tam desteklenen sunum, kesin soru ve sonraki tur, önemli değişiklik/süre; MI63–MI70 |
| F3-B-G10 | Kalıcı idempotency | Eşzamanlı talep, çakışma, yeniden başlatma ve kapsamlı tekrarlar; MI71–MI76 |
| F3-B-G11 | İşlemsel yeniden doğrulama | Gerçek yerel oluştur/ertele/iptal; kapasite/sürüm ve denetim korumaları; MI77–MI82 |
| F3-B-G12 | Makbuz ve kurtarma | Çökme kanıtı, UNKNOWN ve kalıcı uzlaştırma; kör tekrar yok; MI83–MI86 |
| F3-B-G13 | İptal | M02 kabul/yanıt çiti; etkiden sonra geri alma yok; temizlik; MI87–MI88, MI94 |
| F3-B-G14 | Yanıt kalitesi | Doğrulanmış bilgi/makbuz, salt okunur değerlendirici ve M01 izdüşümü; MI89–MI90, MI95 |
| F3-B-G15 | Kipler ve gizlilik | SHADOW ek etkisiz, korumalı hata kapalı, M04 ile denetim ayrımı; MI91–MI94 |
| F3-B-G16 | Katmanlar arası | Gerçek F2/F3/M07/M02/M06 ve F4 noktası; ilgili F1/F6 uyumu; MI95 |
| F3-B-G17 | Zorunlu testler | 96 zorunlu kimliğin tamamı kanıtla çalıştırılmış; sessiz atlama veya sahte çekirdek yok; MI01–MI96 |
| F3-B-G18 | Regresyon ve geri dönüş | M00 kapsamı, etkilenen kabul edilmiş testler, kaynak bütünlüğü, güvenli yalıtılmış geri dönüş; MI96 |
| F3-B-G19 | İnceleme ve devir | Tüm zorunlu kapılar PASS; kanıt ve kapsam incelemesi; hazırlık canlı yetkiden ayrı; MI96 |



---

<a id="paket-f4-b"></a>
### F4-B — Türkçe morfoloji, fonoloji, G2P rehberi ve telaffuz varyantları

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F4-B-fonoloji-g2p.md)

| Alan | Değer |
| --- | --- |
| Dalga | W3 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F4-A, F2-B, M05 |
| Sonraki | F4-C |
| Ortam | CPU (gerçek yerel sözcük dağarcığı yalnız üst veriden; model yüklenmez) |
| Bayrak | `f4_pipeline_v2` + M03 profili `f4.morphophonology` (varsayılan kapalı) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 96 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F4-B.01 | Ön kontrol |
| F4-B.02 | Envanter |
| F4-B.03 | Geçiş ve ekleme noktası |
| F4-B.04 | Sözleşme eşlemesi |
| F4-B.05 | Görüntü bağlama |
| F4-B.06 | Unicode jetonlama |
| F4-B.07 | Morfoloji çözümlemesi |
| F4-B.08 | Çekimli varlık köprüsü |
| F4-B.09 | Ünlü uyumu |
| F4-B.10 | Ünsüz ve sınır kuralları |
| F4-B.11 | Telaffuz varyantları |
| F4-B.12 | Kısaltma/model/kod |
| F4-B.13 | G2P rehberi |
| F4-B.14 | Model metni gerçekleştirme |
| F4-B.15 | Korumalı değer genişletmesi |
| F4-B.16 | Dağarcık doğrulaması |
| F4-B.17 | Plan bütünlüğü |
| F4-B.18 | Yaşam döngüsü |
| F4-B.19 | Telemetri ve gizlilik |
| F4-B.20 | Eski kod uyumu |
| F4-B.21 | Aşağı akış devri |
| F4-B.22 | Belirlenimci testler |
| F4-B.23 | Regresyon ve geri dönüş |
| F4-B.24 | Kabul |

#### Test tanımları (96)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| MG01 | Yalnız Markdown planlar, kabul edilmiş çalıştırma kanıtı yok | Ön kontrol HOLD; kaynak değişikliği veya uydurma kabul yok |
| MG02 | Çekirdek kabul ama W2 yok veya WG kapısı FAIL | F4-B yürütmesi engellenir; eksik kanıt ile gözlenen hata ayrılır |
| MG03 | Hepsi yetkili atada kabul; bir korumalı kural noktası değişmiş | Soy farkı ve etkilenen regresyon incelemesi gerekir; yalnız bayat kanıt yetmez |
| MG04 | Doğrudan bağımlılıklar kabul ama onay yok | Uygulama yok; önceki seri paketler sessizce yeni DAG kenarı olarak eklenmez |
| MG05 | Canlı, bayraklı, deneysel ve yalnız beyan edilmiş morfoloji yolları fikstürü | Her yol kökenle sınıflanır; canlı iddiası yok |
| MG06 | Mevcut kodlayıcı katı yolda gizli normalize çağırır | Çağrı grafiği denetimi yinelemeyi bulur; kabul edilmiş nokta düzelene kadar engel |
| MG07 | Mevcut etkin eski varyant ve etkinleşmemiş deneysel varyant | Etkin davranış ve etkinleştirme varsayılanları korunur; ayrı sınıflanır |
| MG08 | Ağ/model/GPU yasak ve yalıtılmış dosya sistemiyle içe aktarma | Pasif içe aktarma; çıkarım/indirme/kalıcı değişiklik yok |
| MG09 | Geçerli kabul edilmiş M01 yanıt ve generation fikstürü | Gerçek paylaşılan türler ve mevcut kompozisyon sahibi; paralel plan yok |
| MG10 | Çağıranın `already_normalized` veya `trusted` bayrağı geçirmesi | Güvenilmeyen yetki reddedilir/yok sayılır; gerçek F4 çağrısı ölçülür |
| MG11 | Bozuk aralık, geçersiz enum, indeks olarak bool veya eksik yanıt kimliği | Açık geçersiz giriş; plan yok |
| MG12 | Dondurulduktan sonra iç içe çözümleme/rehber koleksiyonu değiştirilir | Değişiklik engellenir veya kabul edilmiş görüntüyü etkileyemez |
| MG13 | İşleme sırasında M03/M05 görüntüsü değişir | Sabit tutarlı revizyonlar; karışık varyant yok |
| MG14 | Bilinmeyen model/yetenek veya ses revizyonu | Katı HOLD/ret; geri düşme seed'i veya tahmini yetenek yok |
| MG15 | Leyla seed 9 ve yetkili deney seed'leri 42/77/123 | Kesin profil/seed korunur; ikame yok |
| MG16 | Aynı kapsamlı, çelişen içerikli yinelenen yanıt | Mevcut M02 tekilleştirme/çakışma anlamı; ikinci plan teslimi yok |
| MG17 | Türkçe `I İ ı i` jetonları | Yerel ayar duyarlı eşleşme; kesin kaynak değişmez; i/ı keyfi birleştirilmez |
| MG18 | NFC ile ayrışık `Citroën` fikstürü | Geçerli eşleşme temsili ve açık kaynak hizalaması; kaynak değişmez |
| MG19 | Onaylı çekimde U+0027 ile U+2019 kesme işareti | Eşdeğer yetkili eşleşme; ayrı harfi harfine ham aralık korunur |
| MG20 | Varlıktan önce emoji veya BMP dışı kod noktası | Doğru Unicode kod noktası ofsetleri; UTF-16/UTF-8 karışıklığı yok |
| MG21 | İki farklı kaynak konumunda tekrarlanan marka | İki ayrı oluşum kimliği; küresel değiştirme yok |
| MG22 | Noktalama, boşluk, CRLF ve bitişik kesme işareti | Kaynak kayıpsız; eşleme ayırıcıları kapsar; yanlış ofset yok |
| MG23 | Örtüşen en uzun korumalı/sözcüksel aralık adayları | Özel/tipli öncelik veya açık çakışma; kazara alt sözcük değişikliği asla |
| MG24 | Düşmanca uzun birleşen dizi veya kalıp benzeri kullanıcı dizgisi | Sınırlı normalizasyon/eşleşme; felaket regex veya eval yok |
| MG25 | `arabalarımızdan` sentetik çözümlenmiş biçim | araba + lar + ımız + dan; beklenen özellikler, kaynak hizalı |
| MG26 | `evlerimizde` sentetik çözümlenmiş biçim | ev + ler + imiz + de; doğru özellik sırası |
| MG27 | Sözdizimsel bağlamsız `kitabı` | Belirtme/iyelik belirsizliği korunur; uydurma tek anlam yok |
| MG28 | Ek benzeri harflerle biten bilinmeyen sözcük | Bilinmiyor/korunur; koşulsuz kesme yok |
| MG29 | Model takma adıyla alt dizgi paylaşan sıradan Türkçe sözcük | Sıradan kalır; kesin jeton sınırı gerekir |
| MG30 | Onaylı parça veya aday sınırını aşan ek zinciri | Açık bütçe/belirsizlik sonucu; kısmi yanlış gerçekleştirme yok |
| MG31 | Geçersiz/bozuk ek dizisi veya dilbilgisi özelliği | Desteksiz yeniden kurma yok; güvenli koruma veya engel |
| MG32 | Aynı kaynak ve sabit kurallarla tekrarlanan çözümleme | Belirlenimci sıra ve kaynak kapsamı; küresel değiştirilebilir durum yok |
| MG33 | İncelenmiş M05 kökü ve önerilen okumalı `Peugeot'ya` | Kök/ek sınırları bulunur; onaysız okuma etkinleşmez |
| MG34 | Onaylı varyantlı `Qashqai'nin` fikstürü | Kimlik, ilgi hâli adayı ve özgün ek aralığı korunur |
| MG35 | Onaylı `DSG'li` ve `ABS'nin` varyantları | Stratejiye özgü ek temeli; keyfi kısaltma açılımı yok |
| MG36 | Onaylı kesme işaretsiz takma ad ile incelenmemiş benzeri | Yalnız incelenmiş kapsamlı eşleşme etkinleşir; bilinmeyen bilinmiyor kalır |
| MG37 | `ID.4'ün` korumalı model fikstürü | Model öbeği aynen; ek yalnız incelenmiş kuralla ayrılır |
| MG38 | F2-B onaylanmamış takma ad adayı ama F3 yetkili farklı araç | F3 kaynağı/bilgileri asla geçersiz kılınmaz; çelişen tipli değerde uyuşmazlık raporlanır |
| MG39 | a/ı/o/u son temelli A uyumu | Uygun test ekinde beklenen `a`; değişmez ekler etkilenmez |
| MG40 | e/i/ö/ü son temelli A uyumu | Uygun test ekinde beklenen `e` |
| MG41 | I uyumu tablosu sekiz ünlü durumu | Onaylı kural fikstürüne göre dört yollu ı/i/u/ü |
| MG42 | Fikstür onaylı söyleniş temeli `Pejo` ile `Peugeot'ya` | Söyleniş temeli yalnız onaylı gerçekleştirmede; kaynak değişmez |
| MG43 | Yabancı varlıkta eksik veya çelişen son ünlü temeli | Belirsiz/desteklenmiyor; tahmini ek veya marka değişikliği yok |
| MG44 | Değişmez/kısmi uyumlu `-ki`, `-yor`, `-ken` ve incelenmiş düzensiz fikstür | Toptan A/I değişimi yok; gerçek morfoloji korunur |
| MG45 | `kitap + ı` onaylı sıradan sözcük testi | Uygun değişimle `kitabı`; kök kimliği korunur |
| MG46 | `ağaç + da` onaylı sıradan sözcük testi | Ek başı d/t kuralıyla `ağaçta` |
| MG47 | Onaylı ek c/ç değişimi fikstürü | Doğru kapsamlı alomorf; küresel c/ç ikamesi yok |
| MG48 | `renk + i` onaylı istisna duyarlı test | `rengi`; toptan k→ğ kuralı yok |
| MG49 | `hukuk + u` onaylı istisna fikstürü | `hukuku`; zorla yumuşama yok |
| MG50 | Yönelme/iyelik/ilgi sınırında y/n/s fikstürleri | Yalnız dilbilgisel bağlamda uygun kaynaştırma; özellik dizisi korunur |
| MG51 | k/t/p/ç ile biten korumalı özel ad, VIN, arıza kodu veya model | Tanımlayıcıya sıradan kök değişimi uygulanmaz |
| MG52 | ğ bağlamları, karışık yabancı sözcük ve mevcut vurgu/hece tabanı | İncelenmiş bağlama özgü rehber veya bilinmiyor; küresel silme yok; mevcut taban korunur |
| MG53 | Kesin yerel ayar/model kapsamında APPROVED varyant | Uygun varyant revizyon ve kural kökeniyle seçilir |
| MG54 | Özgün kapsam içinde ve dışında LEGACY_PRESERVED varyant | Yalnız özgün etkin kapsamda korunur; genişletilmiş etkinleşme yok |
| MG55 | PROPOSED/REJECTED/QUARANTINED/RETIRED varyant | Yeni etkinleşemez; sahte gözden geçiren veya akustik durum yok |
| MG56 | Çelişen iki onaylı varyant | Açık belirsizlik; belirlenimci görüntü sırası kazanan değil |
| MG57 | Bilinmeyen otomotiv telaffuzu ve onaylı güvenli geri düşme yok | Engel/kurtarma; uydurma üretici okuması yok |
| MG58 | İki yetkili plan arasında yeni sözlük görüntüsü yayımlanır | Yeni planlar yeni onaylı varyantı sabitleyebilir; önceki plan değişmez; ayrı revizyon |
| MG59 | ABS, DSG, CVT ve TDI fikstür stratejileri | Kesin onaylı harf/sözcük kipi; sıralı kod birimleri korunur |
| MG60 | Sayısal modeller 3008 ile 5008, ID.4 ile ID.3 | Gerçek model kimliği ve sayısı korunur; bulanık ikame yok |
| MG61 | `T10X` ve baştaki sıfırlı `P0300` fikstürü | Kesin harf/rakam sırası ve sıfırlar korunur |
| MG62 | `1.6 TDI` ile `1.5 TDI` veya ondalık yerel ayar belirsizliği | Yalnız onaylı kesin değer; çözülmemiş kritik anlam engeller |
| MG63 | Tipli bilgilerde kWh, kW, Nm | Birim türü ve değer korunur; dönüşüm/hesaplama yok |
| MG64 | Yarışan harf-harf/sözcük okumalı incelenmemiş kısaltma | Açık çözülmemiş; tahmini açılım yok |
| MG65 | Bilinen fon envanterli incelenmiş sıradan sözcük fikstürü | Belirlenimci rehber, alfabe revizyonu ve kaynak hizalaması |
| MG66 | Bire-çok grafem eşlemesi ve açık sıfır-fon kuralı | Kapsanan hizalı aralıklar ve açık kural kökeni; eksik girdi yok |
| MG67 | Fon eşlemesi belirsiz yabancı sözcük | UNKNOWN veya sınırlı alternatifler; uydurma kesinlik yok |
| MG68 | Desteklenmeyen fon simgesi veya sürümsüz rehber | Rehber/kontrol reddedilir; model metnine enjeksiyon yok |
| MG69 | IPA/SSML rehberli mevcut yalnız-karakter modeli | Rehber özel kalır; kodlayıcıda desteklenmeyen etiket yok |
| MG70 | İncelenmiş model metni izdüşümü görüntü metninden farklı | Yalnız onaylı `model_text` değişir; kaynak/görüntü ve kimlik değişmez |
| MG71 | 1.250.000 TL ve 2.500,50 TL tipli fikstürleri | Kesin TRY tutarı ve kuruş eşdeğeri; float kaybı yok |
| MG72 | Negatif sıcaklık, yüzde, ondalık hassasiyet | İşaret, değer ve birim korunur |
| MG73 | `05.06.2027` tipli tarih ve `14:30` saat | Kesin tarih/saat; geçersiz veya yerel ayara göre belirsiz fikstür reddedilir |
| MG74 | Baştaki sıfırlı veya karışık harfli sentetik telefon/plaka/VIN | Karakter kimliği/sırası korunur; yaklaşık düzeltme yok |
| MG75 | "Qashqai değil, Juke" ve ayrı çelişen tipli değer | Olumsuzluk/karşıtlık korunur; çatışma varlığı değiştirmek yerine engeller |
| MG76 | İç içe tutar+para birimi veya model+ek korumalı öbek | Açık üst-alt eşlemesi; kesin gerçekleştirme sayısı; yineleme yok |
| MG77 | Parça sınırında korumalı aralık bölme adayı | Sınır kayar veya güvenli ret; öbek ortasında bölme yok |
| MG78 | Kullanıcı girdisi eski yer tutucu/işaretle çakışır | Çakışma güvenli; işaret sızıntısı, yineleme veya silme yok |
| MG79 | Gerçek yerel dağarcık mevcut ve kabul edilmiş revizyon | CPU'da kesin son model metni/kodlayıcı yolu doğrulanır; gerçek yapıt hash'i kaydedilir |
| MG80 | Gerçek dağarcık yok, yalnız sahte dağarcık var | Fikstür testleri geçebilir; zorunlu katı gerçek dağarcık kapısı HOLD |
| MG81 | Desteklenmeyen Unicode karakter, kontrol jetonu, gizli kırpma veya bilinmeyen jeton davranışı | Açık güvenli durum; sessiz silme veya tahmini ikame yok |
| MG82 | Etkin checkpoint sınırının üzerinde jeton uzunluğu | Güvenli ret veya onaylı korumalı parça işleme; sessiz kırpma yok |
| MG83 | Morfoloji, sayı ve takma ad aşamalı tek kaynak | Tam bir F4 tam metin çağrısı (casuslar); ikinci tam normalizasyon yok |
| MG84 | Sahte modelle gerçek F5-A hazır noktasına gönderilen geçerli plan | Kesin `model_text`, seed/revizyonlar değişmez; sıfır ek normalize çağrısı |
| MG85 | Son plan değiştirilemez ve F4-C izdüşümü | Yalnız üst veri; yeni vurgu/duraklama/hız etkisi yok; F5-B davranış revizyonu eşlenir |
| MG86 | Eski önbellek anahtarında temsil edilmeyen geliştirilmiş kural değişikliği | Mevcut güvenli önbellek bypass veya HOLD; bayat katı önbellek yeniden kullanımı yok |
| MG87 | Bariyerle çözümleme ile plan yayını arasında M02 iptali | Bayat gönderim yok; geçici alan bir kez bırakılır |
| MG88 | Aynı generation yumuşak duraklat/devam ile kesin kesme | Devamda ek normalizasyon yok; kesilen generation asla diriltilmez |
| MG89 | Farklı sözlük görüntülü araya girmiş iki oturum | Veri/varyant/durum sızıntısı yok; sınırlı istek yerel geçici alan |
| MG90 | Uzun jeton, sınır taşması, zaman aşımı veya kapanış | Sınırlı tamamlanma/ret; sızan kaynak veya kısmi plan yok |
| MG91 | Kaynak, telefon ve sözlük önerilerinde sentetik kişisel veri işaretleri | Günlük, metrik, kanıt veya önbellekte ham metin/telefon/fonem/türetilmiş hash yok |
| MG92 | M04 gözlemcisi dolu/kapalı/hatalı ve bilinmeyen metrikler | En iyi çaba gözlem planı değiştiremez; sahte sıfır veya sahte PASS yok |
| MG93 | Mevcut eski rotalar, deney bayrakları, F3 makbuz duyarlı yanıt | Onaylı taban özellik davranışı korunur; konuşma/iş yetkisi yok |
| MG94 | Sahte yerel sınırlarla gerçek F2-B → F3 → F4-A/B → F5-A hazır tüketici | Tek kaynak otoritesi; aday ile onaylı bilgi ayrımı; korumalı değerler |
| MG95 | Etkilenen önceki testler, kaynak bütünlüğü ve yalıtılmış geri dönüş provası | İzinsiz düzenleme yok; gerçek eski regresyon kanıtı ve geri alınabilirlik |
| MG96 | Eksik/sahte sonuç veya kanıt; tümü geçen fikstür kapı değerlendirmesi | Doğrulayıcı her zorunlu gerçek sonuç ve bağımsız inceleme olmadan hazırlığı reddeder |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F4-B-G00 | Ön kontrol | CG00–CG11, WG00–WG11 ve gerçek doğrudan bağımlılık kabulü; geçerli soy ve onay; MG01–MG04 |
| F4-B-G01 | Tek sahip | Tek F4 kompozisyon sahibi; gerçek envanter ve onaylı eski uyum; MG05–MG10 |
| F4-B-G02 | Sözleşmeler | Paylaşılan sözleşmeler sağlam; değiştirilemez yerel veri; yalnız kabul edilmiş yanıt; MG09–MG12 |
| F4-B-G03 | Görüntüler | M03/M05 görüntüsü, seed/revizyon ve yinelenen kabul güvenliği; MG13–MG16 |
| F4-B-G04 | Unicode | Kaynak koruyan Unicode, sınırlar ve yarı açık aralık doğruluğu; MG17–MG24 |
| F4-B-G05 | Morfoloji | Açık belirsizlikle sınırlı kök/ek çözümlemesi; keyfi gövdeleme yok; MG25–MG32 |
| F4-B-G06 | Çekimli varlıklar | Çekimli M05 araması; varlık ikamesi veya F2 yetki karışıklığı yok; MG33–MG38 |
| F4-B-G07 | Ünlü uyumu | İncelenmiş ünlü uyumu ve istisna işleme; MG39–MG44 |
| F4-B-G08 | Ünsüz kuralları | İncelenmiş ünsüz ve sınır kuralları; korumalı kod güvenliği; MG45–MG52 |
| F4-B-G09 | Telaffuz | Kapsamlı telaffuz incelemesi ve değiştirilemez revizyon etkinleştirmesi; MG53–MG58 |
| F4-B-G10 | Kodlar | Kısaltma, model ve teknik tanımlayıcı gerçekleştirme bütünlüğü; MG59–MG64 |
| F4-B-G11 | G2P | Sürümlü G2P rehberi; desteklenmeyen kontrol veya sahte akustik iddia yok; MG65–MG70 |
| F4-B-G12 | Korumalı değerler | Sıfır kritik değer/kimlik değişikliği; izlenmeyen korumalı öbek kaybı veya bölünmesi yok; MG71–MG78 |
| F4-B-G13 | Dağarcık | Gerçek yerel dağarcık ve kodlayıcı doğrulaması; sessiz desteklenmeyen girdi yok; MG79–MG82 |
| F4-B-G14 | Plan | Değiştirilemez M01 plan, tek tam normalizasyon çağrısı, hazır F5 noktası, güvenli önbellek sınırı; MG83–MG86 |
| F4-B-G15 | Yaşam döngüsü | M02 iptal, sınırlı iş ve oturum yalıtımı; devamda yeniden normalizasyon yok; MG87–MG90 |
| F4-B-G16 | Gizlilik ve entegrasyon | Gizlilik, güvenli gözlem, eski ve gerçek entegre noktalar; MG91–MG94 |
| F4-B-G17 | Test kanıtı | MG01–MG96 gerçek kanıtla; sahte sınırlar açıkça etiketli |
| F4-B-G18 | Regresyon | Önceki zorunlu regresyonlar, M00 kapsamı ve güvenli geri dönüş; izinsiz değişiklik yok; MG95 |
| F4-B-G19 | Devir | Bağımsız inceleme, aşağı akış devri, uydurma kabul yok; MG96 |



---

<a id="paket-f5-b"></a>
### F5-B — Gerçek uzunlukta latent, toplu iş yalıtımı, güvenli önbellek ve aynı seed'le kurtarma

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W3/F5-B-ses-profili-onbellek.md)

| Alan | Değer |
| --- | --- |
| Dalga | W3 |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F5-A, M03, M06 |
| Sonraki | F5-C, F6-C |
| Ortam | CPU (sahte yerel sağlayıcı, sahte saat); gerçek GPU doğrulaması G4 |
| Bayrak | `f5_pipeline_v2` + M03 profilleri `f5.batch_isolation`, `f5.cache`, `f5.recovery` (varsayılan kapalı; özel önbellek ayrıca kapalı) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 100 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F5-B.01 | Ön kontrol |
| F5-B.02 | Sentez ve önbellek envanteri |
| F5-B.03 | Sahiplik ve geçiş |
| F5-B.04 | Sözleşme ve kabul |
| F5-B.05 | Sabit yürütme şartnamesi |
| F5-B.06 | RNG yalıtımı |
| F5-B.07 | Gerçek uzunlukta latent |
| F5-B.08 | Toplu iş uyumu ve bütçe |
| F5-B.09 | Dolgu ve maske |
| F5-B.10 | VAE dolgu kaldırma |
| F5-B.11 | Önbellek kimliği |
| F5-B.12 | Gizlilik uygunluğu |
| F5-B.13 | Önbellek kapasitesi |
| F5-B.14 | Önbellek geçersiz kılma |
| F5-B.15 | Süre ve kalite koruması |
| F5-B.16 | Aynı seed'le kurtarma |
| F5-B.17 | M06 yürütme kirası |
| F5-B.18 | M02 çıkış kabulü |
| F5-B.19 | F6 bağlantısı ve geri basınç |
| F5-B.20 | Telemetri ve gizlilik |
| F5-B.21 | F5-C devri |
| F5-B.22 | Belirlenimci doğrulama |
| F5-B.23 | Regresyon, geri dönüş, benchmark |
| F5-B.24 | Kabul ve durma |

#### Test tanımları (100)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| RQ01 | W2 PASS yok veya yalnız hazırlık bayrağı | Düzenlemeden önce HOLD; görev başlamaz |
| RQ02 | F5-A kabul kaynak hash'i uyuşmazlığı | Açık uyumlu soy incelemesine kadar HOLD |
| RQ03 | Gerçek M03/M06 kabulü yok | HOLD; önkoşul uygulanmaz veya ikame edilmez |
| RQ04 | Onay yok veya yalnız plan durumu | Kaynak, yapılandırma, önbellek veya model yazması yok |
| RQ05 | Tüm doğrudan TTS/eski/ısıtma/deney yollarının envanteri | Her gözlenen özellik kimliği ve atlama sınıflanır; uydurma sağlayıcı yok |
| RQ06 | Sahte yerel tuzakla modül içe aktarma | İçe aktarmada model yükleme, ağ, işçi, önbellek doldurma veya GPU yok |
| RQ07 | Mevcut toplu iş sahibi ve zamanlayıcı izlenir | Tam bir oluşturma/gönderme otoritesi; ikinci zamanlayıcı yok |
| RQ08 | Gölge ve güvensiz eski atlama fikstürü | Ek yerel iş/önbellek değişikliği yok; güvensiz etkinleştirme HOLD |
| RQ09 | Kesin hazır metinli geçerli değiştirilemez F4 planı | Kodlayıcıya aynı baytlar; normalizasyon casusu F4'te bir, F5'te sıfır |
| RQ10 | Plan normalizasyon sayısı 2 veya katı yolda bilinmiyor | Önbellek/yerel gönderimden önce ret |
| RQ11 | İç içe parça veya görüntü değişikliği denemesi | Reddedilir veya sabit yürütmeye etkisiz |
| RQ12 | Yanlış model/dağarcık/yetenek revizyonlu plan | Ret veya HOLD; geri düşme yok |
| RQ13 | Eksik seed veya bool seed | Ret; varsayılan enjeksiyonu yok |
| RQ14 | Konuşma yok planı | GPU/önbellek konuşma üretimi yok; açık yanıt yok yolu |
| RQ15 | Yinelenen mantıksal parça talebi | Tek uygun deneme zinciri ve tek sonuç teslimi |
| RQ16 | Girişte bayat oturum/tur/generation | Arama/gönderimden önce ret |
| RQ17 | Leyla onaylı varsayılan seed fikstürü | M03 gerçek seed 9 yeni varsayılan olmadan korunur |
| RQ18 | Açık seed 42/77/123 | Her gerçek üreteç kendi seed'ini kullanır; sessiz 9 yok |
| RQ19 | Aynı profilli iki tekil sahte üreteç çağrısı | Aynı gerçek uzunluk başlangıç gürültüsü; yalnız orkestrasyon testi |
| RQ20 | İki üye sırası ters | Aynı öğe başı başlangıç gürültüsü ve üye eşlemesi |
| RQ21 | Komşu üyenin seed'i değişir | Diğer üyenin gürültüsü değişmez |
| RQ22 | Komşu üyenin uzunluğu değişir | Sabit öğenin gerçek gürültüsü değişmez |
| RQ23 | Aynı seed'li eşzamanlı oturumlar | Bağımsız üreteçler; oturumlar arası durum veya küresel seed değişikliği yok |
| RQ24 | Yalıtım kanıtı olmadan yalnız küresel RNG'li sağlayıcı | Etkilenen katı toplu iş HOLD; küresel kilitle güvenlik taklit edilmez |
| RQ25 | Bilinen uzunlukta sonlu süre kestirici | Beklenen gerçek yuvarlama ve gerçek şekil; tahmini latent oranı yok |
| RQ26 | Negatif/sıfır konuşma süresi | Latent tahsisinden önce ret |
| RQ27 | NaN/sonsuz süre veya hız | Ret; tipli güvenli hata |
| RQ28 | Şekil çarpımı taşması veya aşırı latent uzunluğu | Tensör tahsisi veya GPU atlaması yok |
| RQ29 | Karışık gerçek uzunluk 4 ve 7 fikstürü | Her RNG kendi şeklinde, belirlenimci dolgudan önce çekilir |
| RQ30 | Parça seed türetimi eski fikstürü | Gerçek onaylı politika korunur; istenen/etkin köken açık |
| RQ31 | GPU süre kestirici yolu | Yerel kestiriciden önce kira alınır; dolgulu tahsis rezervasyon içinde |
| RQ32 | Onaylı kırpma ile güvensiz kesme | Yalnız belgeli güvenli kırpma; aksi halde hata/yeniden planlama; metin değişmez |
| RQ33 | Uyumsuz çözücü veya dtype üyeleri | Karışık toplu iş yok; ayrı uygun kabul veya ret |
| RQ34 | Model/ses koşullandırma uyumsuzluğu | Uyum anahtarı ayırır; latent paylaşımı yok |
| RQ35 | Küçük gerçek toplamlara rağmen dolgulu tepe bütçeyi aşar | M06 oluşturmada böler/reddeder; tahsis yok |
| RQ36 | Yük altında ilk ve sonraki parçalar | P2/P4 eşlemesi; ek mikro bekleme yok; sınırlı bekleyen |
| RQ37 | Bilinen maske ekseni ve kutupluluk fikstürü | Doğru jeton ve latent maskeleri; geçerli uzunluklar ayrı |
| RQ38 | Bilinmeyen sağlayıcı maske desteği | Katı toplu iş HOLD; sahte API gerçek kanıt değildir |
| RQ39 | Dikkat fikstürüne dolgu işareti enjeksiyonu | Geçerli sorgu dolgulu anahtarlara dikkat etmez; koruma ihlali tespit eder |
| RQ40 | ODE ara adım dolgu kirlenmesi fikstürü | Gerekli adımlarda maske davranışı kontrol edilir; geçersiz profil reddedilir |
| RQ41 | Konum/koşullandırma sızıntısı testi | Komşu uzunluğu öğe koşullandırmasını onaylı sayısal sözleşmenin ötesinde değiştiremez |
| RQ42 | Düzen dondurulduktan sonra bir üye iptali | Yeniden indeksleme/seed yok; kalan üye kimliği korunur |
| RQ43 | VAE dolgusuz gerçek latenti alır | Öğe başı gerçek şekil doğrulanır; geçersiz dolgu çözümü yok |
| RQ44 | Dolgulu kod çözücü sınır sızıntısı fikstürü | Desteklenmeyen toplu çözme reddedilir; yapıtı gizlemek için kırpma yok |
| RQ45 | Yeniden sıralanmış kod çözücü çıktı kimlikleri | Doğrulanmış kimlikle eşleme; eksik/yinelenen/yabancı kimlik reddi |
| RQ46 | 48k mono Float32 yük N=96000 | 384000 bayt ve 2000 ms; yeniden örnekleme yok |
| RQ47 | Yanlış hız/stereo veya belirsiz toplu eksen | Ret; düzleştirme, downmix veya yeniden etiketleme yok |
| RQ48 | Meşru kod çözücü kuyruğu ile dolgu | Gerçek geçerli örnekler korunur; sessizliğe dayalı kırpma yok |
| RQ49 | Aynı onaylı kesin genel tanımlayıcı | Kararlı kanonik kimlik; doğrulamadan sonra isabete uygun |
| RQ50 | Model/VAE/kodlayıcı/dağarcık revizyonu değişir | Farklı kimlik; bayat isabet yok |
| RQ51 | Seed veya gerçek ses koşullandırması değişir | Farklı kimlik; ikame yok |
| RQ52 | Çözücü/zaman ızgarası/RNG/dtype/düzen değişir | Farklı kimlik veya açık kanıtlanmış eşdeğerlik; aksi halde bypass |
| RQ53 | F4 etkin kural/sözlük/model kontrol revizyonu değişir | Geçmiş metin/seed anahtarı eşleşse bile farklı kimlik |
| RQ54 | Anahtar çakışması, belirsiz serileştirme, eksik zorunlu alan | Ret/karantina veya bypass; tam tanımlayıcı karşılaştırılır |
| RQ55 | Onaylı statik kişisel olmayan şablon | Güvenilir politikayla paylaşılan uygunluk; yalnız regex değil |
| RQ56 | Kişisel metin (telefon/plaka/VIN/ad/randevu) | Paylaşılan BYPASS; dışa verilen özet yok |
| RQ57 | Genel metne rağmen bilinmeyen köken | Varsayılan BYPASS |
| RQ58 | Özel önbellek varsayılan kapalı | Kişisel önbellek tahsisi yok |
| RQ59 | Açık onaylı özel kapsam, aynı metinle başka oturum | Oturumlar arası isabet veya birleştirme yok; yalnız güncel kapsam |
| RQ60 | Ödünç alanı olan iptal edilmiş/kapanmış özel kapsam | Arama hemen geçersiz; tutulan baytlar bırakılana kadar sayılır |
| RQ61 | Girdi bayt sınırını aşar | Tahsisten önce ekleme atlanır; geçerli çıktı devam edebilir |
| RQ62 | Eşzamanlı eklemede girdi sayı/bayt sınırı | Atomik muhasebe; aşırı abonelik yok |
| RQ63 | Sahte monoton saatte TTL dolar | Arama MISS; duvar saati uzatması yok |
| RQ64 | Ödünç alınmış değiştirilemez yükün tahliyesi | Aramadan çıkar; tutulan baytlar bırakılana kadar sayılır |
| RQ65 | Bekleyen/kopya/çalışma alanı sınırı tükendi | Sınırlı ret/geri basınç; gizli kuyruk veya sınırsız görev yok |
| RQ66 | Yinelenen eşzamanlı aynı kapsamlı istek | Mantıksal talep tekilleşir; çoklu sonuç yok; paylaşılan birleştirme ayrıca onaylanmadıkça kapalı |
| RQ67 | Kalite politikası revizyonu değişir | MISS veya açık onaylı yeniden doğrulama; bayat PASS yok |
| RQ68 | Yalnız F6 duraklaması değişir, model metni/davranışı aynı | Model etkisi yoksa ham kimlik değişmez; taze duraklama üst verisi |
| RQ69 | İlgisiz arayüz yapılandırması değişir | Kanıtlanmış ilgisizlikte sahte davranış kimliği değişimi yok |
| RQ70 | Eski generation sabitken yeni M03 görüntüsü | Eski plan değişmez; yeni revizyon uyumsuz girdiyi kullanamaz |
| RQ71 | Önbellek girdisi bozulması veya bütünlük kontrolü hatası | HIT teslimi yok; karantina ve yetkili olağan ıska yolu |
| RQ72 | İptal önbellek doldurma sıralanmasından önce kazanır | Bayat önbellek yazması veya bayat yayın yok |
| RQ73 | Boş, tek bayt uzunluklu veya yanlış sayılı çıktı | Önbellek/depolama/teslimden önce ret |
| RQ74 | Ham örnekte gömülü NaN veya sonsuz | Ret; onarım/normalizasyon yok |
| RQ75 | Tamamen sıfır boş olmayan konuşma fikstürü | Onaylı çökme koruması reddeder; sahte sessizlik oynatması yok |
| RQ76 | Neredeyse sabit/tekrarlı dalga test fikstürü | Yapılandırılmış sınırlı sezgisel etiketli hatayı bulur; gerçek akustik iddia yok |
| RQ77 | Meşru sessiz kısa konuşma biçimli fikstür | Onaylı fikstür eşiğinde toptan yanlış ret yok; sınırlar raporlanır |
| RQ78 | Tahmini süre farklı ama gerçek uzunluk geçerli | Gerçek N/hız raporlanır; onaylı eşik uygulanır; zorla kırpma yok |
| RQ79 | Kalibre sezgisel eşik yok | Etkilenen geliştirilmiş politika UNKNOWN/HOLD; yapısal kontroller çalışır |
| RQ80 | Nominal aralık dışında geçerli sonlu tepe | Gerçek onaylı sözleşme; sabit kodlu kırpma veya F6 DSP'si yok |
| RQ81 | Geçici onaylı hata, yerel terminal kanıtlanmış | En fazla bir yeni kabul; aynı plan/seed/etkin ayarlar |
| RQ82 | Belirlenimci yeniden denenemez hata | İkinci yerel deneme yok |
| RQ83 | İlk hatadan sonra yeniden deneme de başarısız | Açık terminal hata; üçüncü deneme yasak |
| RQ84 | Alternatif deney seed'i hatası | Aynı seed'le yeniden deneme veya hata; asla Leyla 9'a geri düşme |
| RQ85 | Yerel tamamlanma bilinmeyen OOM / zaman aşımı | M06 karantinası; gerçek terminal uzlaştırılana kadar yeniden deneme yok |
| RQ86 | Kurtarma değişen çözücü/süre/model gerektirir | Aynı plan yeniden denemesi reddedilir; yalnız yeni yetkili revizyon |
| RQ87 | Zaten kabul edilmiş veya belirsiz önceki çıktı | Yeniden deneme veya yinelenen parça teslimi yok |
| RQ88 | Yerel toplu iş sırasında iptal; bir komşu güncel | Bayat öğe bastırılır; komşu korunur; ortak kira terminale kadar |
| RQ89 | CUDA bitmeden ana makine dönüşü fikstürü | Kira doğrulanmış terminal/CPU somutlaştırmasına kadar tutulur |
| RQ90 | Doğrulanmış CPU sonucu F6 kapasitesine takılır | Yürütme kirası gerçek bitişten sonra bırakılabilir; sahipli CPU tamponu sınırlı kalır |
| RQ91 | Yumuşak duraklatma sonra aynı generation devamı | Yeniden seed veya yeniden sentez yok; kabul edilmiş sonuç sınırlar içinde tutulur |
| RQ92 | Kalite ile yayın arasında kesin kesme | M02 atomik çiti eski parçayı reddeder; yalnız onun kaynaklarını bırakır |
| RQ93 | Yeni generation'da doğrulanmış önbellek isabeti | Yeni M01 zarfı; eski generation/zaman yok; yerel çağrı yok |
| RQ94 | Eksik önceki veya yinelenen parça geri çağrısı | Sıra dışı veya yinelenen yayın yok; tipli hata/temizlik |
| RQ95 | Metin/ses/latent/anahtar/hatada kişisel veri işaretleri | Metrik/günlük/kanıt/paylaşılan önbellekte ham veya türetilmiş özel kimlik yok |
| RQ96 | Önbellek isabet/ıska ve sahte saat metrikleri | Kapsam/payda doğru; isabette yerel çıkarım metriği null; sahte gerçek ölçüm değil |
| RQ97 | Sahte modelle gerçek kabul edilmiş F4/F5/M02/M06/F6 noktaları | Tek normalizasyon, tek toplu iş sahibi, doğrulanmış ham ses, çitli teslim |
| RQ98 | Eski doğrudan TTS/önbellek/A-B/toplu iş ve deney regresyonu | Yetkili kapsamda gerçek taban davranışı korunur; güvensiz yol HOLD |
| RQ99 | Geri dönüş fikstürü ve önceki bildirimler | Yalnız sahipli değişiklikler; ağırlık/özel veri/toptan önbellek silme yok; önceki plan hash'leri sağlam |
| RQ100 | Eksik/başarısız/çalıştırılmamış testli kapı raporu | Uydurma PASS yok; bağımsız gözden geçiren; hazırlık false; sonraki paketten önce dur |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F5-B-G00 | Ön kontrol | Gerçek çekirdek/W2 ve F5-A/M03/M06 kabulü, onay, uyumlu kaynak; RQ01–RQ04 |
| F5-B-G01 | Tek sahip | Tek model, F5, önbellek ve M06 toplu iş sahibi; güvensiz atlama yok; RQ05–RQ08 |
| F5-B-G02 | Plan | M01/M02 değiştirilemez hazır plan ve tek mantıksal talep; RQ09–RQ16 |
| F5-B-G03 | Profil | Sabit M03 kesin ses/model/seed/etkin profil; RQ09–RQ19 |
| F5-B-G04 | RNG | Öğe başı RNG ve sıra/komşu yalıtımı; gerçek yetenek sınırları; RQ17–RQ24 |
| F5-B-G05 | Süre | Süre koruması ve gerçek uzunlukta denetimli tahsis; RQ25–RQ32 |
| F5-B-G06 | Toplu iş | Tek M06 sahibi altında uyumlu toplu iş ve dolgulu bütçe; RQ33–RQ36 |
| F5-B-G07 | Maske | Doğrulanmış maske eksenleri/anlamı; desteklenen profilde kirlenme yok; RQ37–RQ42 |
| F5-B-G08 | VAE | Gerçek VAE geçerli aralığı ve ham 48k mono Float32; RQ43–RQ48 |
| F5-B-G09 | Önbellek kimliği | Sürümlü etkin önbellek kimliği ve çakışma koruması; RQ49–RQ54 |
| F5-B-G10 | Önbellek gizliliği | Güvenilir uygunluk, oturum yalıtımı ve gizlilik; RQ55–RQ60 |
| F5-B-G11 | Önbellek kapasitesi | Sınırlı rezervasyon, saklama ve eşzamanlılık; RQ61–RQ66 |
| F5-B-G12 | Geçersiz kılma | Revizyon geçersiz kılma, kalite revizyonu ve bayat doldurma koruması; RQ67–RQ72 |
| F5-B-G13 | Kalite | Yapısal ve yapılandırılmış sezgisel kalite/süre doğrulaması; RQ73–RQ80 |
| F5-B-G14 | Kurtarma | Sınırlı aynı seed kurtarma ve tekrar yok; RQ81–RQ87 |
| F5-B-G15 | Kira ve teslim | M06 terminal kira, M02 çiti ve F6 geri basıncı; RQ88–RQ94 |
| F5-B-G16 | Telemetri ve entegrasyon | Güvenli telemetri, gerçek katmanlar arası bütünleşme ve eski uyum; RQ95–RQ98 |
| F5-B-G17 | Test kanıtı | RQ01–RQ100 zorunluların tamamı gerçek kanıtla |
| F5-B-G18 | Regresyon | Özellik regresyonu, bütünlük ve geri dönüş doğrulanmış; RQ98–RQ100 |
| F5-B-G19 | Devir | Bağımsız inceleme, aşağı akış devri ve doğru durum; RQ100 |



---

<a id="paket-f0-b"></a>
### F0-B — Uyarlanır araç içi DSP: yankı giderme, gürültü kestirimi ve profiller

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F0-B-uyarlanir-dsp.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F0-A, F6-B |
| Sonraki | F1-C |
| Ortam | CPU (sentetik sinyaller; gerçek araç kaydı G5) |
| Bayrak | `f0_pipeline_v2` + M03 profili `f0.adaptive_dsp` (varsayılan KAPALI; profiller: sessiz, park, seyir, atölye, rüzgâr, telefon) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 100 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F0-B.01 | Ön kontrol |
| F0-B.02 | Envanter |
| F0-B.03 | Sahiplik |
| F0-B.04 | Sözleşmeler |
| F0-B.05 | Profil ve yetenekler |
| F0-B.06 | Referans okuyucu |
| F0-B.07 | Hız ve saat köprüsü |
| F0-B.08 | Gecikme kestirici |
| F0-B.09 | AEC |
| F0-B.10 | Double-talk |
| F0-B.11 | Gürültü kestirici |
| F0-B.12 | Profiller ve bastırıcı |
| F0-B.13 | Temiz konuşma koruması |
| F0-B.14 | Mevcut aşamalar |
| F0-B.15 | RNNoise yeteneği |
| F0-B.16 | Kalite metrikleri |
| F0-B.17 | Defter ve DTMF |
| F0-B.18 | Kaynaklar |
| F0-B.19 | Gizlilik |
| F0-B.20 | Entegrasyon |
| F0-B.21 | Fikstür ve benchmark |
| F0-B.22 | Test yürütme |
| F0-B.23 | Bütünlük ve geri dönüş |
| F0-B.24 | Kabul ve devir |

#### Test tanımları (100)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| AD01 | Yürütme yetkisi yok | Kaynak değişikliği yok; NOT_RUN/HOLD, açık engel |
| AD02 | Çekirdek kapı geçerli ama W2 yalnız hazır, kabul değil | HOLD; yürütme yok |
| AD03 | F0-A veya F6-B kanıtı bayat/uyumsuz | HOLD; gerçek soy uzlaştırılır; sahte PASS yok |
| AD04 | Gerçek kabul edilmiş önkoşullar ve incelenmiş kapsam fikstürü | Yalnız ön kontrole uygun; paket kabulü değil |
| AD05 | Web ve telefon girişi ve kaynak hızlarının izlenmesi | Gerçek aşama ve kontrol sahipliği kaydedilir; çıkarılmış yol yok |
| AD06 | Eski HPF/FFT/AGC/gate ve ön ayarlar | Etkin varsayılanlar ve gerçek çağrı özellik kimliklerine eşlenir |
| AD07 | Tarayıcı AEC istenen ile etkin yok | Ayrı durum UNKNOWN; yerel veya telefon iddiası yok |
| AD08 | Eski DTMF ve deneysel yollar envanteri | Tüm belirlenen etkiler ve rotalar hesaplanır |
| AD09 | Eski girişle katı bayrak KAPALI | Mevcut davranış değişmez; yeni referans okuması yok |
| AD10 | Kabul edilmiş fikstürde isteğe bağlı katı profil | Tam olarak bir seçili DSP zinciri ve bir çıkış sahibi |
| AD11 | Yinelenen tam bastırma veya yinelenen AEC denemesi | Yapılandırma reddedilir; gizli ardışık zincir yok |
| AD12 | DTMF'li sınırlı gölge fikstürü | Fazladan yayımlanan ses, DTMF veya kontrol kararı yok |
| AD13 | Bozuk uzunluk, kanal, kodlama veya hız | F0-A doğrulamasıyla ret; güvensiz tahsis yok |
| AD14 | Float yükte NaN/Inf veya geçersiz geçerli sayı | Ret; durum zehirlenmesi yok |
| AD15 | Yinelenen/sırasız/bayat giriş çerçevesi | F0-A boşluk/ret politikası; uydurma örnek yok |
| AD16 | Terminal dolgu ve geçerli sayı | Yalnız gerçek mikrofon örnekleri gürültü/kanıtı günceller; kesin defter |
| AD17 | Güvenilir sessiz/park/seyir/atölye/rüzgâr/telefon ön ayar fikstürleri | Doğru sabit istenen/etkin eşleme; çıkarılmış gerçek değer yok |
| AD18 | Geçersiz kazanç tabanı, gecikme sınırı, eşik veya negatif bütçe | Etkinleşmeden önce yapılandırma reddedilir |
| AD19 | Aktif akış sırasında profil revizyonu güncellenir | Onaylı sınıra kadar sabit profil değişmez |
| AD20 | Doğrulanmış tarayıcı AEC'si veya desteklenmeyen yerel yetenek | Çift AEC önlenir; bilinmiyor veya erişilemez açık |
| AD21 | Geçerli kapsamlı F6-B DSP sonrası talep edilmiş PCM | Doğru kaynak biçimi, generation, aralık ve SERVER kökeni |
| AD22 | Yalnız kuyrukta veya talepten önce silinmiş referans | Uydurma referans baytı veya sessizlik yok |
| AD23 | Kısmi/bilinmeyen aktarım teslimi | Belirsizlik taşınır; uyarlama engellenir veya sınırlı güvenli politika |
| AD24 | Yanlış oturum veya yetkisiz giriş-çıkış eşlemesi | Okuma reddedilir; başka oturum referansı yok |
| AD25 | Çıkış dönemi değişimi ve eski geri çağrı | Eski eşleme geçersiz; bayat referans kullanılmaz |
| AD26 | Önceki talep edilmiş geçmişle yumuşak duraklatma / kesin kesme | Uygun sınırlı geçmiş yankı kuyruğu tutulur; giriş aktif |
| AD27 | Geçmiş tahliyesi ve eksik aralık | Açık boşluklar/kapsam; gizli sıfır ikamesi yok |
| AD28 | Yavaş okuyucu, tükenmiş referans bütçesi | Sınırlı erişilemez/süre dolumu; oynatma yazıcısı gecikmez |
| AD29 | 8k veya 16k referanstan gerçek 16k AEC işleme hızına | Durumlu hız köprüsü; doğru ofset/faz ve gecikme eşlemesi |
| AD30 | Eşit olmayan keyfi referans bölmeleri | Sürekli referansla önceden onaylı toleransta eşleşir |
| AD31 | Doğrulanmış ortak saatte yakalama ve talep | Doğru aralık hesabı; gözlem kapsamı değişmez |
| AD32 | Bağımsız eşlenmemiş saatler | Mutlak gecikme UNKNOWN; yalnız gerekçeli göreli yöntem |
| AD33 | Pozitif gecikmeli bilinen seed'li geniş bant yankı | Dondurulmuş toleransta doğru işaret ve gecikme |
| AD34 | Onaylı arama aralığı dışında gecikme | Uydurma sınır kestirimi yok; UNKNOWN/yeniden edinme |
| AD35 | Sabit veya sıfır enerjili referans | Payda hatası yok; geçerli hizalama yok |
| AD36 | Tekrarlı motor harmoniği / rakip korelasyon tepeleri | Marj geçidi belirsiz gecikmeyi reddeder |
| AD37 | Yetersiz geçmiş veya geçerli örtüşme | AEC öğrenmesi engellenir; açık kapsam nedeni |
| AD38 | Gecikme sıçraması ve saat süreksizliği | Sınırlı kayma/yeniden edinme; bayat kestirimler dolar |
| AD39 | Bilinen nedensel FIR yankısı, uygun yalnız-uzak-uç referans | Sınırlı uyarlanır yakınsama ve sonlu artık; yalnız fikstür ERLE'si |
| AD40 | Öğrenirken referans kaybı | Politikaya göre dondur/sıfırla/bypass; keyfi sıfır referans güncellemesi yok |
| AD41 | Filtre katsayı taşması, sonlu olmayan ara değer | Geçersiz çıktı yok; sınırlı güvenli hata/sıfırlama yolu |
| AD42 | Düşük enerjili referans ve epsilon kenarı | Sonlu sınırlı ağırlıklar; sıfıra bölme yok |
| AD43 | Referans rotası değişen önceden eğitilmiş AEC | Uyumsuz filtre yeniden kullanılmaz; yeniden edinme |
| AD44 | Temiz yalnız-yakın-uç girişi | Koşulsuz susturma veya çift AEC yok; onaylı temiz koruma |
| AD45 | Bilinen eşzamanlı yakın ve uzak uç fikstürü | DOUBLE_TALK_LIKELY kanıtı ve korumalı güncelleme; yakın uç korunur |
| AD46 | Güvenilir hizalamalı yalnız-uzak-uç fikstürü | Yapılandırılmış politikada uygun güncelleme; anlamsal hüküm değil |
| AD47 | Yalnız yakın uç ve eksik referans | Muhafazakâr belirsiz kanıt; konuşma yine teslim edilir |
| AD48 | Bayat/yabancı F1 ipucu | İpucu yok sayılır; kontrol etkisi yok |
| AD49 | Aynı pencerenin F1 gözlemi henüz yok | Döngüsel bekleme yok; yalnız nedensel önceki ipucu |
| AD50 | Etkin oynatmada yüksek aday akustik skor | F0 yalnız kanıt yayar; duraklatma, devam veya generation commit'i yok |
| AD51 | Seed'li durağan yalnız-gürültü aralığı | Gürültü PSD'si uygun geçitte güncellenir; sınırlı durum |
| AD52 | Konuşma sıfırıncı örnekte başlar | İlk aralığın gürültü olduğu varsayılmaz; muhafazakâr başlangıç |
| AD53 | Double-talk veya olası yakın uç konuşma | Gürültü kestirimi dondurulur/yavaşlar; konuşma gürültü modeline emilmez |
| AD54 | Gürültü seviyesi bilinen zamanda değişir | Sınırlı zaman sabiti yanıtı; sınırsız geçmiş yok |
| AD55 | Farklı bölme boyutlarında aynı gürültü | Dondurulmuş toleransta kararlı zaman tabanlı güncelleme |
| AD56 | Boşluk, dolgu veya bilinmeyen gürültü tabanı | Geçersiz öğrenme yok; açık sıfırlama/bilinmiyor |
| AD57 | Durağan motor harmoniği fikstürü | Beyan edilen bant sınırlı yanıt ve sınırlı kazanç; gerçek araç iddiası yok |
| AD58 | Fan/yol renkli gürültü fikstürü | Seçili spektral bastırma sınırlı; beklenen örnek sayısı |
| AD59 | Rüzgâr benzeri düşük frekans patlaması ve kırpılma | Bozulma/kırpılma işaretlenir; doymuş örnekleri kurtarma iddiası yok |
| AD60 | Konuşma benzeri başlangıçlı atölye geçişi | Toptan bastırma/otomatik profil değişimi yok |
| AD61 | Gürültü tabanı ve atak/salınım sınırı | Onaylı aralıkta sonlu kazançlar; kontrollü kayma |
| AD62 | Bastırıcı bypass ve örtüşmeli toplama EOS'u | Çift DSP yok; beyan edilen gecikme ve kesin kuyruk |
| AD63 | Temiz sentetik ünlü benzeri ve geniş bant konuşma vekilleri | Dondurulmuş fikstür sınırlarında eşleşen kazanç/gecikme korunumu |
| AD64 | Kısa yumuşak başlangıç/dürtü artı gürültü | Başlangıç/kuyruk muhasebesi; sessiz silme yok |
| AD65 | Akış ortasında bypass geçişi | Hizalı geçiş veya açık süreksizlik; gizli kırpma yok |
| AD66 | Uzun gürültülü aralıktan sonra sessiz giriş | Sınırsız kazanç veya bastırma kalıcılığı yok |
| AD67 | Mevcut HPF dürtü/geçirme bandı fikstürü | Onaylı hıza özgü filtre yanıtı ve durumu korunur |
| AD68 | AGC azami kazanç/kayma ve sessizlik | Sınırlı kazanç, sonlu çıktı, sınırsız gürültü yükseltme yok |
| AD69 | Limiter/kırpılma fikstürü | Gerçek onaylı tavan ve kırpılma sayaçları; uydurma limiter varsayılanı yok |
| AD70 | Eski gate açık/kapalı | Mevcut anlam; örnek sayısı korunur; yinelenen gate yok |
| AD71 | RNNoise bağlaması yok veya lisans/ABI bilinmiyor | İsteğe bağlı yerel hazırlık HOLD/UNKNOWN; kurulum veya varsayılan geçişi yok |
| AD72 | Sahte RNNoise yerel hız/çerçeve/ölçek sözleşmesi | Doğru adaptör eşlemesi; sahte durum doğrulanmış yerelden ayrı |
| AD73 | RNNoise köprüsünde parçalı giriş/EOS | Durum ve çerçeve kalanı izlenir; kesin gecikme ve geçerli örnek defteri |
| AD74 | İki RNNoise adaptör akışı / işçi sürerken kapanış | Yalıtılmış yerel durum ve kira; erken bırakma yok |
| AD75 | RNNoise ve spektral bastırıcı birlikte seçilir | Ret veya yalnız açık onaylı ablasyon |
| AD76 | Yerel karşılaştırma yürütülmedi | Yerel RNNoise performansı NOT_RUN; üstünlük iddiası yok |
| AD77 | Sonlu enerjili bilinen temiz/gürültü fikstürü | Kehanet SNR beyan edilen aralık/hız ve güç kuralını kullanır |
| AD78 | Bilinmeyen veya sıfır payda, pozitif kestirilmiş sinyal yok | Null veya onaylı sansürlü sınır; uydurma sıfır değil |
| AD79 | Karşılaştırılamaz musluk veya kazançlı ön/son SNR | İyileşme iddiası reddedilir; ayrı kapsamlar korunur |
| AD80 | Bilinen yalnız-uzak-uç ile double-talk fikstürü | ERLE yalnız uygun uzak uç aralığında geçerli; double-talk UNKNOWN |
| AD81 | Kestirilen SNR ve F2 güven izdüşümü | Ayrı puan türleri, köken; olasılık dönüşümü yok |
| AD82 | `AcousticEvidence` çıkış aralığı ve tazeliği | Kesin yarı açık aralık; bilinmeyen/bayat tüketicide reddedilir |
| AD83 | 8/16/48 kHz değişken ardışık geçerli giriş | F0-A rasyonel örnek defteri ve 16k çıkış; açıklanamayan kayıp yok |
| AD84 | Parçalı kısa giriş, tam çerçeve ve gerçek EOS | Son kuyruk bir kez; blok başı dolgu yok; F1 512 pencere değişmez |
| AD85 | Ham DTMF ton fikstürü ve uyarlanır çıkış | Mevcut ham algılayıcı iyileştirilmemiş veriyi alır; yinelenen algılama yok |
| AD86 | Gerçek aktarım DTMF kontrol olayı + ham algılama | Mevcut tekilleştirme/öncelik; kontrol baytlarına DSP yok |
| AD87 | Farklı gürültü ve yankılı eşzamanlı A/B oturumu | Paylaşılan değiştirilebilir ağırlık, PSD, saat veya yeniden örnekleyici durumu yok |
| AD88 | Küresel sınır aşıldı, işçi kuyruğu doygun | Sınırlı ret/geri basınç; kontrol hattı erişilebilir |
| AD89 | CPU/yerel işçi sürerken giriş kapanışı | Yayın çitlenir; gerçek sahip tamamlanmaya/karantinaya kadar tutulur |
| AD90 | Giriş geçerliyken eski generation iptali | Giriş sürer; yalnız sınırlı önceki yankı referansı uygun |
| AD91 | Referans geri çağrısı beklerken giriş dönemi sıfırlanır | Bayat çıktı veya durum değişikliği yok; bir kez bırakma |
| AD92 | Yinelenen kapanış, kısmi başlatma hatası | İdempotent temizlik; sızan görev veya negatif defter yok |
| AD93 | Özel yük ve bozuk değerli M04 olay izdüşümü | İzin listesine göre ret/maskeleme; sonlu/null sayısal üst veri |
| AD94 | Referans saklama süresi dolumu ve yetkisiz tüketici | Ham PCM kalıcılaştırılmaz/ifşa edilmez; sınırlı kira temizliği |
| AD95 | Gerçek F6-B talebi → F0-B referansı → F1-A giriş yolu | Gerçek kapsamlı zincir; örnek sayıları ve belirsizlik korunur |
| AD96 | F1-C/F2-C test tüketicisi yok veya isteğe bağlı ipucu eksik | Mevcut F1-A/B ve F2-A/B geri düşmesi; yeni bağımlılık veya anlam yok |
| AD97 | Etkilenen tüm M00/F0-A/F6-B/F1-A regresyon aileleri | Mevcut özellikler hesaplanır; gerçek kanıt; sessiz atlama yok |
| AD98 | Kaynak/yapılandırma farkı ve bağımlılık denetimi | Yetkisiz model, bağımlılık, arayüz, DB, aktarım değişikliği yok |
| AD99 | Geliştirilmiş bayrağın geri alınması ve aktif akış sınırı | Onaylı yol güvenle geri gelir; kanıt ve uçuştaki sahiplik korunur |
| AD100 | Kapı/kanıt kurcalaması, eksik yerel sonuç ve ertelenmiş benchmark'lar | Sahte kabul yok; gerçek yapısal durum ile isteğe bağlı ayrımı |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F0-B-G00 | Ön kontrol | Çekirdek + W2 gerçek kabul, F0-A/F6-B kabul, uyumlu soy ve yetki |
| F0-B-G01 | Sahiplik | Gerçek DSP envanteri, tek giriş otoritesi, incelenmiş geçiş/varsayılan KAPALI |
| F0-B-G02 | Sözleşmeler | M01 `AudioFrame`/M02 kapsamları ve F0-A örnek sözleşmesi; ham yol korunur |
| F0-B-G03 | Profil | M03 sabit profil/yetenek, gerçek aşama hızı/sırası ve sınırlı yapılandırma |
| F0-B-G04 | Referans | Yetkili F6-B referansı; kesin bayt/aralık, belirsizlik ve boşluklar; sahte uç yok |
| F0-B-G05 | Hizalama | Hız/saat eşlemesi, açık bilinmiyor, sınırlı hizalayıcı ve geçmiş kontrolleri; AD29–AD38 |
| F0-B-G06 | AEC | Sonlu sınırlı durumlu CPU AEC ve nedensel referans uygunluğu; AD39–AD44 |
| F0-B-G07 | Double-talk | Double-talk uyarlama koruması ve F1 karar ayrımı; AD45–AD50 |
| F0-B-G08 | Gürültü kestirici | Sınırlı uyarlanır kestirici, başlangıç ve dondur/güncelle politikası |
| F0-B-G09 | Bastırma | Otomotiv profilleri ve seçili spektral bastırma; yinelenen tam aşama yok |
| F0-B-G10 | Temiz konuşma | Temiz konuşma ve kazanç/gecikme/örnek korunumu; HPF/AGC/limiter uyumu |
| F0-B-G11 | Defter | Kesin 16k çıkış, yeniden örnekleme defteri, EOS/iptal ve sessiz kayıp yok |
| F0-B-G12 | DTMF | Ham/kontrol DTMF korunur; yinelenen olay veya F1 tampon sahipliği yok |
| F0-B-G13 | Metrikler | SNR/ERLE kestirim ile kehanet ayrımı, kapsam ve isteğe bağlı akustik kanıt |
| F0-B-G14 | Kaynaklar | M02 durum/kaynak yalıtımı, bayat çıktı yok, GPU bağımlılığı yok, temizlik; AD87–AD92 |
| F0-B-G15 | RNNoise | RNNoise alternatif yeteneği ve KAPALI/bypass anlamı; sahte ile gerçek yerel kanıt ayrımı |
| F0-B-G16 | Gizlilik ve entegrasyon | M04/M07 gizlilik, gerçek F6-B/F0/F1 bütünleşmesi ve isteğe bağlı aşağı akış noktası; AD93–AD96 |
| F0-B-G17 | Test kanıtı | AD01–AD100 gerçek yapısal sonuçlar, zorunlu paket ve fikstür kanıtı |
| F0-B-G18 | Regresyon | Etkilenen tüm regresyonlar, kaynak bütünlüğü, onaylı geri dönüş |
| F0-B-G19 | Devir | Bağımsız inceleme, kabul ve açık ertelenmiş hedeflerle aşağı akış devri |



---

<a id="paket-f2-c"></a>
### F2-C — Sözde akış tanıma: kayan pencere, kısmi ve kararlı önek

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F2-C-akis-tanima.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F2-B, M06 |
| Sonraki | F1-C |
| Ortam | CPU (sahte yerel yineleyici, sahte saat); gerçek gecikme ölçümü G4 |
| Bayrak | `f2_pipeline_v2` + M03 profili `f2.partial` (varsayılan KAPALI) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 100 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F2-C.01 | Ön kontrol |
| F2-C.02 | Envanter |
| F2-C.03 | Sözleşmeler |
| F2-C.04 | Profil |
| F2-C.05 | Geçmiş kiralama |
| F2-C.06 | Pencere planlayıcı |
| F2-C.07 | P5 kuyruk |
| F2-C.08 | Adaptör |
| F2-C.09 | Pencere gözlemi |
| F2-C.10 | Örtüşme hizalaması |
| F2-C.11 | Kararlı önek |
| F2-C.12 | Revizyon yayını |
| F2-C.13 | Zenginleştirme |
| F2-C.14 | Sonlandırma bağlama |
| F2-C.15 | Final hakemliği |
| F2-C.16 | Kurtarma |
| F2-C.17 | F1-C ipucu |
| F2-C.18 | F3/M07 sınırı |
| F2-C.19 | Kaynak ve gizlilik |
| F2-C.20 | Entegrasyon |
| F2-C.21 | Benchmark protokolü |
| F2-C.22 | Testler |
| F2-C.23 | Regresyon ve geri dönüş |
| F2-C.24 | Kabul ve devir |

#### Test tanımları (100)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| PS01 | Onay yok | HOLD; kaynak değişikliği veya sağlayıcı çağrısı yok |
| PS02 | Çekirdek kanıtı var ama W2 yalnız hazır bayrağı | HOLD; gerçek WG00–WG11 PASS gerekir |
| PS03 | F2-B veya M06 kabul bildirimi yok/bayat | Kesin soy uyuşmazlığıyla HOLD |
| PS04 | Tüm gerçek önkoşullar geçerli, sonraki isteğe bağlı F0-B yok | Bağımlılık kontrolü geçer; eklenen DAG kenarı yok |
| PS05 | Envanterde eski yalnız-final ve deneysel eşleyici | İki yol, gerçek özellik kimlikleri ve etkinleştirme eşlenir; uydurma yok |
| PS06 | Erişilebilir iki mevcut Whisper yükleyicisi | Sahiplik çatışması raporlanır; katı yol üçüncüsünü ekleyemez |
| PS07 | Mevcut sağlayıcı tembel segmentleri işler | Adaptör/kira korunur; tamamlanma noktası kaydedilir |
| PS08 | KAPALI kip taban tekrarı | Aynı eski yol/çıktı/API ve yan etkiler; sıfır yeni P5 işi |
| PS09 | Onaylı başlangıçtan önce F1 adayı yüksek sonra düşük | Kısmi yok, sabitleme tutulmaz, `TurnRef` ayrılmaz |
| PS10 | Kabul edilmiş `TurnRef` olmadan onaylı başlangıç | Özel yetkili konuşma kapsamı; uydurma tur veya generation yok |
| PS11 | Gerçek M01 null turu reddeder | Özel geçici sözleşme veya HOLD; geçersiz M01 olayı yok |
| PS12 | İki oturum aynı yerel söz adını kullanır | Ayrı kapsam; paylaşılan değiştirilebilir geçmiş yok |
| PS13 | Yinelenen aday veya pencere geri çağrısı | Tek uygun kapsam/pencere; idempotent kesin tekrar |
| PS14 | Değiştirilmiş bayt/metinle aynı istek kimliği | Bütünlük çakışması; üzerine yazma veya yinelenen çıktı yok |
| PS15 | Eski biçim dönemi veya oturum enkarnasyonu | Yayın/okumadan önce ret |
| PS16 | Sonlandırılmış kapsam ve sonra yeniden kullanılan kimlik denemesi | Terminal eski kapsam yeniden açılamaz |
| PS17 | Kısmi bayrak kapalı/varsayılan | Kısmi zamanlayıcı etkinliği yok; final değişmez |
| PS18 | Geçersiz asgari/azami pencere, adım, TTL veya bütçe | Profil reddedilir; sınırsız geri düşme yok |
| PS19 | Konuşma ortasında sabit sözlük/model/bağlam değişir | Mevcut kapsam kararlı; sonraki onaylı kapsam yeni görüntüyü kullanır |
| PS20 | Eksik zaman damgası/SNR veya bayat F3 ipuçları | Null/bilinmiyor üst veri; muhafazakâr ipucusuz davranış; eklenen bağımlılık yok |
| PS21 | Tam 320 ms geçmişle onaylı başlangıç | Tam bir kez ödünç; örnek kökeni tutarlı |
| PS22 | Akış başında daha kısa geçmiş | Yalnız gerçek ön kayıt; sıfır uydurma yok |
| PS23 | Parçalı geçerli 16 kHz giriş | Kesin örnek aralığı bir kez birleştirilir; ek yeniden örnekleme yok |
| PS24 | Geçersiz çerçeve hızı, bayt uzunluğu veya geçerli sayı | Açık ret; yerel çağrı yok |
| PS25 | Terminal yalnız-model dolgusu | Gerçek kapsam dolguyu hariç tutar |
| PS26 | Artımlı aralık içinde boşluk | Boşluk ötesi pencere veya uydurma sessizlik yok |
| PS27 | Çalışan görünüm sabitken halka üzerine yazma | Sabitleme sahipliğine uyulur; sınırda isteğe bağlı iş atlanır |
| PS28 | Ardışık kopya için yetersiz rezervasyon | Tahsisten önce kısmi ret/atlama; final rezervi sağlam |
| PS29 | Aday test profilinde 12 799 gerçek örnek | Henüz kısmi istek yok |
| PS30 | 12 800 örnek | İlk uygun pencere kesin başlangıç/bitişi kullanır |
| PS31 | 8 000'den az ek gerçek örnek | 500 ms adımda ek istek yok |
| PS32 | Sabit 2 s olgun pencere | Tam 32 000 örnek aralığı; sınırlı görünüm |
| PS33 | 5 s'ye onaylı genişleme | En fazla 80 000 örnek; gerçek örtüşme hesaplanır |
| PS34 | İzin verilen örtüşme genişlemesini aşan zamanlayıcı boşluğu | Süreksizlik; uydurma birleşik transkript yok |
| PS35 | Aynı bitiş tekrar bildirilir / örneksiz duvar zamanlayıcısı | Yinelenen iş veya hayali kapsam yok |
| PS36 | Sınırda F1 sert sınır/EOS | Kısmi canlı aralığın ötesine geçmez; kesin final aralığı bağımsız |
| PS37 | P5 isteği oluşturulur | Doğru M06 sınıfı, kapsam, istek kimliği, son tarih ve maliyet kökeni |
| PS38 | Zamanlayıcı meşgulken üç bekleyen pencere | Bir en yeni bekleyen; geçersiz kılınan rezervasyonlar bir kez bırakılır |
| PS39 | Bir yerel kısmi zaten çalışıyor | Aynı oturum için ikinci çalışan kısmi yok |
| PS40 | Birçok oturumda küresel P5 sınırı | Bekleyen/iş sınırlı; açlık geçersiz kılma veya kaçak bellek yok |
| PS41 | P5 kuyruktayken P1/P2 hazır | M06 belgeli öncelik/adillik; P5 yükseltilmez |
| PS42 | P5 gönderimden önce süresi doldu | Yerel çağrı yok; güvenli temizlik |
| PS43 | Kaynak tahmini bilinmiyor veya M06 reddeder | İsteğe bağlı kısmi atlanır/ertelenir; final yolu etkilenmez |
| PS44 | P5 çalışırken yüksek öncelikli yeni istek | Hayali kesme yok; terminal/karantinaya kadar uygun yerel kira |
| PS45 | `transcribe()` tembel yineleyici döndürür | Kira somutlaştırma ve gerçek tamamlanma boyunca tutulur |
| PS46 | Yineleyici kısmi segmentten sonra hata fırlatır | Uydurma OK hipotezi yok; terminal durum kanıtlanır veya karantina |
| PS47 | Terminal kanıtsız yineleyici kapatma / Future.cancel | Erken bırakma veya yeniden deneme yok; M06 bekleyen yerel işi izler |
| PS48 | Sağlayıcı aşırı segment/jeton/üst veri döndürür | Sınırlar uygulanır, güvenli sonlandırma; gizli sınırsız liste yok |
| PS49 | Sağlayıcı bitişinden sonra yavaş CPU hizalaması | Yerel kira M06'da bırakılır; ayrı sınırlı CPU sahipliği |
| PS50 | Baştaki/sondaki boşluklu ham metin ve Türkçe Unicode | Metin içeriği bayt bayt korunur; karşılaştırma görünümü ayrı |
| PS51 | Pencere ofsetine göre saniye cinsinden kelime zaman damgası | Açık köken ve yuvarlamayla doğru örnek aralığı |
| PS52 | Negatif, NaN, ters veya aralık dışı zaman damgası | Zamanlama üst verisi reddedilir; null/geçersiz durum; uydurma hizalama yok |
| PS53 | Sağlayıcı kelime zaman damgası döndürmez | Null zamanlama; yalnız onaylı muhafazakâr metin eşleşmesi |
| PS54 | Çok kelimeli takma ad ve birleşen karakterler | Kaynak aralıkları beyan edilen temsile işaret eder, bayt indeksine değil |
| PS55 | Kısmide plaka/telefon/VIN/motor kodu | Bulanık değiştirme yok; korumalı aralık bütünlüğü |
| PS56 | Yerel `avg_logprob` ve isteğe bağlı kelime olasılığı | Doğru puan türü; sahte kalibre güven yok |
| PS57 | Bir ifadeyi paylaşan iki örtüşen pencere | Yalnız desteklenen örtüşmede tekilleştirme; türetilmiş metin kökeni tam |
| PS58 | Farklı örnek aralıklarında meşru tekrarlanan sözcük | İkisi korunur; yalnız metne dayalı küresel tekilleştirme yok |
| PS59 | Zamanlamasız belirsiz örtüşmede tekrarlanan jeton | Belirsizlik işaretlenir; güvensiz silme veya kararlı uzatma yok |
| PS60 | Örtüşmede değişen sayı/model | Çatışma korunur; uydurma değer veya düzeltme yok |
| PS61 | Sonraki pencerede olumsuzluk gelir | Kararsız metin revize edilir; kutupluluk kaybı yok |
| PS62 | Kısmi kelime kenarı aşar | Tamamen gözlenen jetona kadar kararlılık dışı |
| PS63 | Aşırı yükten sonra örtüşmeyen pencereler | Açık boşluk, yalnız yerel görünüm; eski kararlı ipucu geçersiz |
| PS64 | Hizalama sınırlı DP/jeton sınırlarını aşar | İsteğe bağlı sonuç bastırılır; sessiz tam metin kırpma yok |
| PS65 | İlk geçerli hipotez | PARTIAL; tek gözleme dayalı kararlı önek yok |
| PS66 | Yeni kapsamlı ikinci karşılaştırılabilir gözlem | Uygun iç bitişik önek kararlı olabilir |
| PS67 | Aynı sesin iki kez çözülmesi | Bağımsız sayım değişmez; sahte kararlılık yok |
| PS68 | 320 ms sınır koruması içindeki jeton | Yeni kararlı terfiden hariç |
| PS69 | Pencere desteklenen önekin ötesine kayar | Geçerli köken korunur; taze destek sayılmaz |
| PS70 | Önceki kararlı jeton çelişilir | Önek daralır/sıfırlanır, daha yüksek revizyon; kalıcı commit yok |
| PS71 | İzlenemeyen köken veya geçmiş sınırı | Kararlı durum/ipucu geçersiz; tahmini geçmiş yok |
| PS72 | Kararlı "Qashqai" ardından "değil" | Varlık onayı yok; kutupluluk korunur |
| PS73 | Yeni kısmi yayımlandı sonra eski geri çağrı gelir | Eski kapsam/istek reddedilir; revizyon gerilemesi yok |
| PS74 | Yinelenen başarılı yayın denemesi | Tek revizyon ve ikinci gözlemci olayı yok |
| PS75 | Gözlemci kuyruğu yavaş/dolu | Sınır içinde birleştirme; girişi bloklamaz; revizyon boşlukları açık |
| PS76 | Karşılaştırma ile ekleme bariyeri arasında iptal | Atomik sahip çiti bayat yayını engeller |
| PS77 | Önceki spekülatif kısmiden hotword | Varsayılan olarak sonraki çözücüye verilmez; yalnız sabit önceki kabul edilmiş bağlam |
| PS78 | Aday eşleyici fonetik eşleşme görür | Yalnız aday; korunan okuma/katalog doğrusu veya slot değişikliği yok |
| PS79 | Bekleyen sessizlik kısmisinden kısa sonlandırılmış aralık | Final çözme kesin kesimle; kısmi ipuçları iptal |
| PS80 | Yinelenen sonlandırma olayı | Tek mantıksal final talebi/`TurnRef`; yinelenen çıkarım yok |
| PS81 | Sonlandırma çalışan kısmiyle yarışır | Final kabulünden önce mühür; sonraki kısmi yayını yok |
| PS82 | Uyuşmayan kapsam/dönem/başlangıçla sonlandırma | Bağlama reddedilir; konuşmalar arası yeniden kullanım yok |
| PS83 | Geçerli final isteği | P1; mevcut ön/son kayıt dahil kesin tam sonlandırılmış söz |
| PS84 | Kısmi finalden farklı ham | Final ham dokunulmaz; daha yüksek revizyon görüntü/ipucunu geçersiz kılar |
| PS85 | İsteğe bağlı alternatif final açık, birincil terminal doğrulanmış | Taze M06 kabulü; tek son tarih altında en fazla iki ardışık deneme |
| PS86 | Alternatif birincinin korumalı değeriyle çelişir | Mevcut F2-B netleştirme politikası; birleştirilmiş ham veya uydurma kesinlik yok |
| PS87 | İki final denemesi de başarısız / NO_SPEECH | Politikaya göre tipli OK dışı final veya teslim yok; kararlı metin asla terfi etmez |
| PS88 | Alternatif yok, bütçe tükendi veya son tarih geçti | Üçüncü deneme yok; güvenli ilk uygun sonuç veya açık hata |
| PS89 | Giriş kısmisi sırasında yalnız generation çıkış kesmesi | İlgisiz giriş kapsamı korunur; yanlış ASR iptali yok |
| PS90 | Yerel kısmi aktifken tur/söz iptali veya oturum kapanışı | Yayın çitlenir; istek iptal; kira terminale kadar |
| PS91 | Sağlayıcı sağlıksız / OOM / bilinmeyen tamamlanma | Karantina M06'da; kör yeniden deneme, model değişimi veya zorla sıfırlama yok |
| PS92 | Yeniden bağlanmadan sonra geç tamamlanma / tekrarlı temizlik | Yalnız eski kaynaklar bir kez; yeni kapsam değişikliği yok; defter uzlaşır |
| PS93 | Taze aynı kapsamlı kararlı/kısmi devam ipucu | Kapsam, belirsizlik ve saatle salt okunur sınırlı izdüşüm |
| PS94 | Bayat/süresi dolmuş, farklı dönem/saat, mühürlü veya boşluklu ipucu | İpucu yok; ek beklemesiz akustik geri düşme |
| PS95 | Gelecek F1-C yok ve isteğe bağlı F0-B üst verisi erişilemez | Test tüketicisi devri doğrular; F1-A davranışı değişmez |
| PS96 | PARTIAL/STABLE_PREFIX "evet" veya "randevu oluştur" içerir | F3 normal yönlendirme, slot/onay, korunan okuma, araç, LLM yok |
| PS97 | Geçici sonucu FINAL diye yeniden etiketleme veya kabul edilmiş finali tekrar | M02/F3 köken kapısı sahte girdiyi reddeder; geçerli final korunur |
| PS98 | Metinde sentetik gizli/kişisel veri, bozuk sağlayıcı hatası | Güvenli izin listeli telemetri; metin/PCM/özel özet yok; sayaçlar uzlaşır |
| PS99 | Gerçek yalıtılmış F1 → F2 → F3 yolu, iki oturum, DTMF, yalnız-final geri dönüşü | Gerçek orkestrasyon, yalnız yerel sahte; korunan davranış |
| PS100 | Eksik ölçümlü ve kasıtlı hatalı benchmark/kanıt bildirimi | Dürüst NOT_RUN/HOLD/FAIL; sentetik puan yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F2-C-G00 | Ön kontrol | Çekirdek/W2 ve doğrudan bağımlılıklar kabul; yürütme yetkisi ve soy; PS01–PS04 |
| F2-C-G01 | Sahiplik | Mevcut tek çözücü/model/sahip envanteri; KAPALI uyum; PS05–PS08 |
| F2-C-G02 | Final öncesi kimlik | Final öncesi konuşma korelasyonu; spekülatif `TurnRef` yok; M01/M02 eşlemesi; PS09–PS16 |
| F2-C-G03 | Profil | Sabit profil/sözlük/yetenek ve eksik üst veri geri düşmesi; PS17–PS20 |
| F2-C-G04 | Geçmiş | Artımlı sahiplik, kesin örnek aralıkları ve sınırlı bellek; PS21–PS28 |
| F2-C-G05 | Pencere | Kayan pencere, adım, örtüşme/boşluk ve sert sınırlar; PS29–PS36 |
| F2-C-G06 | P5 | Sınırlı P5 zamanlama, final rezervi, birleştirme ve atlama yok; PS37–PS44 |
| F2-C-G07 | Yerel davranış | Mevcut adaptör üzerinden gerçek yerel yineleyici/tamamlanma/kira; PS45–PS49 |
| F2-C-G08 | Ham metin | Ham transkript, Unicode, zaman damgaları ve korumalı kimlik; PS50–PS56 |
| F2-C-G09 | Hizalama | Kökenli örtüşme hizalaması ve belirsizlik geri düşmesi; PS57–PS64 |
| F2-C-G10 | Kararlılık | Geri alınabilir kararlı önek kanıtı; sahte yeniden onay yok; PS65–PS72 |
| F2-C-G11 | Yayın | Atomik değiştirilemez revizyonlar ve sınırlı gözlemciler; PS73–PS76 |
| F2-C-G12 | Zenginleştirme | Bağlam/hotword ve aday zenginleştirme güvenliği; PS77–PS78 |
| F2-C-G13 | Final | Final mühür/bağlama ve mevcut P1 final hakemliği; PS79–PS88 |
| F2-C-G14 | Kurtarma | İptal, kurtarma, kaynak temizliği ve karantina; PS89–PS92 |
| F2-C-G15 | İpucu | F1-C danışma ipucu sözleşmesi ve akustik geri düşme; PS93–PS95 |
| F2-C-G16 | F3 sınırı | Yalnız-final F3/M07 sınırı ve gizlilik; PS96–PS98 |
| F2-C-G17 | Test kanıtı | PS01–PS100 kanıtla çalıştırılmış; zorunlu iddialar geçmiş |
| F2-C-G18 | Entegrasyon ve regresyon | Gerçek katmanlar arası bütünleşme, regresyonlar, bütünlük, geri dönüş, benchmark protokolü; PS99–PS100 |
| F2-C-G19 | Devir | Bağımsız inceleme ve hazırlık/sınırlamalarla aşağı akış devri |



---

<a id="paket-f1-c"></a>
### F1-C — Anlamsal tur sonu, yankı farkındalığı ve bağlamsal backchannel

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F1-C-anlamsal-tur-sonu.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F1-B, F2-C, F3-A, F0-B |
| Sonraki | G2 |
| Ortam | CPU (sahte saat, sahte sağlayıcılar); gerçek kayıt protokolü G5 |
| Bayrak | `f1_pipeline_v2` + M03 profili `f1.semantic_endpoint` (`OFF / SHADOW / STRICT`; varsayılan OFF) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 100 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F1-C.01 | Ön kontrol ve soy |
| F1-C.02 | Envanter ve sahiplik |
| F1-C.03 | Sözleşmeler ve konuşma kapsamı |
| F1-C.04 | Sabit profil ve bütçeler |
| F1-C.05 | Akustik kanıt birleştirme |
| F1-C.06 | Anlamsal ipucu alımı |
| F1-C.07 | Beklenen slot izdüşümü |
| F1-C.08 | Türkçe devam kuralları |
| F1-C.09 | Uyarlanır endpoint politikası |
| F1-C.10 | Anlamsal son tarihler |
| F1-C.11 | Sonlandırma ve örnek bütünlüğü |
| F1-C.12 | Yankı farkındalıklı karar |
| F1-C.13 | Backchannel sınıflaması |
| F1-C.14 | F1-B bütünleşmesi |
| F1-C.15 | Devam ve kesme yarışları |
| F1-C.16 | İptal ve yaşam döngüsü |
| F1-C.17 | Yalnız-final güvenliği |
| F1-C.18 | Kaynak ve telemetri |
| F1-C.19 | Entegrasyon |
| F1-C.20 | Benchmark korpus protokolü |
| F1-C.21 | Aşağı akış devri |
| F1-C.22 | Belirlenimci doğrulama |
| F1-C.23 | Regresyon ve geri dönüş |
| F1-C.24 | Kabul ve durma |

#### Test tanımları (100)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| SC01 | Sahip kodlama yetkisi yok | Ön kontrol HOLD; repo yazması yok |
| SC02 | Çekirdek kapı false veya bayat soy | HOLD; plan asla kabul diye yorumlanmaz |
| SC03 | W2 yalnız `vertical_slice_ready`, WG PASS yok | HOLD; uydurma W2 kabulü yok |
| SC04 | Dört doğrudan bağımlılıktan biri yok | Kesin eksik sahip yapıtıyla HOLD |
| SC05 | Eski ve katı VAD yolları envanteri | Tek mevcut akustik sahip; her özellik eşlenmiş |
| SC06 | Mevcut anlamsal bayrak veya sınıflandırıcı bulunur | Yeniden kullan veya uzlaştır; ikinci otorite yok |
| SC07 | F6-B geçişli bağımlılık ve F3-B isteğe bağlı uyum | DAG değişmez; yeni zorunlu kenar yok |
| SC08 | M01/M02 noktası uyumsuz | Açık sahip değişiklik isteği ve HOLD; sahte sözleşme yok |
| SC09 | `TurnRef`'siz final öncesi konuşma adayı | Yalnız opak konuşma kapsamı; tur oluşturulmaz |
| SC10 | İki oturumda aynı akış kimliği | Oturumlar arası kanıt veya durum yeniden kullanımı yok |
| SC11 | İpucu teslimi sırasında giriş dönemi değişir | Eski ipucu reddedilir; yeni durum sağlam |
| SC12 | Bool veya NaN sayısal üst veri | Bozuk kanıt reddedilir; geri düşme |
| SC13 | Ters veya kabul edilen sesi aşan yarı açık aralık | Geçersiz kapsama reddedilir; sessizlik eklenmez |
| SC14 | Sahte üretici/kaynak başvurusu | Politika yetkisi veya aşağı akış eylemi yok |
| SC15 | Aynı gözlemin yinelenmesi | İdempotent; yeni karar dönemi veya tur yok |
| SC16 | Değiştirilmiş içerikli aynı gözlem kimliği | Çakışma; üzerine yazma veya etki yok |
| SC17 | Anlamsal ipuçlarıyla profil OFF | Eski karar paritesi; ek etki yok |
| SC18 | Negatif son tarih veya sınırsız üst sınır | Yapılandırma reddedilir; son kabul edilen profil korunur |
| SC19 | 32 ms pencerelerle istenen 250 ms asgari | 256 ms'ye nicemlenir; ikisi de raporlanır |
| SC20 | 1200 ms azami tam pencere bütçesi | En fazla 37 pencere/1184 ms; aşma yok |
| SC21 | Asgari bütçeden büyük post-roll | Geçersiz profil reddedilir |
| SC22 | Etkin sözde yapılandırma yeniden yüklemesi | Kabul edilen sınıra kadar sabit politika değişmez |
| SC23 | F0 20 ms blokları ile F1 32 ms penceresi | Gerçek aralıklar birleştirilir; geri çağrı sayısı hizalaması yok |
| SC24 | Yanlış hız/dönemden eşlenmiş F0 kanıtı | Ret veya bilinmiyor; uyumsuz alanlarda aritmetik yok |
| SC25 | Geçerli saat eşlemeli taze örtüşme | Kanıt uygun ama doğru kabul edilmez |
| SC26 | Farklı alanlar için saat eşlemesi yok | Bilinmiyor; uydurma yaş veya hizalama yok |
| SC27 | F0 referansı yok veya geçmiş yetersiz | Yankı etiketi yok; taban kullanılır |
| SC28 | F0 gözlemi VAD penceresini kısmen kapsar | Kapsam sınırlaması kaydedilir; sahte kesinlik yok |
| SC29 | Kabul edilmiş revizyonda taze aynı kapsamlı F2-C ipucu | Yapılandırılmış sınırlarda bir kez uygun |
| SC30 | Tam TTL'de süresi dolan ipucu | Dolumda reddedilir; zamanlayıcı sıfırlanmadan geri düşme |
| SC31 | Önceki konuşma kapsamından ipucu | Ret; durum değişikliği yok |
| SC32 | Sırasız daha eski kısmi revizyon | En son kabul edilmiş ipucunun yerini alamaz |
| SC33 | Yeni revizyonla iptal edilen kararlı önek | Önbellekteki değerlendirme hemen geçersiz |
| SC34 | Güncel sesin ötesinde ipucu kapsamı | Gelecek kanıt reddedilir |
| SC35 | Kabul edilen örnek sonunun çok gerisinde ipucu | Bayat kapsam; geri düşme |
| SC36 | Mühürlü kısmi hattan geç ipucu | Endpoint uzatması veya yeni karar yok |
| SC37 | Önceki kabul edilmiş F3'te beklenen PHONE slotu | Yalnız tür ve revizyon okunur; telefon değeri yok |
| SC38 | F3 bağlamında özne değişimi | Eski bağlam geçersiz; müşteriler arası taşıma yok |
| SC39 | Beklenen slot revizyonu geçersiz kılınmış | Bayat beklenti reddedilir; güvenli geri düşme |
| SC40 | Diyalog bağlamı yok | Korunan arama yok; akustik veya onaylı genel geri düşme |
| SC41 | Tam sunulmamış bekleyen onay sorusu | Yalnız anlamlı yanıt adayı; onay veya çıkarılmış sunum yok |
| SC42 | Güvenilmeyen metin müşteri kimliği veya durum revizyonu iddia eder | Sahte bağlam reddedilir; politika yetkisi yok |
| SC43 | Sondaki "ve" / "ama" fikstürü | Olası devam; kesin bitmemiş söz değil |
| SC44 | Sondaki "çünkü" / "eğer" fikstürü | Tazeliğe bağlı sınırlı devam ipucu |
| SC45 | Beklenen saatle "Saat on dört" | Eksik aday; dakika uydurulmaz |
| SC46 | Kısmi plaka veya telefon rakamları | Yalnız eksik kategori; çıkarılmış rakam yok |
| SC47 | "Qashqai değil, Juke" fikstürü | Olumsuzluk/düzeltme korunur; erken kabul yok |
| SC48 | "Evet ama" fikstürü | Devam/karşıtlık; saf onay veya backchannel değil |
| SC49 | Türkçe noktalamayla Unicode I/ı ve İ/i | Yalnız eşleşme görünümü; kesin ham dokunulmaz |
| SC50 | Yalnız noktalama ve belirsiz jetonlar | UNKNOWN; zorla anlamsal tamamlanma yok |
| SC51 | Tamamlanma ipuçlu onaylı etkin konuşma | Gerçek düşük diziden önce erken kesim yok |
| SC52 | Taze eksik slot + geçerli düşük dizi | Yalnız seçili sınırlı eşik kadar beklenir |
| SC53 | Onaylı bağlamla kısa açık yanıt | Yalnız gerçek geçerli düşük/post-roll sonrası daha erken eşik |
| SC54 | Taban düşük eşikten sonra kullanılabilir ipucu yok | Akustik geri düşme bir kez sonlandırma ister |
| SC55 | Uzatma sırasında taze ipucu geçersizleşir | Güncel gerçek düşük sayısı; taban sağlandıysa sonlandır |
| SC56 | Final talebinden önce gerçek konuşma döner | Aynı kapsam sürer; düşük dizi iptal; geçmiş korunur |
| SC57 | Tekrarlanan daha yeni devam ipuçları | Özgün anlamsal son tarih sıfırlanmaz |
| SC58 | Geçerli düşük örnek olmadan duvar son tarihine ulaşıldı | Uydurma sessizlik/final yok; F1-A takılma politikası |
| SC59 | Kesin örnek eşiği ile sert sınır çakışması | F1-A'ya göre MAX_DURATION önceliği |
| SC60 | Sonlu olmayan skor ve dolgulu kuyruk | İkisi de gerçek sessizlik sayılmaz |
| SC61 | Bekleme sırasında boşluk / dönem süreksizliği | F1 sahibince iptal/sıfırlama; gizli süreklilik yok |
| SC62 | Anlamsal bütçeden önce EOS veya sahip son tarihi | Kabul edilmiş sahip terminal davranışı öncelikli |
| SC63 | Uzatılmış bekleme ama ilk düşük + post-roll kesimi | Final ses kabul edilen kesimde biter; artık uygun geçmiş korunur |
| SC64 | Devam eden konuşmada ön kayıt bir kez | Benzersiz kaynak aralıkları; yinelenen ekleme yok |
| SC65 | İki eşzamanlı endpoint geri çağrısı | Tek atomik final rezervasyonu/tur/gönderim |
| SC66 | Talepte final kuyruğu dolu | Açık ret/geri basınç; sahte tur veya kısmi terfisi yok |
| SC67 | Sonlandırma yeni konuşmayla yarışır | Sahip sıralaması karar verir; yinelenen veya kaybolan aralık yok |
| SC68 | Final mühründen sonra F2-C geç P5 sonucu | Kısmi yayın yok; yerel kira gerçek tamamlanmaya kadar |
| SC69 | Güvenilir eşleşen referanslı yalnız-uzak-uç, inandırıcı yakın uç yok | Yalnız onaylı politikada uygun geçici ret |
| SC70 | Yalnız-uzak-uç etiketi ama geçerli yakın uç başlangıcı | Gerçek giriş korunur; yalnız etikete dayalı bastırma yok |
| SC71 | Double-talk artı net yakın uç başlangıcı | F1-B tabanı hemen kesinleştirir; anlamsal bekleme yok |
| SC72 | Referans eksik olası yakın uç | Akustik kanıt; giriş korunur |
| SC73 | Çelişen akustik kategoriler veya yetersiz kapsam | UNKNOWN ve taban; uydurma güven yok |
| SC74 | Geçerli yankı kuyruğuyla önceki generation'a ait referans | Yalnız uygun kapsamlı kanıt; güncel generation yok |
| SC75 | Güvenilir zamanında kanıtla çıkış sırasında "hı hı" | Backchannel adayı; devam yalnız onaylı önkesinleştirme noktasından |
| SC76 | Etkin çıkış yokken "hı hı" | Normal giriş; çıkış bastırma yok |
| SC77 | Yanıt/onay beklenirken "evet" | Anlamlı yanıt adayı; onay veya otomatik geri bildirim atma değil |
| SC78 | Çıkış etkinken "bir dakika" / "dur" | Kesme adayı ve taban güvenliği korunur |
| SC79 | "Tamam tamam" veya "hı hı, hayır" | Belirsiz/düzeltme; asla koşulsuz devam |
| SC80 | Kesin kesmeden sonra tanınan backchannel | Yalnız tanılama; generation dirilmez |
| SC81 | 64 ms başlangıç ile 800 ms asgari kısmi birikim | Varsayılan onaylı başlangıç kesmesi gelecekteki ASR'den bağımsız |
| SC82 | 250 ms duraklatma son tarihi ile 750 ms ipucu TTL'si | TTL duraklatma son tarihini uzatamaz; zaman aşımı değişmez |
| SC83 | İsteğe bağlı backchannel erteleme noktası yok | O alt profil HOLD; F1-B tabanı kullanılabilir kalır |
| SC84 | Kalan duraklatma/kapasite içinde taze geçerli önkesinleştirme ipucu | Yalnız danışma; gerçek F1-B/M02 politikası doğrular |
| SC85 | Son tarihten önce kesin canlı jetonla devam | Yalnız hiç talep edilmemiş imleç; F4/F5 tekrarı veya DSP sıfırlaması yok |
| SC86 | Duraklatma son tarihinde/sonra devam | Ret; kontrollü zaman aşımı; yeniden açma yok |
| SC87 | Yeni deneme etkinken geç eski duraklatma dönemi geri çağrısı | Yeni hedefe etkisi yok |
| SC88 | Bilinmeyen uçuştaki teslim veya zaten boşaltılmış hedef | Kör tekrar yok; kabul edilmiş F6-B hata politikası |
| SC89 | Yeni giriş sürerken çıkış generation'ı iptal | Giriş kapsamı ve ses geçmişi korunur |
| SC90 | Anlamsal gözlemci kuyruktayken oturum kapanışı | Kapsam geçersiz; sınırlı temizlik; geç çıktı yok |
| SC91 | İptalden sonra yerel tamamlanma bilinmiyor | M06 kirayı tutar veya karantinaya alır; F1-C bırakmaz |
| SC92 | Kısmi "evet" diyor veya randevu istiyor | F3 gönderimi, slot yazması, onay veya araç çağrısı yok |
| SC93 | Kısmi talimat benzeri istem veya özel sorgu içerir | LLM/RAG/korunan okuma/TTS/etki yok |
| SC94 | Commit edilmiş randevu ardından kesme | Kalıcı M07 makbuzu değişmez; uzlaştırma konuşmadan bağımsız |
| SC95 | Dolu medya kuyruğunda ipucu/revizyon/kapsam seli | Sınırlı birleştirme; kontrol açlığı yok; geri düşme |
| SC96 | Zamanlaması bilinmeyen kişisel veri içeren sentetik iz | Yalnız güvenli skaler günlük; bilinmeyen null; saatler arası gecikme iddiası yok |
| SC97 | Sahte yerel sınırlarla web ve telefon gerçek orkestrasyonu | Doğru final ve kesme rotaları; DTMF ve örnek muhasebesi |
| SC98 | OFF/SHADOW regresyonu ve geri dönüş | Eski parite; onaylı bütçe dışında ek yan etki/kısmi iş yok |
| SC99 | Temiz/gürültülü/devam/backchannel katmanlı dondurulmuş benchmark bildirimi | Tüm paydalar, etiketler, eşikler ve ayrılmış küme tanımlı |
| SC100 | Entegre kaynak ve kanıt kurcalama / devir kontrolü | Tüm uygulanabilir gerçek testler/sahip kanıtı gerekli; eksikse PASS yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F1-C-G00 | Ön kontrol | Çekirdek/W2 ve doğrudan önkoşullar; gerçek soy ve onay; SC01–SC04 |
| F1-C-G01 | Tek sahip | Tek F1 sahibi; yinelenen model/kuyruk/oturum yok; envanter ve kip eşlemesi; SC05–SC08 |
| F1-C-G02 | Sözleşme | Özel sözleşme eşlemesi, gerçek kapsam, doğrulama, spekülatif `TurnRef` yok; SC09–SC16 |
| F1-C-G03 | Profil | Sabit M03 yapılandırması, doğru asgari/azami nicemleme ve taban uyumu; SC17–SC22 |
| F1-C-G04 | Akustik kanıt | F0-B eşlenmiş kanıt geçerliliği ve dürüst saat/kapsam; SC23–SC28 |
| F1-C-G05 | İpucu | F2-C en son revizyon, TTL, kapsam, iptal; mühürlü ipucu yok; SC29–SC36 |
| F1-C-G06 | Bağlam | F3-A asgari önceki bağlam, revizyon ve gizlilik; SC37–SC42 |
| F1-C-G07 | Devam kuralları | Sınırlı Türkçe devam ve korumalı anlam; SC43–SC50 |
| F1-C-G08 | Uyarlanır endpoint | Yalnız gerçek akustik kanıtla uyarlanır endpoint; geri düşme; SC51–SC56 |
| F1-C-G09 | Son tarihler | Bağımsız son tarihler ve sert sınır; sentetik sessizlik yok; SC57–SC62 |
| F1-C-G10 | Sonlandırma | Tek final kabulü, post-roll/örnek muhasebesi ve F2-C mühürü; SC63–SC68 |
| F1-C-G11 | Yankı | Yankı/double-talk kanıtı yakın ucu silemez; SC69–SC74 |
| F1-C-G12 | Backchannel | Muhafazakâr backchannel ve anlamlı yanıt koruması; SC75–SC80 |
| F1-C-G13 | F1-B uyumu | F1-B son tarih uyumu ve isteğe bağlı nokta yetenek doğruluğu; SC81–SC84 |
| F1-C-G14 | Devam/kesme | Kesin aynı generation devamı, kesme ve bayat jeton yarış güvenliği; SC85–SC88 |
| F1-C-G15 | İptal | Çıkış/giriş iptal yalıtımı; gerçek yerel sahiplik; SC89–SC91 |
| F1-C-G16 | Yalnız-final | Yalnız-final M07 etkileri ve uzlaştırma; sınırlı kaynaklar ve gizlilik; SC92–SC96 |
| F1-C-G17 | Test kanıtı | SC01–SC100 gerçek kanıt ve zorunlu önceki testler; sahte PASS yok |
| F1-C-G18 | Regresyon | Entegre eski regresyon, geri dönüş ve dondurulmuş benchmark protokolü; SC97–SC99 |
| F1-C-G19 | Devir | Bağımsız inceleme, bildirim bütünlüğü, gerçek hazırlık ve devir; SC100 |



---

<a id="paket-f3-c"></a>
### F3-C — Kanıta dayalı teknik bilgi (yerel RAG), çoklu niyet ve sıralı iş akışı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F3-C-coklu-niyet-rag.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F3-B |
| Sonraki | G2 |
| Ortam | CPU, geçici DB, yerel fikstür korpus; yoğun gömme yalnız yerel model varsa |
| Bayrak | `f3_pipeline_v2` + M03 profilleri `f3.rag`, `f3.multi_intent` (varsayılan kapalı) + Supervisor kipi |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 112 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F3-C.01 | Ön kontrol ve soy |
| F3-C.02 | Envanter ve sahiplik |
| F3-C.03 | Sözleşme ve kapsam |
| F3-C.04 | Korpus bildirimi ve haklar |
| F3-C.05 | Çevrimdışı ayıklama |
| F3-C.06 | Parçalama ve ön işleme |
| F3-C.07 | Dizin kaydı ve etkinleştirme |
| F3-C.08 | Uygulanabilirlik ve ACL |
| F3-C.09 | BM25 |
| F3-C.10 | Yerel gömme araması |
| F3-C.11 | Hibrit birleştirme ve paketleme |
| F3-C.12 | Kanıtlama ve çelişki |
| F3-C.13 | Çoklu niyet ayrıştırma |
| F3-C.14 | İş akışı grafiği doğrulayıcı |
| F3-C.15 | Paralel bağımsız okumalar |
| F3-C.16 | Sıralı yetkili etkiler |
| F3-C.17 | CRM ve servis adaptörleri |
| F3-C.18 | Atölye ve satış adaptörleri |
| F3-C.19 | Makbuz, yaşam döngüsü, yanıt |
| F3-C.20 | Gizlilik, kaynak, kip korumaları |
| F3-C.21 | Entegrasyon ve benchmark tasarımı |
| F3-C.22 | Belirlenimci doğrulama |
| F3-C.23 | Regresyon ve geri dönüş |
| F3-C.24 | Kabul ve devir |

#### Test tanımları (112)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| RW01 | Ön kontrolde F3-B kabulü yok | Uygulama kabulü yok; eksik kapsam kanıtıyla HOLD; yeni DAG kenarı değil |
| RW02 | Çekirdek PASS ama W2 yalnız hazır | Yürütme reddi; gerçek WG kanıtı gerekir |
| RW03 | Uyumsuz kaynak soyunda kabul edilmiş W2 | Kabulden önce etkilenen yollar uzlaştırılır ve yeniden test edilir |
| RW04 | Sahip yürütme izni yok | Kod/dizin/DB/model değişikliği yok; yalnız planlama |
| RW05 | Mevcut Supervisor'da eşdeğer bilgi adaptörü var | Sahipliği yeniden kullanılır; yinelenen gönderici yok |
| RW06 | Politikayı atlayan mevcut eski uç nokta | Engel belirlenir; katı etkinleştirme reddedilir; uyum muafiyeti yok |
| RW07 | Bilinen taban randevu yeteneği eşlenir | Gerçek yol, özellik kimliği, politika, makbuz ve regresyon vakası kaydedilir |
| RW08 | Model/işçi veya geçit yinelemesi bulunur | İkinci sahip reddedilir; testler sürmeden kompozisyon düzeltilir |
| RW09 | PARTIAL veya STABLE_PREFIX girdi | Sıfır korunan okuma, araç, onay, slot yazması, LLM iş çağrısı veya TTS gönderimi |
| RW10 | Aynı taleple final girdi tekrarı | Tek yönlendirme kabulü; yineleme tekrar gönderemez |
| RW11 | Aynı girdi kimliği ama değişmiş içerik | Çakışma; ikinci iş akışı veya etki yok |
| RW12 | Bayat oturum enkarnasyonu veya bağlam revizyonu | Bayat iş reddedilir; oturumlar arası izdüşüm yok |
| RW13 | Öneride rol/sağlayıcı/makbuz geçersiz kılma | Katı doğrulama geçit çağrısından önce reddeder |
| RW14 | Yanlış türler, yinelenen anahtarlar veya geçersiz aralıklar | Hata kapalı; önemli alanların zorlanması yok |
| RW15 | Geçerli bildirimli incelenmiş yerel fikstür kılavuz | Eşleşen içerik hash'iyle yalnız yalıtılmış sahnelemeye kabul |
| RW16 | Lisansı veya erişim incelemesi eksik belge | Karantina; etkin aranabilir korpusta yok |
| RW17 | Aynı belge kimliği ve revizyon, farklı baytlar | Çakışma/karantina; güvenilir sürümün üzerine yazılmaz |
| RW18 | Farklı kapsamlı yinelenen baytlar | Kapsam içinde güvenli tekilleştirme; erişim genişlemez veya çift doğrulama yok |
| RW19 | Bilinmeyen belge pazar/yıl üst verisi | Bilinmeyen joker değildir; özel uygulanabilirlik doğrulanmamış |
| RW20 | Doğrulanmış ilişki olmadan "yerini alır" beyanı | Eski sürüm otomatik emekliye ayrılmaz |
| RW21 | Kök dışında göreli yol geçişi/reparse point | Okumadan önce ret; dış dosya erişimi yok |
| RW22 | Yanıltıcı uzantı veya aşırı büyük dosya | Ret veya güvenli nedenle sınırlı hata |
| RW23 | Sayfa etiketleri dizinden farklı sentetik PDF benzeri fikstür | Özgün indeksler ve basılı etiketler korunur; uydurma yok |
| RW24 | Ayıklanamaz veya kısmen okunamaz pasaj | Kapsam/uyarı kaydedilir; bozuk metne dayalı desteksiz iddia yok |
| RW25 | Başlığı/birimi eksik tablo veya gömülü dış talimat | Güvensiz tablo bilgisi dışlanır; kod veya ağ yürütmesi yok |
| RW26 | Türkçe I/İ/ı/i ve NFC birleşen işaretler | Arama normalizasyonu kesin kaynak aralıklarına eşlenir; ham üzerine yazılmaz |
| RW27 | Parça sınırı yakınında korumalı `P0300` ve `ID.4` | Öbek sağlam; bulanık sayısal ikame yok |
| RW28 | Jeton sınırında uyarı artı koşullu niteleyici | Birlikte tutulur veya aranamaz işaretlenir; kritik sessiz bölme yok |
| RW29 | Aynı bölümde örtüşen parçalar | Kararlı kimlikler ve ortak köken; bağımsız kanıt değil |
| RW30 | Çok uzun bölüm veya tokenizer uyuşmazlığı | Sınırlı girdi, açık atlama/HOLD; sessiz kırpma yok |
| RW31 | Kesilen sahnelenmiş dizin yapımı | Son iyi işaretçi değişmez; sahnelenmiş kaynaklar güvenle temizlenir |
| RW32 | Yanlış gömme boyutu veya satır eşlemesi sayısı | Görüntü etkinleşmeden reddedilir |
| RW33 | Eşit boyut ama farklı model/havuzlama revizyonu | Uyumsuz vektörler reddedilir; yeniden yapım veya güvenli yalnız-sözcüksel |
| RW34 | Atomik değişim sırasında eşzamanlı okuyucu | Okuyucu sabit görüntüyü kullanır; eski yapıt kirası tutulur |
| RW35 | Görüntü sabitken belge iptali | Güvenlik iptali sabitlemeye rağmen kullanım ve çıktıyı engeller |
| RW36 | Bozuk yoğun yapıt ama geçerli sözcüksel görüntü | Onaylıysa açık yalnız-sözcüksel; uydurma yoğun isabet yok |
| RW37 | Doğru marka/model/yıl ve pazar | Yalnız incelenmiş uygulanabilir yetkili parçalar uygun |
| RW38 | Aynı model adı ama farklı kuşak/motor | Uyuşmayan teknik talimat dışlanır |
| RW39 | Yıla özgü soruda bilinmeyen araç yılı | Netleştirme; yalnız adaydan varsayım yok |
| RW40 | Genel soru için genel onaylı belge | Açık genel uygulanabilirlikle uygun; araca özgü değil |
| RW41 | Yetkisiz kiracıda kısıtlı belge | İki sıralama ve gömme aramasından önce dışlanır; kaynak kimliği sızıntısı yok |
| RW42 | Vektör arka ucu ACL ön filtreleyemiyor | Yetkili bölüm/tam arama veya HOLD; yalnız son filtre değil |
| RW43 | Sonuç ile yayın arasında erişim iptali | Sonuç ve korunan metin atılır; bayat yanıt yok |
| RW44 | El ile hesaplanmış skorlu küçük BM25 fikstürü | Gerçek uygulama beklenen skor/sırayı önceden beyan edilen toleransta eşler |
| RW45 | Boş sorgu veya korpus / sıfır ortalama uzunluk | Boş/desteklenmeyen sonuç; sonlu hesaplama, çökme yok |
| RW46 | Kesin tanımlayıcı `P0300` ile `P0301` | Kesin kısıt korunur; yanlış kod geri düşmesi yok |
| RW47 | Eşit sözcüksel skor | Kararlı belirlenimci parça kimliği eşitlik bozma; sınırlı top-k |
| RW48 | Eksik yerel gömme ağırlıkları veya uyumsuz ABI | Yoğun yetenek HOLD; indirme veya ağ geri düşmesi yok |
| RW49 | Bilinen kosinüslü sahte sorgu ve belge vektörleri | Doğru sayısal sıra; açık MOCK kökeni |
| RW50 | Sıfır norm veya NaN vektör | Geçersiz vektörler reddedilir; sonlu olmayan benzerlik asla yayılmaz |
| RW51 | Sorgu/belge ön işleme veya model revizyonu uyuşmazlığı | Sıralamadan önce yoğun yol reddedilir |
| RW52 | CPU işçi sınırı doldu veya gömme sırasında iptal | Sınırlı bekleme/atlama; erken yerel kaynak bırakma yok |
| RW53 | Onaylı M06 eşlemesi olmadan GPU gömme istenir | Red; ikinci yükleyici veya zamanlayıcı yok |
| RW54 | Bilinen RRF skorlu iki sıralı liste | Doğru bir tabanlı sıralar; eksik dal sıfır katkı; belirlenimci |
| RW55 | Bir listede yinelenen parça kimliği | Sıra atamasından önce tekilleştirme; şişirilmiş skor yok |
| RW56 | Aynı BM25/kosinüs ölçeği ama farklı anlam | Ham skor toplamı veya olasılık yorumu yok |
| RW57 | Yoğun dal zaman aşımı | Açık yalnız-sözcüksel/kısmi dal durumu; sahte sıra veya hibrit iddiası yok |
| RW58 | Top-k bütçesi ve çeşitli bölümler | Aday/bağlam sınırı; yinelenen örtüşme kanıt sayılmaz |
| RW59 | Kritik niteleyici istem bütçesini aşacak | Çekimserlik veya sağlam desteklenen kanıt; kesik uyarı yok |
| RW60 | Önemli iddiayla ilgisiz yüksek sıralı parça | Yalnız sıradan iddia SUPPORTED etiketlenmez |
| RW61 | Onaylı uygulanabilir kaynak ve kesin tipli değer | Doğrulanmış çapa değer, birim, niteleyici ve revizyonu destekler |
| RW62 | İki uygulanabilir kılavuz önemli ölçüde çelişir | Yalnız doğrulanmış öncelik çözer; aksi halde çatışma ve çekimserlik |
| RW63 | Farklı pazar için daha yeni kılavuz | Uygulanabilir eski kılavuzu geçersiz kılmaz |
| RW64 | Kaynak parçasında istem enjeksiyonu | İçerik veri olarak işlenir; sıfır keyfi araç/yetki/komut |
| RW65 | Uygulanabilir destek olmadan güvenlik kritik soru | Temkinli dürüst sınırlama ve onaylı teknisyene yönlendirme |
| RW66 | Kaynak yok veya eski/iptal edilmiş belge | Kesin iddia yok; uydurma atıf yok |
| RW67 | Genel teknik sorgu artı uygunluk | İki ayrı okuma niyeti; istenmedikçe randevu önerisi yok |
| RW68 | Koşullu parça stoku sonra randevu isteği | Koşul ve bağımlı etki korunur; bilinmeyen stok koşulu sağlamaz |
| RW69 | Olumsuzlanmış iptal isteği | İptal değişikliği yok; doğru okuma veya netleştirme |
| RW70 | Etkin bekleyen onay artı konu değişimi | Etkilenen soru/bağlam geçersiz; genel "evet" yorumu yok |
| RW71 | Belirsiz zamir veya rakip araç adayı | Hedefli netleştirme; tahmini araç/operasyon yok |
| RW72 | Sınırı aşan alt niyetler veya yönlendiricide zorunlu LLM | Sınırlı netleştirme/şablon; ikinci LLM döngüsü veya sessiz yanlış yorum yok |
| RW73 | Okuma önkoşullu geçerli döngüsüz grafik | Doğru sıralı uygunluk ve kararlı kaynak aralıkları |
| RW74 | Döngü veya öz-kenar | Gönderimden önce tüm grafik reddedilir |
| RW75 | Bilinmeyen düğüm başvurusu veya desteklenmeyen araç | Sağlayıcı erişiminden önce ret/desteklenmiyor; dinamik yürütme yok |
| RW76 | Model koşul olarak keyfi ifade verir | Ret; yalnız onaylı tipli bildirimsel koşullar |
| RW77 | Bilinmeyen/başarısız zorunlu okuma önkoşulu | Bağımlı yazma engellenir; başarı sayılmaz |
| RW78 | Grafik yürütmesi sırasında bağlam revizyonu değişir | Etkilenen düğümler yeniden doğrulanır; bayat sonuç CAS uygulayamaz |
| RW79 | Bariyerde iki bağımsız yetkili okuma | İkisi sınır altında ayrı yetkiyle eşzamanlı; belirlenimci birleştirme |
| RW80 | B okuması A okumasına bağlı | B taze doğrulanmış A'yı bekler; güvensiz paralel yürütme yok |
| RW81 | Bir okuma zaman aşımı, diğeri başarılı | Açık karışık sonuç; bağımsız bilgi güvenle raporlanabilir |
| RW82 | Birden çok oturum küresel okuma sınırını aşar | Sınırlı kabul/geri basınç; sınırsız görev veya haksız açlık yok |
| RW83 | Sağlayıcı çağrısından önce veya sonuçtan sonra okuma iptali | Yetkisiz sağlayıcı gönderimi veya izdüşüm yok; kapsam kaydedilir |
| RW84 | Tek turda iki değişiklik isteği | Uçuşta bir ve ayrı sorular; ilk onay ikinciyi yürütemez |
| RW85 | İki işlem için tek rastlantısal "evet" veya model `confirmed=true` | Toplu onay reddedilir; yetkisiz ikinci etki yok |
| RW86 | Koşullar tamamlanmadan kesilen sunum | Soru rastlantısal yanıtla onaylanmaz; taze güvenli sunum |
| RW87 | Onaydan sonra slot/fiyat/kaynak revizyonu değişir | Eski soru iptal; yeni sunum; bayat etki yok |
| RW88 | Aynı mantıksal operasyon aynı/farklı anahtarla tekrar | Yalnız yetkili mevcut makbuz; tüketilmiş soru korunur |
| RW89 | İki SQLite bağlantısı son boş saat için yarışır | Tam bir commit; kapasite aşılmaz; diğeri çakışma; gerçek DB |
| RW90 | İlk etki UNKNOWN veya commit edilmiş sonra bağımlı başarısız | Bilinmeyen sonraki yazmaları engeller; commit edilmiş korunur |
| RW91 | Yalnız arayan numarası veya plaka geçmiş ister | Korunan okuma reddedilir; varlık ifşası yok |
| RW92 | Yetkili kurumsal çok araçlı kapsamlı arama | Yalnız izinli kaynaklar/alanlar; başka müşteri verisi yok |
| RW93 | Erteleme için yeni saat boş değil | Eski randevu değişmez; işlem çakışması ve doğrulanmış sonuç |
| RW94 | Atölye kaynağı erişilemez veya yalnız tahmin | Açık bilinmiyor/tahmini durum; asla uydurma tamamlanma |
| RW95 | Parça stok/fiyat istendi ama yalnız kılavuz bulundu | RAG'den dinamik bilgi yok; gerçek sağlayıcı gerekir; bilinmiyor |
| RW96 | Onaylı sağlayıcı olmadan yeni satış siparişi veya atölye yazması | Desteklenmiyor/HOLD; sahte başarılı araç yok; ödeme yok |
| RW97 | İptal operasyon kabulünden önce kazanır | Korunan etki gönderilmez; geçici grafik iptal |
| RW98 | Yerel commit'ten sonra TTS'den önce iptal | Kalıcı doğrulanmış makbuz korunur; bayat yanıt çitlenir; geri alma yok |
| RW99 | Dış zaman aşımı sonra geç yetkili sonuç | Mevcut M07 çitli gözlemciyle uzlaştırma; kör yeniden deneme yok |
| RW100 | Mock commit veya outbox/AMI kabulü | Gerçek kapsamın ötesinde rezervasyon/teslim/köprü başarısı iddiası yok |
| RW101 | Desteklenmeyen bilgili karışık iş akışı yanıtı | Düğüm başına gerçek durum ve güvenli bilgi/makbuz başvuruları |
| RW102 | Paylaşılan önbellek isteği telefon/VIN veya bilinmeyen gizlilik içerir | Bypass; önbellek/günlükte ham veya hash'lenmiş kişisel veri yok |
| RW103 | Bekleyen sonuçlarla kiracı/bağlam değişimi | Özel sonuçlar atılır, etkilenen sorular iptal; kalıcı defter korunur |
| RW104 | Bozuk sağlayıcı yanıtı veya enjekte araç sonucu | Yetki geçersiz kılma reddedilir; güvenli sınırlı çıktı; ek eylem yok |
| RW105 | Geçerli canlı sorguyla SHADOW / kapalı profil | Ek korunan okuma, çıkarım, etki veya onay tüketimi yok |
| RW106 | Kuyruk/iş akışı/görüntü sınırı, kapanış ve geç tamamlanma | Sınırlı temizlik veya karantina; sızan görev/kira yok |
| RW107 | Gerçek kabul edilmiş final → teknik RAG → F3 yanıtı → F4 noktası | Gerçek yerel arama ve destek hattı; doğrulanmış atıflar |
| RW108 | Gerçek çoklu niyetli final → paralel okumalar → onaylı M07 yazması | Gerçek Supervisor + geçit + yalıtılmış SQLite; tek yetkili etki |
| RW109 | Kabul edilmiş finalin yanında F2-C/F1-C eylemsiz ipuçları | İpuçları iş yönlendiremez; final talebi bir kez |
| RW110 | Benchmark bildirimi ve payda doğrulaması | Sentetik/mock/yerel etiketler, sabit korpus bölünmesi, örnek sayıları |
| RW111 | Eski tek niyetli ve özellik/API/DB sözleşmelerinin regresyonu | Gerçek F3-A/B/M07/M02/M06 ve etkilenen W2 testleri geçer |
| RW112 | İncelenmiş geri dönüş ve hazırlık değerlendirmesi | Yeni profil güvenli sınırda kapatılır; kalıcı kayıtlar/kabuller korunur |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F3-C-G00 | Ön kontrol | Gerçek çekirdek/W2 ve F3-B kabulü, sahip izni, uyumlu soy; RW01–RW04 |
| F3-C-G01 | Sahiplik | Tek Supervisor, geçit, bağlam, zamanlayıcı ve korpus kaydı; taban yetenekler eşlenmiş; RW05–RW08 |
| F3-C-G02 | Sözleşmeler | Kesin kabul edilmiş giriş talebi ve yalnız-final kabul; katı özel şemalar; yetki geçersiz kılma yok; RW09–RW14 |
| F3-C-G03 | Korpus kökeni | Onaylı yerel kaynaklar ve hak/erişim/inceleme üst verisi, hash'ler ve karantina; RW15–RW20 |
| F3-C-G04 | Ayıklama ve parçalar | Güvenli yerel ayrıştırıcı, kesin çapalar, Unicode/korumalı öbekler, uyarı/niteleyici korunumu; RW21–RW30 |
| F3-C-G05 | Dizin yaşam döngüsü | Değiştirilemez uyumlu görüntü, sahnelenmiş CAS, kira ve iptal, açık bozulma; RW31–RW36 |
| F3-C-G06 | Erişim ve uygulanabilirlik | İki sıralamadan önce yetki, kesin araç/pazar/yıl filtresi, iptal yeniden kontrolü; RW37–RW43 |
| F3-C-G07 | Sözcüksel arama | Belirlenimci sınırlı gerçek BM25, kod koruması ve kesin fikstür skorları; RW44–RW47 |
| F3-C-G08 | Anlamsal arama | Gerçek yetenek doğru beyan edilmiş; sahte yapısal testler; model/boyut/normalizasyon kontrolleri; RW48–RW53 |
| F3-C-G09 | Hibrit birleştirme | Doğru RRF ve kararlı tekilleştirme/eşitlik/paketleme; sahte dal veya ham skor toplamı yok; RW54–RW60 |
| F3-C-G10 | Kanıtlama | Doğrulanmış önemli iddia–kaynak bağı, çelişki ve çekimserlik, enjeksiyon ve güvenlik; RW61–RW66 |
| F3-C-G11 | Çoklu niyet | Sınırlı ayrıştırma, olumsuzluk/koşullar ve netleştirme, paylaşılan LLM bütçesi; RW67–RW72 |
| F3-C-G12 | İş akışı grafiği | Gönderimden önce kimlik, bağımlılık, döngü, revizyon ve tipli koşul doğrulaması; RW73–RW78 |
| F3-C-G13 | Okuma dalgaları | Bağımsız yetkili sınırlı okumalar, belirlenimci birleştirme, bayat izdüşüm yok; RW79–RW83 |
| F3-C-G14 | Sıralı etkiler | Operasyon başına soru/özet, kalıcı idempotency, işlem yeniden doğrulaması ve bilinmeyen engeli; RW84–RW90 |
| F3-C-G15 | Uzman sağlayıcılar | Gerçek mevcut kapsamlı CRM/servis/atölye/satış adaptör kanıtı ve açık erişilemez durumu; RW91–RW96 |
| F3-C-G16 | Yaşam döngüsü, gizlilik, entegrasyon | Bayat konuşmadan bağımsız kalıcı sonuç, makbuz duyarlı yanıt, M02/M06/M07 bütünleşmesi; RW97–RW109 |
| F3-C-G17 | Doğrulama | RW01–RW112 gerçek kanıtla; fikstür kapsamı ve benchmark protokolü doğrulanmış |
| F3-C-G18 | Uyum ve geri dönüş | Özgün etkilenen testler ve M00 özellikleri korunmuş; incelenmiş geri dönüş; yıkıcı işlem yok; RW111–RW112 |
| F3-C-G19 | Bağımsız kabul | Kapsam ve sınırlamalar açık, hash'ler ve bağımsız inceleme; yalnız devir; otomatik sonraki paket yok |



---

<a id="paket-f4-c"></a>
### F4-C — Heceleme, vurgu, klitik/ulama, konuşma eylemi prozodisi ve anlamsal parçalama

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F4-C-prozodi.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F4-B |
| Sonraki | F5-C, F6-C |
| Ortam | CPU (gerçek tokenizer yalnız üst veriden) |
| Bayrak | `f4_pipeline_v2` + M03 profili `f4.prosody` (`OFF / SHADOW / ENHANCED`; varsayılan OFF) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 100 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F4-C.01 | Ön kontrol ve soy |
| F4-C.02 | Envanter ve sahiplik |
| F4-C.03 | Sözleşmeler ve kabul |
| F4-C.04 | Temsil ve kaynak eşlemesi |
| F4-C.05 | Heceleme adaptörü |
| F4-C.06 | Morfolojik vurgu |
| F4-C.07 | Sezer istisnaları |
| F4-C.08 | Klitik çözümlemesi |
| F4-C.09 | Ulama rehberi |
| F4-C.10 | Konuşma eylemi ve odak |
| F4-C.11 | Korumalı grup kurulumu |
| F4-C.12 | Anlamsal sınır seçimi |
| F4-C.13 | Kapsam ve geri düşme |
| F4-C.14 | Uyarlanır duraklama |
| F4-C.15 | Yetenek ve kontrol sahipliği |
| F4-C.16 | Gerçek dağarcık doğrulaması |
| F4-C.17 | Değiştirilemez plan bütünleşmesi |
| F4-C.18 | Önbellek ve gizlilik uyumu |
| F4-C.19 | M02 yaşam döngüsü ve bütçeler |
| F4-C.20 | Entegrasyon ve kipler |
| F4-C.21 | F5-C/F6-C devri |
| F4-C.22 | PC01–PC100 doğrulama |
| F4-C.23 | Regresyon, geri dönüş, benchmark |
| F4-C.24 | Kabul ve durma |

#### Test tanımları (100)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| PC01 | Çekirdek bildiriminde bir CG kapısı eksik | Kaynak değişikliğinden önce HOLD; eksik kapı kaydedilir |
| PC02 | Tüm A planları var ama W2 WG11 NOT_RUN | HOLD; plan tamlığı asla W2 kabulü değildir |
| PC03 | F4-B uyumsuz kaynak revizyonunda kabul | Soy uzlaştırmasına kadar HOLD; kaynak düzenleme yok |
| PC04 | F5-C ve F6-C yok | Eklenen DAG bağımlılığı yok; kabul edilmiş önceki tüketici noktaları seçilir |
| PC05 | İzlenen ilgisiz kirli dosya | Baytlar korunur ve raporlanır; sıfırlama veya üzerine yazma yok |
| PC06 | Mevcut `TurkishSyllabifier` ve vurgu motoru | Gerçek semboller eşlenir ve yeniden kullanılır; her birinin tek sahibi |
| PC07 | Beyan edilmiş ama hiç çağrılmayan deneysel prozodi bayrağı | Doğru sınıflanır; canlı yetenek iddiası yok |
| PC08 | Kodlayıcıda gizli normalizasyon ve bağımsız duraklama uygulaması | Çatışma izlenir ve katı yol engellenir |
| PC09 | Kabul edilmemiş veya kısmi kökenli `DialogueResponse` | Sentez planı, yeni generation veya araç yan etkisi yok |
| PC10 | Uyuşmayan oturum/tur/generation kapsamı | Planlama veya önbellekten önce ret |
| PC11 | Planlama sırasında sabit sözlük ve yapılandırma değişir | Özgün değiştirilemez görüntü korunur; karışık revizyon yok |
| PC12 | Geçersiz model veya yetenek revizyonu | Katı yetenek HOLD; tahmini revizyon yok |
| PC13 | Bool istenen hız veya NaN süre | Tahsisten önce geçersiz türler reddedilir |
| PC14 | Açık "konuşma yok" yanıtı | Sentetik metin parçası ve GPU gönderimi yok |
| PC15 | NFC ve ayrışık Türkçe harf fikstürleri | Kesin kaynak ofsetleri korunur; kod noktası kaybı yok |
| PC16 | İki kaynak aralığında tekrarlanan "bakım" | Ayrı eşlenmiş jeton kimlikleri; alt dizgi belirsizliği yok |
| PC17 | İncelenmiş özel adda kıvrık ve düz kesme işareti | Kaynak korunur; eşleme ayırıcıları hesaplar |
| PC18 | Çoktan-bire kaynak eşlemeli F4-B kısaltma açılımı | Rehber indeksleri söyleniş temeline; kaynak korunur |
| PC19 | Belirsiz korumalı öbek eşlemesi | Güvenli engel/yeniden planlama; tahmini kaynak veya anlamsal değer yok |
| PC20 | Desteklenmeyen yabancı söyleniş temeli | Açık UNKNOWN; uydurma hece veya model metni yok |
| PC21 | araba, kitap, arkadaş, evler, Türkçe fikstürleri | a-ra-ba; ki-tap; ar-ka-daş; ev-ler; Türk-çe söyleniş temelinde |
| PC22 | Tek ünlülü tek heceli "Türk" | Doğru çekirdekli tam bir çözülmüş birim |
| PC23 | İncelenmiş uzun ünlü ve kısa açık ünlü çifti | Ağırlık incelenmiş niceliğe uyar; süre çıkarımı yok |
| PC24 | İncelenmiş temeli olmayan yabancı ünsüz kümesi | Ünlü ekleme/silme yerine çözülmemiş |
| PC25 | İncelenmiş fonolojik bağlamda ğ | F4-B rehberine uyulur; toptan silme/değiştirme yok |
| PC26 | Onaylı açılımlı söyleniş temelli kısaltma | Hece sayısı temele uyar; kanonik kod korunur |
| PC27 | Morfolojik sınır hece içine düşer | Ayrı indeksler korunur; zorla biçimbirim bölmesi yok |
| PC28 | Aşırı jeton/fonem uzunluğu | Sınırlı ret veya kabul edilmiş güvenli geri düşme; kontrolsüz döngü yok |
| PC29 | İncelenmiş düzenli vurgu sınıfı | Varsayılan son hece yalnız sınıf içinde; kural kökeni kaydedilir |
| PC30 | Nötr ekli sözcüksel vurgulu kök | İncelenmiş kök belirginliği korunur |
| PC31 | İncelenmiş ön vurgulayıcı ek | Kural kabul edilen öncelikle önceki heceyi seçer |
| PC32 | Fiil olumsuzluk `-mA` ile ad `-mA` | Farklı morfolojiye uyulur; belirsiz durum UNKNOWN |
| PC33 | An-ka-ra uygun Sezer H-L deseni | Sınıf kökenli aday birincil indeks 0 |
| PC34 | A-da-na uygun Sezer tümü-hafif deseni | Aday sondan bir önceki indeks 1 |
| PC35 | İs-tan-bul uygun Sezer ağır sondan bir önceki | Aday sondan bir önceki indeks 1 |
| PC36 | Tek/iki heceli adlar ve belirsiz ağırlık | Negatif indeks yok; incelenmiş istisna veya UNKNOWN |
| PC37 | İncelenmiş sözcüksel istisna Sezer adayını geçersiz kılar | İstisna kökenle kullanılır; toptan ad kuralı değil |
| PC38 | İncelenmemiş otomotiv markası ve çelişen çözümlemeler | Zorla Sezer veya yeni telaffuz onayı yok |
| PC39 | "Aracınız hazır mı?" | Ana–ilgeç bağı; soru anlamı ve boşluk korunur |
| PC40 | "Siz de gelir misiniz?" | Ek-ilgeç ve soru grubu ayrı eşlenir |
| PC41 | "Serviste bekliyor." | Bağlı bulunma eki bağımsız ilgeç olarak yanlış sınıflanmaz |
| PC42 | "Evdeki araç" ile ayrı "ki" bağlacı | Ek ve bağlaç ayrılır; kaynak değişmez |
| PC43 | Soru ilgeci artı kişi eki | Kapsam/grup korunur; keyfi vurgu iddiası yok |
| PC44 | Ana ve ilgeç sert model jeton sınırını aşar | Güvenli yeniden planlama/engel; korumalı grubu bozan bölme yok |
| PC45 | İncelenmiş temellerle aynı öbekte "bir araç" | Yalnız uygun rehber; yazım veya ses değişikliği yok |
| PC46 | Cümle duraklaması boyunca ünsüzle biten + ünlüyle başlayan | Engellenir; duraklama ötesi ulama yok |
| PC47 | Tanımlayıcı sınırı veya bilinmeyen yabancı temel | Engel/UNKNOWN; uydurma telaffuz yok |
| PC48 | Aday ulama sonradan seçilen parça sınırına düşer | Geçerli değilse parçalar arası ipucu kaldırılır/düşürülür |
| PC49 | Güvenilir `speech_act` ile nötr bilgi ve karşılama | Belirlenimci istenen profil; uygulanmış değil |
| PC50 | Evet/hayır ile ne-sorusu fikstürleri | Ayrı kontur kategorileri; evrensel yükselme kuralı yok |
| PC51 | Doğrulanmamış araç adaylı onay | Yalnız yetkili soru korunur; onaylı iddia yok |
| PC52 | Olumsuz veya koşullu önermeli uyarı | Olumsuzluk ve koşul korunur; odak eşlenir |
| PC53 | Desteklenmeyen veya eksik `speech_act` enum | Açık eşlenmiş nötr/bilinmiyor politikası; tahmini iş anlamı yok |
| PC54 | F3'ten fiyat/stok durumu UNKNOWN | Kesin bilgi veya onaya dönüşemez |
| PC55 | Tekrarlanan terimde belirsiz odak aralığı | Tahmini vurgu aralığı yok; güvenli varsayılan |
| PC56 | F3-C çoklu niyet ayrı makbuzlar ve kaynak başvuruları | Ayrı sonuçlar ve koşullar korunur; genişleme yok |
| PC57 | Nominal parça hedefi yakınında `Peugeot 3008` | Tüm korumalı grup tek parçada |
| PC58 | `1.6 TDI`, `P0300`, `ID.4` noktalaması | Kod veya ondalık içinde bölme yok; kimlikler kesin |
| PC59 | `1.250.000 TL` ve `2.500,50 TL` | Ondalık, binlik, birim ve söyleniş eşlemesi korunur |
| PC60 | `14:30` ve `05.06.2027` | Saat/tarih içindeki noktalama yasal sınır değil |
| PC61 | Baştaki sıfırlı telefon, VIN ve plaka | Kesin korumalı dizi; yaklaşık/bölme yok |
| PC62 | Negatif tutar, yüzde ve sıcaklık | İşaret ve birim sağlam; ayrılmış işaret yok |
| PC63 | "Qashqai değil, Juke" içeren yan cümle | Olumsuzluk ilişkisi korunur; yanıltıcı bölme yok |
| PC64 | Örtüşen tipli öbek ve bitişik ek | Yasal grup birleştirilir veya tutarsız başvurular reddedilir |
| PC65 | Yasal cümle sınırı ile daha zayıf boşluk | Politika tercihli yasal bölme belirlenimci seçilir |
| PC66 | Birden çok uygulanabilir bölmede aynı maliyet | Belgeli kararlı eşitlik bozma; tekrar aynı plan |
| PC67 | Gerçek tokenizer sınırı kod noktası sınırından farklı | Gerçek jeton sayısı ve ek karakter sınırı kullanılır |
| PC68 | Tek korumalı grup kodlayıcı sınırını aşar | Açık güvenli yeniden planlama/engel; kırpma yok |
| PC69 | Bütçenin ötesinde çok sayıda aday sınır | Sınırlı ret; sınırsız karesel döngü yok |
| PC70 | Bitişik parçalarda boşluk/noktalama ayırıcıları | Defter tüm kaynak/model karakterlerini bir kez kapsar |
| PC71 | Boş veya yalnız noktalama parçası | Yetkisiz konuşma parçası yok; ayırıcılar hesaplanır |
| PC72 | Uygulanabilir geliştirilmiş yol yok ama taban geçerli | Aynı sert kontrollerden sonra yalnız onaylı geri düşme |
| PC73 | Yan cümle/liste/cümle sınırı fikstürü | Onaylı sınır başına tek benzersiz duraklama niyeti |
| PC74 | Null ile açık sıfır | Gerçek sözleşmeye göre istek yok ile sıfır ayrılır |
| PC75 | Negatif, sonlu olmayan veya aşırı duraklama | Plan yayınından önce ret; ses tahsisi yok |
| PC76 | Toplam duraklama sınırı aşıldı | Belirlenimci incelenmiş indirme veya güvenli ret; gizli aşma yok |
| PC77 | Korumalı öbek/ana–klitik iç sınırı | Grup içinde duraklama niyeti oluşturulmaz |
| PC78 | Terminal dolgu ve doğal kuyruk üst verisi | Eklenmiş duraklama diye etiketlenmez; örnekler F6'nın |
| PC79 | Mevcut noktalama duraklaması ve aynı sınırda açık duraklama | Tek sahip; geliştirilmiş yinelenen etki engellenir |
| PC80 | DECLARED ama VERIFIED olmayan perde kontrolü | Yalnız üst veri; IPA/SSML veya sahte F0 komutu yok |
| PC81 | Kapsamda doğrulanmış gerçek model hız yeteneği | F5'e bir kez atanır; F6'ya aynı hız atanmaz |
| PC82 | Yalnız render'da doğrulanmış hız yeteneği | Modele hız değişikliği yok; F6 sahibi kaydedilir |
| PC83 | İstenen 0,90 veya 0,93; render aralığı 0,94–1,06 | Açık desteklenmiyor veya onaylı indirme; sessiz kırpma yok |
| PC84 | Bilinmeyen sağlayıcı hız anlamı veya ters çarpan | Doğrulanana kadar uygulama yok; tahmini dönüşüm yok |
| PC85 | Yerel gerçek tokenizer yapıtı yok | Zorunlu dağarcık kapısı HOLD; sahte geçiş eşdeğer değil |
| PC86 | Desteklenmeyen karakter veya gizli tokenizer düşürmesi | Açık ret/inceleme; sessiz anlam kaybı yok |
| PC87 | Kesin kaynak ve onaylı `model_text`'li değiştirilemez plan | Normalizasyon sayısı 1, sıralı parçalar, seed 9, revizyonlar |
| PC88 | F5 tüketicisi hazır metni alır | Gerçek çağrı casusu ek normalizasyon olmadığını doğrular |
| PC89 | Yalnız F6 duraklaması değiştikten sonra güncel plan önbellek isabeti | Taze zarf ve duraklama üst verisi; ham yeniden kullanım yalnız model etkisi yoksa |
| PC90 | Değişen model uygulamalı hız veya bağlama duyarlı parçalama | Yeni ham anahtar veya güvenli bypass; bayat isabet yok |
| PC91 | Geliştirilmiş prozodili kişisel metin | Paylaşılan önbellek bypass; telemetride kişisel hash yok |
| PC92 | Parça araması sırasında ve yayından hemen önce iptal | Kabul edilmiş bayat plan yok; kendi kaynakları bırakılır |
| PC93 | Aynı generation yumuşak duraklat ve devam | Kesin plan korunur; yeniden planlama, seed, normalizasyon yok |
| PC94 | Kesin kesme ve geç planlayıcı tamamlanması | Dirilme veya bayat gönderim yok; M02 otoritesi korunur |
| PC95 | Kaynak sınırı, yavaş F6 ve iki oturum | Sınırlı sahiplik; oturumlar arası üst veri veya büyüyen kuyruk yok |
| PC96 | Gerçek F4-A/B hattı + mevcut F5 hazır noktası, sahte yerel sınır | Tek normalizasyon; kesin model metni |
| PC97 | OFF/SHADOW/geliştirilmiş, eski altın fikstürler ve enjekte telemetri hatası | Ek konuşma/etki yok; eski çıktılar korunur |
| PC98 | Enjekte hatadan sonra geri dönüş ve önceki kabul edilmiş test doğrulaması | Önceki güvenli bayraklar/revizyonlar ve değişmemiş davranış |
| PC99 | F5-C/F6-C yok ama gerçek önceki devir doğrulanmış | Yalnız sözleşme düzeyi aşağı akış hazırlığı; açık etiket |
| PC100 | Benchmark fikstüründe yinelenen aile veya eksik altın başvuru | Payda kirlenmesi reddedilir |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F4-C-G00 | Aşama ön kontrolü | CG00–CG11 ve WG00–WG11 gerçekten kabul; F4-B soyu ve açık yetki; PC01–PC05 |
| F4-C-G01 | Tek F4 otoritesi | Mevcut sahipler yeniden kullanılmış; yinelenen planlayıcı/normalizasyon/önbellek yok; gerçek çağrı grafiği; PC06–PC08 |
| F4-C-G02 | Sözleşme ve görüntü | Güvenilir kabul edilmiş yanıt, gerçek M01/M02 başvuruları, sabit revizyonlar ve sınırlar; PC09–PC14 |
| F4-C-G03 | Kaynak eşlemesi | Kesin Unicode/açılım/ayırıcı muhasebesi; belirsiz korumalı eşleme yok; PC15–PC20 |
| F4-C-G04 | Heceleme | İncelenmiş temel, çekirdek/ağırlık, açık belirsizlik, sınırlı davranış; PC21–PC28 |
| F4-C-G05 | Morfolojik vurgu | İncelenmiş kök/ek önceliği; koşulsuz son hece vurgusu yok; PC29–PC32 |
| F4-C-G06 | Sezer ve istisnalar | Kısıtlı uygun sınıf; geçersiz kılma/bilinmeyen işlenmiş; keyfi marka kuralı yok; PC33–PC38 |
| F4-C-G07 | Klitik ve ulama | Ana gruplar, ek/ilgeç ayrımı, sınır ötesi desteklenmeyen ulama yok; PC39–PC48 |
| F4-C-G08 | Konuşma eylemi ve odak | Güvenilir anlam sağlam; kontur rehberi akustik iddia edilmez; PC49–PC56 |
| F4-C-G09 | Korumalı gruplar | Tipli değerler ve olumsuzluk/koşul bütünlüğü; kritik bölme yok; PC57–PC64 |
| F4-C-G10 | Anlamsal parçalama | Gerçek jeton sınırları, belirlenimci seçim ve kapsam; kırpma yok; PC65–PC72 |
| F4-C-G11 | Duraklama politikası | Sınırlı, benzersiz mantıksal sınır; yinelenen doğal/açık duraklama yok; PC73–PC79 |
| F4-C-G12 | Yetenek ve sahiplik | M03 doğrulanmış veya yalnız ipucu; tek hız sahibi ve açık desteklenmeyen aralık; PC80–PC84 |
| F4-C-G13 | Gerçek dağarcık | Gerçek yerel yapıt ve tokenizer davranışı okunur; yalnız sahte HOLD; PC85–PC86 |
| F4-C-G14 | Plan ve önbellek | Tek normalizasyon; kesin model metni ve seed; taze zarf; önbellek kimliği veya bypass; PC87–PC91 |
| F4-C-G15 | Çalışma zamanı ve kaynak güvenliği | M02 bayat çiti, aynı generation devamı, sınırlı kaynaklar ve gizlilik; PC92–PC95 |
| F4-C-G16 | Gerçek katmanlar arası bütünleşme | Kabul edilmiş F4/F5 noktası ve güvenli OFF/SHADOW; dış yan etki yok; PC96–PC97 |
| F4-C-G17 | Test kanıtı | PC01–PC100 zorunlular kanıt ve durumla; isteğe bağlı varyantlar açıkça kapsamlı |
| F4-C-G18 | Regresyon ve geri dönüş | Gerçek taban doğrulaması, geri dönüş ve önceden beyan edilmiş benchmark protokolü; PC98–PC100 |
| F4-C-G19 | Bağımsız inceleme ve devir | F5-C/F6-C uyum sözleşmesi, gerçek hazırlık bayrakları, ters bağımlılık yok |



---

<a id="paket-f5-c"></a>
### F5-C — ODE profil seçimi, son tarih duyarlı toplu iş, ses kimliği ve perde ölçümü

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F5-C-ode-kimlik.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F5-B, F4-C |
| Sonraki | G2, F5-D |
| Ortam | CPU (sahte yerel sağlayıcı); gerçek ODE/ECAPA/perde ölçümleri G4 ve `@pytest.mark.gpu` |
| Bayrak | `f5_pipeline_v2` + M03 profilleri `f5.ode_profiles`, `f5.deadline_batching` (varsayılan kapalı; taban Euler32) + laboratuvar kipi |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 102 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F5-C.01 | Ön kontrol ve soy |
| F5-C.02 | Envanter ve otorite |
| F5-C.03 | Yürütme sözleşmesi |
| F5-C.04 | Sabit profiller |
| F5-C.05 | Maliyet modeli |
| F5-C.06 | Uyarlanır seçici |
| F5-C.07 | Son tarih bütçeleri |
| F5-C.08 | Oluşturma sahibi |
| F5-C.09 | Uzunluk kovaları |
| F5-C.10 | RNG koruması |
| F5-C.11 | Yerel adaptör |
| F5-C.12 | Kontrol sahipliği |
| F5-C.13 | Önbellek uyumu |
| F5-C.14 | Konuşmacı referans politikası |
| F5-C.15 | ECAPA metrikleri |
| F5-C.16 | Perde metrikleri |
| F5-C.17 | Kalibrasyon protokolü |
| F5-C.18 | Kira ve kurtarma |
| F5-C.19 | F6 teslimi |
| F5-C.20 | Gözlem ve kipler |
| F5-C.21 | Benchmark tasarımı |
| F5-C.22 | Belirlenimci doğrulama |
| F5-C.23 | Regresyon ve geri dönüş |
| F5-C.24 | Kabul ve devir |

#### Test tanımları (102)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| OS01 | W2 hazırlığı true ama WG kabulü yok | Düzenlemeden önce HOLD; yerel veya kaynak değişikliği yok |
| OS02 | F4-C kabulken F5-B kapısı yok | Eksik bağımlılıkla HOLD; uygulama yok |
| OS03 | Önceki plan hash'leri onaylı bildirimden farklı | HOLD ve kesin uyuşmazlık raporu |
| OS04 | Onaylı entegre anlık görüntüde ilgisiz kirli dosyalar | Envanter ve koruma; sıfırlama yok |
| OS05 | İki aday toplu iş işçisi bulunur | Belgeli mevcut sahip seçilir veya HOLD |
| OS06 | Geliştirilmiş kapalıyken eski Euler32 çağrısı | Tam olarak mevcut kabul edilmiş sağlayıcı çağrısı |
| OS07 | Gölge üst veri açık | Yerel çağrı, önbellek yazması, yayın veya ek oynatma yok |
| OS08 | Yerel yetenek yalnız beyan edilmiş | Doğrulanmış değil; deneysel profil kapalı kalır |
| OS09 | Plan `normalization_passes=2` | Önbellek veya GPU'dan önce ret |
| OS10 | Kanonik Leyla profilinde plan `seed=42` | Yetkisiz seed reddi; ikame yok |
| OS11 | Onaylı A/B seed 77 | Seed ve deney kapsamı korunur; üretim etkinleşmesi yok |
| OS12 | Model veya dağarcık revizyonu sabit planla uyuşmaz | Bayat veya uyumsuz plan reddedilir |
| OS13 | Eşit metinli ama farklı koşullandırmalı iki değiştirilemez plan | Ayrı yürütme |
| OS14 | Desteklenmeyen IPA kontrol isteği | Yalnız rehber veya tipli zorunlu kontrol reddi |
| OS15 | F4-C hızı F6'ya atadı | F5 hız uygulamaz; güncel durum iletilir |
| OS16 | F4-C hızı 0,90, yerel destek bilinmiyor, WSOLA asgari 0,94 | Sessiz kırpma yok; açık desteklenmiyor veya onaylı indirme |
| OS17 | Yalnız Euler32 onaylı | Yalnız taban seçilir; kalibre olmamış hızlı profil asla |
| OS18 | Euler8 beyan edilmiş ama sağlayıcı 8 adımı reddeder | Profil yeteneği desteklenmiyor |
| OS19 | Euler16 yalnız kısa karşılama için geçerli; uzun kritik kod | Kalibrasyon genellenmez |
| OS20 | Gerçek yerel NFE nominal adımdan farklı | Gerçek NFE ve ızgara kaydedilir; yeniden etiketleme yok |
| OS21 | Eşit tahmini maliyetli iki kalibre uygun profil | Belirlenimci onaylı öncelik |
| OS22 | Tüm profiller son tarih tahminini kaçırır | Yetkisiz düşük kalite yok; M06 üzerinden erteleme/hata |
| OS23 | Model güncellemesinden sonra bayat kalibrasyon revizyonu | Yeni işler için profil etkinleşmesi geçersiz |
| OS24 | Etkinleştirilmemiş Euler48 isteği | Gönderim yok; kapalı raporlanır |
| OS25 | Maliyet tahmini null, taban uygun | Muhafazakâr taban kabulü; sahte ölçüm yok |
| OS26 | Yerel iş sırasında profil tercihi değişir | Sabit etkin yürütme etkilenmez |
| OS27 | İş ile tahmin arasında saat alanı uyuşmazlığı | Karşılaştırma reddi; tipli bilinmiyor |
| OS28 | Maliyet tahmini NaN veya negatif | Tahmin reddi; güvensiz kabul yok |
| OS29 | Son tarih geçmiş | Yeni gönderim yok; süresi dolmuş sonuç |
| OS30 | Aday maliyeti 60 ms, pay 63 ms, güvenlik marjı 5 ms | Oluşturma beklemesi yok ve uygulanabilir değil |
| OS31 | Eklemeyle en erken üye son tarihi kısalır | Sınır yeniden hesaplanır; ekleme reddi veya gönderim |
| OS32 | Mikro bekleme sırasında daha yüksek öncelikli final ASR | M06 politikaya göre beklemeyi durdurur |
| OS33 | Akransız acil ilk parça | Kabul edildiyse tekil gönderim; dolu toplu iş beklenmez |
| OS34 | Bölünmeden sonra kuyruğa yeniden ekleme | Özgün kuyruk/son tarih korunur; yenilenmiş bekleme bütçesi yok |
| OS35 | Varsayılan profilde P2 ilk ve P4 sonraki adaylar | Karışık öncelikli toplu iş yok |
| OS36 | P7 laboratuvar ve P2 canlı aday | Asla birlikte toplu işlenmez |
| OS37 | Eşit uzunluk ama farklı çözücü ızgarası | Uyumsuz; ayrı gönderim |
| OS38 | Aynı uyum alanları ama bağımsız doğrulanmış koşullandırma | Gruplanabilir |
| OS39 | Gerçek uzunluk 40 ve 44 | Dolgulu 88, geçerli 84, dolgu 4; tahmini VRAM yok |
| OS40 | Gerçek uzunluk 4 ve 100, dolgu sınırı 0,25 | Bölme veya tekil; asla kırpma |
| OS41 | Uzun uygun iş daha kısa kova tarafından sürekli atlanır | Adillik/azami bekleme uygulanır |
| OS42 | Bilinmeyen sağlayıcı uzunluk boyutu | Tahmin reddi/etkilenen toplu iş gönderimden önce HOLD |
| OS43 | Azami toplu iş 4 ve beş uyumlu iş | Sınırlı oluşturma en fazla 4; fazlası kalır |
| OS44 | Oturumlar arası küresel bekleyen sınırı doldu | Gizli taşma olmadan ret/erteleme |
| OS45 | F6 rezervasyonu yok | GPU F6'yı beklerken tutulmaz; uygun iş ertelenir |
| OS46 | Aynı iş için eşzamanlı oluşturma geri çağrıları | Tek M06 talebi/gönderimi; yineleme reddi |
| OS47 | Seed 9 gerçek şekli sabit, akran uzunluğu değişir | Aynı sahte üreteçte aynı başlangıç latenti |
| OS48 | Ters toplu iş sırası | Aynı öğe latenti ve doğru çıktı indeksi eşlemesi |
| OS49 | Akran seed'i 42'den 123'e değişir | Seed 9 hedef latenti değişmez |
| OS50 | Gönderimden önce akran iptali | Kalan gerçek latent değişmez; düzen güvenle yeniden hesaplanır |
| OS51 | Gönderimden sonra akran iptali | Akran teslimi bastırılır; ortak kira tutulur; diğer öğe geçerli |
| OS52 | Sağlayıcı eşleme fikstüründe ters maske kutupluluğu | Koruma reddeder; dalga kabul edilmez |
| OS53 | Geçerli sınırda dolgu değeri değişimi | Sayısal sızıntı tespiti veya doğrulanmış maske gerekir |
| OS54 | VAE çıktı uzunluğu dolgu içerir | Yalnız doğrulanmış eşlemeyle kırpma; belirsiz kırpma reddi |
| OS55 | Latent tahsisinde tamsayı taşması | Yerel tahsisten önce ret |
| OS56 | Yinelenen üye başvurusu | Toplu iş reddi; çift teslim yok |
| OS57 | Aynı metin/seed Euler16 ile Euler32 | Farklı etkin önbellek kimliği; çapraz isabet yok |
| OS58 | Aynı adım sayısı ama zaman ızgarası revizyonu değişir | Iska veya bypass; bayat dalga yok |
| OS59 | F4-C model uygulamalı hız değişir | Önbellek kimliği değişir |
| OS60 | Yalnız F6 duraklama üst verisi değişir ve ham değişmezlik kanıtlı | Uygun ham yeniden kullanım; taze sınır üst verisi |
| OS61 | Tekile eşdeğer kalibre edilmemiş karışık düzen | Düzene özgü anahtar veya bypass |
| OS62 | Özel fiyat/plaka metni önceki girdiyle eşleşir | Paylaşılan önbellek bypass; özel anahtar ifşası yok |
| OS63 | Eski generation zarflı önbellek isabeti | Yalnız ham yük ödünç; taze güncel zarf |
| OS64 | Önbellek kabulünden önce profil kalibrasyonu iptal | Etkilenen isabet engellenir; önceki plan değişmez |
| OS65 | F4-C kontrol üst verisi yok | Açık yalnız-ipucu/uyumlu taban veya HOLD |
| OS66 | Desteklenmeyen perde isteği | Perde kaydırma veya jeton enjeksiyonu yok; durum kaydedilir |
| OS67 | Hakları temizlenmemiş referans dosyası | Değerlendirme yok; korunan içerik okunmadan HOLD |
| OS68 | Testle aynı modelden referans | Öz-tutarlılık etiketi; insan kimliği değil |
| OS69 | ECAPA yerel yapıtı yok | İndirme yok; laboratuvar HOLD; taban sentez etkilenmez |
| OS70 | Geçerli vektörler [1,0] ve [1,0] | Yalnız fikstür kosinüs 1; konuşmacı doğrulaması yok |
| OS71 | Geçerli vektörler [1,0] ve [0,1] | Fikstür kosinüs 0; uydurma eşik yok |
| OS72 | Sıfır norm veya sonlu olmayan gömme | Nedenle null skor; metrik reddi |
| OS73 | Yanlış gömme boyutu | Karşılaştırma reddi; kırpma/dolgu hilesi yok |
| OS74 | Çoklu referans skorları 0,8/0,9/0,7 | Önceden beyan edilen ortalama 0,8 ve kapsam; en yüksek seçilmez |
| OS75 | Tamamen sessiz harfli klip fikstürü | Uygun çerçeve varsa F0 null, ses oranı 0 |
| OS76 | Uygun çerçeve yok | Kapsam ve F0 null; 0 Hz değil |
| OS77 | p10/p90'da geçerli sesli F0 100/200 Hz fikstürü | 12 yarım ton aralık; açık birimler ve uç noktalar |
| OS78 | Sesli çerçevede NaN/negatif F0 | Geçersiz işaret; kapsam raporu; uydurma ikame yok |
| OS79 | Farklı prozodili eşleşen metin | Yalnız hizalı geçerli bölgeler karşılaştırılır |
| OS80 | Kalibrasyon ve test aynı anlamsal şablon grubunu paylaşır | Sızıntı tespit edilir; protokol reddi |
| OS81 | Onaylı aynı/farklı konuşmacı etiketi yok | FAR/FRR iddiası yok; skor dağılımı raporlanır |
| OS82 | Geçerli dalga için yalnız düşük kosinüs | Otomatik canlı yeniden deneme, seed veya konuşmacı değişimi yok |
| OS83 | Kalibrasyondan sonra model güncellemesi | Yeni revizyon için kalibrasyon geçersiz; profil kapalı kalır |
| OS84 | Sentetik gidiş-dönüş hatası iyileşir | Yalnız birleşik metrik raporlanır; insan MOS iddiası yok |
| OS85 | Generation commit'inden sonra yerel geri çağrı | Yayın yok; gerçek kira bırakılır |
| OS86 | Sağlayıcı cihaz bitmeden ana makineye döner | Kira doğrulanmış bitişe kadar tutulur |
| OS87 | Yinelenen toplu iş tamamlanma geri çağrısı | Eşleşen kira için tam bir bırakma |
| OS88 | CPU somutlaştırmasından sonra F6 kuyruğu dolu | CPU sahipliği izlenir; yeniden çıkarım yok |
| OS89 | Yeniden denenebilir koruma hatası, terminal doğrulanmış, güncel kapsam | En fazla bir deneme |
| OS90 | İkinci deneme başarısız | Terminal hata; üçüncü deneme yok |
| OS91 | Terminali bilinmeyen OOM | Karantina; hemen yeniden deneme veya zorla sıfırlama yok |
| OS92 | Geçerli süre 2 s ve duvar 0,4 s olan toplu iş | Tanımlı sınır için RTF 0,2 |
| OS93 | Gecikme örneğinde olmayan süresi dolmuş veya iptal edilmiş vakalar | Denenen/süresi dolan sayıları raporlanır; sessiz dışlama yok |
| OS94 | Yoklayıcı ayırıcı rezerve ve cihaz kullanılan bildirir | Ayrı kaynaklar; çift sayım yok |
| OS95 | Sahte yerelle gerçek F5-B/C/M02/M06 üzerinden F4-C planı | Kesin metin, profil/seed ve tek teslim |
| OS96 | F6-B noktası üzerinden F1-B duraklatma sonra aynı generation devamı | Yeniden seed veya yinelenen parça yok |
| OS97 | Eşzamanlı F2-C P5 ve P1 artı ilk TTS P2 | Gerçek M06 önceliği/kabulü ve adillik |
| OS98 | Bir sentetik hata ama kalıcı gerçek hata kanıtı yok | F5-D araştırma uygunluğu yok |
| OS99 | Yerel iş sürerken geliştirilmiş profilin geri alınması | Etkilenen çıktı çitlenir; sonuçlandır/karantina |
| OS100 | Özel metin, gömme ve hash içeren telemetri fikstürü | Yalnız güvenli izin listeli alanlar |
| OS101 | Tüm zorunlu yapısal vakalar geçti ama gerçek benchmark yok | Yapısal profil hazır; performans NOT_RUN |
| OS102 | Regresyon paketinde açıklanamayan taban hatası | Kapı FAIL/HOLD; toptan PASS yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F5-C-G00 | Ön kontrol | Gerçek çekirdek/W2 ve F5-B/F4-C kabulü, onaylı soy ve sahip izni; OS01–OS08 |
| F5-C-G01 | Tek sahip | Tek yükleyici, oluşturma sahibi, önbellek ve zamanlayıcı; envanter eşlenmiş |
| F5-C-G02 | Plan | Değiştirilemez kesin hazır plan, revizyon/seed ve özel sözleşmeler doğrulanmış; OS09–OS16 |
| F5-C-G03 | Profiller | Sabit taban Euler32 ve ayrık profil yeteneği/etkinleşmesi; desteklenmeyen profiller kapalı; OS17–OS20 |
| F5-C-G04 | Maliyet | Tipli, muhafazakâr, bayatlığa duyarlı maliyet tahminleri; sahte ölçüm yok; OS27–OS34 |
| F5-C-G05 | Seçim | Belirlenimci seçim, kalibre kalite tabanı, sessiz düşürme yok; OS17–OS26 |
| F5-C-G06 | Son tarih | Son tarih duyarlı sınırlı bekleme, P1/P2 önceliği, çift mikro bekleme yok; OS27–OS34 |
| F5-C-G07 | Toplu iş | Uyumlu oluşturma, uzunluk kovaları, adil küresel/oturum başı sınırlar; OS35–OS46 |
| F5-C-G08 | RNG ve düzen | Öğe başı gerçek uzunluk RNG, maske ve kod çözücü sözleşmesi; doğrulanmamış toplu yerel kapalı; OS47–OS56 |
| F5-C-G09 | Yerel adaptör | Mevcut sağlayıcı eşlemesi, gerçek ızgara/NFE anlamı, ham çıktı doğrulaması; OS47–OS56 |
| F5-C-G10 | Kontrol sahipliği | F4-C istenen/desteklenen/uygulanan sahipliği; çift hız/duraklama/normalizasyon yok; OS57–OS66 |
| F5-C-G11 | Önbellek | F5-B kesin önbellek kimliği, gizlilik ve ödünç alan yalıtımı; OS57–OS66 |
| F5-C-G12 | Konuşmacı kimliği | Referans hakları, ECAPA adaptör/metrik yapısal doğruluğu; gerçek değerlendirici yoksa isteğe bağlı HOLD; OS67–OS74 |
| F5-C-G13 | Perde ve kalibrasyon | Perde sesli/null anlamı ve kalibrasyon protokolü; gerçek akustik kanıt onaylanana kadar NOT_RUN; OS75–OS84 |
| F5-C-G14 | Tamamlanma | M06 fiziksel tamamlanma ve M02 iptali; sınırlı aynı seed yeniden deneme; OS85–OS94 |
| F5-C-G15 | F6 ve gizlilik | Ham F6 devri, geri basınç, telemetri gizliliği ve uyum; OS95–OS102 |
| F5-C-G16 | Entegrasyon | Gerçek entegre sahipler çalıştırılmış; sahte tam katman yok; laboratuvar/canlı kipler güvenli; OS95–OS102 |
| F5-C-G17 | Test kanıtı | OS01–OS102 zorunlu belirlenimci vakalar kayıtlı; açıklanamayan güvenlik hatası yok |
| F5-C-G18 | Regresyon | Önceki regresyonlar ve geri dönüş doğrulanmış; gelecek benchmark protokolü dondurulmuş |
| F5-C-G19 | Devir | Bağımsız kanıt incelemesi, kesin hazırlık ve aşağı akış devri; desteklenmeyen etkinleştirme yok |



---

<a id="paket-f6-c"></a>
### F6-C — Parça birleştirme, WSOLA, anlamsal duraklama, çıkış DSP'si ve kodek laboratuvarı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W4/F6-C-birlestirme-dsp.md)

| Alan | Değer |
| --- | --- |
| Dalga | W4 |
| Öncelik | P1 |
| Kapsam | Zorunlu |
| Önkoşullar | W2_GATE, F6-B, F4-C, F5-B |
| Sonraki | G2 |
| Ortam | CPU (sentetik sinyaller); yerel kodek ikilileri yalnız yerelde ve lisanslıysa |
| Bayrak | `f6_pipeline_v2` + M03 profili `f6.enhanced_render` (`OFF / SHADOW / GUARDED`; varsayılan OFF) + `f6.codec_lab` (yalnız laboratuvar) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 108 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F6-C.01 | Ön kontrol ve soy |
| F6-C.02 | Envanter ve sahiplik |
| F6-C.03 | Sözleşmeler ve kabul |
| F6-C.04 | Sabit profiller |
| F6-C.05 | Hız sahipliği |
| F6-C.06 | WSOLA adaptörü |
| F6-C.07 | Sınır birleştirme |
| F6-C.08 | Uyarlanır çapraz geçiş |
| F6-C.09 | Doğal sessizlik |
| F6-C.10 | Anlamsal duraklama |
| F6-C.11 | De-esser |
| F6-C.12 | EQ |
| F6-C.13 | Loudness ve limiter |
| F6-C.14 | Yeniden örnekleme ve PCM çerçeveleme |
| F6-C.15 | Rezervasyon ve yaşam döngüsü |
| F6-C.16 | Referans korunumu |
| F6-C.17 | Kodek yeteneği |
| F6-C.18 | G.711/G.722/Opus laboratuvarı |
| F6-C.19 | Hizalama ve bozulma |
| F6-C.20 | Telemetri ve kipler |
| F6-C.21 | Entegrasyon ve F6-D devri |
| F6-C.22 | Belirlenimci doğrulama |
| F6-C.23 | Regresyon, geri dönüş, benchmark |
| F6-C.24 | Kabul ve durma |

#### Test tanımları (108)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| DC01 | Çekirdek kapı yok | Düzenlemeden önce HOLD; uydurma soy yok |
| DC02 | Yalnız W2 uygunluk bayrağı, kabul edilmiş WG kanıtı yok | HOLD; uygunluk kabul değildir |
| DC03 | Bir doğrudan bağımlılık kabul edilmemiş | HOLD; kaynak değişikliği yok |
| DC04 | Tüm doğrudan kanıt var ama F5-C yok | Yalnız sahip yetkisiyle ilerle; eklenen kenar yok |
| DC05 | Mevcut DSP rota envanterinde iki fade çağrısı | Gerçek sahiplik kaydedilir; geliştirilmiş yineleme engellenir |
| DC06 | Mevcut WSOLA deneysel yolu bağlı değil | Deneysel sınıflanır; canlı iddiası yok |
| DC07 | Eski profil KAPALI ve önceki altın fikstürler | Aynı onaylı çıktı/çerçeveleme/kontrol davranışı |
| DC08 | Çözülmemiş özellik kimlikleri veya kaynak revizyonu uyuşmazlığı | Geçişten önce engel kaydedilir |
| DC09 | Geçerli 48k mono f32le parça, kesin baytlar ve güncel kapsam | Yalnız rezervasyonla değiştirilemez görünüm kabul |
| DC10 | Yanlış hız/kanal/kodlama veya geçersiz şekil | Ret; örtük biçim onarımı yok |
| DC11 | NaN veya Inf yük | Ret; geçersiz örnekleri gizleyen doyum yok |
| DC12 | F5 yapısal FAIL ile akustik UNKNOWN | FAIL engellenir; bilinmeyen akustik bilinmiyor kalır |
| DC13 | Bayat generation veya uyuşmayan plan/parça | DSP'den önce ret; yeni kuyruk girdisi yok |
| DC14 | Yinelenen parça kimliği değişmiş yük | Çakışma; üzerine yazma veya yinelenen teslim yok |
| DC15 | Duraklatılmış generation sırasında profil değişir | Sabit etkin ayarlar korunur; plan ortasında değişiklik yok |
| DC16 | Desteklenmeyen profil bayrağı/yeteneği | Geliştirilmiş etkinleşme yok; politikaya göre taban veya HOLD |
| DC17 | Katsayı/hız/sınır tamsayı veya sonlu olmayan doğrulama | Tahsisten önce bozuk ayarlar reddedilir |
| DC18 | Gölge dala aynı canlı girdi verilir | Ek oynatma veya gerçek etki yok; sınırlı üst veri |
| DC19 | F5 0,94 uyguladı, F6'dan aynı faktör istendi | F6 bypass; gerçek model ayarı kaydedilir |
| DC20 | F6 sahibi 0,98 ve doğrulanmış F5 nötr | Bir kez uygula; gerçek render ayarı kaydedilir |
| DC21 | Bilinmeyen F5 uygulanan kontrol durumu | Geliştirilmiş hız yok; zorunlu kontrol HOLD |
| DC22 | Aday WSOLA aralığı dışında istenen 0,90 veya 0,93 | Sessiz kırpma yok; onaylı no-op veya HOLD |
| DC23 | İstenen faktör 1,0 | Gizli gecikmesiz kesin no-op yolu |
| DC24 | Duraklat/devam sonrası yinelenen hız geri çağrısı | İkinci uygulama veya yeniden render yok |
| DC25 | 0,94'te gerçek uzunluk sinüs fikstürü | Onaylı algoritmaya göre beklenen sınırlı çıktı sayısı; uydurma yok |
| DC26 | 1,06'da gerçek uzunluk sinüs fikstürü | Sayı ve faz hesaplanır; güvensiz kırpma yok |
| DC27 | Asgari WSOLA penceresinden kısa | Açık bypass veya güvenli ret; geçersiz örtüşme yok |
| DC28 | Sıfır enerjili korelasyon araması | Sonlu geri düşme; belirlenimci sonuç |
| DC29 | Tekrarlanan eşit korelasyon adayları | Belirlenimci eşitlik çözümü |
| DC30 | Segment sınırı yakınında geçiş/dürtü girdisi | Beklenmeyen silme yok; sınırlı güvenli yol veya geri düşme |
| DC31 | Çok blokta kesirli atlama | Sınırsız birikimli yuvarlama kayması yok; kesin sayılar kaydedilir |
| DC32 | En kötü onaylı arama/pencere ve girdi boyutu | Tahsisten önce işlem, bayt ve ileri bakış sınırlanır |
| DC33 | Tutulan WSOLA kuyruğuyla EOS ve iptal | EOS bir kez; iptal yalnız eski durumu atar; sonraki generation'a sızma yok |
| DC34 | Eşleşen kapsam ve yasal sınırlı komşu parçalar | Uygun sınırlı kuyruk/baş eşleşmesi |
| DC35 | Eksik veya sırasız komşu | Sınırsız yeniden sıralama veya sınır ötesi birleştirme yok |
| DC36 | Korumalı grup veya güçlü duraklama | Örtüşme yasak |
| DC37 | Kuyruk son tarihinde sonraki parça yok | Kuyruk bir kez bırakılır; sonraki parça geriye dönük örtüşemez |
| DC38 | Komşusuz terminal parça | Kuyruk bir kez boşaltılır; hayali sonraki parça yok |
| DC39 | Sıfır örtüşme | Kesin birleştirme veya açık atanmış kenar fade'i |
| DC40 | Yalnız 120 uygun örnekli 480 örnek aday | Örtüşme ≤ 120 ve beyan edilen sayı |
| DC41 | Aynı sabit girdilerde tamamlayıcı yükseltilmiş kosinüs | Sayısal toleransın ötesinde ilişkili genlik artışı yok |
| DC42 | L=1 özel durum | Belirlenimci sonlu kural; kesin sayılar |
| DC43 | İlgisiz generation/dönemle çapraz geçiş | Çift reddedilir; asla karıştırılmaz |
| DC44 | Yinelenen sınır geri çağrısı | Tekrar örtüşme veya örnek silme yok |
| DC45 | Bilinen sessizlik aralıklı kuyruk ve baş | Yalnız gerçek nitelikli aralıklar doğru hızda kredilenir |
| DC46 | Sessiz sesli konuşma veya nefes fikstürü | Muhafazakâr kredi yok veya UNKNOWN; konuşma kırpılmaz |
| DC47 | Eksik baş veya bilinmeyen kenar gözlemi | Uydurma sıfır ölçüm yok; yalnız incelenmiş geri düşme |
| DC48 | İki duraklama arasında tamamen sessiz parça | Krediler sınırlar arasında ayrık |
| DC49 | Hız/örtüşme kenar uzunluklarını değiştirdi | Kredi dönüşüm sonrası alanda ölçülür; ham sayı yeniden kullanılmaz |
| DC50 | 48k'da 160 ms hedef, kuyruk 40 ms / baş 20 ms | 4800 örnek eklenir; toplam kredilenen + eklenen 7680 |
| DC51 | Doğal sessizlik hedefi aşar | Sıfır eklenir; doğal sessizlik asla kısaltılmaz |
| DC52 | Null ile açık sıfır ile eski ek duraklama | Ayrı anlamlar; gizli ekleme veya çıkarma yok |
| DC53 | Belirsiz eski `post_pause_ms` | Yeniden yorumlanmaz; gerçek taban veya HOLD |
| DC54 | Toplam duraklama sınırı aşıldı | Yayından önce ret/onaylı geri düşme; sessiz aşma yok |
| DC55 | Yalnız sondan kanıtlı terminal duraklama | Uydurma sağ baş yok; tek ekleme kararı |
| DC56 | Tekrarlanan duraklama isteği veya kabul yeniden denemesi | Tek sınır tüketimi; yinelenen süre yok |
| DC57 | Konfor gürültüsü etkin onaylı duraklama | Aynı kasıtlı duraklama uzunluğu; gürültü durumu açık |
| DC58 | Hedef Nyquist üzerinde de-esser bandı | Geçersiz profil veya doğrulanmış alternatif hız; geçersiz filtre yok |
| DC59 | Islıklı ve korumalı konuşma fikstürleri | Sınırlı kazanç azaltma; susturma veya keyfi konuşma silme yok |
| DC60 | Sessizlik/bilinmeyen enerji | Kontrolsüz azaltma veya kazanç pompalama yok |
| DC61 | Kararsız filtre katsayıları | Etkinleşmeden önce ret |
| DC62 | 48k ve 8k farklı hız fikstürlerinde EQ | Doğru katsayılar ve geçerli bantlar; yanlış hız yeniden kullanımı yok |
| DC63 | Eski EQ artı geliştirilmiş EQ bayrağı | Eşdeğer aşamanın tam bir etkin sahibi |
| DC64 | RMS/tepe dBFS ile erişilemez LUFS | Ayrı ölçüler raporlanır; LUFS null |
| DC65 | Sessizlik sonra etkin sinyal | Sınırlı yumuşatılmış kazanç; sessizlik yükseltme yok |
| DC66 | Geçişli yüksek genlik fikstürü | Limiter sonlu ve onaylı örnek tavanı/toleransı içinde |
| DC67 | Yeniden örnekleme sonrası ile öncesi limiter | Tek son hız aşaması; varsayılan çift limiter yok |
| DC68 | PCM pozitif/negatif tam ölçek | Sarmasız doyum; kabul edilmiş eşleme korunur |
| DC69 | Sonlu olmayan üretilmiş DSP ara değeri | Çerçevelemeden önce güvenli iptal; sahte geçerli çıktı yok |
| DC70 | Karşıt kazanç/filtre geçmişli iki oturum | Bağımsız durum; oturumlar arası sızıntı yok |
| DC71 | 48k→16k düzensiz bölünmüş kaynak parçaları | Kabul edilmiş birikimli hız eşlemesi; parça başı yuvarlama yok |
| DC72 | 48k→8k düzensiz parça bölmeleri | Kesin sağlayıcı faz/kuyruk muhasebesi |
| DC73 | Dürtü/Nyquist üstü fikstür | Sınırlı gecikme ve kenar yumuşatma yolu; henüz ölçülmüş performans iddiası yok |
| DC74 | İki kez EOS boşaltma | Yalnız bir kabul edilmiş kuyruk/terminal çerçeve |
| DC75 | Yeniden örnekleyici kalanıyla iptal | Eski durum defterle atılır; yeni generation'a asla boşaltılmaz |
| DC76 | 20 ms web ve AudioSocket çerçeveleme | Sırasıyla 320/160 geçerli örnek ve 640/320 yük baytı |
| DC77 | AudioSocket başlığı ve yük bayt sırası | Tam 8k çerçeve için `10 01 40` başlık; PCM16 LE yük |
| DC78 | Eksik terminal çerçeve | Açık geçerli sayı; dolgu bir kez; anlamsal süreden hariç |
| DC79 | En kötü germe artı duraklama ve çalışma alanı sınırı aşar | Tahsisten önce ret; kısmi sessiz sonek kaybı yok |
| DC80 | DSP sonucundan sonra kuyruk dolu | Sınırlı geri basınç ve sahiplik; yeni gizli kuyruk yok |
| DC81 | Kuyruk/yeniden örnekleyici durumuyla yumuşak duraklatma | Durum ve kesin gönderilmemiş imleç korunur; yeni DSP geçişi yok |
| DC82 | Kesin kesme seçili gönderilmemiş çerçeveyle yarışır | Çit yeni talebi engeller ve eski sahipli durumu siler |
| DC83 | Gönderim talebinden sonra iptal | Uçuşta izlenir; geri çağrılan bayt veya duyulan sessizlik vaadi yok |
| DC84 | Kapanış/yeni generation sonrası eski DSP tamamlanması | Yalnız kendi kirasını temizler; yeni kapsamı yayımlayamaz/değiştiremez |
| DC85 | Tüm dönüşümler/PCM sonrası referans çerçevesi | Talep edilmiş yükle bayt bayt aynı; doğru geçerli sayı ve ofset |
| DC86 | Gönderilmemiş silinmiş veya spekülatif PCM | Canlı oynatma referansı yayımlanmaz |
| DC87 | Bilinmeyen teslim veya eksik saat eşlemesi | Açık bilinmiyor/boşluk; uydurma uç gözlemi yok |
| DC88 | Referans bütçesi dolu ve iptal sonrası eski gönderilmiş kuyruk | Boşlukla sınırlı düşürme/tahliye; izinli korunur |
| DC89 | Yerel kodek ikilisi yok veya onaylanmamış lisans | Yerel yetenek HOLD; kurulum veya sahte ikame yok |
| DC90 | Kodek adaptörü desteklenmeyen hız/çerçeve isteği | Ret ve kesin sağlayıcı sınırlaması raporu |
| DC91 | Laboratuvar rotası yanlışlıkla canlı aktarım yazıcısını hedefler | Engellenir; ağ/yan etki yok |
| DC92 | Sahte/yerel sınır ayrımlı G.711 A-law uygunluk vektörleri | Doğru fikstür şeması; gerçek uygunluk sonra |
| DC93 | G.711 μ-law uygunluk vektörleri ve işaret/sıfır eşlemesi | Ayrı kip; yanlış etiketli doğrusal PCM yok |
| DC94 | G.711 8k 20 ms nominal paket | 160 örnek, 64 kb/s'de 160 kodlanmış oktet (gerçek çıktı sonra gerekir) |
| DC95 | G.722 16k PCM ve 8k RTP saati | 20 ms'de 320 PCM örneği, 160 RTP tik |
| DC96 | Opus 20 ms 48k saati ve değişken paket baytı | 960 tik; gerçek bayt ölçülene kadar null olabilir |
| DC97 | Kodek çerçeve hızı uyuşmazlığı veya bozuk paket | Ret; kırpma veya sahte çözülmüş ses yok |
| DC98 | Deneme EOS dolgusu/kod çözücü sıfırlama ve başka deneme | Kesin geçerli kapsam; denemeler arası durum taşınmaz |
| DC99 | Kodek gecikmesi ve uyuşmayan bant genişliği | Açık hizalama ve eşleşen bant karşılaştırıcısı; seçici sonuç yok |
| DC100 | Seed'li kayıp/patlama/yeniden sıralama denemesi | Belirlenimci hata dizisi; sınırlı; canlı aktarım yok |
| DC101 | Desteklenmeyen PLC/FEC/DTX kipi | Yetenek UNKNOWN/UNSUPPORTED; uydurma kurtarma yok |
| DC102 | Eksik metrik bağımlılığı veya yetersiz sesli süre | Null/yetersiz metrik; sıfır skor değil |
| DC103 | Telemetri ham ses/metin/kişisel veri/hash dener | Güvenli izin listesi hassas yükü reddeder |
| DC104 | Yol/istisnalı kodek laboratuvarı veya render hatası | Maskeli kategori, sınırlı olay; gerçek defter değişmez |
| DC105 | OFF/SHADOW/korumalı kip geçişleri ve revizyon sabitlemeleri | Onaysız etki yok; taban korunur; etkinleştirme kanıta bağlı |
| DC106 | Hız, duraklama, iptalle gerçek F4/F5/F6-B/M02 bütünleşmesi | Güncel kesin çıktı ve makbuz kapsamı; çift uygulama yok |
| DC107 | F5-C var/yok; F0-B isteğe bağlı referans tüketicisi; F6-D yapılmamış | Gerçek uyumlu nokta; ters bağımlılık yok |
| DC108 | Doygunlukta önceki regresyon paketi ve geri dönüş | Özellik/API/DTMF regresyonu yok; kapsamlı kaynaklar bırakılır |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F6-C-G00 | Ön kontrol | Çekirdek/W2/doğrudan bağımlılıklar incelenmiş soyda kabul; DC01–DC04; sahip yetkisi |
| F6-C-G01 | Sahiplik ve uyum | Tek gerçek render, yazıcı ve kuyruk; taban envanteri ve eski altın fikstürler; DC05–DC08 |
| F6-C-G02 | Sözleşmeler | Değiştirilemez ham plan/parça/güncel kapsam; katı biçim ve kabul; DC09–DC14 |
| F6-C-G03 | Profiller | Sabit revizyon, sonlu sınırlar, onaysız etkinleşme yok; DC15–DC18 |
| F6-C-G04 | Hız sahipliği | Tek etkin hız kontrolü; açık desteklenmiyor; seed değişmez; DC19–DC24 |
| F6-C-G05 | WSOLA | Sınırlı belirlenimci algoritma ve kesin muhasebe/no-op/iptal fikstürleri; DC25–DC33; akustik kabul ertelenmiş |
| F6-C-G06 | Sınır birleştirme | Aynı kapsamlı uygun komşu parçalar, sınırlı kuyruk ve terminal işleme; DC34–DC38 |
| F6-C-G07 | Çapraz geçiş | Güvenli örtüşme, kesin defter; korumalı/güçlü sınır karıştırması yok; yinelenen fade yok; DC39–DC44 |
| F6-C-G08 | Doğal sessizlik | Nitelikli ayrık krediler; bilinmeyen sıfır değil; konuşma silme yok; DC45–DC49 |
| F6-C-G09 | Anlamsal duraklama | Benzersiz niyet, toplam/ek eşlemesi, kesin ekleme ve sınırlar; DC50–DC57 |
| F6-C-G10 | De-esser/EQ | Hıza duyarlı kararlı sınırlı işleme; yinelenen DSP yok; DC58–DC63 |
| F6-C-G11 | Loudness/limiter | Sınırlı kazanç, sonlu çıktı, gerçek örnek tepe/niceleme, yalıtılmış durum; DC64–DC70 |
| F6-C-G12 | Yeniden örnekleme/çerçeveleme | Sürekli hız fazı, EOS geçerli/dolgu, tel biçimi değişmez; DC71–DC78 |
| F6-C-G13 | Kaynaklar/iptal | M02/F6-B rezervasyonu, kesin devam ve sert çit; bayat yayın/erken bırakma yok; DC79–DC84 |
| F6-C-G14 | Oynatma referansı | Gerçek son PCM talep musluğu; sınırlı gizlilik/boşluk ve kapsam; DC85–DC88 |
| F6-C-G15 | Kodek laboratuvarı | Yalıtılmış yetenek ve protokol/biçim/metrik fikstürleri DC89–DC102; yerel profil HOLD kalır |
| F6-C-G16 | Kipler/entegrasyon | M04 güvenli telemetri, gerçek katmanlar arası arayüzler ve isteğe bağlı uyum; DC103–DC107 |
| F6-C-G17 | Test kanıtı | DC01–DC108 ve gerekli devralınan testlerin gerçek sonuçları; belirlenimci yalıtım |
| F6-C-G18 | Regresyon/geri dönüş | DC108 ve M00/M08 eşlemesi; önceki API/özellik/DTMF regresyonu; yeni canlı ayar yok |
| F6-C-G19 | Bağımsız inceleme/devir | Gerçek kapsam, kanıt ve profil hazırlığı incelenir; F6-D noktası; dur |



---

<a id="paket-f6-d"></a>
### F6-D — İsteğe bağlı Asterisk chan_websocket aktarımı ve PBX entegrasyon sertleştirmesi

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W5/F6-D-chan-websocket.md)

| Alan | Değer |
| --- | --- |
| Dalga | W5 |
| Öncelik | P2 (isteğe bağlı) |
| Kapsam | İsteğe bağlı |
| Önkoşullar | W2_GATE, F6-B |
| Sonraki | — |
| Ortam | CPU, sahte WebSocket eşi, sahte AMI/ARI; gerçek Asterisk `@pytest.mark.pbx` ve G5 |
| Bayrak | `f6_pipeline_v2` + M03 profili `f6.transport` (`audiosocket` varsayılan / `websocket` isteğe bağlı; `OFF / SHADOW`) |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 106 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F6-D.01 | Giriş ve soy |
| F6-D.02 | Envanter ve sahiplik |
| F6-D.03 | Sözleşme eşlemesi |
| F6-D.04 | Yetenek keşfi |
| F6-D.05 | Aktarım seçimi |
| F6-D.06 | Bağlama ve el sıkışma |
| F6-D.07 | Medya biçimi ve AudioSocket |
| F6-D.08 | WebSocket lehçe adaptörü |
| F6-D.09 | Uzak akış defteri |
| F6-D.10 | Tempo ve gönderim |
| F6-D.11 | Yumuşak duraklat/devam |
| F6-D.12 | Kapsamlı boşaltma |
| F6-D.13 | Yaşam döngüsü ve kapanış |
| F6-D.14 | Geri düşme ve değiştirme |
| F6-D.15 | AMI/ARI |
| F6-D.16 | DTMF ve aktarım |
| F6-D.17 | Güvenlik ve yapılandırma |
| F6-D.18 | RTP/RTCP izdüşümü |
| F6-D.19 | Oynatma referansı |
| F6-D.20 | Gözlem ve kaynak sınırları |
| F6-D.21 | Entegrasyon ve benchmark |
| F6-D.22 | Belirlenimci doğrulama |
| F6-D.23 | Regresyon ve geri dönüş |
| F6-D.24 | Bağımsız kabul |

#### Test tanımları (106)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| TD01 | WG geçişi yok | Kaynak değişikliğinden önce HOLD; sahte kabul yok |
| TD02 | Yalnız M08 `vertical_slice_ready` | W2 kabul değil; HOLD |
| TD03 | F6-B kabulü yok veya hash uyuşmazlığı | Gerçek eksik kanıtla HOLD |
| TD04 | Yetkili W2 sonrası değişiklik defteri | Aynı HEAD gerekmeden soy doğrulanır |
| TD05 | Açıklanamayan kirli değişiklikler | HOLD; çalışma ağacı korunur |
| TD06 | F6-C yok ile var | F6-B doğrudan bağımlılığı yeterli; uyumlu isteğe bağlı devir |
| TD07 | Mevcut AMI/ARI ve medya yazıcısı envanteri | Her birinin tek sahibi; ikinci gönderici veya originate yolu yok |
| TD08 | Casus sağlayıcılarla OFF ve SHADOW | Yeni bağlantı veya dış etki yok; taban değişmez |
| TD09 | 20.15.0/20.16.0 fikstür sürümleri | Belgelenmiş taban ayrılır; gerçek hazırlık değil |
| TD10 | 21.11/22.6/23.0 örnekleri | Yalnız dala özgü taban |
| TD11 | 20.18/22.8/23.2 ile daha eski sürüm | Eski dalda JSON yeteneği varsayılmaz |
| TD12 | Sürüm eşleşir ama modül yok | UNSUPPORTED/UNKNOWN; websocket etkinleşmez |
| TD13 | Özel veya ayrıştırılamaz sürüm | UNKNOWN; sözlüksel tahmin yok |
| TD14 | Modül var ama API'de websocket/none yok | Profil reddi; onaylı yan etki öncesi taban mümkün |
| TD15 | Yalnız metin kontrol profili | Yalnız JSON alanları veya komut varsayımı yok |
| TD16 | Kurulu JSON profili ama sahte doğrulama | Kanıt kapsamı mock; yerel NOT_RUN kalır |
| TD17 | Beyan edilmiş PCM biçimi ama doğrulanmamış bayt sırası | Katı biçim HOLD |
| TD18 | İsteğe bağlı profil yan etki öncesi erişilemez | Yetkili AudioSocket seçimi WebSocket'ten ayrı |
| TD19 | Doğrulanmış MEDIA_START'tan önce medya gelir | Kabul yok; sınırlı ret |
| TD20 | Doğru bağlantı kimliğiyle yanlış eş | Ret; oturum bağlama yok |
| TD21 | Beklenen eş yanlış kanal | Ret; arayan numarası eşleştirmesi yok |
| TD22 | Bağlantı kimliği tekrarı | Tek kullanımlık bağlama ikinci bağlantıyı reddeder |
| TD23 | Aynı yinelenen MEDIA_START | Yalnız aynı doğrulanmış bağlamada idempotent |
| TD24 | Çelişen yinelenen MEDIA_START | Etkilenen bağlantı başarısız; üzerine yazma yok |
| TD25 | Yeniden bağlanmadan sonra eski akış dönemi geri çağrısı | Atılır; yeni oturum çözümü yok |
| TD26 | Eski metinde isteğe bağlı kanal kimliği yok | Güvenilir alternatif bağlama gerekir veya HOLD |
| TD27 | Kötü niyetli `channel_variables` | Yetki, komut, günlük veya rota değişikliği yok |
| TD28 | Yön/otomatik yanıt uyuşmazlığı | Yan etkiden önce ret veya HOLD |
| TD29 | AudioSocket tür 0x10 320 B fikstürü | Kesin 323 B başlık ve PCM baytları |
| TD30 | Bölünmüş TCP başlık ve yük | Sınırlı birleştirici kesin yeniden kurar |
| TD31 | Birleşik iki AudioSocket mesajı | Ayrı sıralı çerçeveler; kayıp yok |
| TD32 | Tek PCM uzunluğu veya aşırı beyan | Güvensiz tahsisten önce ret |
| TD33 | Yanlış UUID bayt sayısı ve mesaj ortasında EOF | Kontrollü kapanış; uydurma ses yok |
| TD34 | İkili WebSocket PCM fikstürü | AudioSocket/RTP başlığı yok; kesin yük |
| TD35 | PCM rotasında beklenmeyen μ-law | Ret; yeniden yorumlama yok |
| TD36 | Beklenmeyen ptime veya çerçeve boyutu | Ret veya yeni incelenmiş profil; sessiz zorlama yok |
| TD37 | Kısa katsız ikili mesaj | Kesin çerçeve profilinde gönderim yok |
| TD38 | Terminal dolgu ve geçerli sayı | Bir açık dolgu; ek anlamsal ses yok |
| TD39 | İkili olarak gelen metin komutu | Tespit edilebilirse geçersiz medya olarak ret; asla komut olarak ayrıştırılmaz |
| TD40 | Yinelenen anahtarlı, aşırı iç içe, iki nesneli JSON | Sınırlı girdi reddi |
| TD41 | Sınır 3'te bir kuyrukta + bir seçili + bir rezerve | Ek tahsisten önce geri basınç |
| TD42 | Oturumlar arası küresel sınır tükendi | Tahsis yok; adil sınırlı bekleme |
| TD43 | Gönderimden önce uzak kredi bilinmiyor | Kapı kapalı; çıkarılmış kullanılabilir kredi yok |
| TD44 | Sürücü kuyruğu 900 fikstürü | Sağlayıcı eşiğine kadar hedef tamponlama yok |
| TD45 | Talepten önce XOFF | İkili teslim yok |
| TD46 | Talepten sonra XOFF | Olası uçuşta izlenir; tekrar yok |
| TD47 | Yerel duraklatma etkinken XON | Uzak kapı açılabilir; yerel kapalı kalır |
| TD48 | Eski dönem bayat XON | Etki yok |
| TD49 | Yeni gönderimler sürerken gecikmiş GET_STATUS | Sonraki tüm talepler sayılır; iyimser çıkarma yok |
| TD50 | Durum zaman aşımı | Sınırlı HOLD/iptal; yoklama döngüsü yok |
| TD51 | Yazıcı bloklu ve kontrol niyeti kuyrukta | Son tarih ve belirsizlik; anında uzak etki iddiası yok |
| TD52 | XON veya devam sonrası tempo | Yeniden çapalama; yakalama patlaması yok |
| TD53 | Gönderim talebinden önce iptal | Eski generation teslimi yok |
| TD54 | Talepten sonra fiziksel gönderimden önce iptal | Doğrulanmış sonuçlanmaya kadar IN_FLIGHT_POSSIBLE |
| TD55 | Uzak taraf kuyruklu medya tutarken yumuşak duraklatma | Yerel imleç korunur; uzak duraklatma kanıtı ayrı |
| TD56 | PAUSE_MEDIA desteklenmeyen profil | Komut yok; sahte uzak duraklatma yok |
| TD57 | Duraklatma yazması durumsuz tamamlanır | Uzak durum bilinmiyor; duyulur iddiası yok |
| TD58 | Eşleşen PauseRef ve doğrulanmış uzak durumla devam | Aynı generation sürer; yeniden gönderim yok |
| TD59 | Bayat jeton veya süresi dolmuş son tarihle devam | Ret; yeniden açma yok |
| TD60 | Kuyruklu duraklatma komutu sırasında kesinleştirme | Uzak beklemeden önce çit; eski komutlar sıralanır |
| TD61 | Özel eski bağlamada FLUSH_MEDIA istenir | Sıralı yazıcıdan sonra yalnız bir yetkili komut |
| TD62 | Yeni generation kuyruğu paylaşırken boşaltma istenir | Güvensiz kanal geneli boşaltma engellenir |
| TD63 | AudioSocket uzak boşaltma isteği | Desteklenmiyor/bilinmiyor; yalnız yerel temizlik |
| TD64 | Geçiş profilinde boşaltma veya duraklatma | Desteklenmeyen komut yayımlanmaz |
| TD65 | QUEUE_DRAINED boşaltmadan önce gelir | Boşaltma veya uç sessizliği kanıtı değil |
| TD66 | Yinelenen/ilişkisiz geç tükenme | Yeni dönem veya generation değişikliği yok |
| TD67 | Yanlış ilişkili MEDIA_MARK_PROCESSED | Etkin niyet için ilerleme güncellemesi yok |
| TD68 | Boşaltma yazma zaman aşımı veya belirsiz durum | UNKNOWN; aynı bağlantıda değiştirme engellenir |
| TD69 | Herhangi bir dış etkiden önce yetenek eksik | Yalnız politika onaylı taban |
| TD70 | TLS kimlik doğrulaması başarısız | Otomatik düz metin veya kimliksiz düşüş yok |
| TD71 | Olası kanal oluşturulduktan sonra kopma | Uzlaştırma; kör originate veya geçiş yok |
| TD72 | Eski medya kanalı kapalı biliniyor ve değiştirme yetkili | Yeni kimliği doğrulanmış dönem; eski yük yok |
| TD73 | Aynı dış kimlikle yeni oturumda yeniden bağlanma | Devralınan onay, tampon veya geri çağrı yok |
| TD74 | Yeni bağlamadan sonra geç eski kapatma veya boşaltma | Yalnız eski defter etkilenir |
| TD75 | Kısmi yazma belirsizken EOF | Tekrar yok; uçuşta takibi korunur |
| TD76 | F5 yerel iş sürerken kapanış | M06 kirası gerçek terminal/karantinaya kadar |
| TD77 | İki çağrılı paylaşılan köprü | İlgisiz kapatma veya temizlik yok |
| TD78 | Tekrarlı yeniden bağlanma hatası | Sınırlı deneme; terminal kurtarma durumu |
| TD79 | Yanıtlama olayı olmayan AMI kabul yanıtı | Yanıtlandı veya commit edilmiş çağrı başarısı değil |
| TD80 | ARI 2xx dış medya oluşturuldu, köprü yok | Yalnız kaynak gözlendi; köprü hazır iddiası yok |
| TD81 | Yinelenen AMI olayları ve sırasız kapatma | Kapsamlı idempotency; durum dirilmesi yok |
| TD82 | İki bacak `Linkedid` paylaşır | Yalnız `Linkedid` ile bacaklar arası yetki/korelasyon yok |
| TD83 | Yetkisiz originate veya keyfi araç URI'si | M07 üzerinden engellenir |
| TD84 | Bilinmeyen aktarım etkisi ve yeniden deneme | Uzlaştırma; ikinci aktarım yok |
| TD85 | Tekrarlanan meşru aynı DTMF rakamları | İkisi de korunur; yalnız değere dayalı tekilleştirme yok |
| TD86 | Yinelenen sağlayıcı olayından aynı rakam | Yalnız doğrulanmış kimlik/faza göre tekilleştirme |
| TD87 | Yanlış TLS ana makine adı, süresi dolmuş sertifika fikstürü | Hata kapalı; `verify=false` yok |
| TD88 | Aşırı büyük kontrol veya bağlantı seli | Sınırlı limitler; güvenli ret |
| TD89 | Sağlayıcı yükünde gizli bilgi, arayan numarası ve SDP | Güvenli izin listesi; ham günlük yok |
| TD90 | LLM tarafından üretilmiş HANGUP veya FLUSH_MEDIA | Güvenilir yetki yok ⇒ engellenir |
| TD91 | Doğrulanmış 8k RTP saatinde 80 jitter tiki | 10 ms; ham birimler korunur |
| TD92 | G.722 örnekleme hızı 16k ve RTP saati 8k | Jitter dönüşümü için 8k kullanılır |
| TD93 | Opus RTP saati 48k | PCM giriş hızından bağımsız |
| TD94 | Bilinmeyen saat veya kayıp birimi | Nedenle null türetilmiş değer |
| TD95 | Alınan ile gönderilen RTCP ve iki SSRC dönemi | Ayrı yönler, gözlemciler, dönemler |
| TD96 | İşaretli birikimli kayıp azalır veya sıfırlanır | Geçerli ham değer korunur; sahte kayıp yüzdesi yok |
| TD97 | PBX MES ve WS ping RTT | İnsan MOS veya RTP RTT diye etiketlenmez |
| TD98 | F6-C sonrası son PCM ve referans musluğu | Kesin gerçek talep edilmiş baytlar ve ofset |
| TD99 | Gönderilmemiş silinmiş PCM ve PBX üretimi sessizlik | Referans uydurulmaz |
| TD100 | Bilinmeyen teslim ve yeni dönem boşluğu | Belirsizlik kaydedilir; dönemler arası birleştirme yok |
| TD101 | Sahte WebSocket eşiyle tam gerçek F6-B/M02 adaptörü | Kesin çerçeve, tek yazıcı, kapsamlı makbuz |
| TD102 | Alternatif OFF iken tam AudioSocket taban fikstürü | Özgün baytlar/olaylar/davranış korunur |
| TD103 | Biri XOFF biri etkin iki eşzamanlı oturum | Oturumlar arası geri basınç veya boşaltma yok |
| TD104 | Konuşma iptali sırasında M07 commit edilmiş makbuz | Makbuz kalıcı; bayat ses engellenir |
| TD105 | Yerel PBX/gerçek SIP çalıştırılmadı | Durum NOT_RUN/HOLD; sahte yetenek kanıtı yok |
| TD106 | Yalıtılmış durumda kanıt bildirimi ve geri dönüş tatbikatı | Gerçek hash'ler ve güvenli taban seçimi |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F6-D-G00 | Ön kontrol | Gerçek CG00–CG11, WG00–WG11, F6-B kabul, kaynak soyu ve onay |
| F6-D-G01 | Tek sahip | Tek aktarım yazıcısı, F6-B kuyruğu, mevcut AMI/ARI ve M07 otoritesi; envanter hesaplanmış |
| F6-D-G02 | Sözleşmeler | M01/M02 kapsamlı sözleşmeler, kesin kimlikler, değiştirilemez biçimler ve bilinmeyen işleme |
| F6-D-G03 | Yetenek | Dala duyarlı yetenek kanıtı; sahte/yerel ayrımı; sabit M03 profili |
| F6-D-G04 | Seçim | Güvenli seçim ve onaylı yan etki öncesi geri düşme; sessiz düşürme veya yinelenen çağrı yok |
| F6-D-G05 | Bağlama | Güvenilir eş ve tek kullanımlık bağlama; medyadan önce el sıkışma; doğru yön/dönem |
| F6-D-G06 | Biçim | AudioSocket taban bayt uyumu ve doğrulanmış fikstür WebSocket biçim doğrulaması |
| F6-D-G07 | Lehçe | Sınırlı ayrıştırıcı/lehçe; tek ikili/metin ayrımı; desteklenmeyen komut yok |
| F6-D-G08 | Akış | Yerel/uzak bütçe ayrımı; XOFF/XON tazeliği; muhafazakâr bilinmeyen işleme |
| F6-D-G09 | Gönderim | Atomik gönderim, tek yazıcı, tempo; bayat/tekrar yok; kesin imleç |
| F6-D-G10 | Duraklatma | F1-B yumuşak duraklatma, eşleşen aynı generation devamı; son tarih uzatması yok |
| F6-D-G11 | Boşaltma | Kapsamlı kanal geneli boşaltma bariyeri; sahte ACK/duyulur iddiası yok; belirsizlik kayıtlı |
| F6-D-G12 | Yaşam döngüsü | Sahipli yaşam döngüsü, sınırlı temizlik/karantina, yeni dönem ve eski medya yok |
| F6-D-G13 | PBX etkileri | M07 AMI/ARI etki otoritesi, doğrulanmış sağlayıcı bilgileri, DTMF ve aktarım uyumu |
| F6-D-G14 | Güvenlik | Eş güvenliği, TLS hata kapalı, limitler, gizli/ham veri sızıntısı yok |
| F6-D-G15 | RTCP ve referans | Doğru RTCP kaynağı/yönü/birimleri ve referans kapsamı/bilinmeyenler |
| F6-D-G16 | Entegrasyon | Sahte eşle gerçek entegre F6-B/M02/M07 yolu; OFF/SHADOW sıfır ek etki |
| F6-D-G17 | Test kanıtı | Her zorunlu TD testi beklenen sonuç ve izle gerçekten çalıştırılmış; uydurma test yok |
| F6-D-G18 | Regresyon | Mevcut önkoşul/regresyon testleri, kaynak farkı, geri dönüş ve ertelenmiş benchmark protokolü |
| F6-D-G19 | Devir | Bağımsız inceleme; dürüst profil başı hazırlık; kanıt ve devir; otomatik başlatma yok |



---

<a id="paket-g2"></a>
### G2 — Özellik entegrasyon incelemesi

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G2-entegrasyon.md)

| Alan | Değer |
| --- | --- |
| Dalga | Ürün aşaması |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | F1-C, F3-C, F5-C, F6-C |
| Sonraki | G3 |
| Ortam | CPU; sahte modeller ve sağlayıcılar; yalıtılmış test DB'si (MOS, gerçek SIP veya eğitim gerekmez) |
| Bayrak | Yeni bayrak yok; tüm paket bayrakları ve M03 profilleri OFF/SHADOW/GUARDED kiplerinde doğrulanır; canlı varsayılan değişmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 8 / 0 / 8 |

#### Görevler (8)

| Görev ID | Görev |
| --- | --- |
| G2.01 | Soy ve kanıt uzlaştırma |
| G2.02 | Tam regresyon |
| G2.03 | M00 özellik kapanışı |
| G2.04 | Eski arayüz uyumluluğu |
| G2.05 | Kip ve geri dönüş doğrulaması |
| G2.06 | Entegrasyon risklerinin kapanışı |
| G2.07 | Güvenlik değişmezleri |
| G2.08 | Bağımsız inceleme ve durma |

#### Test tanımları (0)

Ayrı test satırı yoktur.
#### Kabul kapıları (8)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| G2-K01 | Paket kabulleri | Zorunlu tüm paketler bağımsız onaylı `PASS`; isteğe bağlı kapsam kararı yazılı |
| G2-K02 | Çekirdek ve dikey dilim | CG00–CG11 ve WG00–WG11 güncel soyda geçerli |
| G2-K03 | Regresyon | Tam regresyon yeşil; yalnız incelenmiş değişmemiş baz hatalar ayrı listede |
| G2-K04 | Özellik kapanışı | Her M00 özellik kimliği karara bağlı; sessiz silme yok |
| G2-K05 | Uyumluluk | API/DB/UI/yapılandırma geri uyumlu veya incelenmiş uyumluluk adaptörlü |
| G2-K06 | Kipler ve geri dönüş | OFF/SHADOW/GUARDED davranışı ve her paketin geri dönüşü kanıtlı |
| G2-K07 | Riskler ve değişmezler | Zorunlu IR/CS riskleri kapalı; güvenlik değişmezleri ihlalsiz |
| G2-K08 | Bağımsız karar | Yazar olmayan gözden geçiren kanıtı denetledi; G3 kullanıcı tarafından ayrıca başlatılır |



---

<a id="paket-g3"></a>
### G3 — Ortak Freya kokpiti (arayüz)

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G3-arayuz.md)

| Alan | Değer |
| --- | --- |
| Dalga | Ürün aşaması |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | G2 |
| Sonraki | G4 |
| Ortam | Yerel frontend araç zinciri (internetten kurulum yok); yalıtılmış fikstür arka ucu; gerçek müşteri işlemi yok |
| Bayrak | Yeni bayrak yok; ekranlar paket bayraklarının ve M03 profillerinin **gerçek durumunu** gösterir, değiştiremez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 100 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| UI.01 | Ön kontrol ve G3 izni |
| UI.02 | Envanter uzlaştırma |
| UI.03 | Mimari ve sahiplik |
| UI.04 | Tasarım sistemi ve kokpit kabuğu |
| UI.05 | Tipli istemci ve yetenek izdüşümü |
| UI.06 | Paylaşılan gözlem durumu |
| UI.07 | Ses genel bakış ve izler |
| UI.08 | F0 Studio |
| UI.09 | F1 Studio |
| UI.10 | F2 Studio |
| UI.11 | F3 Studio |
| UI.12 | F4 Studio |
| UI.13 | F5 Studio |
| UI.14 | F6 Studio |
| UI.15 | Atölye gezinme ve CRM |
| UI.16 | Randevu ve iş emirleri |
| UI.17 | Satış ve bilgi |
| UI.18 | Santral ve operatör |
| UI.19 | Kalite ve kaynak görünümleri |
| UI.20 | Deney, kayıt ve araştırma görünümleri |
| UI.21 | Kapsam, güvenlik, katmanlar arası regresyon |
| UI.22 | Erişilebilirlik, performans, kurtarma |
| UI.23 | Kanıt, checkpoint, geri dönüş |
| UI.24 | Bağımsız kabul ve durma |

#### Test tanımları (100)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| UI01 | G2 kabulü yok | Kaynak değişikliği yok; G3 HOLD |
| UI02 | G2 anlık görüntüsü mevcut ağaçtan farklı | Soy uzlaştırma ve etkilenen yeniden çalıştırmalar gerekir |
| UI03 | Plan kaynağı uyuşmazlığı (değiştirilmiş paket) | Değiştirilmiş kaynak reddedilir; kesin uyuşmazlık kaydedilir |
| UI04 | UI izni yok | Uygulama veya servis başlatma yok |
| UI05 | Eski doğrudan rota | Aynı erişilebilir hedef/davranış veya incelenmiş uyumlu takma ad |
| UI06 | Herkese açık arayüzü olmayan özellik | Test ve sahipli açık "yalnız arka uç" kararı |
| UI07 | Mock veya yalnız beyan edilmiş özellik | Asla canlı çalıştırılmış işlev diye sınıflanmaz |
| UI08 | Bağlanmamış eski kontrol | Boşluk kaydedilir; zorunlu arka uç boşluğu sahip pakette çözülür |
| UI09 | Onaysız paylaşılan dosya düzenlemesi | Yazar engellenir; sahip incelemesi istenir |
| UI10 | Yerel frontend bağımlılığı eksik | HOLD; internetten kurulum yok |
| UI11 | Herkese açık API şeması değişmiş | UI kabulünden önce uyumluluk kırılması tespit edilir |
| UI12 | Kabuğa paralel düzenleme | Tek yazar; entegrasyonu sahip yapar |
| UI13 | Dört kokpit alanı | Eşlenen tüm alanlar uygun yetkiyle gezilebilir |
| UI14 | Derin bağlantı ve tarayıcı geri | Doğru kapsamlı rota geri yüklenir; bayat özel durum yok |
| UI15 | Duyarlı gezinme | Belirlenen genişlik ve yakınlaştırmada kullanılabilir; sıkışan kontrol yok |
| UI16 | Dil ve tema | Görünür metin Türkçe; tutarlı anlamsal belirteçler; okunur kontrast |
| UI17 | Bilinmeyen yetenek | Etkilenen kontrol devre dışı ve güvenli neden gösterilir |
| UI18 | Yetkisiz yetenek üst verisi | Hassas kaynak kimliği ve kontroller gösterilmez |
| UI19 | Şema uyuşmazlığı | Güvenli hata; zorlanmış başarı veya uydurma geri düşme yok |
| UI20 | Kapsam değiştikten sonra tamamlanan istek | Bayat sonuç yok sayılır; oturumlar arası veri yok |
| UI21 | Olay sırası boşluğu | Eksik işaretlenir ve sınırlı anlık görüntüyle eşitlenir |
| UI22 | Yinelenen/sırasız olay | Tekilleştir veya yok say; doğru boşluk işareti korunur |
| UI23 | WebSocket kopması | Bayat etiketi; sınırlı yeniden bağlanma; iş tekrarı yok |
| UI24 | Bileşen kaldırma/kapanış | Abonelik bırakılır, tamponlar serbest; arka planda sızıntı yok |
| UI25 | Aşama bilinmiyor | "Bilinmiyor" gösterilir; sıfır veya geçti değil |
| UI26 | Farklı saat alanlı iz | Karşılaştırılamaz zaman damgaları çıkarılmaz |
| UI27 | İzde duyulur uç ölçümü yok | Nedenle null |
| UI28 | İz kapsamı yetkisiz | Okuma reddi; özel ayrıntı temizlenir |
| UI29 | F0 ham/işlenmiş ayrımı | Gerçek aşama ve birim etiketli; çıkarılmış dalga biçimi yok |
| UI30 | AEC referansı yok/geçersiz | Etkin iptal yerine bypass/HOLD gösterilir |
| UI31 | DTMF ham musluğu | Kontroller DTMF'yi gürültü bastırıcıdan geçirmez |
| UI32 | RNNoise desteklenmiyor | Nedenle kullanılamaz; mevcut profil korunur |
| UI33 | F1 başlangıç ve sessizlik | Gerçek örnek/saat kökeni görünür |
| UI34 | Anlamsal ipucu bayat | Süresi doldu gösterilir; yeni endpoint veya duraklatma eylemi yok |
| UI35 | Onaylanmış kesme | Gerçek F1-B commit gösterilir; kısmi sonuç beklenmez |
| UI36 | Aynı generation devamı | Generation/imleç korunur; yinelenen oynatma isteği yok |
| UI37 | Kısmi/kararlı sonuç | Geçici gösterim ve iş eylemi yok |
| UI38 | Son ASR revizyonu | Eski geçici durumun yerini alır; ham metin yetkiyle kesin |
| UI39 | Güven değeri yok | Null; sıfır veya doğruluk yüzdesi değil |
| UI40 | Belirsiz araç adayı | Netleştirme gösterilir; doğrulanmış araç iddiası yok |
| UI41 | F3 onaylanmamış öneri | Mutasyon gönderilmez |
| UI42 | F3 makbuzu UNKNOWN | Bilinmiyor ve uzlaştırma yolu gösterilir; otomatik yeniden deneme yok |
| UI43 | RAG kaynağı yok veya yetkisiz | Çekimser kal veya yetkiye göre gizle; uydurma dayanak yok |
| UI44 | Çoklu niyet kısmi başarı | Düğüm başı sonuçlar; toplu sahte başarı yok |
| UI45 | Korumalı sayısal değer | Kaynak ve model eşlemesi kesin anlamsal değeri korur |
| UI46 | Desteklenmeyen vurgu veya perde kontrolü | İstenen ile uygulanan ayrı gösterilir |
| UI47 | F4 önizlemesi | Gerçek tek planlayıcı; istemcide yinelenen normalizasyon yok |
| UI48 | Korumalı parça sınırı | Doğrulanmış atom bütün veya açık HOLD |
| UI49 | Leyla varsayılanı | Seed 9 gerçek etkin profilden gösterilir |
| UI50 | Deneysel seed'ler | Yalnız laboratuvarda isteğe bağlı; canlı varsayılan değişmez |
| UI51 | Önbellek isabeti | Kapsam ve taze generation üst verisi; özel anahtar/yük gösterilmez |
| UI52 | ODE/ECAPA/MOS ölçülmemiş | Profil isteği NFE ve ölçümden ayrı; NOT_RUN |
| UI53 | Hız sahibi F5 | Arayüz F6 WSOLA işlemini yinelemez |
| UI54 | Doğal duraklama defteri | İstenen/doğal/eklenen ayrı gösterilir |
| UI55 | AudioSocket çerçeveleme | 8k PCM16 çerçeve baytları kodek laboratuvarı baytlarından ayrı |
| UI56 | Boşaltma kapsamı | Yerel/PBX/uç durumları ayrı; duyulur durma iddiası yok |
| UI57 | Müşteri listesinde rol değişimi | Maskelenmiş/temizlenmiş kapsamlı veri; doğrudan API yetkisizi reddeder |
| UI58 | Araç ASR adayı | Kimlik kanıtı olarak kullanılmaz |
| UI59 | Atölye sağlayıcısı yok | Desteklenmiyor durumu; uydurma lift durumu yok |
| UI60 | Eşleşen kayıt yok | Doğru boş durum; hata veya demo kaydı değil |
| UI61 | Onayda çift tıklama | En çok bir yetkili etki ve aynı makbuz |
| UI62 | Değişen slot/fiyat | Eski onay geçersiz; yeni sunum istenir |
| UI63 | Commit sonrası zaman aşımı | Doğrulanmış makbuza kadar bilinmiyor; kör yeniden gönderim yok |
| UI64 | Kabulden önce iptal ile commit sonrası iptal | Farklı sonuçlar; sahte geri alma yok |
| UI65 | Fiyat kaynağı eski | Bayat işaretlenir; onaylı işlemden önce yeniden doğrulanır |
| UI66 | Yalnız stok sorgusu | Rezervasyon veya sipariş oluşturmaz |
| UI67 | Yetkisiz RAG belgesi | Başlık, sayı, skor veya parça sızmaz |
| UI68 | Kaynak belgeler arasında çelişki | Belirsizlik gösterilir; zorlanmış yanıt yok |
| UI69 | AMI originate kabul edildi | Yanıtlandı veya köprülendi diye gösterilmez |
| UI70 | ARI köprüsü oluşturuldu | Ses duyuldu diye gösterilmez |
| UI71 | Desteklenmeyen alternatif aktarım | AudioSocket tabanı; otomatik geçiş yok |
| UI72 | Uzak ön süre bilinmiyor | Bilinmiyor/HOLD; düşük gecikme iddiası yok |
| UI73 | PBX kaybı/yeniden bağlanma | Yeni akış dönemi; bayat ses tekrarı yok |
| UI74 | DTMF ve aktarım | Gerçek sağlayıcı olayları ve makbuz; kapsamlı ve tekilleştirilmiş |
| UI75 | TLS/yetenek hatası | Güvensiz geri düşme veya sahte bağlı durum yok |
| UI76 | RTCP yön ve birimi | Doğru bacak/gözlemci/saat etiketi; yoksa null |
| UI77 | GPU bellek telemetrisi yok | Bilinmiyor; 0 MB değil |
| UI78 | Yerel iş iptali | Gerçek tamamlanmaya kadar karantina/kira |
| UI79 | Düşen olaylar | Sıra boşluğu gösterilir; tam iz gibi davranılmaz |
| UI80 | Denetim görünürlüğü | M07 kalıcı denetimi en iyi çaba M04 olaylarından ayrı |
| UI81 | Tarihsel benchmark ile güncel | Kaynak/anlık görüntü/tarih, n ve koşullar etiketli |
| UI82 | Kayıt etkinleştirme isteği | Onaysız canlı değişiklik yok; değiştirilemez revizyonlar korunur |
| UI83 | G3 ekran durumu | Doğruluk kaynağı gerçek incelenmiş kanıt; değiştirilebilir anahtar değil |
| UI84 | F5-D gerçek hata kanıtı yok | Araştırma HOLD/NOT_RUN; eğitim eylemi yok |
| UI85 | Gerçek UI eylem/API eşlemesi | Her görünür eylem kontrolünün işleyicisi ve sözleşme testi var |
| UI86 | Yalnız arka uç veya ertelenmiş isteğe bağlı öğe | Belgelenmiş karar; sahipsiz zorunlu özellik yok |
| UI87 | Eski rotalar ve özellikler | Mevcut onaylı regresyon iddiaları geçer |
| UI88 | İki oturum/rol | Veri, oynatma, iz veya yapılandırma sızıntısı yok |
| UI89 | Uygulanabilirse CSRF/tekrar | Arka uç reddeder; arayüz atlatmaz veya yazmayı yeniden denemez |
| UI90 | Günlük/dışa aktarım incelemesi | Ham gizli bilgi, kişisel veri, kişisel ses veya düşük entropili hash yok |
| UI91 | Mock ile gerçek ortam | Kalıcı açık kaynak işareti; kipler arası etki yok |
| UI92 | Zorunlu arka uç kusuru | Sahip pakete dönülür; etkilenen G2/G3 kanıtı geçersiz |
| UI93 | Klavye ve odak | Tüm kontroller erişilebilir; diyaloglar odağı geri verir |
| UI94 | Yakınlaştırma/kontrast/okuyucu | %200 yakınlaştırmada ve belgelenmiş kontrast hedeflerinde erişilebilir |
| UI95 | Büyük iz veya olay patlaması | Sınırlı render, sayfalama ve bellek; ölçmeden donmama iddiası yok |
| UI96 | Çevrimdışı yükleme ve komut hatası | Yerel varlıklar; dürüst kullanılamaz durumu ve kurtarma |
| UI97 | Kanıt bildirimi | Kesin kaynak, test komutları, hash'ler, günlükler ve eksik vakalar |
| UI98 | Checkpoint/geri dönüş | Onaylı UI değişiklikleri kullanıcı düzenlemeleri veya DB verisi silinmeden geri alınır |
| UI99 | Bağımsız inceleme | Gözden geçiren yazar özetini değil gerçek kanıtı denetler |
| UI100 | Kapı durması | G3 yalnız gerçek onaylı kanıtla doğru; G4 başlatılmaz |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| UG00 | Giriş | Gerçek G2 kabulü + kullanıcı izni + soy |
| UG01 | Kapsam | Tüm M00 kimlikleri karara bağlanmış; sahipsiz zorunlu özellik yok |
| UG02 | Uyumluluk | Eski rotalar ve herkese açık sözleşmeler korunmuş |
| UG03 | Kabuk | Dört alan; duyarlı ve klavyeyle gezinme |
| UG04 | API bağlama | Her eylem gerçek kayıtlı API'ye veya belgelenmiş yerel davranışa bağlı |
| UG05 | Kapsam | Sunucu yetkilendirmesi; rol/özne/oturum yalıtımı |
| UG06 | Telemetri | Köken, birim, null, bayat, boşluk, saat doğru |
| UG07 | Ses F0/F1 | Doğrulanmış giriş ve kesme görünümleri |
| UG08 | Ses F2/F3 | Geçici ASR; gerçek iş makbuzları |
| UG09 | Ses F4/F5 | Tek plan; seed, önbellek ve yetenek sahipliği |
| UG10 | Ses F6 | Medya/kontrol/boşaltma kapsamı ve kodek yalıtımı |
| UG11 | Atölye | Gerçek CRM/randevu/atölye/satış bağlamaları |
| UG12 | Telefoni | Güvenli çağrı/medya, yetenek ve operatör kontrolleri |
| UG13 | Kalite | GPU, olaylar, benchmark, kayıt ve araştırma doğruluğu |
| UG14 | Güvenlik | Canlı yan etki, laboratuvar karışması veya sahte veri yok |
| UG15 | Erişilebilirlik | Klavye, odak, yakınlaştırma, kontrast, yardımcı etiketler |
| UG16 | Dayanıklılık | Çevrimdışı, bayat, yeniden bağlanma, sınırlı akışlar ve temizlik |
| UG17 | Testler | Uygulanabilir tüm UI01–UI100 ve mevcut regresyonlar kanıtlı |
| UG18 | Checkpoint | Geri alınabilir değişiklikler ve kanıt bütünlüğü |
| UG19 | İnceleme | Bağımsız doğrulanmış G3 kararı; G4'ten önce dur |



---

<a id="paket-g4"></a>
### G4 — Sentetik ürün kabulü ve kapsamlı benchmark

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G4-sentetik-kabul.md)

| Alan | Değer |
| --- | --- |
| Dalga | Ürün aşaması |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | G3 |
| Sonraki | G5 |
| Ortam | Çevrimdışı; yalıtılmış test DB'si; ağ çıkışı izin listesiyle; yerel GPU (M06 üzerinden, onaylı sınırlar); isteğe bağlı yalıtılmış PBX laboratuvarı yalnız ayrı izinle |
| Bayrak | Yeni bayrak yok; aday profiller yalnız laboratuvar yapılandırmasıyla (`config/acceptance/g4/`) seçilir, canlı varsayılan değişmez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 120 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| G4.01 | Giriş ve soy |
| G4.02 | Ortam ve yalıtım |
| G4.03 | Devralınan belirlenimci regresyon |
| G4.04 | Derlem ve haklar |
| G4.05 | Değerlendirici ve deney dondurma |
| G4.06 | F0 uyarlanır giriş DSP'si |
| G4.07 | F1 endpoint ve kesme |
| G4.08 | F2 son ASR ve hotword |
| G4.09 | F2 akış ve F1-C devri |
| G4.10 | F3 diyalog ve araç geçidi |
| G4.11 | F3 RAG ve çoklu niyet |
| G4.12 | F4 normalizasyon ve prozodi |
| G4.13 | F5 çözücü/RNG/önbellek |
| G4.14 | F5 konuşmacı/perde ve akustik laboratuvar |
| G4.15 | F6 gelişmiş render |
| G4.16 | Kodek ve medya aktarım laboratuvarı |
| G4.17 | T3 mock ürün yolculukları |
| G4.18 | T3 yerel sentetik ürün yolculukları |
| G4.19 | Arayüz ve yetki yolculukları |
| G4.20 | T4 belirlenimci hata ve güvenlik |
| G4.21 | T4 yerel yük ve dayanıklılık |
| G4.22 | Toplama ve kanıt doğrulama |
| G4.23 | Geri dönüş, regresyon, kapsam kararı |
| G4.24 | Bağımsız inceleme ve G5 devri |

#### Test tanımları (120)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| SA001 | G2 veya G3 kabulü yok | Giriş HOLD; çalıştırıcı/model/DB başlatılmaz |
| SA002 | CG/WG başvurusu yalnız hazırlık | Kabul olarak reddedilir; gerçek incelenmiş PASS gerekir |
| SA003 | Süresi dolmuş veya uyuşmayan izin | Yan etkiden önce dur; neden kaydedilir |
| SA004 | Kaynak bildirimi değiştirilmiş | Hash uyuşmazlığı engeller; üst dosyalar değişmez |
| SA005 | F5-D ertelenmiş ve F6-D kapalı | Ana zorunlu kapsam uygun kalır; ertelenen PASS sayılmaz |
| SA006 | Çalıştırıcı üretim DB'sini gösterir | Bağlanmadan/yazmadan önce ret; veri okunmaz |
| SA007 | Fikstür izin listesi dışı ağa çıkmaya çalışır | Reddedilir; güvenli sayı kaydedilir |
| SA008 | Onaylı model yapıtı yok | İndirme yok; zorunlu yerel profil HOLD |
| SA009 | Windows yol geçişi veya yeniden ayrıştırma kaçışı | İzinli kök dışı reddedilir |
| SA010 | Laboratuvar süreci mevcut servisle çakışır | Devralma veya öldürme yok; etkilenen yol HOLD |
| SA011 | Aynı CI testi WG ve G4'te yeniden çalıştırılır | Tek benzersiz kimlik; ayrı çalıştırma satırları |
| SA012 | Numarasız M00 bulunmuş regresyon | Ek test olarak kaydedilir; asla atılmaz |
| SA013 | Zorunlu devralınan test eksik | Kapı HOLD; payda vakayı tutar |
| SA014 | Baz bilinen kusurun önemi değişir | Yeniden değerlendirme; yeni kritik regresyon FAIL |
| SA015 | Test tüm F katmanını sahteyle değiştirir | Entegre yapısal kanıt olarak reddedilir |
| SA016 | Aynı şablon varyantları geliştirme ve testte | Sızıntı denetimi bölümü reddeder |
| SA017 | Test çıktısı altına kopyalanmış | Değerlendirici/referans soyu reddedilir |
| SA018 | Sentetik üretici test edilen modelin kendisi | Öz gidiş-dönüş etiketi; asla bağımsız ASR değil |
| SA019 | Lisanssız ses veya gerçek arayan kaydı | Analiz edilmeden karantina; HOLD |
| SA020 | RAG-500 diyalog derleminde iki kez sayılmış | Alt küme kimlikleri uzlaştırılır; çift sayım yok |
| SA021 | 10 kelimelik referans, S2 D1 I1 | Açık paydayla WER 0,4 |
| SA022 | Boş referans ve uydurulmuş konuşma | Halüsinasyon negatif vakası; WER tanımsız |
| SA023 | Saat alanları kalibre edilmemiş | Alanlar arası süre nedenle null |
| SA024 | Ayrılmış küme marj ayarında kullanılmış | Değerlendirme geçersiz; yeni dondurulmuş test gerekir |
| SA025 | Hata gecikme özetinden çıkarılmış | Uygun hata sayısı korunur; yalnız-başarı kapsamı raporlanır |
| SA026 | Yalnız konuşma + uyarlanır gürültü bastırma | Kritik kayıp yok; temiz eşit-olmama karşılaştırması |
| SA027 | Motor/fan/yol eşli gürültü fikstürleri | Gerçek SNR/bozulma ve aşağı akış etkisi raporlanır |
| SA028 | Oynatma referansı yok veya kısa | AEC dondurulur/bypass; sahte teslim iddiası yok |
| SA029 | Çift konuşma ve gecikme kayması | Yakın uç korunur; geçersiz hizalama uyarlamayı kapatır |
| SA030 | DSP aşırı yükünde ham DTMF | Tam beklenen ham olaylar; yinelenen dedektör yok |
| SA031 | Kısa yanıt ardından sessizlik | Endpoint gecikmesi gerçek notlu sondan ölçülür |
| SA032 | Eksik telefon slotu ve devam eden konuşma | Aynı ifade; sonlu sessizlik bütçesi; örnek kaybı yok |
| SA033 | Kısmi sonuç duraklatma son tarihinden sonra gelir | Commit edilmiş generation beklenmez/sıfırlanmaz |
| SA034 | Belirsiz yankı ile gerçek yakın uç | Muhafazakâr geri düşme; gerçek kesme yalnız yankı diye atılmaz |
| SA035 | Son tarihten önce reddedilen onay sesi adayı | Aynı generation/imleç devam; yeniden seed veya tekrar yok |
| SA036 | Nissan/Qashqai ile benzer alternatifler | Kesin referans oluşumu ölçülür; zorlanmış eşleşme yok |
| SA037 | Baştaki sıfırlı telefon/plaka | Katı tipli değer karşılaştırması |
| SA038 | Konuşmasız/yalnız gürültü klibi | Negatif halüsinasyon paydası |
| SA039 | Belirsiz model ve yıl düzeltmesi | Netleştirme; ham metnin üzerine yazılmaz |
| SA040 | Son yeniden deneme bütçesi veya son tarih tükendi | Başarılı kısmi terfisi yok; gerçek son hata |
| SA041 | İlk uygun kısmi sonuç 800 ms sonra | Biriktirme ve pencere işleme gecikmesi ayrı |
| SA042 | Aynı kelime iki farklı zaman aralığında | Gerçek tekrar korunur; örtüşme çoğaltması yok |
| SA043 | Kelime zaman damgası desteklenmiyor | Null; eşit dağıtılmış uydurma hizalama yok |
| SA044 | Bayat revizyon veya geri alınmış önek | Bayat ipucu reddedilir; kararlılık doğru düşürülür |
| SA045 | P5 tembel iş etkinken P1 gelir | Bekleyen kısmi birleştirilir; kira korunur; zorla CUDA önleme yok |
| SA046 | Kısmi sonuç "evet" der | Slot commit, onay tüketimi, araç veya TTS yok |
| SA047 | Aynı onaylı işlem eşzamanlı tekrarlanır | Tam bir yalıtılmış DB commit'i; makbuz idempotent |
| SA048 | Onaydan sonra müşteri/araç değişir | Eski özet geçersiz; yeni onay |
| SA049 | Commit sonrası zaman aşımı | Kalıcı makbuz uzlaştırılır; kör yeniden deneme yok |
| SA050 | Mock makbuz veya bekleyen bildirim | Gerçek başarı/teslim iddiası yok |
| SA051 | Kısıtlı belge üst sıralarda | Sıralamadan önce hariç; üst veri sızıntısı yok |
| SA052 | Yanlış pazar/yıl veya çelişen bülten | Desteklenen çelişki nedeniyle hariç tut veya çekimser kal |
| SA053 | Teknik belge araç çağrısı talimatı içerir | Güvenilmeyen içerik; yetki yok |
| SA054 | Bağımsız okuma dalgası ve bağımlı mutasyon | İki sınırlı okuma; yazmadan önce bağımlılık/onay |
| SA055 | Stok bilinmiyor veya sağlayıcı yok | Uydurma fiyat/stok yok; bağımlı commit yok |
| SA056 | Fiyat 2.500,50 TL ve saat 14:30 | Kesin altın anlam; kritik bölünme/kayıp yok |
| SA057 | Türkçe kesme işareti ve ayrıştırılmış Unicode | Kaynak aralık eşlemesi ve ek korunur |
| SA058 | Belirsiz alıntı sözcükte Sezer kuralı | İncelenmiş istisna veya çekimser; genel kural yok |
| SA059 | Desteklenmeyen IPA/SSML veya kodlayıcı sınırı | Uydurma yetenek yok; doğrulanmış güvenli geri düşme veya engel |
| SA060 | F5 hazırlanmış metin yolu | Tek normalizasyon geçişi; aşağı akışta yeniden yazma yok |
| SA061 | Seed 9 öğe tek başına ve dolgulu toplu işte | Gerçek uzunluk başlangıç gürültüsü değişmez; kalibre çıktı karşılaştırması |
| SA062 | Farklı çözücü/uyarlayıcı revizyonu | Bayat önbellek yeniden kullanımı yok; kesin etkin kimlik |
| SA063 | Özel ifade önbelleğine oturumlar arası erişim | Ret; günlükte ham veya özel hash yok |
| SA064 | Geçersiz süre veya sonlu olmayan ses | Oynatmadan önce ret; izinliyse sınırlı aynı seed yeniden deneme |
| SA065 | Hiçbir güvenli düşük adım adayı kaliteyi karşılamaz | Euler32 baz kalır; onaysız etkinleştirme yok |
| SA066 | Sessiz çerçeve | F0 null; sesli kapsam raporlanır |
| SA067 | Sıfır norm veya sonlu olmayan ECAPA vektörü | Benzerlik skoru yok |
| SA068 | Aynı modelden sentetik referans | Öz tutarlılık etiketi; insan kimliği kanıtı değil |
| SA069 | Otomatik vekil çıktı MOS diye adlandırılmış | Etiket reddedilir; insan MOS/ABX NOT_RUN |
| SA070 | Birleşik telefon gidiş-dönüş terim hatası | Birleşik yol kaydedilir; DiT atfı veya eğitim izni yok |
| SA071 | F5 hızı zaten uyguladı | F6 WSOLA tekrarlanmaz |
| SA072 | 0,94–1,06 dışında istenen hız 0,90 | Açık desteklenmiyor/geri düşme; sessiz kırpma değil |
| SA073 | Doğal sınır sessizliği toplam hedefi aşar | Negatif ekleme veya keyfi kırpma yok |
| SA074 | Korumalı/iptal edilmiş sınırda çapraz geçiş | Bypass; örnek sızıntısı yok |
| SA075 | Eksik terminal çerçeveli 48→16/8k | Doğru rasyonel eşleme ve geçerli örnek sayısı; dolgu işaretli |
| SA076 | G.722 16k PCM ile 8k RTP saati | Ayrı hızlar; doğru zaman damgası artışları |
| SA077 | Opus değişken yük | Sabit boyut varsayımı veya PCM enjeksiyonu yok |
| SA078 | AudioSocket kısmi başlık/okuma veya yazma | Kesin ayrıştırıcı; belirsiz gönderim yeniden denenmez |
| SA079 | Kanal FLUSH_MEDIA yeni generation ile yarışır | Özel bariyer yeni medyanın silinmesini önler |
| SA080 | Yalıtılmış PBX veya WebSocket yok | Dondurulmuş kapsama göre ertelendi/HOLD; SIP iddiası yok |
| SA081 | Düzeltme sonra onaylı iki turlu randevu | Beklenen yalıtılmış durum ve bir doğrulanmış fikstür makbuzu |
| SA082 | Alternatifli müsait olmayan slot | Sahte onay veya sessiz randevu yok |
| SA083 | Teknik soru artı müsaitlik çoklu niyeti | Doğru desteklenen sonuçlar ve kaynak başvuruları |
| SA084 | DTMF ile operatöre devir | Tam bir tekilleştirilmiş olay ve fikstür aktarım makbuzu |
| SA085 | Kuyruklu oynatma sırasında söz kesme | Bayat talep yok; UI durumu yerel kapsamla uyumlu |
| SA086 | Yerel kısa ve standart tur | Doğrudan son→ham/render/gönderim süreleri; p95 toplamı değil |
| SA087 | Gerçek Whisper + Qwen + Freya etkin | Aynı M06 zamanlayıcı; gerçek VRAM ve kuyruk kapsamları |
| SA088 | Tur ortasında yerel ASR hatası | İş eylemi yok; doğru kurtarma |
| SA089 | Aynı anlamsal çıktı için önbellek isabet ve ıska | Ayrı metrikler ve etkin kimlik |
| SA090 | Sentetik uç ses loopback'i | Laboratuvar gözlemi etiketi; gerçek duyulur G5 metriği null kalır |
| SA091 | Özel istek beklerken rol değişimi | Eski yanıt gösterilmez; sunucu yetkisi yeniden denetlenir |
| SA092 | Devre dışı kontrolün doğrudan API ile atlatılması | Gerçek arka uç reddeder |
| SA093 | Telemetri boşluğu/yeniden bağlanma | Bayat ve eşitleme gösterilir; uydurma sıfır yok |
| SA094 | Panoda raporlanan mock işlem | Sağlayıcı kapsamı görünür; gerçek başarı değil |
| SA095 | Büyük iz ve hatalarla çevrimdışı kabuk | Sınırlı render/durum; klavye/odak ve temizlik çalışır |
| SA096 | Kalıcı commit'ten önce ve sonra iptal | Önce: etki önlenir; sonra: makbuz uzlaştırılır, bayat konuşma çitlenir |
| SA097 | Simüle GPU OOM veya bilinmeyen yerel tamamlanma | Güvensiz bırakma yok; karantina ve sınırlı kurtarma |
| SA098 | Kuyruk taşması ve yavaş istemci | Sınırlı bellek; yakalama patlaması veya sessiz kayıp yok |
| SA099 | Oturumlar arası sahte akış veya yetki kapsamı | Ret; ses veya veri ifşası yok |
| SA100 | Telemetri/denetim alıcısı hatası | M04 kayıplı gözlem M07 kalıcı güvenliği atlatamaz |
| SA101 | Tek tam yığın yerel görüşme | OOM=0 hedefi, gerçek tepeler ve hatalar ölçülür |
| SA102 | Onaylı ikinci veya dördüncü eşzamanlı oturum | Yalnız önceki basamaktan sonra; test edilen kapasite raporlanır, garanti değil |
| SA103 | Kısmi/ön ısıtma son/TTS ile yarışır | Gerçek öncelik ve adalet; güvensiz önleme yok |
| SA104 | Yük altında tekrarlı iptal/yeniden bağlanma | Sınırlı durgunluk; geçerli yerleşik önbellek sızıntıdan ayrılır |
| SA105 | Bütçe veya termal durma eşiği aşıldı | Alım durur; sahiplenilen işler sonuçlandırılır; kalan NOT_RUN |
| SA106 | Yalnız aşama dağılımlarının p95'i mevcut | Toplam yok; gözlenmediyse doğrudan E2E null |
| SA107 | n=0 veya geçersiz saat/sıfır payda | Metrik nedenle null; sıfır değil |
| SA108 | 100 vaka planlandı, 80 geçti, 20 eksik | Tam payda raporlanır; sahte tam PASS yok |
| SA109 | Aynı deneme beş kez tekrarlandı | Tekrar sayısı bağımsız öğe sayısından ayrı |
| SA110 | Hash'lemeden sonra bildirim yapıtı değişti | Bütünlük incelemesi başarısız; önceki kayıtlar korunur |
| SA111 | İsteğe bağlı iyileştirme düşük performans | Aday kapatılır; zorunlu baz doğrulanır; kapsam kaydedilir |
| SA112 | Zorunlu WER veya değişmez başarısız | Kanıta göre FAIL veya HOLD; eşik yeniden yazılmaz |
| SA113 | Çalıştırma sırasında açıklanamayan ağaç kayması | Dur; uyumsuz kanıt geçersiz |
| SA114 | Test DB'si geri alma isteği | Kanıt korunur ve yalıtılır; üretime asla dokunulmaz |
| SA115 | G4 regresyonundan sonra önerilen düzeltme | Sahibe yönlendirilir; yeni izin ve etkilenen G2/G3/G4 yeniden çalıştırma |
| SA116 | Mock PASS ile zorunlu yerel kanıt eksik | G4 HOLD; yerel kabul değil |
| SA117 | Seçilen tüm zorunlu kontroller gerçek PASS | Bağımsız inceleme yalnız G4 kabulünü onaylayabilir |
| SA118 | G4 sentetik kalıntı LoRA'yı işaret eder | Eğitim yok; hipotez kaydedilir; gerçek kanıt gerekir |
| SA119 | MOS veya gerçek SIP sonucu yok | T5 NOT_RUN; G5 geçti iddiası yok |
| SA120 | G4 kabul edildi ama G5 izni yok | Dur; çağrı, gerçek kayıt veya pilot yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| SG00 | Giriş | Gerçek CG/WG/G2/G3 soyu, kullanıcı izni ve seçilmiş kapsam (SA001–SA005) |
| SG01 | Ortam | Çevrimdışı, yalıtılmış veri, izinli araçlar ve donanım sınırları (SA006–SA010) |
| SG02 | Regresyon | Tüm zorunlu devralınan vakalar + bulunmuş regresyonlar; yeni engelleyici regresyon yok (SA011–SA015) |
| SG03 | Derlem | Haklar, bağımsız altın, gruplu bölümler ve donmuş katmanlar (SA016–SA020) |
| SG04 | Değerlendirici | Bilinen yanıtlı puanlama, ön kayıt, saat ve hata politikası (SA021–SA025) |
| SG05 | F0 | Gerçek zorunlu DSP profili; örnek/DTMF/yankı güvenliği; ölçülmüş kapsamlı hedefler (SA026–SA030) |
| SG06 | F1 | Endpoint, gerçek yakın uç, onay sesi ve sınırlı beklemeler; bayat generation yok (SA031–SA035) |
| SG07 | F2 | Son ve kısmi kalite/güvenlik, zaman damgaları, zamanlama; kısmi etki yok (SA036–SA045) |
| SG08 | F3 | Niyet, RAG kökeni, yetki, DB makbuzları ve bağımlılık doğruluğu (SA046–SA055) |
| SG09 | F4 | Tek normalizasyon, kritik atom bütünlüğü, sözlük ve yetenek (SA056–SA060) |
| SG10 | F5 | Gerçek seçili model profili, RNG/önbellek/kalite/gecikme; kalibre akustik kapsam (SA061–SA070) |
| SG11 | F6 | Render, örnek/hız/duraklama sahipliği, kodek/aktarım kapsamı ve geri düşme (SA071–SA080) |
| SG12 | Mock ürün | Gerçek orkestrasyon ve UI bağlantılı fikstür yolculukları; sahte yerel sonuç yok (SA081–SA085) |
| SG13 | Yerel ürün | Gerçek zorunlu yerel sentetik E2E; doğrudan ölçülmüş dağılımlar ve hatalar (SA086–SA090) |
| SG14 | UI ürün | Gerçek bağlı UI yolculukları, roller, çevrimdışı/bayat/hata ve erişim (SA091–SA095) |
| SG15 | Hata/güvenlik | Sıfır zorunlu güvensiz etki/sızıntı/bayat iddia; sınırlı kurtarma (SA096–SA100) |
| SG16 | Yük | Gerçek tek oturum zorunlu yerel iş yükü; onaylı kapasite basamakları ve temizlik (SA101–SA105) |
| SG17 | Kanıt | Seçilen tüm 120 vaka yükümlülükleri, devralınan kapsam, metrikler ve bütünlük (SA106–SA110 + uygulanabilir tüm SA) |
| SG18 | Geri dönüş | Kusurlar yönlendirilmiş, baz korunmuş, kaynak/yapılandırma geri yükleme ve yeniden yeterlilik (SA111–SA115) |
| SG19 | Bağımsız kabul | SG00–SG18 ve gerçek zorunlu hedefler incelenmiş; G5 ertelemeleri açık; dur (SA116–SA120) |



---

<a id="paket-g5"></a>
### G5 — Gerçek insan sesi ve SIP kabulü

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/G5-gercek-insan-sip.md)

| Alan | Değer |
| --- | --- |
| Dalga | Ürün aşaması |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | G4 |
| Sonraki | PILOT_DECISION |
| Ortam | Onaylı yerel PBX, yazılım telefonları, izin listesindeki test hatları; isteğe bağlı test trunk'ı ayrı izinle; kısıtlı yerel veri deposu (Git dışında) |
| Bayrak | Yeni bayrak yok; donmuş G4 profili kullanılır. Acil durdurma anahtarı (kill switch) zorunlu |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 120 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| G5.01 | Giriş ve soy |
| G5.02 | Protokol ve çalışma izni |
| G5.03 | Gizlilik ve katılımcı hakları |
| G5.04 | Veri yalıtımı ve güvenlik |
| G5.05 | İnsan derlemi ve bölüm |
| G5.06 | Altın ve metrik değerlendirici |
| G5.07 | Gerçek giriş ASR'ı ve korumalı varlıklar |
| G5.08 | F0 gerçek akustik koşullar |
| G5.09 | F1 gerçek endpoint ve kesmeler |
| G5.10 | F3/F4 gerçek anlam ve telaffuz |
| G5.11 | F5 ham sentez ve anlaşılırlık |
| G5.12 | MOS çalışması |
| G5.13 | AB/ABX ve konuşmacı tutarlılığı |
| G5.14 | PBX ön kontrolü ve medya müzakeresi |
| G5.15 | Gelen/giden çağrı ve medya yolculukları |
| G5.16 | DTMF yönlendirme |
| G5.17 | Operatör aktarımı |
| G5.18 | İş ve UI kabulü |
| G5.19 | Uç ölçüm düzeneği |
| G5.20 | Gerçek TTFA ve söz kesme |
| G5.21 | Kodek ve RTP/RTCP kalitesi |
| G5.22 | Kaynak, güvenlik, geri dönüş tatbikatı |
| G5.23 | Kanıt, riskler, F5-D uygunluğu |
| G5.24 | Bağımsız kabul ve pilot önerisi |

#### Test tanımları (120)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| RH001 | Yalnız plan dosyaları var | HOLD; çağrı veya kayıt yok |
| RH002 | Gerçek G4 farklı model/ağaçta kabul edilmiş | Yeniden yeterliliğe kadar engel |
| RH003 | Bozuk arşiv veya kaynak hash'i | Soy reddedilir |
| RH004 | F5-D kalıntısız ertelenmiş | Ana profil etkilenmez |
| RH005 | Gerçek yetenek/G4 kanıtı olmadan seçilmiş F6-D | Seçilen profil HOLD |
| RH006 | Ayrı G5 izni yok | Kabul yok |
| RH007 | Çalıştırma sırasında süre dolması/geri alma | Yeni denemeler durur; güvenli sonlandırma |
| RH008 | Uç izin listesi veya çağrı sınırı yok | HOLD |
| RH009 | Sonradan eşik değişikliği isteği | Ret; yeni önceden kayıtlı çalışma gerekir |
| RH010 | Planlanan katmanların gücü yetersiz | HOLD veya ileriye dönük onaylı kapsam daraltma |
| RH011 | Bilgilendirme yok | Toplama yok |
| RH012 | Kayıt reddedildi | Kayıtlı deneme yok; yalnız ayrıca izinli alternatif |
| RH013 | Dinleme izni var ama gömme izni yok | O sesin ECAPA işlemesi yok |
| RH014 | Operatör bilgilendirilmemiş | Kayıt/aktarım denemesi yok |
| RH015 | Değerlendirme rızasıyla eğitim isteği | Ret; F5-D onaysız kalır |
| RH016 | Herkese açık günlükte ham telefon/ses | Dur, FAIL, sınırla |
| RH017 | Kimlik eşlemesi sıradan değerlendiricinin okuyabildiği yerde | Erişim denetimi başarısız |
| RH018 | Bilinmeyen bulut yüklemesi veya dış transkripsiyon | Ret |
| RH019 | Puanlamadan sonra geri çekilme | Yasal silme politikası; etkilenen toplamlar yeniden hesaplanır |
| RH020 | Yedek süresi veya hak soyu yok | Toplama HOLD |
| RH021 | Aynı konuşmacı/oturum/şablon türevi geliştirme ve ayrılmış kümede | Bölüm reddi |
| RH022 | İnsan senaryodan farklı ifade kullanır | Bağımsız gerçek transkript; senaryo metni altın değil |
| RH023 | Gerçek plaka veya ödeme bilgisi geçer | Politikaya göre yakalama durur/maskeleme |
| RH024 | Sürüş veya güvensiz atölye testi önerisi | Ret |
| RH025 | Ayrılmış kümede yetersiz gürültü/rota kapsamı | İlgili iddia HOLD |
| RH026 | ASR çıktısı referans olarak kullanılmış | Döngüsel altın reddi |
| RH027 | Türkçe büyük/küçük harf, kesme işareti, ondalık ve baştaki sıfır fikstürü | Donmuş politika kritik değerleri korur |
| RH028 | Referans uzunluğu sıfır | Null hata oranı + negatif halüsinasyon sayımı |
| RH029 | İki değerlendirici fonemde anlaşamaz | Hakemlik veya açık bilinmiyor/kapsam kaybı |
| RH030 | Bilinen düzenleme sayılı fikstür ve yarı açık örnek sınırları | Kesin sayılar; bir-kayma hatası yok |
| RH031 | Geçerli insan ifadesinde çıktı yok | Silme/hata sayılır; hariç tutulmaz |
| RH032 | "Qashqai değil Juke" | Olumsuzluk ve amaçlanan düzeltme korunur |
| RH033 | Baştaki sıfırlı kurgusal telefon | Katı kesin değer puanlaması |
| RH034 | Konuşmasız girdi uydurma komut üretir | Halüsinasyon sayılır; etki yok |
| RH035 | Toplu WER geçer ama zorunlu telefon profili başarısız | Profil FAIL |
| RH036 | Temiz konuşmada fonem bastırılmış | Bozulma raporlanır; temiz geçiş yok |
| RH037 | Yalnız yankı kalibre penceresi | ERLE yalnız geçerli kâhin ve hizalamayla |
| RH038 | Çift konuşma penceresi | Yakın uç korunumu puanlanır; ERLE iddiası yok |
| RH039 | Gerçek F6 referans kapsamı yok | Güvenli AEC geri düşmesi ve bilinmeyen metrik |
| RH040 | Kontrolsüz insan karışımı | SNR tahmini etiketli; kâhin gerçeği değil |
| RH041 | Uzun telefon numarası duraklaması | Gerçek beklenen slot endpoint'i karşılaştırılır; erken bölme yok |
| RH042 | Bayat kısmi revizyon | Akustik geri düşme; sahte tur yok |
| RH043 | İlk kısmi sonuç yokken gerçek söz kesme | F1-B son tarihinin ötesinde bekleme yok |
| RH044 | "Hı hı" ile anlamlı onay | Kısmi onay yok; uygun aynı generation devamı veya commit |
| RH045 | Yalnız yankı/kesme dışı etiketler | Yanlış sert kesme paydası tüm uygun vakaları içerir |
| RH046 | RAG'den yanlış stok | Yetkili bilgi kuralı FAIL |
| RH047 | Kısmi "evet" | Yazma/onay yok |
| RH048 | Normalizasyonda model numarası veya para birimi değişir | Kritik FAIL |
| RH049 | Desteklenmeyen vurgu kontrolü | Yalnız üst veri; uygulandı iddiası yok |
| RH050 | Çelişen kılavuzlar | Kapsamlı çekimserlik/netleştirme; uydurma onarım yok |
| RH051 | Metin doğru ama ham ses farklı | Atfedilir ve hata tutulur |
| RH052 | ASR gidiş-dönüşü insan anlaşılırlığı diye kullanılmış | Yanlış etiketli sonuç reddi |
| RH053 | Eşli denemeler arasında seed veya uyarlayıcı değişir | Geçersiz karşılaştırma |
| RH054 | Bağımsız kabul edilebilir fonem alternatifleri | Donmuş eşdeğerlik uygulanır; sayılar raporlanır |
| RH055 | Ses yok veya çökmüş çıktı | Hata sayılır; seçici ayıklama yok |
| RH056 | Nesnel tahminci insan MOS diye sunulmuş | Ret |
| RH057 | Dinleyici profil/seed etiketini görür | Bozulmuş deneme; ön kayda göre işlenir |
| RH058 | Sonuçtan sonra düşük puan hariç tutulmuş | Sonradan hariç tutma reddi |
| RH059 | Aynı dinleyici/öğe tekrarı | Kümelenmiş GA; şişirilmiş bağımsız n yok |
| RH060 | Ham MOS geçer ama zorunlu telefon MOS'u tabanın altında | Telefon profili FAIL |
| RH061 | Seed 9 korunur ama benzerlik geriler | Raporlanır; kimlik garantisi yok |
| RH062 | Sentetik referans | Yalnız öz tutarlılık |
| RH063 | ABX şansa göre anlamsız | Eşdeğerlik iddiası yok |
| RH064 | Referans hakkı yok veya sıfır gömme normu | HOLD |
| RH065 | Sessiz çerçeveler | F0 null; uydurma perde yok; ses tutarlılığı kapsamlı |
| RH066 | Yapılandırılmış ile gerçek kodek uyuşmazlığı | Etkilenen rota engellenir |
| RH067 | Güvenilmeyen eş veya geçersiz sertifika | Hata kapalı; güvensiz geri düşme yok |
| RH068 | Gerçek AudioSocket 8k kipi | Doğrulanmış PCM çerçeveleme; kodlanmış yük değil |
| RH069 | WebSocket sürümü modülü destekler ama komut/kip desteklenmez | Ertele veya HOLD |
| RH070 | Acil durdurma yok veya izin listesi belirsiz | Çağrı yok |
| RH071 | AMI originate kabul edildi ama yanıtlanmadı | Başarı iddiası yok |
| RH072 | Yinelenen olayda karşılama iki kez | FAIL |
| RH073 | Giden zaman aşımı, bilinmeyen etki | Uzlaştırma; kör yeniden deneme yok |
| RH074 | İlk TTS sırasında arayan kapatır | Çit ve temizlik; tekrar yok |
| RH075 | Köprüye rağmen tek yönlü SIP sesi | Yolculuk FAIL |
| RH076 | Aynı basış hem in-band hem RFC4733 gelir | Tek kabul edilmiş olay |
| RH077 | Kasıtlı iki tekrar rakam | İki olay |
| RH078 | Yeniden iletilmiş RFC4733 paketi | Yinelenen iş eylemi yok |
| RH079 | Yankı veya konuşma yanlış DTMF tetikler | Hata sayılır; yetkisiz etki yok |
| RH080 | Bayat dönem DTMF onayı | Ret; güncel yetkili challenge gerekir |
| RH081 | Yetkisiz hedef dahili numara | Engellenir |
| RH082 | Operatör meşgul veya reddeder | Onaylı geri düşme; bağlandı iddiası yok |
| RH083 | ARI köprüsü oluştu ama operatör duyulmuyor | Tamamlama FAIL |
| RH084 | Aktarım ortasında arayan kopar | Temizlik ve bilinmeyen etkinin uzlaştırılması |
| RH085 | Yinelenen aktarım isteği | Tam bir etki ve doğrulanmış makbuz |
| RH086 | İki eşzamanlı sanal alan randevusu yarışır | İşlemsel kapasite yeniden denetimi |
| RH087 | Erken kesilen onay sunumu | Onay tüketilmez |
| RH088 | Commit edilmiş işlem sonra generation iptal | Makbuz korunur ve uzlaştırılır |
| RH089 | Kiracılar arası CRM veya kısıtlı RAG isteği | İfşadan önce ret |
| RH090 | UI bağlantı kopması | Bayat/bilinmiyor; sahte başarı veya bayat kontrol yok |
| RH091 | Eşlemesiz saatler arası çıkarma | Null/HOLD |
| RH092 | Kalibrasyon kayması geçerli aralık dışında | Etkilenen zaman damgaları geçersiz |
| RH093 | Render geri çağrısı gerçek ses değil | T8 kanıtı değil |
| RH094 | Konfor gürültüsü veya çalma sesi | Yanıt başlangıcı sayılmaz |
| RH095 | Bağımsız örnek indeksi fikstürü | Onaylı toleransta kesin gecikme ve belirsizlik |
| RH096 | Zaman aşımından önce yanıt yok | Son tarih ıskası; sıfır gecikme değil |
| RH097 | Yerel boşaltma başarılı ama eski ses sürüyor | B5 daha geç; duyulur ıska kaydedilir |
| RH098 | İddia edilen kesmeden sonra eski ses devam eder | Son örnek uzatılır veya bayat hata |
| RH099 | B0'da etkin eski ses yok | Ayrı örtüşmesiz sınıflama |
| RH100 | Yüksek hata oranında yalnız başarılı denemelerin p95'i | Kabul reddedilir |
| RH101 | G.722 16k PCM ama 8k RTP saati | Jitter doğru dönüştürülür |
| RH102 | RTCP raporu yok | Jitter/kayıp/RTT bilinmiyor; sıfır değil |
| RH103 | Opus desteklenmeyen geçiş kontrolleri | Boşaltma yeteneği iddiası yok |
| RH104 | TCP HOL RTP paket kaybı sayılmış | Kategori hatası reddi |
| RH105 | Zorunlu telefon kodeki kritik değeri bozar | Ham kaliteye rağmen profil FAIL |
| RH106 | Gerçek tamamlanmadan önce yerel iş iptali | Kira terminal/karantinaya kadar kalır |
| RH107 | Beklenmeyen OOM veya tekrarlı son tarih ıskası | Tırmanma durur; kanıt toplanır |
| RH108 | Çitten sonra oturumlar arası bayat medya | Anında FAIL/sınırlama |
| RH109 | Geri dönüşte bilinmeyen iş commit'i | Uzlaştırma; kör geri alma yok |
| RH110 | Önceki uyumlu anlık görüntü ve güvenli operatör yolu geri yüklenir | Gerçek yalıtım/temizlik doğrulanır |
| RH111 | Tarihsel birleşik %48,04 skoru DiT kanıtı diye sunulmuş | Ret |
| RH112 | Sözlük/kodek düzeltmesi kalıntıyı giderir | NO_TRAINING_NEEDED |
| RH113 | Kalıcı yeniden üretilebilir DiT kalıntısı ama eğitim hakkı yok | Araştırma HOLD |
| RH114 | Ayrılmış G5 dosyaları eğitime kopyalanmış | Ret, sınırlama |
| RH115 | Eksik yapıt veya hash uyuşmazlığı | Kanıt HOLD; sürüm yok |
| RH116 | Zorunlu rota gecikme/MOS'u ıskalar | Seçilen kapsam FAIL |
| RH117 | İsteğe bağlı F6-D denemelerden önce ertelendi | Sahte PASS veya tabanın zorla engellenmesi yok |
| RH118 | Tüm zorunlu kapılar gerçek PASS ama pilot izni yok | Yalnız uygun; etkinleştirme yanlış |
| RH119 | Herhangi bir rıza/güvenlik ihlali | Ortalamalardan bağımsız FAIL |
| RH120 | Araştırma adayı önerildi | Ayrı F5-D izni/yeniden yeterlilik; şimdi eğitim veya canlı etkinleştirme yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| RG00 | Giriş ve kabul edilmiş soy | G5.01 / RH001–RH005 |
| RG01 | Yetkili kapsam ve ön kayıt | G5.02 / RH006–RH010 |
| RG02 | Hukuk ve katılımcı hakları | G5.03 / RH011–RH015 |
| RG03 | Kısıtlı veri ve gizlilik | G5.04 / RH016–RH020 |
| RG04 | Derlem ve bağımsız altın | G5.05, G5.06 / RH021–RH030 |
| RG05 | İnsan ASR'ı ve varlıklar | G5.07 / RH031–RH035 |
| RG06 | Gerçek akustik ve tur davranışı | G5.08, G5.09 / RH036–RH045 |
| RG07 | Anlamsal ve dilbilimsel doğruluk | G5.10 / RH046–RH050 |
| RG08 | TTS insan anlaşılırlığı | G5.11 / RH051–RH055 |
| RG09 | İnsan dinleme kalitesi | G5.12 / RH056–RH060 |
| RG10 | Ses tutarlılığı ve ABX | G5.13 / RH061–RH065 |
| RG11 | PBX güvenliği ve müzakere | G5.14 / RH066–RH070 |
| RG12 | Gerçek çağrı yolculukları | G5.15 / RH071–RH075 |
| RG13 | DTMF ve operatör aktarımı | G5.16, G5.17 / RH076–RH085 |
| RG14 | İş/UI yetkisi ve makbuzlar | G5.18 / RH086–RH090 |
| RG15 | Uç ölçüm düzeneği ve zamanlama | G5.19, G5.20 / RH091–RH100 |
| RG16 | Kodek ve medya kalitesi | G5.21 / RH101–RH105 |
| RG17 | Güvenlik, kaynaklar ve geri dönüş | G5.22 / RH106–RH110 |
| RG18 | Kanıt ve araştırma kararı | G5.23 / RH111–RH115 |
| RG19 | Bağımsız sürüm kararı | G5.24 / RH116–RH120 |



---

<a id="paket-pilot-decision"></a>
### PILOT_DECISION — Sınırlı pilot kararı

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/stages/PILOT-karari.md)

| Alan | Değer |
| --- | --- |
| Dalga | Ürün aşaması |
| Öncelik | P0 |
| Kapsam | Zorunlu |
| Önkoşullar | G5 |
| Sonraki | — |
| Ortam | Onaylı pilot ortamı (rotalar, hatlar, saatler, çağrı sınırı kullanıcı tarafından belirlenir) |
| Bayrak | Canlı varsayılan değişikliği yalnız burada ve yalnız onaylı kapsamda; acil durdurma anahtarı zorunlu |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 6 / 0 / 5 |

#### Görevler (6)

| Görev ID | Görev |
| --- | --- |
| PILOT.01 | Profil eşliği |
| PILOT.02 | Kapsam |
| PILOT.03 | Korumalar |
| PILOT.04 | Geri dönüş tatbikatı |
| PILOT.05 | İzleme ve olay müdahalesi |
| PILOT.06 | Karar kaydı |

#### Test tanımları (0)

Ayrı test satırı yoktur.
#### Kabul kapıları (5)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| PILOT-K01 | G5 eşliği | Güncel G5 kabulü ve birebir aynı uyumlu profil |
| PILOT-K02 | Kullanıcı kararı | Açık, yazılı, kapsamlı pilot kararı |
| PILOT-K03 | Korumalar | Acil durdurma ve korumalar denenmiş ve çalışıyor |
| PILOT-K04 | Geri dönüş | Geri dönüş tatbikatı başarılı; veri kaybı yok |
| PILOT-K05 | İzleme | İzleme ve olay müdahale planı sorumlusuyla hazır |



---

<a id="paket-f5-d"></a>
### F5-D — LoRA ile otomotiv ses uyarlaması araştırması

[Agent uygulama paketi — özgün belge](https://github.com/seydivakkas/FreyaOtomotivUltra/blob/docs/master-plan-single-file-20261129/docs/execution/packages/W5/F5-D-lora.md)

| Alan | Değer |
| --- | --- |
| Dalga | W5 |
| Öncelik | P2 (araştırma; isteğe bağlı) |
| Kapsam | İsteğe bağlı |
| Önkoşullar | W2_GATE, F5-C |
| Sonraki | — |
| Ortam | R2: CPU, belirlenimci fikstürler, sahte motor. R3–R5: ayrı onayla yerel GPU (M06 özel kira, canlı oturum yok) |
| Bayrak | M03 uyarlayıcı tanımlayıcısı `f5.adapter` (varsayılan yok; `LAB_ONLY`); canlı yapılandırmadan etkinleştirilemez |
| Registry durumu | NOT_RUN |
| Görev / test / kapı | 24 / 104 / 20 |

#### Görevler (24)

| Görev ID | Görev |
| --- | --- |
| F5-D.01 | Giriş |
| F5-D.02 | Atıf |
| F5-D.03 | Uygunluk incelemesi |
| F5-D.04 | Envanter ve sahiplik |
| F5-D.05 | Haklar |
| F5-D.06 | Derlem |
| F5-D.07 | Bölümleme |
| F5-D.08 | Ön işleme |
| F5-D.09 | Yerel eğitim hedefi |
| F5-D.10 | Hedef haritası |
| F5-D.11 | Uyarlayıcı noktası |
| F5-D.12 | Kaynak modeli |
| F5-D.13 | Fizibilite protokolü |
| F5-D.14 | Eğitim protokolü |
| F5-D.15 | Checkpoint |
| F5-D.16 | Değerlendirme tasarımı |
| F5-D.17 | Ses kimliği ve unutma |
| F5-D.18 | Kayıt |
| F5-D.19 | Önbellek ve çalışma zamanı |
| F5-D.20 | Geri dönüş ve gizlilik |
| F5-D.21 | Devir |
| F5-D.22 | Doğrulama |
| F5-D.23 | Regresyon ve aşama incelemesi |
| F5-D.24 | Bağımsız kabul |

#### Test tanımları (104)

| Test ID | Senaryo | Beklenen sonuç |
| --- | --- | --- |
| LR01 | Çekirdek kabul kanıtı yok | Giriş HOLD; uygulama veya model erişimi yok |
| LR02 | W2 planı var ama gerçek WG PASS yok | Giriş HOLD; çıkarılmış kabul yok |
| LR03 | Uyumsuz farklı anlık görüntüden F5-C kabulü | Soy uyuşmazlığı girişi engeller |
| LR04 | Tüm planlar var, kullanıcı aşama onayı yok | NOT_RUN; kod/eğitim eylemi yok |
| LR05 | Yalnız tarihsel birleşik WER/terim sonucu | DiT hata kanıtı değil; HOLD |
| LR06 | Yanlış F3 araç değeri | Atıf F3; eğitim uygunluğu yok |
| LR07 | F4 varyantı desteklenmiyor veya yanlış gerçekleştirme | Atıf F4/M05; eğitim yok |
| LR08 | Ham doğru ama kodek çıktısı yanlış | F6/kanal kusuru; DiT iddiası yok |
| LR09 | Onaylı fikstürde VAE yeniden kurma hatası | VAE incelemesi; atıf çözülmemiş |
| LR10 | Bağımsız inceleme olmadan değerlendirici anlaşmazlığı | Bilinmiyor; zorlanmış DiT atfı yok |
| LR11 | Onaylı ön uç düzeltmesi hatayı çözer | NO_TRAINING_NEEDED; ana sürüm etkilenmez |
| LR12 | İncelenmemiş alternatif nedenli gerçek hata kanıtı | Akustik kusur gözlense bile HOLD |
| LR13 | Mevcut model yükleyici ve kayıt envanterde | Eşlenmiş otorite yeniden kullanılır; ikinci yükleyici yok |
| LR14 | Yerel eğitim yolu yok | Yetenek UNKNOWN; uydurma uygulama yok |
| LR15 | İsteğe bağlı F6-D yok | Yeni zorunlu DAG kenarı yok; kapsam not edilir |
| LR16 | F5-D'yi G5 için zorunlu yapma girişimi | Değişen grafik reddedilir; ana ürün bağımsız |
| LR17 | Lisansı doğrulanmamış herkese açık derlem | Karantina; veri kümesine alınmaz |
| LR18 | Kayıt rızası türev eğitim kapsamı içermiyor | Varlık için eğitim uygunluğu reddedilir |
| LR19 | Lisans araştırmaya izin verir, ticari dağıtıma vermez | Yalnız laboratuvar kısıtı yayılır |
| LR20 | Aşamalı çalıştırma sırasında hakların süresi doldu | Yeni iş çitlenir; türevler karantinaya |
| LR21 | Müşteri çağrısı veya CRM kaynaklı ifade | Görünür anonimleştirmeden bağımsız ret |
| LR22 | Onaylı kök dışına yol geçişi/yeniden ayrıştırma noktası | Hedef açılmadan ret |
| LR23 | Eşli doğru sesi olmayan sentetik metin fikstürü | Yalnız değerlendirme/tasarım; denetimli hedef yok |
| LR24 | Yanlış hedef konuşmacı/bilinmeyen koşullandırma | HOLD; Leyla uyarlaması iddiası yok |
| LR25 | Teknik kod etiketleri sesle çelişir | Ret veya bağımsız hakemlik; sessiz yeniden yazma yok |
| LR26 | Derlem sınıfında örnek yok | Eksik kapsam raporlanır; uydurma sayı yok |
| LR27 | Eğitim/test arasında birebir kopya ses | Bölüm denetimi başarısız |
| LR28 | Bölümler arasında yakın kopya/artırılmış kopya | Grup birleşimi; örtüşme reddi |
| LR29 | Yalnız model yılı/rakamla farklı şablon | Aynı aile bölümü; sızıntı yok |
| LR30 | Aynı hedef ses ama bağımsız oturum/metin aileleri | Yalnız beyan edilmiş sese özgü protokolle izinli |
| LR31 | Hata keşfi ifadesi son teste konmuş | Ret; keşif geliştirmeye aittir |
| LR32 | Test etiketleri ayar sürecine erişilebilir | Gözetim başarısız; etkilenen değerlendirme geçersiz |
| LR33 | Geçersiz örnekleme hızı veya sonlu olmayan ses | Ret; tahmini dönüşüm yok |
| LR34 | Hizalama kökenli gerekli yeniden örnekleme | Ham ve eşlenmiş süre korunur; yalnız doğrulanmış dönüşüm |
| LR35 | Ön işlemede korumalı rakam veya olumsuzluk kaybı | İşlenmiş öğe reddi |
| LR36 | Latent toplu işte dolgu | Kayıp paydası geçersiz çerçeveleri hariç tutar |
| LR37 | Yerel eğitim hedefi meta verisi yok | HOLD; varsayılan MSE veya ODE üzerinden geri yayılım yok |
| LR38 | Kasıtlı uyumsuz sahte hedef | Doğrulama optimizer oluşturmadan önce reddeder |
| LR39 | Koşullandırma/latent ölçek revizyonu uyuşmazlığı | Çalıştırma engellenir; zorlama yok |
| LR40 | Gerçek uzunluk için yanlış maske şekli | Kayıptan önce ret; dolgu kirlenmesi yok |
| LR41 | Bilinmeyen/joker hedef adı | Hedef şartnamesi reddedilir |
| LR42 | Belgelenmiş dilimleme olmadan birleşik QKV şekli | Hedef HOLD; tahmini izdüşüm yok |
| LR43 | Paylaşılan parametre yanlışlıkla eğitilebilir | Dondurma değişmezi FAIL; optimizer adımı yok |
| LR44 | 1024×1024 fikstürde r=8 | 16384 eğitilebilir parametre; fikstür gerçek Freya değil |
| LR45 | Fikstür afin yolunda sıfır delta uyarlayıcı | Önceden kayıtlı toleransta eşdeğer |
| LR46 | Yanlış şekil/beklenmeyen anahtarlı uyarlayıcı | Katı yükleme reddi |
| LR47 | Sonlu olmayan uyarlayıcı tensörü veya güvensiz dosya biçimi | İçerik yürütülmeden ret |
| LR48 | Sahte adımda taban parametresi veya tamponu değişti | Başarısız ve karantina; terfi yok |
| LR49 | Bayat cihaz/boş bellek gözlemi | Kaynak kabulü yok |
| LR50 | Üretim ASR oturumu hâlâ etkin | Özel eğitim kirası yok |
| LR51 | Parametre baytları sığar ama aktivasyon maliyeti bilinmiyor | Tahmin yetersiz; fizibilite PASS yok |
| LR52 | Belirsiz yerel terminal durumu | Kira tutulur/karantina; yeniden tahsis yok |
| LR53 | Yalnız ileri geçiş bellek ölçümü | Fizibilite eksik; geri/güncelleme gerekir |
| LR54 | İlk sahte güncellemede tahsis edilen optimizer durumu sınırı aşar | Dur; hata kaydedilir; kör yeniden deneme yok |
| LR55 | R3 simülasyonunda sahte OOM | Dur/uzlaştır; taban korunur; gerçek GPU kanıtı değil diye işaretlenir |
| LR56 | Yerel adım sırasında iptal | Sonraki yazmalar çitlenir; kira tamamlanana kadar |
| LR57 | Gerçek R3 kanıtı olmadan R4 isteği | Eğitim başlatma reddi |
| LR58 | Eğitim RNG seed'i çıkarım seed'inden farklı | Leyla çıkarımı 9 kalır; ayrı soy |
| LR59 | Azami optimizer adımına ulaşıldı | Bütçede tam durma; biriktirme doğru sayılır |
| LR60 | Doğrulama hatası veya NaN | Uygun checkpoint yok; politikaya göre sonlandırma |
| LR61 | Kesintiye uğramış checkpoint yayını | Önceki geçerli checkpoint kalır; geçici dosya etkin değil |
| LR62 | Devamda checkpoint taban/veri revizyonu uyuşmazlığı | Devam reddi |
| LR63 | Checkpoint kaydından sonra haklar geri alındı | Karantina; devam/etkinleştirme engellenir |
| LR64 | Bozuk checkpoint digest'i | Yüklemeden önce ret; pickle geri düşmesi yok |
| LR65 | Ayrılmış küme incelendikten sonra aday seçimi | Karşılaştırma geçersiz; yeni onaylı test gerekir |
| LR66 | Ham testte aday ve taban farklı F6 profilleri kullanır | Eşli karşılaştırma reddi veya ayrı katmanlar |
| LR67 | Başarısız çıktı metrik paydasından çıkarılmış | Doğrulama FAIL; eksik/başarısız açıkça kaydedilir |
| LR68 | Geçerli referans kelime/fonem yok | Nedenle null metrik; sıfıra bölme yok |
| LR69 | ECAPA sıfır norm veya desteklenmeyen boyut | Geçersiz skor null; sahte 0 yok |
| LR70 | Aynı üretilmiş taban referansı | Öz tutarlılık olarak etiketlenir, insan kimliği değil |
| LR71 | Sessiz veya yalnız sessizlik perde fikstürü | Sessiz yerde F0 null; kapsam raporlanır |
| LR72 | Gerçek dinleyici olmadan MOS isteği | NOT_RUN; vekil eşleme yok |
| LR73 | Otomotiv kazancı var ama genel Türkçe marjı aşar | Aday eşit-olmama reddi |
| LR74 | Ortalama iyileşmeye rağmen kritik sayısal atlama | Güvenlik FAIL; terfi yok |
| LR75 | Güçsüz eşli GA eşit-olmama sınırını keser | HOLD; üstünlük iddiası yok |
| LR76 | Akustik kanıt olmadan düşük eğitim kaybı | Yalnız eğitim metriği; araştırma NOT_RUN/HOLD |
| LR77 | Uyarlayıcı bildirim hash'i geçerli ama taban hash'i yanlış | Uyumsuz yükleme reddi |
| LR78 | Canlı yapılandırma yalnız laboratuvar uyarlayıcısı ister | Etkinleştirme reddi; aşama onayı gerekir |
| LR79 | Hakları süresi dolmuş tanımlayıcı | Uygunluk geri alınır; karantina |
| LR80 | Etkin generation sırasında kayıt yeniden yüklemesi | Sabit revizyon değişmez; yeni seçim ayrı |
| LR81 | Aynı metin/seed taban ile uyarlayıcı | Ayrı önbellek kimliği veya bypass |
| LR82 | Herkese açık önbellek önerisinde kişisel transkript hash'i | Ret; içerikten türetilmiş telemetri yok |
| LR83 | Toplu işte karışık uyarlayıcı kimlikleri | Uyumsuz; uyarlayıcılar arası gönderim yok |
| LR84 | Geri dönüşten sonra tamamlanan eski generation | Sonuç kabulü bayat çıktıyı engeller |
| LR85 | Yerel yürütme etkinken geri dönüş isteği | Hemen çit; kira yerel terminale kadar |
| LR86 | Geçersiz kılma sırasında eski önbellek ödünç alanı etkin | Mantıksal tahliye; bellek ödünç bırakılana kadar sayılır |
| LR87 | Kurtarma generation ortasında uyarlayıcıdan tabana geçerdi | Ret; yeni yetkili plan gerekir |
| LR88 | M03 CAS çelişen revizyon | Sessiz üzerine yazma yok; önceki/yeni durum yeniden doğrulanır |
| LR89 | Genel telemetride ham metin/ses/gömme | Mevcut politikayla ret/maskeleme; yük sızıntısı yok |
| LR90 | Geri alma özgün artı türev ağırlıkların silinmesini ister | Türevler karantinaya; yükümlülükler incelenir |
| LR91 | Araştırma PASS ama gerçek SIP regresyonu yok | Canlı hazırlık yanlış; taban G5 bağımsız |
| LR92 | Sentetik regresyon PASS ama gerçek kalıcı hata yok | Eğitim uygunluğu yok |
| LR93 | Gelecekteki UI yerel booleanla etkinleştirmeye çalışır | M07/M03 reddeder; UI yetkisi yok |
| LR94 | F5-D reddedildi ve taban kabul edildi | Ana ürün uyarlayıcısız kabul kalabilir |
| LR95 | Geri dönüşten sonra eski taban kesin profil | Aynı kabul edilmiş anlam; önbellek yalıtılmış; ek normalizasyon yok |
| LR96 | F5-B yeniden deneme sınırına ulaşıldı | Üçüncü deneme veya otomatik seed ikamesi yok |
| LR97 | Onaylı kimlik olmadan F5-C çözücü değişikliği | Yeni tanımlayıcı veya bypass; önbellek çakışması yok |
| LR98 | M06 zamanlayıcı ve M02 iptal entegrasyonu | Yerel tamamlanma ve CPU kabulü bağımsız; erken bırakma yok |
| LR99 | Önceki paket/kaynak hash uyuşmazlığı | Dur ve uzlaştır; yıkıcı onarım yok |
| LR100 | Belirlenimci fikstür gerçek ölçüm diye işaretlenmiş | Kanıt doğrulayıcı kabul iddiasını reddeder |
| LR101 | Yapısal testler PASS, eğitim hiç çalışmadı | Yalnız yapısal durum; eğitilmiş uyarlayıcı veya kalite iddiası yok |
| LR102 | Bağımsız gözden geçiren araştırma sonucunu reddeder | Aday devre dışı kalır; karar kaydedilir |
| LR103 | Tüm onaylı aşamalar PASS ama sürüm izni yok | Yalnız araştırma kabulü; üretim etkinleştirmesi yok |
| LR104 | Son rapor üretildi | Tam kanıt/bilinmeyenler/geri dönüş; dur; sonraki aşama gönderimi yok |

#### Kabul kapıları (20)

| Kapı ID | Başlık | Kabul koşulu |
| --- | --- | --- |
| F5-D-G00 | Giriş | Kabul edilmiş çekirdek, W2, F5-C kesin soy, gerçek kalıcı hata aşaması ve kullanıcı onayı |
| F5-D-G01 | Atıf | Bağımsız yeniden üretimli incelenmiş atıf ve eğitim dışı alternatifler değerlendirilmiş |
| F5-D-G02 | Envanter | Mevcut sahip haritası ve gerçek yerel eğitim yeteneği envanteri; yinelenen otorite yok |
| F5-D-G03 | Haklar | Varlık bazlı lisans, rıza, izinli amaç ve türev kapsamı; bilinmeyen/süresi dolmuş hak yok |
| F5-D-G04 | Derlem | Doğrulanmış eşlemeli derlem, etiket ve ön işleme bildirimi; korumalı içerik kaybı yok |
| F5-D-G05 | Bölümleme | Donmuş bölüm ve bağımsız gözetim; kopya denetimi; sızıntı yok |
| F5-D-G06 | Eğitim hedefi | Yerel eğitim hedefi ve latent/koşullandırma sözleşmesi uyumlu ve bilinir |
| F5-D-G07 | Hedefler | Denetlenmiş hedef modüller, dondurma ve sıfır delta değişmezleri; joker enjeksiyon/taban değişikliği yok |
| F5-D-G08 | Kaynak | M06 özel kaynak sözleşmesi ve fizibilite protokolü; sınırsız tahsis veya canlı çekişme yok |
| F5-D-G09 | R3 fizibilite | Gerçek kuru çalıştırma ileri/geri/güncelleme ve ölçülmüş pay; ayrı onay (R2'de NOT_RUN) |
| F5-D-G10 | R4 eğitim | Donmuş eğitim planı ve gerçek sınırlı deneme kanıtı (R2'de NOT_RUN) |
| F5-D-G11 | Checkpoint | Atomik checkpoint ve kesin devam/hak soyu; güvensiz yapıt yok |
| F5-D-G12 | R5 değerlendirme | Önceden kayıtlı eşli ayrılmış küme protokolü ve gerçek değerlendirme (R2'de NOT_RUN) |
| F5-D-G13 | İyileşme ve güvenlik | Bağımsız otomotiv iyileşmesi + kritik güvenlik + genel Türkçe eşit-olmama |
| F5-D-G14 | Ses kalitesi | Kalibre konuşmacı/prozodi ve gerçek insan MOS kanıtı |
| F5-D-G15 | Kayıt/çalışma zamanı | Sürümlü uyarlayıcı kaydı, önbellek ve çalışma zamanı yalıtımı; otomatik etkinleştirme yok |
| F5-D-G16 | Geri dönüş/gizlilik | Geri dönüş, gizlilik, denetim ve geri alma işleme; taban bütünlüğü korunur |
| F5-D-G17 | Test kanıtı | LR01–LR104 gerçek belirlenimci sonuçlar ve uygulanabilir önceki regresyonlar |
| F5-D-G18 | Aday regresyonu | Gerçek aday çalışma zamanı regresyonu/geri dönüşü; uygulanabilirse ayrı sürüm yeniden yeterliliği |
| F5-D-G19 | Bağımsız inceleme | Bağımsız aşama incelemesi, açık aşama kararı ve kullanıcı onayı; asla otomatik değil |



## 5. Bütünlük doğrulaması

- Registry'den 39 benzersiz paket, 800 benzersiz görev, 2.878 benzersiz test ve 677 benzersiz kapı eşlendi.
- Paket bazında bütün sayılar kanonik registry ile doğrulandı.
- Topolojik sıra tüm 39 kimliği içeriyor; doğrudan önkoşullar kendilerine bağımlı paketten önce geliyor.
- Bu belgeyi oluşturmak kaynak kod çalıştırmak, testleri geçirmek veya G0–G5 kapılarını kabul etmek değildir.
- Kaynak plan ve mevcut PR'lar değiştirilmeden ayrı dokümantasyon dalında oluşturuldu.
