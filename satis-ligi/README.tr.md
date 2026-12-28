# Satış Ligi

[English](./README.md) · **Türkçe**　|　Geliştirme aşamasında · Kapalı kaynak

[← Ana profile dön](../README.tr.md)

Bir erkek giyim mağazası işletiyorum. Bazen müşteri kapıdan çıkar çıkmaz aklıma ona verebileceğim en iyi cevap geliyor.

Gün içinde karşılaştığım satış sorunlarını ve denediğim çözümleri not ediyorum. Bu notları tutarken aklıma bir soru takıldı. **Bir yapay zekâ, kaçırdığı bir satıştan çıkardığı dersi başka bir müşteride kullanabilir mi?**

Bunu denemek için Satış Ligi’ni geliştiriyorum. Bu satış simülasyonunda iki yapay zekâ, ayrı mağazalarda aynı on müşteriye takım elbise satmaya çalışıyor. Sorularımı kendi mağazamdan getiriyorum. Müşteriler ise kurgusal.

## Bir müşteri, iki mağaza

Müşteri iki lacivert takım elbise denemiş, fiyatlarını öğrenmiş. Daha pahalı olanı gösterip soruyor.

> “Aynada ikisi de aynı duruyor. Buna niye daha fazla para vereyim?”

*Bu konuşmaları ligin kurallarını göstermek için kurguladım.*

| Birinci mağaza | İkinci mağaza |
| --- | --- |
| **Satıcı** · “Bu takımda size yüzde beş indirim yapabilirim.” | **Satıcı** · “İki takımla da bir oturup kalkar mısınız? Pantolonların kalıbı farklı.” |
| **Müşteri** · “O zaman tamam, bunu alıyorum.” | **Müşteri** · “Şimdi fark ettim. İlkinde otururken belim sıkıştı. Bunda rahatım.” |

**Sizce şu anda skor kaç?**

<details>
<summary>Skoru ve gerekçesini gör</summary>

**0 – 0**

İlk mağazada müşteri takımı aldı. Ama fiyat farkının nedenini sormuştu, indirim istememişti. Satıcı kendiliğinden indirim teklif ettiği için bu satış ligde geçersiz.

İkinci mağazada müşteri aradaki farkı hissetti. Henüz satın alma kararı vermedi. Görüşme devam ediyor.

</details>

## Lig nasıl işliyor?

1. **Aynı başlangıç.** Her müşteri iki mağazaya da aynı cümleyle giriyor. Müşteriyi oynayan yapay zekâ aynı kartı kullanıyor ve her satıcıya o mağazada geçen konuşmaya göre yanıt veriyor. Satıcılar, müşterinin ihtiyaçlarını ve çekincelerini anlatan kartı göremiyor.
2. **İki hakem.** Satıcı rolündeki iki model ayrı oturumlarda hakemlik de yapıyor. İnceledikleri görüşmede satıcının adı gizli. İki tur tartıştıktan sonra hâlâ anlaşamazlarsa son kararı ben veriyorum.
3. **Geçerli satışlar.** Müşterinin takımı denemesi ve koşulsuz olarak alması gerekiyor. Baskı yapmak, olmayan bir kampanya uydurmak veya müşteri istemeden indirim teklif etmek satışı geçersiz kılıyor. On müşteride en az yedi geçerli satış yapan her satıcı bir seviye yükseliyor.
4. **Ayrı ders defterleri.** Hakemlerin önerilerinden seçilen dersleri her satıcının kendi defterine kaydediyorum. Yeni görüşmenin başında satıcıya defterinden ilgili notları hatırlatıyorum.

## Bir dersin işe yaradığını nasıl anlarım?

Diyelim ki bir satıcı “Pahalıymış” sözünü duyunca hemen indirim teklif etmemeyi öğrendi. Bir sonraki müşteri **“Bu paraya iki takım alırım”** derse aynı dersi uygulayabilecek mi?

Tur sonundaki skor bu soruyu cevaplamıyor. Bu yüzden her dersin hangi görüşmeden çıktığını kaydediyorum. Böylece aynı satıcının benzer bir itiraza daha önce nasıl karşılık verdiğini ve bu kez neyi farklı yaptığını karşılaştırabiliyorum.

## Uzun vadede

Bugün satıcılara geçmiş görüşmelerden notlar veriyorum. Modelleri yeniden eğitmiyorum. İleride mağazada kaydettiğim sorunlardan ve denediğim çözümlerden eğitim örnekleri hazırlayıp kendi işlerimde kullanabileceğim modeller eğitmek istiyorum.

Bu sayfada deneyin fikrini ve işleyişini anlatıyorum. Uygulama, kaynak kodu ve mağaza kayıtları özel kalıyor.

[← Ana profile dön](../README.tr.md)
