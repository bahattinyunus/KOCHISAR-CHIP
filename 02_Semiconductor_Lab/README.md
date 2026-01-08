# 🧪 02 Semiconductor Lab

KOCHISAR-CHIP'in kalbi olan Ar-Ge laboratuvarları, yonga tasarımından (design) üretim (manufacturing) aşamasına kadar olan tüm kritik süreçleri yönetir. Bu modül, sadece bir üretim hattı değil; aynı zamanda Türkiye'nin yarı iletken bağımsızlığının beyin merkezidir.

---

## 🧬 Ar-Ge Fazları

### Faz 1: Tasarım (Logic & Physical Design)

**ASIC Tasarımı ve PDK (Process Design Kit):**  
Savunma sanayiine özel (Custom) yonga mimarileri, genel amaçlı işlemcilerden farklı olarak, belirli bir görev için optimize edilmiş donanım çözümleridir. KOCHISAR-CHIP, müşterilerine (savunma, otomotiv) kendi **PDK'sını (Process Design Kit)** sunarak, onların da fabrika standartlarına uygun tasarım yapabilmelerini sağlar.

*   **IP Core Kütüphanesi:** USB, PCIe, DDR kontrolcüleri gibi standart bloklar hazır olarak sunulur.
*   **EDA Entegrasyonu:** Cadence ve Synopsys araçlarıyla tam uyumlu tasarım akışları.

**FPGA Programlama - Field Programmable Gate Arrays:**  
FPGA'ler, üretim sonrası programlanabilen esnek donanım platformlarıdır. Hızlı prototipleme, gerçek zamanlı sinyal işleme ve adaptif sistemler için idealdir. KOCHISAR-CHIP, FPGA tabanlı hızlı prototipleme laboratuvarları kurarak, yeni yonga tasarımlarının üretim öncesi test edilmesini ve optimize edilmesini sağlayacaktır. Bu, geliştirme süresini kısaltırken, maliyetleri de minimize eder.

**RISC-V Entegrasyonu - Açık Kaynaklı İşlemci Mimarisi:**  
RISC-V, açık kaynaklı bir işlemci mimarisidir ve lisans maliyetlerinden bağımsız olarak özelleştirilebilir. KOCHISAR-CHIP, RISC-V tabanlı yerli çekirdek (core) geliştirme programları başlatarak, Türkiye'nin kendi işlemci mimarisini oluşturmasının temellerini atacaktır. Bu, uzun vadede tam dijital egemenlik için kritik bir adımdır.

---

### Faz 2: Litografi & Fabrikasyon

<p align="center">
  <img src="../assets/semi_vision.png" alt="Semiconductor Lab Vision" width="100%">
</p>

**EUV Entegrasyonu - Extreme Ultraviolet Lithography:**  
7 nanometre ve altı düğümler (nodes) için EUV litografi teknolojisi zorunludur. Bu teknoloji, 13.5 nanometre dalga boyunda ultraviyole ışık kullanarak, silikon üzerine inanılmaz derecede küçük transistörler kazır. 

*   **ASML NXE:3400C Sistemi:** Fabrikamız, dünyanın en gelişmiş litografi tarayıcılarından biri olan NXE:3400C serisi ile donatılacaktır. Bu sistem, saatte 170 wafer işleme kapasitesine sahiptir.
*   **Vakum Ortamı:** EUV ışığı havada emildiği için, tüm süreç ultra-yüksek vakum altında gerçekleşir.

**Wafer İşleme ve FOUP Sistemleri:**  
Modern yarı iletken üretimi, 300mm (12-inch) silikon plakalar (wafer) üzerinde gerçekleşir. Her bir wafer, insan eli değmeden, **FOUP (Front Opening Unified Pod)** adı verilen kapalı taşıyıcılar içinde robotik kollarla taşınır.

*   **OHT (Overhead Hoist Transport):** Fabrika tavanında gezen raylı robotlar (OHT), FOUP'ları işlem istasyonları arasında dakikalar içinde taşır.
*   **Sıfır Kontaminasyon:** Wafer'lar asla fabrika havasıyla doğrudan temas etmez; her zaman kendi mikro-ortamlarında korunurlar.

**Kimyasal Süreç Yönetimi:**  
Yarı iletken üretimi, yüksek saflıkta (Electronic Grade) kimyasallar gerektirir. Bu kimyasalların yerel tedarik zinciri entegrasyonu, hem maliyetleri düşürür hem de tedarik güvenliğini artırır. KOCHISAR-CHIP, Türkiye'deki kimya endüstrisiyle iş birliği yaparak, bu kritik girdilerin yerli üretimini teşvik edecektir.

---

## 📊 Öngörülen Yonga Tasarım Akışı (Design Flow)

```mermaid
graph TD
    A[Sistem Gereksinimleri] --> B[Mimari Tasarım]
    B --> C[RTL Kodlama - Verilog/VHDL]
    C --> D[Sentez & Optimizasyon]
    D --> E[Fiziksel Tasarım - Layout]
    E --> F[Maske Üretimi]
    F --> G[Üretim - Fab]
    G --> H[Test & Validasyon]
    H --> I{Başarılı?}
    I -->|Evet| J[Seri Üretim]
    I -->|Hayır| C
```

Bu akış, bir yonganın konsept aşamasından seri üretime geçene kadar olan tüm adımları gösterir. Her aşama, titiz kalite kontrol ve sürekli geri bildirim döngüleriyle desteklenir.

---

## 🛡️ Kalite ve Güvenlik Standartları

**ISO 9001 / AS9100 - Savunma ve Havacılık Kalite Standartları:**  
Yarı iletken üretimi, havacılık ve savunma sektörlerinin en yüksek kalite standartlarını gerektirir. KOCHISAR-CHIP, ISO 9001 ve AS9100 sertifikasyonlarını alarak, ürettiği her yonganın uluslararası standartlara uygun olduğunu garanti eder.

**Cyber-Physical Security - Donanım Seviyesinde Güvenlik:**  
Modern yongalar, sadece hesaplama yapmaz; aynı zamanda kritik verileri de işler. Donanım seviyesinde güvenlik (Hardware Root of Trust), yazılımsal saldırılara karşı en güçlü savunmadır. KOCHISAR-CHIP, her yongaya gömülü şifreleme motorları ve güvenli önyükleme (secure boot) mekanizmaları entegre ederek, siber güvenliği donanım katmanından başlatır.

---

> "Bir yonga, sadece silikon ve metal değildir; o, bir vizyonun, bir stratejinin ve bir milletin geleceğinin kristalize olmuş halidir."

---

© 2026 KOCHISAR-CHIP Initiative.
