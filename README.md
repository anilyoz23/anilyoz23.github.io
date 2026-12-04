# anilcodez

Anıl Yağız Öz'ün kişisel sitesi. Yazılım, yapay zeka ve tasarım üzerine içerikler, çizimler ve çalışmalar.

**Canlı site:** [aniloz.dev](https://aniloz.dev/)

![anilcodez paylaşım kapağı](assets/og-cover.png)

## Neler var?

- **Açık / koyu tema.** Site cihazın ayarına uyar. Butonla seçilen tema, cihaz ayarı değişene kadar hatırlanır.
- **Çalışmalar.** İçerik serileri ve projeler için kartlar (ör. Fırsat Radarı).
- **İletişim.** E-posta, Instagram, LinkedIn ve GitHub bağlantıları.
- **Bağlantılar sayfası.** [/links](https://aniloz.dev/links/) Linktree yerine kullanılan, site temasında link-in-bio sayfası.
- **DM sayfaları.** `/dm/` altında Instagram DM otomasyonunun gönderdiği sayfalar; ilki [/dm/claude-video](https://aniloz.dev/dm/claude-video/) (5 araç + tek dokunuşla kopyalanan kurulum prompt'u). İkincisi [/dm/tarz](https://aniloz.dev/dm/tarz/) (kendi stil skill'ini kurma prompt'u). Üçüncüsü [/dm/depo](https://aniloz.dev/dm/depo/) (Claude limitini daha az harcayan 5 araç, kurulum komutları ve hepsini kurma prompt'u). Dördüncüsü [/dm/montaj](https://aniloz.dev/dm/montaj/) (Claude Code ile video kurgulamanın 5 adımı için hazır prompt'lar ve kurulum). Beşincisi [/dm/skill](https://aniloz.dev/dm/skill/) (Claude'a soru sordurup SKILL.md'yi kendisine yazdıran prompt; Claude Code ve claude.ai'de kullanımı). Altıncısı [/dm/taslak](https://aniloz.dev/dm/taslak/) (kağıda ya da iPad'e çizilen taslağı Claude Code ile animasyona çevirmenin 5 adımı, kurulum ve hazır prompt'lar). Yedincisi [/dm/slop](https://aniloz.dev/dm/slop/) (yapay zeka kokusunu silen 6 skill: humanizer, stop-slop, no-ai-slop, avoid-ai-writing, anti-slop, insanca; linkler, kurulum komutları ve insanca + humanizer kurulum prompt'u).
- **Video sayfaları.** `/video/` altında YouTube videolarının açıklamasındaki linkin gittiği sayfalar; ilki [/video/claude-md-sablon](https://aniloz.dev/video/claude-md-sablon/) ("Claude Code'u 12 Dakikada Öğren" videosu: kopyalanabilir CLAUDE.md şablonu, onu soru sorarak dolduran prompt, videodaki komutlar ve kurulum komutları).
- **Portfolyo.** [/portfolio](https://aniloz.dev/portfolio/) İşverenler ve ajanslar için İngilizce portfolyo: GDG İstanbul / DevFest İstanbul 2026 sosyal medya işleri, @anilcodez Reels'leri ve YouTube uzun videoları. Videolar `portfolio/media/` içinde 720p sıkıştırılmış durur ve tıklayınca oynar; YouTube videosu tıklanınca yüklenir. İkinci stil [/portfolio/elan](https://aniloz.dev/portfolio/elan/) ÉLAN parfüm prototipinin görünümünde; sayfaların üstündeki Classic / Élan seçicisiyle geçilir, seçim tarayıcıda hatırlanır ve /portfolio açılınca o stile gider.
- **Özel 404 sayfası.** Yapay zeka sohbeti tarzında, "yanıtı yeniden oluştur" butonlu.
- **Paylaşım önizlemesi.** Link WhatsApp, Instagram ya da LinkedIn'de kapak görseliyle görünür.
- **Hafif.** Framework yok, build adımı yok. Tek HTML dosyası, WebP görseller, yerel fontlar.

## Dosya yapısı

```
index.html     Ana sayfa (HTML, CSS ve JS tek dosyada)
dm/            DM otomasyonundan gelenler için sayfalar
video/         YouTube videolarının açıklamasından gelenler için sayfalar
portfolio/     İngilizce portfolyo; media/ içinde sıkıştırılmış videolar ve posterler
links/         Instagram biyografisi için bağlantılar sayfası
404.html       Bulunamayan sayfalar için hata ekranı
CNAME          Özel alan adı (aniloz.dev)
robots.txt     Arama motorlarına tarama izni
sitemap.xml    Arama motorları için sayfa listesi
assets/        Görseller, favicon, paylaşım kapağı ve fontlar
```

## Bilgisayarda açmak

```bash
python3 -m http.server 8791
```

Sonra tarayıcıda `http://localhost:8791` adresine git.

## Güncelleme

1. `index.html` içinde değişikliği yap.
2. Yeni bir çalışma eklemek için `<div class="projects">` içindeki bir `<article class="project">` bloğunu kopyalayıp başlık, açıklama, görsel ve bağlantıyı değiştir. Görseller `assets/` içinde WebP olarak durur, açık ve koyu tema için ayrı birer sürüm kullanılır.
3. Commit atıp `main` dalına gönder. GitHub Pages siteyi bir iki dakika içinde yayına alır.

## Yazım notu

Sitede "yapay zeka" ve "hikaye" şapkasız yazılır.

## İletişim

- E-posta: [anilcodez@gmail.com](mailto:anilcodez@gmail.com)
- Instagram: [@anilcodez](https://www.instagram.com/anilcodez/)
- LinkedIn: [anilyoz](https://www.linkedin.com/in/anilyoz)

## Lisanslar

Fontlar kendi lisanslarıyla kullanılır: Satoshi ([assets/Satoshi-Lisans-FFL.txt](assets/Satoshi-Lisans-FFL.txt)) ve JetBrains Mono ([assets/JetBrainsMono-Lisans-OFL.txt](assets/JetBrainsMono-Lisans-OFL.txt)). Çizimler ve içerikler Anıl Yağız Öz'e aittir.
