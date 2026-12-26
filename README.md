# Arap Dilinde Geçişlilik ve İf‘âl Bâbı — Açık Veri Seti ve Dijital Ekler
### *Transitivity and Form IV (If‘āl) in Arabic: Open Lexical Dataset and Reproducible Digital Supplements*

**Yazar / Author:** Doç. Dr. Doğan FIRINCI  
**İlgili Eser / Monograph:** *Arap Dilinde Geçişlilik ve İf‘âl Bâbı: Kuram, Çift Çatılılık ve 185 Fiil Üzerinde Sözlük-Tabanlı Bir İnceleme*  
**Lisans / License:** CC BY 4.0 (Atıf şartıyla açık akademik erişim)  
**Veri Kaynağı / Lexical Source:** *Mu‘cemü’l-Ġanî ez-Zâhir* (`4.581` sülâsî mücerred × `992` if‘âl fiili tam taraması)

---

## 1. Araştırma ve Veri Seti Özeti

Bu depo, ilgili monografide sunulan tüm nicel tabloların (`Tablo 1–11`), çapraz analizlerin, istatistiksel testlerin ve tersine dizinlerin (`EK 4.1` ve `EK 4.2`) **%100 tekrarlanabilir (*reproducible*)** ve dış denetime açık dijital eklerini içermektedir.

### Deterministik Eleme Hunisi (`Tablo 1`)
* **Başlangıç Evreni:** `4.581` sülâsî mücerred fiil (`2.844` kök) ve `992` if‘âl (`أَفْعَلَ`) fiil maddesi (`972` kök).
* **1. Eleme (Sülâsî Karşılığı Yok / İġnâ):** `-70` madde → `922` fiil.
* **2. Eleme (Çok Bâblı / Eşsesli / Yalnızca Meçhul Sülâsî):** `-517` madde (`427` çok bâblı + `89` aynı bâbda eşsesli + `1` meçhul) → `405` tek maddeli–tek bâblı ma‘lûm sülâsî–if‘âl çifti.
* **3. Eleme (Tek Çatılı ve Meçhul İf‘âl):** `-220` madde (`169` salt müteaddî + `48` salt lâzım + `3` meçhul) → **`185` çift çatılı (`لازمتع`) if‘âl fiili** (`184` tekil kök; `1.493` anlam birimi = `712` sülâsî + `781` if‘âl).

### Temel Doğrulanmış Nicel Bulgular (Kitap ile %100 Eşitlenmiş Nihai Değerler)
* **Doğrudan Geçişlilik Kayması (`Tablo 8`):** Sülâsî mücerredde **`%35,1`** (`250/712`) olan doğrudan müteaddîlik, if‘âl bâbında **`%53,1`**’e (`415/781`; `+18,0` puan) yükselmektedir:
  * `2×2` Pearson Ki-Kare: $\chi^2(1, N = 1.493) = 48,99$, $p < 0,0001$, Cramér’s $V = 0,181$, $OR = 2,10$ (`%95 GA: 1,70–2,58`).
  * `5×2` Tam Çatı Dağılımı: $\chi^2(4, N = 1.493) = 52,03$, $p < 0,0001$, Cramér’s $V = 0,187$.
