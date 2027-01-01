# CV Optimizasyon

> CV'ni bir iş ilanına göre analiz eden, eksik anahtar kelimeleri gösteren ve ATS uyumlu hale getiren araç.

## Problem

İş başvurularının büyük kısmı otomatik sistemler (ATS) tarafından anahtar kelime uyumuna göre elenir. Adaylar aynı CV'yi onlarca ilana gönderir; ilanın istediği becerilerle CV'deki ifadeler örtüşmediği için mülakata bile çağrılmaz. Profesyonel CV danışmanlığı ise pahalıdır.

## Çözüm

CV Optimizasyon, PDF/DOCX CV'yi ve iş ilanı metnini karşılaştırır. İlanın gerektirdiği becerileri, eksik kalanları, güçlü eşleşmeleri ve ATS'nin okuyamayabileceği biçim sorunlarını raporlar. Kullanıcının onayıyla CV'deki başarı maddelerini ilana uygun şekilde yeniden ifade eder — asla olmayan bir deneyim uydurmaz.

## Hedef Kitle

- İş arayan yazılımcılar, mühendisler, yeni mezunlar
- Kariyer değiştiren profesyoneller
- Üniversite kariyer merkezleri ve işe alım koçları

## Özellikler

### MVP

- [ ] CV yükleme (PDF/DOCX) ve yapılandırılmış ayrıştırma (eğitim, deneyim, beceri, dil)
- [ ] İş ilanı yapıştırma veya URL'den çekme
- [ ] Eşleşme raporu: eşleşen beceriler, eksik beceriler, kısmi eşleşmeler
- [ ] Uyum puanı (0–100) ve kategori bazlı kırılım
- [ ] ATS biçim kontrolü: tablo, sütun, grafik, taranmış PDF, başlık stili
- [ ] Öneriyle yeniden yazma (yalnızca var olan deneyime dayalı, onaylı)
- [ ] Sürüm geçmişi: her ilana özel CV varyantı

### Sonraki Sürümler

- [ ] Kapak mektubu taslağı
- [ ] Mülakat soruları hazırlığı (ilana ve CV'ye özel)
- [ ] LinkedIn profil analizi
- [ ] Çoklu dil (İngilizce ilanlar için)
- [ ] İşe alım uzmanı görünümü: ATS simülasyonu

## Teknoloji Yığını

| Katman | Öneri | Neden |
| --- | --- | --- |
| Ön yüz | Next.js 15 + TypeScript + Tailwind CSS | Yükleme, rapor görünümü, düzenleyici |
| CV ayrıştırma | `pdf-parse`/`pdfjs` + `mammoth` (DOCX) + LLM ile yapılandırma | Farklı formatlardan güvenilir veri |
| Eşleştirme | Gömme benzerliği + anahtar kelime sözlüğü (TR/EN) | "JS" ↔ "JavaScript" gibi eş anlamlar |
| Dil modeli | Sağlayıcıdan bağımsız LLM | Yeniden yazma ve öneri |
| Veritabanı | PostgreSQL + Prisma | Kullanıcı, CV, ilan, rapor |
| PDF çıktı | Şablonlu PDF üretici | ATS uyumlu tek sütun çıktı |
| Gizlilik | CV'ler özel depoda, şifreli, silme seçeneği | Hassas kişisel veri |

## Mimari (Özet)

1. CV yüklenir; metin çıkarılır, LLM ile yapılandırılmış JSON'a dönüştürülür, kullanıcı düzeltir.
2. İlan metni beceri ve gereksinim listesine ayrıştırılır (deneyim yılı, araçlar, sertifikalar, yumuşak beceriler).
3. Eşleştirme katmanı sözlük + gömme benzerliği ile her gereksinimi CV'deki kanıtlarla eşler; "kanıtsız" iddiaları ayırır.
4. Rapor ve öneriler üretilir; yeniden yazma yalnızca kullanıcının seçtiği maddeler için yapılır ve mevcut deneyime bağlı kalır.
5. Kullanıcı ATS uyumlu şablonla yeni CV varyantını PDF/DOCX indirir.

## Temel Veri Modeli

- `User` — hesap, plan
- `Resume` — orijinal dosya, ayrıştırılmış içerik, sürümler
- `JobPosting` — ilan metni, kaynak URL, ayrıştırılmış gereksinimler
- `MatchReport` — puan, eşleşen/eksik gereksinimler, biçim uyarıları
- `Suggestion` — madde, öneri metni, kabul/ret durumu
- `ResumeVariant` — ilana özel CV sürümü

## Yol Haritası

| Hafta | Çıktı |
| --- | --- |
| 1 | CV yükleme, ayrıştırma, düzenleme |
| 2 | İlan ayrıştırma, eşleştirme motoru, puan |
| 3 | ATS biçim kontrolü, rapor arayüzü |
| 4 | Öneriyle yeniden yazma, PDF çıktı, beta |
| 5+ | Kapak mektubu, mülakat hazırlığı, LinkedIn |

## Başarı Metrikleri

- Kullanıcıların ATS uyum puanını ortalamada 20+ artırması
- İndirilen CV varyantı başına ≥ 1.5 yeniden yazma kabulü
- 30 gün içinde ikinci ilan analizi yapma oranı ≥ %30

## Riskler ve Önlemler

| Risk | Önlem |
| --- | --- |
| Kullanıcıyı deneyim uydurmaya teşvik | Yeniden yazma yalnızca mevcut kanıtı ifade eder; "uydurma ekleme" kuralı |
| CV'lerin hassas veri olması | Şifreleme, saklama süresi sınırı, hesap silme ile kalıcı silme |
| ATS kurallarının şirkete göre değişmesi | Genel en iyi uygulamalar + "sistem garanti vermez" açıklaması |
| LLM maliyeti | Ücretsiz katmanda ayda 3 analiz |

## Gelir Modeli

- **Ücretsiz:** Ayda 3 ilan analizi, temel rapor
- **Pro (₺149/ay):** Sınırsız analiz, yeniden yazma, kapak mektubu, sürümler
- **Kariyer Paketi (₺499 tek seferlik):** 10 ilan + mülakat hazırlığı

## Katkı

Öneri ve hata bildirimleri için Issue açabilirsin.

## Lisans

MIT
