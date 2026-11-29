# Karakter Sayacı

Havale açıklaması gibi karakter sınırı olan metinleri kontrol eden, reklamsız, sade Android uygulaması.

- Boşluklar dahil sayar. Varsayılan sınır 100, uygulamadan değiştirilebilir (kalıcı).
- Sınırı aşan son kısım renklenir; "Fazlayı sil" ile tek dokunuşta kesilir.
- Uygulama arayüzü: `app/src/main/assets/index.html` (tek dosya)
- Android kabuğu: `app/src/main/java/.../MainActivity.java`
- APK, GitHub Actions ile otomatik derlenir: `.github/workflows/apk-derle.yml`
- Yazı tipi: Atkinson Hyperlegible (SIL Open Font License)
