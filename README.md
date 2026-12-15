# Kestane Şekerci Hüsnü Usta — Stil Rehberi ve Erişilebilirlik Raporu (Hafta 10)

## 1. Müşteri Profili ve Zorluk Satırı
* **Müşteri:** Kestane Şekerci Hüsnü Usta (1952'den beri)
* **Zorluk Satırı:** Yaşlı kullanıcı (78 yaşındaki Hüsnü Usta ve yaşlı müşteriler), büyük yazı boyutu (minimum `18px`), yüksek kontrast ve kolay tıklanabilir geniş hedefler (`min-height: 60px`).

## 2. Stil Rehberi (CSS Değişkenleri)

### 5 Renkli Palet (`:root`)
* `--ana: #0f2a1d` — Ana zemin rengi (Koyu orman yeşili)
* `--ikincil: #17382a` — Kart ve yan panel zemini
* `--koyu: #08170f` — Üst bant, alt bilgi ve koyu buton metni
* `--yazi: #f5ecd6` — Ana metin rengi (Yüksek kontrastlı krem)
* `--vurgu: #d8914a` — Bakır kazan rengi (Butonlar, fiyatlar ve vurgu çizgileri)

### 2 Yazı Tipi
* `--font-baslik: Georgia, "Times New Roman", serif` — Başlıklar (`h1`, `h2`, `.logo`) için geleneksel ve okunaklı tırnaklı yazı tipi.
* `--font-govde: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif` — Gövde metinleri ve menüler için ekran okunabilirliği yüksek tırnaksız yazı tipi.

## 3. Lighthouse Erişilebilirlik Raporu
* **Lighthouse Erişilebilirlik (Accessibility) Puanı:** **100 / 100**

### Düzeltilen 3 Erişilebilirlik İyileştirmesi
1. **Yüksek Kontrast ve Okunabilir Tipografi (WCAG AAA):** Yaşlı kullanıcıların metinleri rahat okuyabilmesi için ana zemin (`#0f2a1d`) ile metin rengi (`#f5ecd6`) arasında 11.8:1 kontrast oranı sağlandı, gövde yazı boyutu `18px` ve satır aralığı `1.6` olarak sabitlendi.
2. **Klavye Odak Göstergesi ve Atlama Bağlantısı:** Görme veya motor zorluğu yaşayan ve klavye ile gezinen kullanıcılar için tüm bağlantı/butonlara belirgin `:focus-visible` dış çizgisi ve sayfa başına `"Ana içeriğe atla"` (`skip-link`) bağlantısı eklendi.
3. **Geniş Dokunma Hedefleri ve Anlamsal Etiketleme:** Tıklama zorluğunu önlemek için tüm sipariş butonlarının yüksekliği en az `60px` yapıldı ve `<nav>`, `<section>` gibi bölgelere ekran okuyucular için açıklayıcı `aria-label` öznitelikleri tanımlandı.
---

## 4. Hafta 11 — Figma Ana Sayfa Tasarımı ve Kod Eşleşmesi

* **Figma Ortak Tasarım Dosyası:** [Hüsnü Usta Ana Sayfa Tasarımı (Figma)](https://www.figma.com/design/wLGplRkhArkXN5IXI3j6uG/Web-Tasar%C4%B1m-Figma-%C3%96devi?node-id=0-1&t=J9xfssv2mOefvmPu-1)
* **Eşlenen Bölüm:** Kartlar (Kutu Fiyatları — 3 Sütunlu Responsive Grid)
* **Kullanılan Stil Rehberi:** `--ana` (`#0f2a1d`), `--ikincil` (`#17382a`), `--vurgu` (`#d8914a`), `--yazi` (`#f5ecd6`), `--font-baslik` (Georgia) ve `--font-govde` (Segoe UI).

### Tasarım ve Canlı Sayfa Karşılaştırması

| Figma Tasarımı (Kartlar Bölümü) | Canlı Web Sayfası (Kartlar Bölümü) |
| :---: | :---: |
| ![Figma Kartlar Tasarımı](figma-kartlar.png) | ![Canlı Site Kartlar Görünümü](site-kartlar.png) |

---

## 5. Hafta 12 — İstem Karşılaştırması ve Kod Denetim Raporu

### 5.1. Kötü İstem vs. İyi İstem Karşılaştırması (Yeni Bölüm: Sipariş ve İletişim Formu)

| Kriter / Başlık | Kötü İstem (Belirsiz) | İyi İstem (Kapsamlı ve Kurallı) |
| :--- | :--- | :--- |
| **Yazılan İstem (Prompt)** | *"Siteme bir iletişim formu yap."* | *"Kestane Şekerci Hüsnü Usta sitesi için `--ana` (`#0f2a1d`), `--ikincil` (`#17382a`), `--koyu` (`#08170f`), `--vurgu` (`#d8914a`) ve `--yazi` (`#f5ecd6`) CSS değişkenlerini kullanan bir Sipariş ve İletişim Formu oluştur. Müşteri 78 yaşında olduğu için tüm metinler en az `18px`, satır aralığı `1.6` olsun; her `<input>` için `<label>` bulunsun ve gönder düğmesi büyük (`min-height: 60px`) tasarlanıp odak (`:focus-visible`) halkası eklensin."* |
| **Üretilen Sonuç Özeti** | Beyaz zeminli, küçük (`13px`) yazılı, `<label>` etiketi olmayan, sadece `placeholder` kullanan ve site temasıyla uyumsuz standart bir form üretti. | Site renk paletiyle uyumlu, büyük yazılı (`18px`), yüksek kontrastlı, erişilebilir ve mobil uyumlu bir sipariş formu üretti. |
| **Denetim Puanı** | **30 / 100** | **85 / 100** *(Denetim sonrası düzeltmelerle 100/100)* |

---

### 5.2. İyi İstemin Ürettiği Kodda Bulunan Hatalar ve Düzeltmeler

| # | Bulunan Hata / Eksiklik | Neden Hata? (Denetim Kriteri) | Yapılan Düzeltme |
| :-: | :--- | :--- | :--- |
| **1** | Form etiketlerinde (`<label>`) `for` özniteliği ile `<input>` `id` eşleşmesi eksikti. | Ekran okuyucular ve yaşlı kullanıcılar etikete tıkladığında kutuya odaklanamıyordu (Erişilebilirlik hatası). | Tüm `<label for="...">` ve `<input id="...">` öznitelikleri birebir eşlendi (`ad-soyad`, `telefon`, `kutu-secim`, `notunuz`). |
| **2** | Gönder butonundaki metin rengi beyaz (`#ffffff`) ile bakır (`#d8914a`) zemin üzerinde düşük kontrast oluşturuyordu. | WCAG AA kontrast oranı ($4.5:1$) sağlanmadığı için yaşlı gözler yazıyı seçmekte zorlanıyordu. | Buton yazı rengi koyu zemin rengi olan `var(--koyu)` (`#08170f`) ve kalın (`bold`) yapıldı. |
| **3** | Kutu seçimi (`<select>`) ve mesaj kutusunda (`<textarea>`) `line-height` varsayılan değerde (`1.2`) kalmıştı. | Müşteri dosyasındaki *"Yazı boyutu en az 18px, satır aralığı 1.6"* kuralına aykırıydı. | Tüm form elemanlarına `font-size: 18px; line-height: 1.6;` kuralı eklendi. |
| **4** | Klavye ile gezinirken (`Tab` tuşu) odak çizgisi (`outline`) gizlenmişti. | Klavye erişilebilirliğini bozuyordu. | `:focus-visible` için belirgin `3px solid var(--vurgu)` odak çerçevesi tanımlandı. |
| **5** | Buton yüksekliği varsayılan boyutta (`36px`) bırakılmıştı. | Müşterinin *"düğmeler kocaman olsun"* isteğine aykırıydı. | Mevcut `.dugme` sınıfı ile birleştirilerek `min-height: 60px` ve mobilde `width: 100%` yapıldı. |
| **6** | Form gönderildiğinde sayfa yenileniyor ve kullanıcıya geri bildirim verilmiyordu. | Kullanıcının sipariş talebinin alındığını anlamasını engelliyordu. | Semantik doğrulama (`required`, `type="tel"`) ve erişilebilir durum mesajı (`role="status"`, `aria-live="polite"`) eklendi. |
