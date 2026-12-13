<p align="center">
  <img src="docs/icon.png" width="160" alt="Rugintosh ikonu">
</p>

<h1 align="center">Rugintosh</h1>

<p align="center">
  <b>Mac masaüstün için gerçek bir halı. Dağınıklığı altına süpür.</b><br>
  Kumaş fiziği · sallanan püsküller · hikâyesiyle 24 halı · üstünde uyuyan bir kedi
</p>

<p align="center">
  <a href="https://github.com/mozgor19/rugintosh/releases/latest"><b>⬇︎ macOS için indir</b></a>
  &nbsp;·&nbsp; macOS 13 Ventura ve sonrası · Apple Silicon ve Intel · ücretsiz
  &nbsp;·&nbsp; <a href="README.md">English</a>
</p>

<p align="center">
  <img src="docs/hero.jpg" alt="Masaüstünde köşesi katlanmış bir halı, altında saklanan dosyalar ve üstünde uyuyan bir kedi">
</p>

<!-- Bir ekran kaydın olunca buraya ekle:
<p align="center"><img src="docs/demo.gif" alt="Rugintosh çalışırken"></p>
-->

## Ne yapar?

Rugintosh masaüstüne, masaüstü ikonlarının hemen üstüne ve bütün pencerelerin altına bir halı serer. Köşesini kaldır, dosyaları altına sürükle, halıyı geri bırak: dosyalar gözden kaybolur. Dosyalar yerinden kıpırdamaz, halı sadece üstlerini örter.

- **Gerçek bir halı gibi davranır.** Herhangi bir yerinden tutunca ağır bir yün gibi bükülür, kendi üstüne katlanır, kırışır. Bırakınca olduğu yerde kalır. Köşesini katlarsan katlı kalır.
- **Püsküller hareket eder.** Püsküller ip ip simüle edilir: halıyı savurunca sallanır, kaldırınca sarkar, sürükleyince arkada kalır.
- **Her biri hikâyesiyle 24 halı.** Anadolu kilimlerinden Yıldızlı Uşak'a, Tebriz madalyonundan Japon dalgasına ve mid-century moderne kadar. Her halının kısa bir tanıtımı ve arkasındaki kültüre dair "Biliyor muydun?" notları var.
- **Her halıya 10 renk.** Lacivert, zümrüt, turkuaz, hardal, bordo, erik, gül kurusu, kum, antrasit ve orijinali. Renk değiştirme desenin kontrastını koruduğu için her halı her renkte okunaklı kalır.
- **Taşı, döndür, boyutlandır.** <kbd>⌥ Option</kbd>'a basılı tut, köşe tutamaçları çıkar. Köşeyi sürükleyince döner ve büyüyüp küçülür (düz açılara yapışır); ortadan sürükleyince taşınır.
- **Tek tuşla ört.** <kbd>⌥ Option</kbd> <kbd>⇧ Shift</kbd> <kbd>R</kbd> halıyı bütün masaüstüne serer; ekran paylaşımından önce birebir. Tekrar basınca katlarıyla birlikte aynen eski haline döner.
- **Bir kedi.** Arada bir bir kedi (turuncu tekir, gri tekir ya da siyah-beyaz) gelir, halıda birkaç tur dönüp uyur. Tıklarsan mırlar, halıyı çekersen kaçar.
- **Gün ışığı.** Işık saati takip eder: sabah soldan sıcak güneş, öğlen beyaz, akşam turuncu, gece sıcak bir abajur. Gölgeler de ışıkla birlikte döner.
- **Ses (varsayılan kapalı).** Halıyı sürüklerken yumuşak yün hışırtısı, düşerken boğuk bir "pof", kediyi sevince mırlama. Hepsi anlık üretiliyor, ses dosyası yok.
- **Tüm masaüstleri ya da tek masaüstü.** Halı varsayılan olarak her masaüstünde, çünkü masaüstündeki dosyalar da her masaüstünde. Halısız bir çalışma alanı mı istiyorsun? Halıyı bulunduğun masaüstüne sabitle. Masaüstleri arasında geçerken halı gecikmeden, masaüstüyle birlikte kayarak gelir.
- **Pili yormaz.** Hiçbir şey hareket etmiyorsa simülasyon ve çizim uykuya geçer.

