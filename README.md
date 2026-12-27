# Mağazadan çalışma masasına

**Türkçe** · [English](./README.en.md)

Ben Hazar. Merak ettiğim konularda deneyler yapan, kendi hayatımdaki problemleri teknolojiyle çözmeye çalışan ve öğrendiklerimi insanlarla paylaşan bir girişimciyim.

Bir erkek giyim mağazası işletiyorum. Bazen gün boyu aklımda kalan soru, bir müşterinin “Pahalıymış” derken aslında neyi kastettiği oluyor. Son zamanlarda bir de kendi yapay zekâ asistanımın beni ne kadar tanıyabileceğini düşünüyorum.

## Jarvis sizi gerçekten tanıyor mu?

Instagram’da kendi Jarvis’ini yapan insanlara denk gelmişsinizdir. Ben o videoları izlerken hep şunu merak ediyorum. **Kamera kapandığında o asistan hayatınıza ne katıyor?**

Diyelim ki bir yıl önce heyecanla başladığım bir işten vazgeçtim. Bugün aynı fikirle **ARYA**’ya döndüm. Aramızda şöyle bir konuşma geçmesini isterdim.

> **Ben** — O işi tekrar denesek mi?
>
> **ARYA** — Geçen yıl bu fikir mağazada yaşadığın bir sorundan çıkmıştı. Sonra her akşamını işe ayırınca arkadaşlarına hiç vakit kalmadığını söylemiştin. Bu kez akşamlarını kendine ayırabileceğin bir yol düşünelim mi?

Bu konuşmada benim için en değerli kelime “akşamlarını”. Çünkü fikrin nereden çıktığını, o dönem neler yaşadığımı ve sonunda neden vazgeçtiğimi bilen bir asistan, bugün bana başka bir yol önerebilir.

### ARYA’yı bu yüzden geliştiriyorum

Yıllar içinde beni tanıyan bir kişisel yapay zekâ asistanı istiyorum. Arkadaşlarımın hayatımdaki yerini, birlikte yaşadıklarımızı ve bunların bende nasıl bir iz bıraktığını anlayabilsin. Bazen bir öneride bulunsun, bazen de önce “Bugün hâlâ böyle mi hissediyorsun?” diye sorsun. Bir asistanda aradığım duygusal zekâ biraz da bu.

Mağazadaki işlerim, antrenmanlarım, bedenime dair takip ettiğim veriler ve evim aynı hayatın parçaları. ARYA’nın masaüstü uygulamasında bunları bir araya getiriyorum. Evimin üç boyutlu modeli de bu uygulamanın içinde.

**Beynim**, ARYA’nın kişisel hafızasını incelemek için geliştirdiğim üç boyutlu bilgi haritası. Burada kişiler, notlar ve projeler arasındaki bağlantıları görebiliyor, bir bağlantının neden kurulduğunu anlamak için kaynak nota dönebiliyorum.

*Kullandığım yapay zekâ modeli değişse de bu hafızanın benimle kalmasını istiyorum. ARYA’nın kodu ve kişisel kayıtlarım özel.*

## Diğer çalışmalarım

### [Satış Ligi](./satis-ligi/README.md)

İki yapay zekâ aynı on kurgusal müşteriye takım elbise satmaya çalışıyor. Müşteri “Alıyorum” dediği hâlde satıcı nasıl sıfır puan alabilir?

[İki konuşmayı oku ve skoru tahmin et →](./satis-ligi/README.md)

<table>
<tr>
<td width="50%" valign="top">
<sub>MAĞAZA EĞİTİMİ</sub>
<h3>Bay Etiket</h3>
<p>Mağazada karşılaştığım satış sorunlarından kısa dersler hazırlıyorum. İki takım elbise arasındaki fiyat farkını müşteriye nasıl anlatırsınız?</p>
</td>
<td width="50%" valign="top">
<sub>VİDEO ÜRETİMİ</sub>
<h3>Bay Yönetmen</h3>
<p>Bir fikri senaryoya, senaryoyu da sahnelere dönüştürürken yapay zekâdan nasıl yararlanabileceğimi deniyorum. Şu sıralar aynı karakteri farklı sahnelerde tutarlı çizdirmekle uğraşıyorum.</p>
</td>
</tr>
</table>

## Deney defteri

<details>
<summary><b>Satış Ligi · Müşterinin yanıtını beklerken geçen süreyi nasıl kısalttım?</b></summary>

Üç kurgusal müşteriyle yapılan görüşmelerden 23 adım seçtim. Müşteriyi oynayan modelin her adımda ne kadar sürede yanıt verdiğini XHigh ve Medium ayarlarında ölçtüm. Her adımda müşteri kartını, konuşma geçmişini ve satıcının son mesajını sabit tuttum.

| Yanıt süresi | XHigh | Medium |
| --- | ---: | ---: |
| Ortalama | 61,01 sn | 15,42 sn |
| Medyan | 52,31 sn | 15,78 sn |

Medium bu denemede 23 adımın tamamında daha hızlıydı. Ortalama bekleme süresi **%74,7** kısaldı.

İki ayarda da müşteri aynı kararı verdi. Yine de yanıtlar arasında önemli bir fark gördüm. Bir yanıtta müşteri, henüz beden seçilmeden kıyafeti denemiş gibi konuştu. Kararların eşleşmesi, yanıtların aynı kalitede olduğunu göstermiyor. Bu denemede satış başarısını ölçmedim.

</details>

<details>
<summary><b>ARYA · On dakikalık kayıtla nasıl bir ses elde ettim?</b></summary>

ARYA için tasarladığım sesi Piper ile denedim. Küçük bir modeli 222 cümleden oluşan yaklaşık on dakikalık bir ses kaydıyla 650 tur eğittim. Kelimeler kulağıma bulanık geldi. Bu sürümü ARYA’ya bağlamadım.

</details>

---

**Sizin asistanınız** yıllar önce yaşadığınız tek bir şeyi hatırlayabilseydi, bugün size nasıl farklı bir cevap verirdi?