* **Doğrudan Nesnesiz İf‘âl Payı (`Tablo 8`):** İf‘âl anlamlarının **`%46,9`**’u (`366/781` = `194` salt lâzım `[%24,8]` + `172` yalnızca harf-i cerle müteaddî `[%22,0]`) doğrudan mansûb mef‘ûlün bih almamaktadır.
* **Harf-i Cer Dağılımı (`Tablo 9`, $n = 172$):** `بِـ` (`56`; `%32,6`), `فِي` (`39`; `%22,7`), `عَلَى` (`32`; `%18,6`), `لِـ` (`14`; `%8,1`), `إِلَى` (`13`; `%7,6`), `مِنْ` (`10`; `%5,8`), `عَنْ` (`8`; `%4,7`). İlk üç edat toplamın `%73,8`’ini oluşturur.
* **15 Semantik İşlev Dağılımı (`Tablo 10` & `EK 4.1`, $n = 781$):** **Ta‘diye** `285` anlam (**`%36,5`**) ile en büyük tekil kategori iken, **`%63,5`**’lik çoğunluk (`496` anlam) *İzhâr ve İbrâz* (`99`), *Sayrûret / İsimden Türetim* (`82`), *Kesret ve Mübâlağa* (`72`), *Sayrûret / İzhâr* (`52`), *Taḍmîn* (`40`), *Temkîn ve İ‘tâ* (`40`), *Mücerrede Muvâfakat* (`36`), *Duhûl* (`26`), *Selb ve İzâle* (`18`), *İstihkâk ve Haynûnet* (`14`), *Vicdân / Musâdefe* (`9`) ve *Mutâvaat / Şâz Lâzımlaşma* (`8`) kategorilerine dağılmaktadır.
* **Sülâsî Bâb × İf‘âl Ta‘diye (`Bölüm 2.4.2`):** $\chi^2(5, N = 781) = 19,64$, $p = 0,0015$, Cramér’s $V = 0,159$ (nihai klasik sarf tahkikli dağılım: `63 + 52 + 26 + 34 + 8 + 2 = 185`).

---

## 2. Depo İçeriği ve Dosya Haritası

Veriler hem **insan okuyucu / hakem incelemesi (`.xlsx`)** hem de **R, Python, SPSS, Stata ve JASP ile doğrudan analiz (UTF-8 `.csv`)** için ikili standartta sunulmuştur.

### Ana Çalışma Kitapları ve Kök Dosyalar
| Dosya | Açıklama |
| :--- | :--- |
| `Mucem_Gani_4581_992_Tum_Capraz_Veri_Setleri_2000_Nihai.xlsx` | **13 Sekmeli Ana Çalışma Kitabı:** İçindekiler sekmesiyle birlikte `70` sülâsîsiz iġnâ, `220` tek çatılı kontrol grubu, `427 vs. 405` ki-kare, `4.581` bâb/aksâm matrisi, `89` eşsesli kök, `151` mülâzım li’l-mechûl, `405` model verisi, `185` fiil / `1.493` anlam mikro verisi (`Sekme 10`), özet istatistikler (`Sekme 12`) ve `781` satırlık `EK 4.1` tersine dizini (`Sekme 13`). |
| `mucem_gan_fiiller.xlsx` | **Yardımcı Kontrol Dosyası:** Bölüm 2.4.4’te belgelenen bağlamsal câmid/şürû‘ istisna kontrol sayfalarını (`A_YariCamid_Suru_Istisna` ve `B_Baglamsal_Camid_Suru`) içerir. |
| `V24_EK4_Ifal_Tersine_Dizin_781_Satir.csv` | `781` if‘âl anlamının `1–15` kanonik semantik kategori eşlemesi (`EK 4.1` tam dökümü; `285` Ta‘diye). |

