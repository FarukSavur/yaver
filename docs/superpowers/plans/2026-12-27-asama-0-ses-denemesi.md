# Aşama 0: Ses Denemesi Planı

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Yaver'in seslendirme, yazıya çevirme ve uyanma motorlarını bu bilgisayarda ölçüp seçmek; sesi kullanıcıya seçtirmek.

**Architecture:** Atılacak Python betikleri depo dışında, `~/.cache/yaver-deneme/` içinde çalışır. whisper.cpp Docker'da derlenir, bilgisayarda çalıştırılır; böylece yönetici yetkisi gerekmez. Depoya yalnızca ölçüm sonucu ve güncellenen tasarım girer.

**Tech Stack:** Python 3.12 (`uv` sanal ortamı), pytest, FreyaTTS-small, pocket-tts-tr, whisper.cpp v1.9.6 (Vulkan), Silero VAD, PipeWire.

**Spec:** `docs/superpowers/specs/2026-12-27-yaver-design.md`

## Global Constraints

- Ses kaydı bilgisayardan çıkmaz, depoya girmez; aşama bitince kullanıcıya sorulup silinir.
- `sudo` kullanılmaz, sistem ayarı kalıcı değiştirilmez.
- İndirme en çok 15 GB. Başlamadan boyut söylenir ve izin alınır.
- İndirilen her modelin sürümü, SHA-256 özeti ve lisansı sonuca yazılır. Lisansı doğrulanamayan veya ticari kullanıma kapalı model aday olamaz.
- Hesap açılmaz. LiveKit ile eğitim ancak Görev 5 kalırsa ve kullanıcı hesabı kendisi açarsa gündeme gelir.

## Geçme ölçüleri

| Ölçü | Değer | Kaynak |
|---|---|---|
| Uyanma, müzik açık, 1 m | 20'de en az 18 | tasarım |
| Boşuna uyanma, 3 saat Türkçe konuşma | en çok 1 | tasarım |
| Dinlerken işlemci | tek çekirdeğin en çok %5'i | tasarım |
| Doğru anlaşılan komut | 20'de en az 18 | plan |
| 4 saniyelik sözü yazıya çevirme | en çok 0,8 sn | 2,5 sn'lik hedeften pay |
| İlk sesin çıkması, 8 kelimelik cümle | en çok 0,7 sn | 2,5 sn'lik hedeften pay |
| İki model birlikte ekran belleği | en çok 2,8 GB | boşta 3 GB kalıyor |

Claude'un yanıt süresi bu aşamada ölçülmez, Aşama 1'in işidir.

## Review Focus

- Türkçe büyük/küçük harf: "Işığı" ile "ışığı" aynı sayılmalı, "I" harfi "i" olmamalı → Görev 1.
- Rakam ve yazı: "yüzde 30" ile "yüzde otuz" yanlış sayılmamalı → Görev 1.
- "Ya ver şunu" uyandırmamalı, "Yaver, şunu ver" uyandırmalı → Görev 5.
- İlk çağrıda model yüklenmesi süreyi şişirir; ısınma ayrı ölçülmeli → Görev 2 ve 4.
- Bluetooth hoparlörün gecikmesi yankı engellemeyi bozabilir; kablosuz ve dahili çıkış ayrı denenmeli → Görev 3.

---

### Task 1: Ortam ve ölçü işlevleri

**Files:**
- Create: `~/.cache/yaver-deneme/olcu.py`, `~/.cache/yaver-deneme/test_olcu.py`

**Interfaces:**
- Produces: `sadelestir(metin: str) -> str`, `kelime_hatasi(beklenen: str, duyulan: str) -> float`, `uyandi_mi(yazi: str) -> bool`

- [ ] **Step 1:** Klasörü ve `uv venv --python 3.12` ortamını kur, `pytest` ekle.
- [ ] **Step 2: Başarısız testleri yaz**

