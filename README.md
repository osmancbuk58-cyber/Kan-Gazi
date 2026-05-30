# Kan Gazı · Cep

Pediatrik kan gazı yorumcusu. Tek sayfa, 5 adımlı analiz.

## Akış

1. **Birincil bozukluk** — pH yönü + hangisi sapmış (HCO3 vs pCO2). Asidoz/alkaloz × metabolik/respiratuvar matrisinde otomatik yerleşir. Mikst bozukluklar (örn. pH normal ama hem HCO3 hem pCO2 anormal) ayrıca tespit edilir.

2. **Kompansasyon** — Beklenen vs ölçülen değer hesaplanır:
   - Met. asidoz → Winter (1.5×HCO3 + 8 ± 2)
   - Met. alkaloz → 0.7×HCO3 + 21 ± 5
   - Resp. asidoz akut/kronik → ΔHCO3 = +1/+3.5 per +10 pCO2
   - Resp. alkaloz akut/kronik → ΔHCO3 = −2/−5 per −10 pCO2
   - Sapma varsa ek primer bozukluk uyarısı

3. **Anyon açığı** — AG = Na − (Cl + HCO3). Albümin girilirse düzeltilmiş AG hesaplanır (her 1 g/dL düşüş için +2.5).

4. **Delta-delta** — ΔAG / ΔHCO3 oranı:
   - <0.4 → saf hiperkloremik
   - 0.4–1 → mikst (hem yüksek AG hem non-AG)
   - 1–2 → saf yüksek AG
   - >2 → yüksek AG + metabolik alkaloz

5. **Etiyoloji** — Yüksek AG (MUDPILES), normal AG (RTA/ishal/dilüsyonel), metabolik alkaloz (klorürle düzelen/dirençli), respiratuvar nedenleri ayrı listeler.

## Otomatik refleksler

- **DKA paterni**: yüksek AG asidoz + glukoz >200 + keton(+) → DKA Cep'e link
- **Salisilat şüphesi**: respiratuvar alkaloz + yüksek AG asidoz birlikte
- **Laktat yorumu**: >2 hafif, >4 belirgin yüksek
- **Hiperkalemi + asidoz**: tip 4 RTA / AKI / tümör lizis uyarısı
- **Normal AG asidoz → Tübül Cep linki** (UAG ile RTA/ishal ayrımı için)

## Pediatri-spesifik

- **Örnek tipi** (arter / venöz / kapiller) referans aralığı değiştirir. Default: arter.
- **Yaş grubu** (yenidoğan / süt çocuğu / çocuk). Yenidoğanda HCO3 fizyolojik olarak düşük (18-22). Default: çocuk.
- **Venöz–arter farkı**: pH ~0.03 düşük, pCO2 ~5 yüksek, HCO3 ~1-2 yüksek. Sekme değiştirince otomatik.

## Kullanım

Tek HTML dosyası. `index.html`'i aç. pH, pCO2, HCO3 zorunlu — yorum üçü girilince otomatik açılır. Diğer parametreler opsiyonel (girildikçe yorum derinleşir).

## Klinik referanslar

- Berend K. NEJM 2014 — Acid-Base Disorders
- Adrogue HJ, Madias NE. NEJM 1998 — Management of acid-base disorders
- Pediatrik venöz/arteryel korelasyon: Pediatr Emerg Care literatürü

## Sorumluluk

Karar destek aracı. Klinik karar, hasta bağlamı ve lokal protokol esastır.
