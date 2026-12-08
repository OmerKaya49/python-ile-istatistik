# Beşeri Coğrafya Veri Setleri ve İstatistiksel Analiz Eşleştirme Rehberi

Bu klasörde yer alan veri setleri, **Betimsel İstatistik ve Normallik Testlerinden** başlayarak karar rehberindeki tüm parametrik, dirençli (Welch/Huber) ve parametrik olmayan testleri gerçek beşeri coğrafya verileriyle Google Colab üzerinde uygulayabilmek için hazırlanmıştır. Orijinal `T_2015_verileri.xlsx` dosyası korunmuş, üzerine bölge ve yapısal sınıflandırmalar eklenerek `05_turkiye_illeri_bolgeli_2015.csv` dosyası da üretilmiştir.

---

## 1. Veri Setleri Envanteri

| Dosya | Kaynak | Boyut | Temel Beşeri Coğrafya Kapsamı |
| --- | --- | --- | --- |
| `01_dunya_beseri_cografya_2022.csv` | Dünya Bankası WDI (2022) + OWID/UNDP İGE + OWID Dünya Mutluluk Raporu | 217 ülke × 23 sütun | Nüfus, nüfus yoğunluğu, kentsel nüfus oranı, yaşam beklentisi, doğurganlık, bebek ölümü, kişi başı GSYİH (SAGP), net göç, tarım/hizmet istihdamı, internet kullanımı, İGE, mutluluk puanı, 7 Dünya Bankası bölgesi, gelir grubu ve ikili/sıralı göstergeler. |
| `02_dunya_demografik_donusum_panel_1990_2020.csv` | Dünya Bankası WDI (1990, 2000, 2010, 2020) | 196 ülke × 32 sütun (0 eksik) | Aynı 196 ülkenin 4 dönemdeki kentsel nüfus oranı, yaşam beklentisi, doğurganlık hızı, bebek ölüm hızı ve ikili eşik geçişleri (`kentsel_50_ustu`, `yasam_70_ustu`, `dogurganlik_yenilenme_alti`). |
| `03_dunya_demografik_donusum_uzun_1990_2020.csv` | Dünya Bankası WDI (1990, 2000, 2010, 2020) | 784 satır × 12 sütun (0 eksik) | `02` numaralı dosyanın `pingouin.rm_anova`, `AnovaRM` (Tekrarlı Ölçümler ANOVA) ve `seaborn` grafiklerine doğrudan hazır uzun (long) panel biçimi. |
| `04_gapminder_beseri_panel_1952_2007.csv` | Gapminder (1952–2007, beşer yıllık 12 dönem) | 1.704 satır × 6 sütun (0 eksik) | 142 ülkenin 55 yıllık nüfus, yaşam beklentisi ve kişi başı GSYİH dönüşümü; 5 kıta (`Asya`, `Avrupa`, `Afrika`, `Amerika`, `Okyanusya`). |
| `05_turkiye_illeri_bolgeli_2015.csv` | `T_2015_verileri.xlsx` (TÜİK İl Yaşam Endeksi / 2015) + 4 coğrafi sınıf | 81 il × 33 sütun (0 eksik) | 81 ilin 29 sosyoekonomik/demografik göstergesine ek olarak resmi `cografi_bolge` (7 bölge), `buyuksehir_mi` (30 büyükşehir / 51 il), `denize_kiyisi_var_mi` (28 kıyı / 53 iç il) ve `net_goc_alan_mi`. |
| `T_2015_verileri.xlsx` | Mevcut ders veri seti | 81 il × 29 sütun | Orijinal Excel dosyası (dokunulmadan korunmuştur). |

---

## 2. Hangi Test Hangi Veri Seti ve Beşeri Coğrafya Sorusuyla Öğretilebilir?