```python
from olcu import sadelestir, kelime_hatasi, uyandi_mi

def test_turkce_harf():
    assert sadelestir("IŞIĞI Kıs, İyi!") == "ışığı kıs iyi"

def test_rakam():
    assert sadelestir("Sesi yüzde 30 yap") == "sesi yüzde otuz yap"

def test_hata_orani():
    assert kelime_hatasi("sesi kıs", "sesi kıs.") == 0.0
    assert kelime_hatasi("spotify aç", "spotify kapat") == 0.5

def test_uyanma():
    for s in ("Yaver, Spotify'ı aç", "Hey Yaver sesi kıs", "yaver"):
        assert uyandi_mi(s), s
    for s in ("Ya ver şunu", "Dün yaver geldi", "Yaverler toplandı", ""):
        assert not uyandi_mi(s), s
```

- [ ] **Step 3:** `pytest -q` çalıştır. Beklenen: `ModuleNotFoundError: olcu`.
- [ ] **Step 4:** Üç işlevi yaz. Küçültmede önce `I→ı`, `İ→i` değişir; 0-100 arası sayılar yazıya döner; hata oranı kelime düzeyinde Levenshtein uzaklığının beklenen kelime sayısına bölümüdür.
- [ ] **Step 5:** `pytest -q` çalıştır. Beklenen: `4 passed`.

### Task 2: Yaver'in sesi

**Files:**
- Create: `~/.cache/yaver-deneme/seslendir.py`; çıktı `ornek/<motor>-<n>.wav`, `seslendirme.json`

**Interfaces:**
- Produces: seçilen motorun adı; `seslendirme.json` alanları `motor, aygit, isinma_sn, ilk_ses_sn, gercek_zaman_orani, vram_mib`

- [ ] **Step 1:** İndirme boyutunu söyle, izin al. FreyaTTS-small'ı (733 MB ve PyTorch) kur; pocket-tts-tr'nin lisansını ve kurulumunu model kartından doğrula, uymuyorsa ele ve nedenini yaz.
- [ ] **Step 2:** Her motorla şu altı cümleyi üret:
  1. "Günaydın Faruk. Dün Tebeşir'de kalmıştın, açayım mı?"
  2. "Spotify'ı açtım, sesi yüzde otuza aldım."
  3. "Bilgisayarı kapatmamı istiyorsun. Onaylıyor musun?"
  4. "İnternete ulaşamıyorum."
  5. "Her sabah bu üçünü açıyorsun. Kendim açayım mı?"
  6. "Saat 14:45'te toplantın var, on dakika kaldı."
- [ ] **Step 3:** Isınmadan sonra beşer kez ölç, ortancayı yaz: ekran kartında ve işlemcide. `ilk_ses_sn`, tek seferde üreten motorda ilk cümlenin tamamlanma süresidir.
- [ ] **Step 4:** Örnekleri kullanıcıya gönder, sesi seçmesini iste. **Burada dur ve yanıtı bekle.** Hiçbiri beğenilmezse karar kullanıcıya döner.

### Task 3: Kullanıcının kayıtları ve yankı engelleme

**Files:**
- Create: `~/.cache/yaver-deneme/kaydet.py`, `yanki.conf`; çıktı `kayit/<kume>/<n>.wav` (16 kHz, tek kanal) ve `kayit/<kume>.json` (beklenen yazı)

**Interfaces:**
- Produces: kümeler `sessiz` (10 komut), `muzikli` (10 komut), `uyanma` (20 sesleniş, müzikli), `yaver_degil` (10 cümle)

- [ ] **Step 1:** `yanki.conf` ile PipeWire'ın `libspa-aec-webrtc` yankı engelleyicisini geçici bir süreçte aç. Doğrula: `wpctl status` çıktısında `Yaver Mikrofon` kaynağı görünür, süreç kapanınca kaybolur.
- [ ] **Step 2:** `kaydet.py` cümleyi ekranda gösterir, Enter ile kaydeder, tekrar seçeneği sunar. Komutlar tasarımdaki izin tablosunun her satırından en az bir örnek taşır. `yaver_degil` içinde "Ya ver şunu", "Ya verme boş ver", "Dün bir yaver gördüm" bulunur.
- [ ] **Step 3:** Kullanıcıyla kaydı yap: önce sessiz, sonra müzik açıkken bir metreden. Müzik önce dahili, sonra Bluetooth hoparlörden çalar, uyanma kayıtları ikiye bölünür.
- [ ] **Step 4:** Her kümede dosya sayısını ve sesin boş olmadığını (en yüksek genlik > 0,02) doğrula.

