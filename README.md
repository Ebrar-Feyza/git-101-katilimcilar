# 🚀 GDG on Campus AİBÜ — Git & GitHub 101 Atölyesi

Hoş geldin! Bu repo, 18 Aralık 2026 tarihli **Git & GitHub 101** etkinliğinde ilk açık kaynak katkını (Pull Request) yapman için hazırlandı.

## 🛠️ 6 Adımda Katılım Rehberi

### 1. Fork Et
Sağ üstteki **Fork** butonuna basarak bu repoyu kendi GitHub hesabına kopyala.

### 2. Bilgisayarına İndir (Clone)
Kendi hesabındaki kopyanın linkini al ve terminalde (Windows: **Git Bash**) şu komutları çalıştır:

```bash
git clone [https://github.com/KENDI_KULLANICI_ADIN/git-101-katilimcilar.git](https://github.com/KENDI_KULLANICI_ADIN/git-101-katilimcilar.git)
cd git-101-katilimcilar
```

> **Windows Git Bash İpucu:** Linki yapıştırmak için `Ctrl + V` yerine **Sağ Tık → Paste** veya **`Shift + Insert`** kullan.

### 3. Yeni Dal (Branch) Aç
Kendi adınla yeni bir çalışma dalı oluştur (boşluk ve Türkçe karakter kullanmadan):

```bash
git switch -c ad-soyad
```

### 4. Profil Dosyanı Ekle
`katilimcilar` klasörünün içine `ad-soyad.md` (örneğin `kerem-yildirim.md`) adında yeni bir dosya oluştur ve içine şu şablonu doldur:

```markdown
# Ad Soyad

- **Bölüm / Sınıf:** Bilgisayar Mühendisliği / 2. Sınıf
- **GitHub:** @kullaniciadin
- **Kısa Not:** İlk Pull Request'im!
```

### 5. Kaydet ve Gönder (Commit & Push)
Yaptığın değişikliği kaydet ve kendi GitHub hesabına gönder:

```bash
git add .
git commit -m "Ad Soyad katilimci listesine eklendi"
git push -u origin ad-soyad
```

### 6. Pull Request (PR) Aç
Tarayıcıda kendi GitHub repona dön, üstte beliren **Compare & pull request** butonuna tıkla, kısa bir açıklama yaz ve **Create pull request** diyerek katkını gönder! 🎉
