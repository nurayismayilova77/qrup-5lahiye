# Qiymət dəyişməsi (inflyasiya) təhlili – Qrup 5

1. Sual. Gündəlik məhsulların qiyməti 36 ayda (2023-11 – 2026-10) nə qədər dəyişib, hansı məhsul ən çox bahalaşıb və trendlə növbəti ayları proqnozlaşdırmaq olarmı?

2. Verilənlər və təmizləmə. 5 məhsul, 36 ay. Tapılan səhvlər: 2 ad yazılışı ('Süd (1 L) ', 'düyü (1 kq)'), 1 təkrar sətir, 1 boş qiymət, 1 sıfır qiymət, 1 qeyri-real qiymət (25.6 AZN). Adlar düzəldildi, təkrar silindi, sıfır və qeyri-real qiymət boş sayıldı, boşluqlar hər məhsul daxilində xətti interpolate ilə dolduruldu. Nəticə: 36×5 tam pivot cədvəl.

3. 36 aylıq dəyişmə. Düyü (1 kq): +45.4% (Yüksək artım); Tərəvəz yağı (1 L): +39.5% (Yüksək artım); Süd (1 L): +17.4% (Orta artım); Çörək (ədəd): +16.4% (Orta artım); Benzin (1 L): +8.4% (Orta artım). Ən çox bahalaşan: Düyü (1 kq).

4. Aylıq sıçrayış. Ən böyük aylıq artım Tərəvəz yağı (1 L) məhsulunda 2025-02 ayında olub: +3.8%.

5. Səbət indeksi. İlk ay = 100 götürüldükdə səbət indeksi 2026-10-da 125.4 olub, yəni 36 ayda +25.4%.

6. Model (Düyü). İlk 30 ay təlim, son 6 ay test. Trend modelinə görə düyü hər ay orta hesabla 0.035 AZN bahalaşır. MAE: trend 0.069 AZN, baza 0.072 AZN – trend modeli baza proqnozla təxminən eyni dərəcədədir, üstünlüyü yoxdur. Növbəti 3 ay üçün trend proqnozu: 3.72, 3.75, 3.79 AZN.

7. Məhdudiyyətlər. (a) 36 ay cəmi 3 il deməkdir; mövsümiliyi etibarlı qiymətləndirmək üçün azdır və model mövsümiliyi nəzərə almır. (b) Səbət indeksində 5 məhsulun çəkisi bərabərdir, real inflyasiyada isə yüzlərlə məhsul ailə xərclərindəki payına görə çəki alır; ona görə bu indeks real inflyasiyanı yalnız təxmini göstərir. (c) Xətti trend keçmiş tempin davam edəcəyini fərz edir; məzənnə dəyişməsi, idxal rüsumları, məhsul qıtlığı və ya dövlətin qiymət qərarları (məs. benzin) modeli poza bilər. Verilənlər uydurmadır, nəticələr real bazar haqqında deyil.

Mənbələr: W. McKinney, Python for Data Analysis (Fəsil 6–13); scikit-learn sənədləri (LinearRegression, mean_absolute_error).
Süni intellekt: kodların izahı, layihənin planlaşdırılması və texniki xətaların aradan qaldırılması üçün köməkçi vasitə kimi istifadə edilib.