### `Capraz_Analiz_Veri_Setleri/` Klasörü (Tekil UTF-8 CSV Dosyaları)
| Dosya | Kapsam ve İçerik |
| :--- | :--- |
| `EK4_70_Sulasiz_Igna_Ifal_Fiilleri.csv` | Sülâsî mücerred karşılığı bulunmayan `70` iġnâ / câmid isim türevi if‘âl fiili (Veri Seti 4). |
| `EK5_220_Tek_Catili_Kontrol_Grubu.csv` | `405` tek bâblı havuz içinde yer alan `220` tek çatılı/meçhul kontrol grubu fiili (Veri Seti 5). |
| `B1_427_Cok_Babli_vs_405_Tek_Babli_KiKare.csv` | `427` çok bâblı ile `405` tek bâblı sülâsî–if‘âl karşılaştırma ki-kare tablosu. |
| `B2_4581_Sulasi_Bab_Aksam_Gecislilik_Matrisi.csv` | `4.581` sülâsî mücerred fiilin bâb ve aksâm-ı seb‘a dağılım matrisi. |
| `B3_89_Ayni_Babda_Cok_Maddeli_Essesli_Kokler.csv` | Aynı sülâsî bâb altında birden fazla ayrı sözlük maddesi bulunan `89` eşsesli kök listesi. |
| `B4_Fonotaktik_Kok_Harfleri_Ifal_Uretkenligi.csv` | Kök harflerinin fonotaktik yapısına göre if‘âl üretkenliği verisi. |
| `B5_145_Mulazim_lil_Mechul_Fiiller.csv` | Sözlükteki mülâzım li’l-mechûl (yalnızca meçhul kayıtlı) fiil envanteri. |
| `B6_Zenodo_Acik_Veri_405_Tek_Babli_Model_Verisi.csv` | `405` tek maddeli–tek bâblı sülâsî–if‘âl çiftinin tam model matrisi. |
| `B7_185_Fiil_1493_Anlam_v22_Mikro_Veri.csv` | **Ana Mikro Veri Tabanı (`1.493` satır = `712` sülâsî + `781` if‘âl):** Kitabın `001–185` tablo düzeniyle birebir eşitlenmiş çatı (`Tablo 8`), harf-i cer (`Tablo 9`), semantik işlev (`Tablo 10`) ve i‘râb çözümlemeleri. |
| `B8_185_Fiil_Morfo_Sentaktik_Sentez_Ozeti.csv` | `185` fiil tablosunun morfo-sentaktik sentez özetleri. |
| `B9_Kitap_Tablo9_10_11_Nihai_Istatistikler.csv` | Kitaptaki `Tablo 8`, `Tablo 9`, `Tablo 10` ve `Bölüm 2.4.2` bâb × ta‘diye özet istatistik tablosu. |
| `B10_Kok_Duzeyi_Dayaniklilik_Analizleri.csv` | Kök düzeyinde eşleştirilmiş işaret testi, 185 köke göre kümelenmiş (Huber-White) güven aralıkları, `Ta‘diye ġāliben` testi ve ittisâ‘ duyarlılık analizi sonuçları (kitap 2.2, 2.3, 2.4.2 ve Giriş 3.4).

### `docs/` Klasörü (Eğitim ve Doğrulama Rehberi)
| Dosya | Açıklama |
| :--- | :--- |
| `docs/Akademik_Istatistik_ve_Matematiksel_Dogrulama_Kilavuzu.docx` | Eserde uygulanan tüm matematiksel işlemlerin, ki-kare, Cramér’s $V$, $OR$, lojistik regresyon ve duyarlılık testlerinin bağımsız doğrulama raporu ile lisansüstü öğrenciler için görselli adım adım uygulama kılavuzu. |

---

## 3. Atıf Bilgisi / How to Cite

Bu veri setini akademik çalışmalarınızda kullanırken lütfen aşağıdaki biçimde atıfta bulununuz (veya GitHub’daki **"Cite this repository"** düğmesini kullanınız):

> Fırıncı, Doğan. *Arap Dilinde Geçişlilik ve İf‘âl Bâbı: Kuram, Çift Çatılılık ve 185 Fiil Üzerinde Sözlük-Tabanlı Bir İnceleme — Açık Veri Seti ve Dijital Ekler*. GitHub, 2026. https://github.com/Dogan57000/ifal-babi-gecislilik


---

## 4. Kaynak Beyanı / Data Source Statement

Mu‘cemü’l-Ġanî ez-Zâhir’e ait madde başları, anlam açıklamaları, örnek cümleler ve geçişlilik etiketleri, sözlüğün kamuya açık çevrimiçi sürümlerini barındıran [www.almaany.com](https://www.almaany.com), [almougem.com](https://almougem.com) ve [quranpedia.net](https://quranpedia.net) adreslerinden derlenmiştir. Sözlüğe ait bütün haklar hak sahiplerine aittir; bu depodaki türetilmiş veriler yalnızca bilimsel inceleme ve doğrulama amacıyla paylaşılmaktadır.

## 5. Yazar / Author

Doç. Dr. Doğan Fırıncı — Sinop Üniversitesi, İlahiyat Fakültesi
- ORCID: https://orcid.org/0000-0001-7245-7008
- E-posta: dfirinci@gmail.com
