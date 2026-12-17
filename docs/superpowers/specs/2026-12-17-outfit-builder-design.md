# Kombin Oluşturucu — Tasarım

## Amaç ve neden
Kullanıcı sevdiği markaları ve ne istediğini (tarz/durum/bütçe) seçer; uygulama bu markaların gerçek ürünlerinden bir kombin kurar. Her parçanın yanında **swap** tuşu, o parçayı uyumlu bir alternatifle değiştirir. Fiyat ve modeller gerçek ve güncel olmalı; kullanıcı kombini kaydedebilir ve ürünü markanın sitesinden satın alabilir. Hedef global. Ürün baştan **native mobil uygulama** (iOS + Android); sonradan web'i App Store için sarmalamak yok.

## Hedefler
- Marka seçimi → istek seçimi → kombin (üst, alt, ayakkabı, isteğe bağlı dış giyim/aksesuar).
- Parça bazında swap; kombinin geri kalanı sabit kalır.
- Gösterilen fiyat/stok güncel: liste verisi akıştan (saatlik–günlük), ürün detayı açılınca tek ürün için anlık doğrulama.
- Kombin kaydetme (hesapla, cihazlar arası senkron).
- Satın al → affiliate linkiyle marka sitesine yönlendirme.
- Çoklu para birimi/bölge: kullanıcının ülkesinde satılan ürünler, yerel fiyat.

## Hedef dışı (v1)
- Uygulama içi ödeme/sepet, sipariş takibi.
- Sosyal özellikler (paylaşma akışı, takip).
- Fotoğraftan kıyafet tanıma, kullanıcının kendi gardırobu.

## Anti-hedefler (çalışsa da başarısızlık sayılır)
- Scraping ile veri toplamak (ToS ihlali, App Store riski).
- Eski/yanlış fiyat ya da tükenmiş ürün göstermek.
- Uyumsuz (renk/tarz/mevsim çelişen) kombinler.
- Jenerik "AI yapımı" görünen arayüz.
- API anahtarlarının uygulama içinde bulunması.

## Kısıtlar
- Veri yalnızca resmi affiliate ağları/toplayıcılardan (Awin, Rakuten, CJ, Impact, ShopStyle Collective vb.). Marka kapsamı, onaylanan programlarla sınırlı.
- Ağ onayları zaman alır; geliştirme, örnek/ sabit akış verisiyle başlamalı.
- App Store: harici satın alma linki fiziksel ürün için serbest (IAP gerekmez).

## Yaklaşımlar
| Yol | Artı | Eksi |
|---|---|---|
| **A. Affiliate akışları + kendi sunucumuz (seçildi)** | Yasal, kararlı, global, komisyon geliri, hızlı kombin üretimi | Ağ başvuruları; sunucu işletme |
| B. Sunucusuz, uygulamadan doğrudan API | Basit | Anahtarlar uygulamada açık; yavaş; ölçeklenmez |
| C. Scraping | Her marka | ToS ihlali, kırılgan, App Store riski |

Kullanıcı A'yı seçti: satın alma + global hedefiyle uyumlu tek yol.

## Kararlaştırılan "nasıl"
- **Uygulama:** Kotlin Multiplatform + Compose Multiplatform (tek kod tabanı, iOS + Android).
- **Sunucu:** Kotlin (Ktor); paylaşılan domain modelleri `shared` modülünde.
- **Mimari:**
  - *Ingestion:* Zamanlanmış işler ağ akışlarını çeker → normalize (kategori, renk, tarz, mevsim, bölge, fiyat) → veritabanına yazar. Tükenen ürünler pasifleşir.
  - *Outfit engine:* Seçili markalar + istek → kategori başına aday havuzu → uyum puanı (renk uyumu, tarz etiketi, bütçe) → kombin. Swap, aynı kısıtla bir sonraki en iyi adayı döner.
  - *Fiyat doğrulama:* Detay açılınca sunucu ağ ürün API'sinden (varsa) tek ürünü tazeler; kısa süreli önbellek.
  - *Hesap + kayıtlı kombinler:* Sunucu veritabanında; kombin ürün kimliklerini saklar, açılışta güncel fiyatla gösterilir, tükenen parça işaretlenir.
- **Gizli anahtarlar** yalnızca sunucuda, ortam değişkenlerinde.

## Kullanıcı kararları
- **Ağ onayı yok:** v1 geliştirme örnek akış verisiyle başlar. Ingestion, ağdan bağımsız bir `FeedSource` arayüzü üzerinden yazılır; örnek CSV/JSON akışı ilk uygulamadır, gerçek ağlar onaylandıkça eklenir.
- **Başlangıç bölgeleri:** ABD (USD) ve AB (EUR). GDPR geçerlidir: açık rıza, hesap silme, veri dışa aktarma, sunucu AB'de veya GDPR uyumlu barındırma.

## Kurucunun kararları (kullanıcı onayına açık)
- **Maliyet:** Bütçe belirtilmedi; v1 sade kurulur: tek Ktor servisi + PostgreSQL, Docker ile, ucuz tek barındırmaya uygun. Kuyruk/ayrı servis gerekirse sonra.
- **Fiyat tazeliği:** Liste verisi en fazla 24 saatlik olabilir; daha eskisi gösterilmez. "Satın al" yönlendirmesinden önce, ağın ürün API'si varsa fiyat ve stok o an tekrar kontrol edilir. API yoksa yanında "son güncelleme: X saat önce" bilgisi gösterilir.
- **Uyum etiketleme:** Başlangıçta kurallar ve anahtar kelimeler kullanılır: kategori eşleme, renk sözlüğü ve marka/kategori bazlı tarz etiketleri. Feed'den çıkarılamayan etiketler için ingestion sırasında opsiyonel bir LLM zenginleştirme adımı eklenir. Bu adım arkaya takılabilir tasarlanır, sonuçlar önbellekte tutulur.
- **Hesapsız kullanım:** Kombin oluşturma ve swap hesapsız çalışır; bölge ve marka tercihleri cihazda saklanır. Kaydetmek için giriş gerekir. Giriş yapılınca cihazdaki tercihler hesaba taşınır.

## Ekranlar (taslak)
1. Onboarding: bölge, marka seçimi (arama + ızgara).
2. İstek: tarz/durum çipleri, bütçe aralığı, cinsiyet/beden kategorisi.
3. Kombin: dikey parça listesi, her satırda görsel–marka–fiyat–⟳ swap; toplam fiyat; Kaydet.
4. Ürün detayı: güncel fiyat, beden/stok, "Mağazada satın al".
5. Kaydedilenler.

## Kurucuya bırakılanlar
- Veritabanı ve barındırma seçimi, iş zamanlayıcı, önbellek katmanı.
- Uyum puanı algoritmasının ayrıntısı (kural tabanlı başlangıç yeterli).
- Kimlik doğrulama sağlayıcısı (Apple ile giriş iOS'ta zorunlu, sosyal giriş varsa).
- Görsel tasarım dili (frontend-design ilkeleri ile).
