# arazgasimov.github.io — developer saytı

Bu qovluq **https://arazgasimov.github.io** ünvanında açılacaq sadə developer saytıdır (GitHub Pages, "user site").
Public repo `ArazGasimov/arazgasimov.github.io`, GitHub Pages `main` / root (2026-12-01 dərc edilib). Twinpane hüquqi səhifələri dolu (support email, qüvvəyə minmə tarixi 1 dekabr 2026). Qalıb: `app-ads.txt`-də AdMob publisher ID.

## Tərkib

| Fayl | Nə üçün |
|---|---|
| `index.html` | Əsas səhifə "Araz Qasimov — games": Twinpane (ikon, 4 screenshot, Support / Privacy linkləri). Xarici skript, şrift, analitika, cookie yoxdur. |
| `twinpane/privacy.html` | Twinpane məxfilik siyasəti → `https://arazgasimov.github.io/twinpane/privacy.html` (oyunda `PRIVACY_URL`) |
| `twinpane/support.html` | Twinpane dəstək səhifəsi → `https://arazgasimov.github.io/twinpane/support.html` (oyunda `SUPPORT_URL`) |
| `twinpane/img/` | ikon (256 px) + 4 screenshot (oyunun `store/screens/android/en/`-dən, kiçildilmiş) |
| `app-ads.txt` | AdMob üçün, **saytın kökündə** olmalıdır → `https://arazgasimov.github.io/app-ads.txt` |
| `.nojekyll` | GitHub Pages faylları Jekyll-siz, olduğu kimi versin |

Hüquqi səhifələrin mənbəyi oyunun reposundadır: `E:\Projects\twinfold\legal\*.html`. Orada dəyişiklik olanda buraya kopyala.

## Dərc etməzdən əvvəl (sahib)

1. **`app-ads.txt`**: `pub-XXXXXXXXXXXXXXXX` yerinə öz AdMob publisher ID-ni yaz (AdMob → Apps → View all apps → app-ads.txt sətrini olduğu kimi kopyala). Eyni sətri oyunun `store/app-ads.txt` faylına da yaz.
2. **Hüquqi səhifələr** (`twinpane/privacy.html`, `twinpane/support.html`): `SUPPORT_EMAIL` və `EFFECTIVE_DATE` yer tutucularını doldur; ⚖️ hüquqi yoxlamadan sonra sarı "Draft — requires legal review" qutusunu sil. (Əvvəlcə `E:\Projects\twinfold\legal\`-də düzəlt, sonra buraya kopyala.)
3. Oyun mağazada çıxandan sonra `index.html`-dəki `TODO(owner)` şərhində App Store / Google Play linklərini aç.

## Necə dərc etmək

1. GitHub-da (hesab **ArazGasimov**) **public** repo yarat, adı dəqiq: **`arazgasimov.github.io`** (README, .gitignore, lisenziya əlavə etmə — boş repo).
2. Bu qovluqda (yuxarıdakı 1–2-ci addımların dəyişikliklərini commit et, sonra push):
   ```
   git add -A
   git commit -m "Publisher ID, support e-mail, effective date"
   git remote add origin https://github.com/ArazGasimov/arazgasimov.github.io.git
   git push -u origin main
   ```
3. Repo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main** / **(root)** → Save. Bir neçə dəqiqə sonra yoxla:
   - https://arazgasimov.github.io
   - https://arazgasimov.github.io/twinpane/privacy.html
   - https://arazgasimov.github.io/twinpane/support.html
   - https://arazgasimov.github.io/app-ads.txt
4. **App Store Connect** → Twinpane → App Information / versiya səhifəsi: **Marketing URL** = `https://arazgasimov.github.io`, **Support URL** = `https://arazgasimov.github.io/twinpane/support.html`, **Privacy Policy URL** = `https://arazgasimov.github.io/twinpane/privacy.html`.
5. **Google Play Console** → Store settings → Store listing contact details: **Website** = `https://arazgasimov.github.io`; App content → Privacy policy = `https://arazgasimov.github.io/twinpane/privacy.html`.
6. **AdMob** app-ads.txt-i developer website-dan (store-dakı "Website / Marketing URL") oxuyur. Tətbiqlər mağazada çıxıb AdMob-da store-a bağlanandan sonra AdMob → Apps → **app-ads.txt** bölməsində statusu yoxla (bir neçə gün çəkə bilər). "Not found" qalarsa: ünvanın düz yazıldığını və faylın kökdə açıldığını yoxla; problem davam edərsə xüsusi domen (custom domain) variantına keç.

## Qeydlər

- Bu sayt public olacaq: içində sirr, açar, şəxsi məlumat saxlama.
- Twinpane-dən sonra yeni oyun əlavə edəndə: `index.html`-ə yeni `<article>` + `<oyun>/privacy.html`, `<oyun>/support.html`; `app-ads.txt` eyni qalır (bir AdMob hesabı = bir sətir).
