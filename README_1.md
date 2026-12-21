
# QRUP 5 – QİYMƏT DƏYİŞMƏSİ TƏHLİLİ

## 1. Layihə haqqında

Bu layihənin məqsədi beş gündəlik istehlak
məhsulunun 36 aylıq qiymət dəyişməsini
Python proqramlaşdırma dili vasitəsilə
təhlil etməkdir.

Layihə çərçivəsində qiymət dəyişmələri,
statistik göstəricilər, səbət indeksi və
gələcək qiymət proqnozları araşdırılmışdır.

## 2. İstifadə olunan texnologiyalar

- Python
- Google Colab
- Pandas
- Matplotlib
- Scikit-learn
- Openpyxl

## 3. Məlumatlar

Layihədə aşağıdakı məhsulların qiymətləri
təhlil edilmişdir:

1. Benzin (1 L)
2. Düyü (1 kq)
3. Süd (1 L)
4. Tərəvəz yağı (1 L)
5. Çörək (ədəd)

Məlumatlar layihə məqsədilə yaradılmış
simulyasiya məlumatlarıdır.

## 4. Məlumatların təmizlənməsi

- Təkrar sətirlər yoxlanılmışdır.
- Boş qiymətlər müəyyən edilmişdir.
- Sıfır və qeyri-real qiymətlər yoxlanılmışdır.
- İnterpolasiya üsulundan istifadə edilmişdir.
- Təmizlənmiş məlumatlar ayrıca CSV
  faylında saxlanılmışdır.

## 5. Təhlil mərhələləri

- Pivot cədvəlinin yaradılması
- 36 aylıq qiymət dəyişməsinin hesablanması
- Artım siniflərinin müəyyən edilməsi
- Aylıq qiymət dəyişmələrinin təhlili
- Səbət indeksinin hesablanması
- Qrafiklərin hazırlanması
- Düyü üzrə proqnoz modelinin qurulması
- MAE göstəricisinin hesablanması

## 6. Layihə faylları

- qrup5_qiymetler.csv
- temiz_qiymetler.csv
- Qrup5_Hesabat.xlsx
- qrup5_layihe.ipynb
- Hesabat.md (1 səhifəlik mətn, 7 bənd)
- requirements.txt
- README.md

## 7. Layihənin işlədilmə qaydası

1. Google Colab platformasını açın.
2. Notebook faylını yükləyin.
3. İlkin CSV faylını Colab-a əlavə edin.
4. Lazımi kitabxanaların quraşdırıldığını yoxlayın.
5. Kod xanalarını ardıcıllıqla işlədin.
6. Hesablamaları və qrafikləri yoxlayın.
7. Nəticələr Qrup5_Hesabat.xlsx, temiz_qiymetler.csv və Hesabat.md fayllarına yazılır.

## 8. Komanda üzvləri

- Leyla Səlimova – idxal, yoxlama, README
- Cəlal Qəhrəmanov – təmizləmə, MAE, model qrafiki
- Qələndər Tağızadə – pivot, 36 aylıq dəyişmə, artım sinfi, aylıq dəyişmə, Excel
- Nuray İsmayılova – ən böyük sıçrayış, səbət indeksi, qrafiklər, təmiz CSV, requirements
- Selena Qardaşova – bar qrafiki, model (təlim/test, xətti trend, baza proqnoz), xülasə

## 9. Süni intellektdən istifadə

Süni intellekt alətindən kodların izahı,
layihənin planlaşdırılması və texniki
xətaların aradan qaldırılması zamanı
köməkçi vasitə kimi istifadə edilmişdir.

## 10. Mənbələr

- W. McKinney, Python for Data Analysis (Fəsil 6–13)
- scikit-learn sənədləri: LinearRegression, mean_absolute_error

## 11. Nəticə

Layihə beş məhsulun qiymət dinamikasının
təhlilini, səbət indeksinin hesablanmasını
və qiymət proqnozlaşdırılmasını əhatə edir.