## Halılar

<p align="center"><img src="docs/rugs.jpg" alt="24 halının hepsi"></p>

## Her halıya on renk

<p align="center"><img src="docs/colors.jpg" alt="Bir halı, on renk"></p>

## Kedi

<p align="center"><img src="docs/cats.jpg" alt="Yürüyen, oturan, uyuyan ve gerinen üç kedi"></p>

## Kurulum

1. [Son sürümden](https://github.com/mozgor19/rugintosh/releases/latest) **Rugintosh-x.y.z.dmg** dosyasını indir.
2. Aç ve **Rugintosh**'u **Uygulamalar** klasörüne sürükle.
3. Rugintosh'u aç. Masaüstünde bir halı, menü çubuğunda da küçük bir geyik ikonu belirir.

### "Apple, Rugintosh'u doğrulayamadı…"

Rugintosh henüz Apple tarafından onaylanmadığı (notarize edilmediği) için macOS ilk açılışta bir uyarı gösterir. Yine de açmak için:

- **macOS 15 Sequoia ve sonrası:** Uygulamayı bir kez aç, uyarıda **Bitti**'ye bas. Sonra **Sistem Ayarları → Gizlilik ve Güvenlik**'e git, aşağıdaki Rugintosh mesajında **Yine de Aç**'a bas ve parolanla onayla.
- **macOS 13–14:** Uygulamalar'da Rugintosh'a sağ tıkla, **Aç**'ı seç ve tekrar **Aç**'a bas.
- **Ya da Terminal'den:** `xattr -dr com.apple.quarantine /Applications/Rugintosh.app`

Bunu yalnızca bir kez yapman yeterli.

## Kullanım

| | |
|---|---|
| Halıyı sürükle | Kumaş gibi bükülür, katlanır, kayar |
| Köşeyi katla | Katlı kalır; dosyaları altına sürükle, sonra geri ört |
| <kbd>⌥</kbd>'a basılı tut | Tutamaçlar çıkar: köşeler döndürür ve boyutlandırır, orta kısım taşır, **Halılar** seçim penceresini açar |
| <kbd>⌥</kbd><kbd>⇧</kbd><kbd>R</kbd> | Bütün masaüstünü ört / halıyı geri al (sabitlenmiş halıyı bulunduğun masaüstüne de getirir) |
| Menü çubuğundaki geyik ikonu | Halı seçimi, göster/gizle, düzelt, ses, gün ışığı, kedi, kediyi çağır, tüm masaüstleri / sadece bu masaüstü, çıkış |
| Uyuyan kediye tıkla | ♥ (ses açıksa bir de mırlama) |

## Gizlilik

Rugintosh hiçbir özel izin istemez (Erişilebilirlik, Ekran Kaydı vb. yok), internete hiç bağlanmaz ve hiçbir veri toplamaz. Kaydettiği tek şey senin ayarların: hangi halı, hangi renk, nerede durduğu ve nasıl katlandığı.

## Kaldırma

Menü çubuğu ikonundan Rugintosh'tan çık ve uygulamayı Çöp Sepeti'ne at. Ayarlarını da silmek istersen:

```
defaults delete com.mozgor.rugintosh
```

## Emeği geçenler

[Mustafa Özgör](https://github.com/mozgor19) tarafından yapıldı.
Kumaş ve püskül fiziği, renk değiştirme ve sesler sıfırdan yazıldı. Halı ve kedi görselleri yapay zekâ ile üretildi, sonra uygulama için elle işlendi.

Rugintosh'u indirmek ve kullanmak ücretsiz. Ayrıntılar için [LICENSE](LICENSE).
