# Simülasyon veri seti: 1.000 sanal kişi

**Simülasyon verisidir; gerçek kişi ya da hasta verisi içermez ve klinik başarı göstermez.**

- **Nasıl üretildi:** sahte modülün vücut modeliyle (`uygulama/ortak/src/sahte/vucutModeli.ts`), her kişiye ayrı tohum. Yeniden üretmek için: `cd uygulama/ortak && npx tsx scripts/veri-seti-uret.ts` (dört çekirdekte ~80 saniye).
- **Boyut:** 1.000 sanal kişi × 42 gece. Her satır bir kişinin bir gecesidir. Değişim içeren senaryolar 15. gecede başlar.
- **Dosyalar:** `sutyen.csv.gz` ve `ic-camasiri.csv.gz` (her biri 500 kişi: 200 dengeli, 300 senaryolu).
- **Sütunlar:** `kisi`, `senaryo`, `siddet` (senaryonun kişiye göre çarpanı), `gece`, `kalite`, `uyari_seviyesi` (0–3), `sistemik_sapma_c` ve bölge başına `fark_<bölge>_c` (sol − sağ, °C).
- **Parametre kaynakları:** web sitesinde `/veri-seti` sayfası; doğrulama durumlarıyla `docs/05-literatur.md` A7. "Tasarım seçimi" yazan parametrelerin (artış hızı, gürültü, uyarı kuralı) literatür kaynağı yoktur.
- **Sınır:** senaryoların biçimi ve büyüklüğü elle seçildi. Bütün sapma senaryolarının işaretlenmesi yazılımın kurduğumuz senaryoyu yakaladığını gösterir, duyarlılık ölçümü değildir.
- EIT modelinin eğitim verisi ayrıdır: `analiz/ON-BULGULAR.md`.
