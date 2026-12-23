# 🔐 Biyometrik Sistem Değerlendirme (FAR, FRR, Eşik ve EER)

Önceden eğitilmiş bir özellik çıkarıcı (feature extractor) modelinden elde edilen **10 × 110 × 6** boyutlu biyometrik özellik vektörleri üzerinde; **Genuine / Imposter** skor dağılımlarını, **FAR**, **FRR**, **EER** ve **FRR vs. FAR** analizlerini üreten Python betiği.

## 📌 Proje Özeti

- **Veri Kaynağı:** Önceden eğitilmiş modelle çıkarılmış 6 elemanlı özellik vektörleri (`Features.npz` / `Features.npy`, `(10, 110, 6)` şekli).
- **Kişi Filtresi:** İlk **100 kişi** (`[:, :100, :]`) kullanılır; son 10 kişi değerlendirmeye dahil edilmez.
- **Normalizasyon:** Tüm özellik vektörleri global Min-Max normalizasyonu ile `[0, 1]` aralığına çekilir.
- **Karşılaştırıcı (Matcher):** İki vektör arasındaki Öklid mesafesi ($d = \Vert{}a - b\Vert{}_2$) hesaplanır ve benzerlik skoru $S = \frac{1}{1 + d}$ formülüyle üretilir.
- **Kombinasyon Sayıları (100 kişi, 10 zaman):**
  - **Genuine skorlar:** $100 \times \binom{10}{2} = 4.500$
  - **Imposter skorlar:** $\binom{100}{2} \times 10 \times 10 = 495.000$

## ✨ Çıktılar ve Grafikler

Betik çalıştırıldığında aşağıdaki dosyalar oluşturulur:

- `score_distributions.png`: Genuine ve Imposter skor yoğunluk histogramları (`density=True`).
- `far_frr_eer_vs_threshold.png`: Eşik değerine göre FAR, FRR ve EER kesişim noktası.
- `frr_vs_far.png`: FRR değerinin FAR'a göre değişimi ve EER işaretlemesi.
- `computed_scores.npz`: `genuine`, `imposter`, `thresholds`, `FAR`, `FRR`, `EER` ve `EER_threshold` dizilerinin sıkıştırılmış kaydı.

## 🛠️ Gereksinimler

- Python 3.x
- `numpy`
- `matplotlib`

```bash
pip install numpy matplotlib


##--------------------------------------------------------------------------------------------------------------------------------------------

# Biometric_Systems
Calculating FAR, FRR, Threshold, and ERR.


ÖDEV DETAYLARI :
Bir biyometrik sistemin özellik çıkaran modülü (Feature Extractor) ile 10 farklı zamanda 110 kişiye ait 
biyometrik veriler üzerinden her biri 6 elemanlı olan özellik vektörleri (Feature Vectors) çıkarılmıştır. 
Özellik vektörleri Features.npz adlı dosyaya python numpy dosyası halinde kaydedilmiştir. Dosyadan 
okutulacak Features adlı numpy array’i 10, 110, 6 boyutlarındadır. 
Örnek: Features[0, 3] ifadesi (Numaraları 0’dan başlatılan) ilk seferde çıkarılan (yine numaraları 0’dan 
başlatılan) 3. kişiye ait 6 elemanlı özellik vektörünü vermektedir. 
>>> Features[0, 3] 
array([4.03230, 4.20211, 2.86105, 5.81975, 2.61711, 6.42673]) 
Örnek: Features[9, 56] ifadesi son seferde çıkarılan 56. kişiye ait özellik vektörünü vermektedir. 
 >>> Features[9, 56] 
array([5.44869, 4.15940, 5.43823, 6.11477, 2.04102, 6.08631]) 
Features array’inin ilk 100 kişiye ait tüm verilerini alın ve işlemlerinize ilk 100 kişinin verileri ile devam 
edin. (Son 10 kişinin verilerini bu aşamadan itibaren dikkate almayın.) 
Özellik vektörlerini tüm elemanlarının değerleri [0 1] aralığında kalacak şekilde normalize edin. 
Bu biyometrik sistemin karşılaştırıcı modülü (Matcher) ile iki özellik vektörünün öklid mesafesi (euclidiean 
distance) hesaplanıp 1/(1+ ÖklidMesafesi) formülü ile skor hesabı yapılıyor olsun.

 Yazacağınız python betiği (script) ile elde ettiğiniz veriler üzerinde: 
Hesaplanabilecek tüm muhtemel gerçek skor (Genuine Score) hesaplarını yapıp gerçek skor dağılımını 
(Genuine Score Distribution) elde edin. 
Hesaplanabilecek tüm muhtemel sahteci skor (Imposter Score) hesaplarını yapıp sahteci skor dağılımını 
(Imposter Score Distribution) elde edin. 
Sahteci skor dağılımını (Imposter Score Distribution) ve gerçek skor dağılımını (Genuine Score 
Distribution) aynı çizim üzerinde gösterin. 
Eşik değerlerine karşı Yanlış Kabul Oranı (False Acceptance Rate) – FAR hesaplamalarını yapın. 
Eşik değerlerine karşı Yanlış Ret Oranı (False Reject Rate) – FRR hesaplamalarını yapın. 
Eşit Hata Oranı (Equal Error Rate) – EER değerini hesaplayın. 
Eşik değerlerine karşı FAR ile FRR değerlerinin değişimi ve ERR değerini aynı çizimde gösterin. 
FAR değerlerine karşı FRR değerlerinin değişimini çizim üzerinde gösterin.