### Task 4: Yazıya çevirme

**Files:**
- Create: `~/.cache/yaver-deneme/Dockerfile`, `yaziya.py`; çıktı `yaziya.json`

**Interfaces:**
- Consumes: Görev 1'in işlevleri, Görev 3'ün `sessiz` ve `muzikli` kümeleri
- Produces: `cevir(wav: Path, model: str, aygit: str) -> tuple[str, float]`; seçilen model

- [ ] **Step 1:** whisper.cpp v1.9.6'yı `ubuntu:24.04` kapsayıcısında `-DGGML_VULKAN=ON` ile derle, ikiliyi dışarı al. Doğrula: bilgisayarda çalışınca günlükte NVIDIA aygıtı görünür.
- [ ] **Step 2:** `large-v3-turbo-q5_0` ve `small` modellerini indir, özetlerini yaz.
- [ ] **Step 3:** `whisper-server` ile dil `tr` olarak her kaydı çevir; ısınmayı ayrı, süreyi ve ekran belleğini kayıt başına ölç. Aynısını turbo ve small için işlemcide yap.
- [ ] **Step 4:** Kelime hatasını hesapla, "komut doğru mu" sütununu her satırı okuyarak elle doldur. Yanlışları sonuca örnekle yaz.
- [ ] **Step 5:** Seçilen seslendirme motoruyla birlikte yüklüyken ekran belleğini ölç.

### Task 5: Uyanma

**Files:**
- Create: `~/.cache/yaver-deneme/uyanma.py`; çıktı `uyanma.json`

**Interfaces:**
- Consumes: `uyandi_mi`, `cevir`, `uyanma` ve `yaver_degil` kümeleri

- [ ] **Step 1:** Hesapsız yolu kur: Silero VAD konuşma başını bulur, ilk 1,5 saniye `small` modelle yazıya çevrilir, `uyandi_mi` bakar.
- [ ] **Step 2:** `uyanma` kümesinde yakalananı, dahili ve Bluetooth için ayrı say. `yaver_degil` kümesinde uyanan her cümleyi yaz.
- [ ] **Step 3:** FLEURS Türkçe kayıtlarından 3 saatlik ses birleştir (lisansını doğrula), boşuna uyanmaları say.
- [ ] **Step 4:** Aynı 3 saatte VAD ve çevirinin toplam işlemci süresini ses süresine böl; ayrıca sessizlikte ölç. Süre tutmuyorsa çeviriyi ekran kartında dene.
- [ ] **Step 5:** Ölçü tutmazsa iki seçeneği kullanıcıya sun: LiveKit hesabıyla "Yaver" modeli eğitmek ya da uyanmayı "Hey Yaver" ile sınırlamak. **Burada dur ve yanıtı bekle.**

### Task 6: Sonuç ve karar

**Files:**
- Create: `docs/superpowers/olcum/2026-12-asama-0.md`
- Modify: `docs/superpowers/specs/2026-12-27-yaver-design.md` ("Ses", "Donanım" ve "Kabul ölçüleri")

- [ ] **Step 1:** Ölçüm belgesini yaz: geçme tablosu ile ölçülen değerler yan yana, model sürümü, özet, lisans, tutmayan ölçüler ve örnekleri. Kayıtların yazısı dışında kişisel bilgi girmez.
- [ ] **Step 2:** Tasarımda adayları seçilen motorlarla değiştir. Tutmayan ölçü varsa yeni değeri kullanıcıya sor, kendin gevşetme.
- [ ] **Step 3:** Ses kayıtlarını silmek için kullanıcıya sor, yanıtına göre `kayit/` klasörünü sil.
- [ ] **Step 4: Commit**

```bash
git add docs && git commit -m "docs: Aşama 0 ses ölçümleri ve seçilen motorlar" && git push
```
