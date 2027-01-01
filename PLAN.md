# crypttex — Həyata keçirmə planı

> Qeyd: Bu plan ümumi məntiqlə hazırlanıb. Repoda "crypttex" üzrə spesifikasiya yoxdur. Aşağıdakı "Açıq suallar" bölməsindəki məqamlar təsdiqləndikdən sonra plan dəqiqləşdiriləcək.

## 1. Məqsəd

- **Mərhələ 1 (Python):** Alətin məntiq təməlini Python-da yazmaq. Bu mərhələ həm referans implementasiyadır, həm də düzgünlük üçün etalondur.
- **Mərhələ 2 (C++):** Python məntiqini C++-a köçürmək, performans və tip təhlükəsliyini artırmaq.
- **Mərhələ 3 (C):** Əsas hissəni C-də yenidən yazmaq, minimal asılılıqla (dependency) və ən aşağı səviyyəli implementasiya ilə.

Hər mərhələnin çıxışı əvvəlki mərhələ ilə **eyni giriş-çıxış davranışını** verməlidir.

## 2. Prinsiplər

1. **Spesifikasiya əvvəl gəlir.** Kodu yazmazdan əvvəl giriş, çıxış, xəta hallarını və format yazılır.
2. **Python referansdır.** C++ və C versiyaları Python çıxışı ilə bit-bit müqayisə olunur.
3. **Test vektorları dillərdən asılı deyil.** Eyni JSON/CSV test faylları hər üç dildə işləyir.
4. **Kiçik addımlarla irəliləmək.** Hər mərhələdə əvvəlki mərhələ tam test olunmadan növbətiyə keçilmir.

## 3. Mərhələlər

### Mərhələ 0 — Hazırlıq və spesifikasiya

- [ ] "crypttex"in tam funksional tələblərini yazmaq (giriş, çıxış, parametrlər)
- [ ] Məntiqi komponentləri müəyyən etmək (modullar, funksiyalar, axın)
- [ ] Test vektorlarının formatını təsdiqləmək
- [ ] Xəta hallarını və sərhəd şərtlərini siyahılamaq
- [ ] Layihə strukturunu qurmaq (`spec/`, `python/`, `cpp/`, `c/`, `tests/vectors/`)

**Çıxış:** `spec/` qovluğunda təsdiqlənmiş spesifikasiya və `tests/vectors/` üçün test vektorları.

### Mərhələ 1 — Python referans implementasiyası

- [ ] Əsas məntiq modulunu yazmaq (təmiz, test oluna bilən funksiyalar)
- [ ] Giriş/çıxış interfeysini (CLI və ya API) əlavə etmək
- [ ] Unit testlər (`pytest`) yazmaq
- [ ] Test vektorları üzrə avtomatik yoxlama skriptini yazmaq
- [ ] Kodu tip yoxlaması (`mypy`) və format (`ruff`/`black`) ilə yoxlamaq
- [ ] Sərhəd və xəta hallarını test etmək

**Çıxış:** Python versiyası bütün test vektorlarından keçir. Bu, C++ və C üçün etalon olur.

### Mərhələ 2 — C++ implementasiyası

- [ ] Python məntiqini C++ sinif/funksiya strukturuna çevirmək
- [ ] Yaddaş idarəetməsini aydın etmək (RAII, `std::vector`, `std::string`)
- [ ] CMake ilə build sistemi qurmaq
- [ ] Google Test (və ya Catch2) ilə unit testlər
- [ ] Python çıxışı ilə müqayisə: eyni test vektorları
- [ ] Performans ölçmələri (Python ilə müqayisə)

**Çıxış:** C++ versiyası bütün test vektorlarından keçir və Python-dan sürətlidir.

### Mərhələ 3 — C implementasiyası

- [ ] C++ məntiqini C-yə köçürmək (sinif yoxdur, ehtiyac olduqda struktur və funksiya göstəriciləri)
- [ ] Yaddaş ayırma və azad etmənin hər yerdə aydın olması (`malloc`/`free` cütləri)
- [ ] Buffer sərhədlərinin yoxlanması (overflow təhlükəsizliyi)
- [ ] CMake və ya Makefile ilə build
- [ ] Unit testlər (Unity, ya da sadə test harness)
- [ ] `valgrind` / AddressSanitizer ilə yaddaş yoxlaması
- [ ] Test vektorları üzrə müqayisə

**Çıxış:** C versiyası bütün test vektorlarından keçir və yaddaş sızması yoxdur.

## 4. Test strategiyası

| Səviyyə | Python | C++ | C |
|---|---|---|---|
| Unit | pytest | Google Test / Catch2 | Unity / sadə harness |
| Vektor (paritet) | Etalon | Python ilə müqayisə | Python ilə müqayisə |
| Yaddaş | — | ASan | Valgrind / ASan |
| Statik analiz | mypy, ruff | clang-tidy | cppcheck |

Bütün dillərdə eyni `tests/vectors/` faylları istifadə olunur.

## 5. Risklər

- **Spesifikasiya qeyri-dəqiqdir:** Python-a başlamazdan əvvəl ən azı əsas hissələr yazılmalıdır.
- **Dillər arasında fərqli nəticələr:** Tam sayı tipləri, işarəli/işarəsiz əməliyyatlar, simvol kodlaşdırması (UTF-8) və float dəqiqliyi ciddi yoxlanmalıdır.
- **Performans gözləntiləri:** C++ və C-nin sürətli olması üçün məntiq optimallaşdırılmalı, amma əvvəlcə düzgünlük təmin edilməlidir.
- **Təhlükəsizlik (əgər kriptoqrafik xarakterlidirsə):** Öz kriptoqrafik alqoritmi yazmaq riskli ola bilər. Standart və yoxlanılmış kitabxanalardan istifadə etmək və ya ekspertlə məsləhətləşmək tövsiyə olunur.

## 6. Açıq suallar

Planı dəqiqləşdirmək üçün bunlara cavab lazımdır:

1. "crypttex" tam olaraq nə edir? (şifrləmə, deşifrləmə, hash, kodlaşdırma, başqa?)
2. Giriş və çıxış formatı necədir? (fayl, şəbəkə, CLI, kitabxana funksiyası?)
3. Mövcud spesifikasiya, sənəd və ya nümunə kod varmı?
4. Hansı alqoritmlər istifadə olunur, yoxsa onlar da hələ seçilməlidir?
5. Hədəf platforma(lar) hansıdır? (Linux, Windows, macOS, gömülü sistem?)
6. Son istifadəçi üçün bir interfeys lazımdırmı?

## 7. Növbəti addım

Açıq sualların cavabları alındıqdan sonra **Mərhələ 0** tamamlanır və **Mərhələ 1 (Python)** başlanır.