| Analiz / Hipotez Testi | Önerilen Veri Seti | Somut Beşeri Coğrafya Araştırma Sorusu |
| --- | --- | --- |
| **Betimsel İstatistik + Normallik (Q-Q, Çarpıklık/Basıklık, Shapiro-Wilk, Lilliefors)** | `05` ve `01` ve `04` | Normal dağılan (`Mutluluk Düzeyi` `p = 0,535`; `Erkeğin Ortalama Ilk Evlenme Yaşı` `p = 0,146`) ile aşırı çarpık (`Nüfusu` `p < 0,001`; `kisi_basi_gsyih_sagp` `p < 0,001`) dağılımların karşılaştırılması; `04` (`n = 1.704`) ile büyük örneklem normallik paradoksunun gösterilmesi. |
| **Tek Örneklem t / Wilcoxon / İşaret Testi** | `01` veya `05` | Dünya ülkelerinin ortalama doğurganlık hızı yenilenme düzeyi olan `2,1` çocuktan farklı mı? Türkiye illerinde ortalama mutluluk düzeyi `%60` eşiğinden farklı mı? |
| **Bağımsız Student t / Welch t / Mann-Whitney U** | `01` ve `05` | `05`: Büyükşehir ile büyükşehir olmayan illerde erkek ilk evlenme yaşı farkı (Levene `p = 0,922` → Student t). `01`: Yüksek gelirli ve diğer ülkelerde yaşam beklentisi farkı (Levene `p = 0,0026` → **Welch t**); kişi başı GSYİH farkı (normal değil → **Mann-Whitney U**). |
| **Bağımlı t / Wilcoxon İşaretli Sıra / İşaret Testi** | `05` ve `02` | `05`: Aynı 81 ilde erkek ve kadın ortalama ilk evlenme yaşı arasında anlamlı fark var mı? `02`: Aynı 196 ülkede 2000 ile 2020 yılı arasında kentsel nüfus oranı veya doğurganlık hızı nasıl değişti? |
| **Tek Yönlü ANOVA / Welch ANOVA / Kruskal-Wallis + Post-Hoc** | `05` ve `01` ve `04` | `05`: Türkiye'nin 7 coğrafi bölgesine göre YGS puan ortalaması, işsizlik oranı veya konut problemi oranı farklılaşıyor mu (Tukey HSD / Games-Howell / Dunn)? `01`: 4 gelir grubuna veya 7 dünya bölgesine göre kentsel nüfus ve bebek ölüm hızı farkı. |
| **Tekrarlı Ölçümler ANOVA (Mauchly + G-G) / Friedman** | `03` ve `02` | `03`: 1990–2000–2010–2020 dönemlerinde aynı 196 ülkenin kentsel nüfus oranı veya yaşam beklentisi seyri (Mauchly küresellik + Greenhouse-Geisser düzeltmesi; doğurganlık/bebek ölümünde Friedman + Nemenyi/Wilcoxon). |
| **Korelasyon (Pearson / Spearman / Kendall's τ)** | `01`, `04`, `05` | `04`: Kişi başı GSYİH ile yaşam beklentisi arasındaki doğrusal olmayan Preston eğrisi ilişkisi (Pearson vs. Spearman/Kendall). `05`: Eğitim düzeyi (fakülte mezunu oranı) ile ortalama günlük kazanç veya net göç ilişkisi. |
| **Doğrusal Regresyon (OLS) vs. Dirençli (Theil-Sen, Kuantil, LOESS, Huber)** | `01`, `04`, `05` | `01`: Kentsel nüfus oranı, kişi başı GSYİH ve doğurganlık hızının yaşam beklentisi veya İGE üzerindeki etkisi (artık normalliği ihlalinde Theil-Sen / Kuantil / LOESS). |
| **Parametrik GLM: Lojistik ve Ordinal Regresyon** | `01` ve `05` | **Lojistik Regresyon:** `05`'te illerin `net_goc_alan_mi` (1/0) olasılığını işsizlik ve kazançla tahmin etme; `01`'de `net_goc_alan_mi` veya `yuksek_gelir_mi` tahmini. **Ordinal Regresyon:** `01`'de `ig_kademesi_kod` (1–4) tahmin edilmesi. |
| **Binom / Z-Oran / Ki-Kare Uyum İyiliği** | `01` ve `05` | `01`: Dünyada kentli nüfusun çoğunlukta (`kentsel_cogunluk_mu = 1`) olduğu ülkelerin oranı `%50`’den farklı mı? `05`: 81 ilin 7 coğrafi bölgeye dağılımı eşit frekanslı mı? |
| **Ki-Kare Bağımsızlık / Fisher'in Kesin Testi** | `01` ve `05` | `01`: `yuksek_gelir_mi × kentsel_cogunluk_mu` (`χ² = 30,61, p < 0,001`). `05`: `buyuksehir_mi × net_goc_alan_mi` veya küçük alt örneklemlerde (ör. Karadeniz/Ege alt kümesinde kıyı × büyükşehir) Fisher'in Kesin Testi. |
| **McNemar ve Cochran's Q (+ Düzeltmeli McNemar)** | `02` | `02`: 2000→2020 arası `kentsel_50_ustu` (24 ülke eşiği geçti), `yasam_70_ustu` (27 ülke geçti, 1 düştü) ve `dogurganlik_yenilenme_alti` (34 ülke eşik altına indi, 3 çıktı) için **McNemar**; 1990–2000–2010–2020 dört dönem geçişi için **Cochran's Q**. |
