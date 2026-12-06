# SENTINEL: A Hybrid Rule-Based and Explainable AI Architecture for Internal Network Intrusion Detection and Prevention

[![Conference](https://img.shields.io/badge/Conference-ISCT%C3%BCrkiye%202026-blue)](https://www.iscturkiye.com/)
[![IEEE Xplore](https://img.shields.io/badge/IEEE%20Xplore-11779410-00629B)](https://ieeexplore.ieee.org/document/11779410)
[![DOI](https://img.shields.io/badge/DOI-10.1109%2F%28ISCTrkiye%2972907.2026.11779410-blue)](https://doi.org/10.1109/%28ISCTrkiye%2972907.2026.11779410)

Bu depo, **19. Uluslararası Bilgi Güvenliği ve Kriptoloji Konferansı (ISCTürkiye 2026, Ankara, 20–21 Ekim 2026)** kapsamında sunulan ve **IEEE** tarafından yayımlanan *"SENTINEL: A Hybrid Rule-Based and Explainable AI Architecture for Internal Network Intrusion Detection and Prevention"* başlıklı çalışmanın tanıtımını, mimari özetini ve atıf bilgilerini içerir.

**Yazarlar:** Musa Milli, Arda Şen (sorumlu yazar · *corresponding author*)

---

## 📄 Özet (Summary)

**TR —** SENTINEL, iç ağlardaki saldırıları tespit edip engelleyen hibrit bir NIDS/IPS mimarisidir. İki katmanlı çalışır: Yüksek hızlı taramalar ve SYN taşkınları gibi bariz saldırıları eşik tabanlı deterministik bir kural katmanı durdurur. Bu eşiğin altında kalan düşük hızlı, gizli keşif trafiğini ise UNSW-NB15 üzerinde eğitilmiş bir Random Forest sınıflandırıcısı değerlendirir. İki katman arasındaki yarış koşulunu asenkron bir değerlendirme tamponu çözer. Sistemin verdiği her engelleme kararı, hem modelin genel özellik ağırlıkları hem de o alarma özgü TreeSHAP katkılarıyla açıklanır. Mimari, canlı bir test ortamında gerçek tarama araçlarına karşı doğrulanmış ve aynı trafik kayıtları üzerinde Snort ve Suricata ile karşılaştırılmıştır.

**EN —** SENTINEL is a hybrid NIDS/IPS for internal networks. A threshold-based deterministic layer stops overt high-rate scans and SYN floods, while a Random Forest classifier trained on UNSW-NB15 handles the low-rate stealth reconnaissance that stays under that threshold. An asynchronous evaluation buffer resolves the race between the two layers, and every block decision is explained with both model-level feature weights and per-alert TreeSHAP attributions. The system was validated on a live testbed against real scanning tools and compared with Snort and Suricata on identical captures.

---

## 🏗️ Sistem Mimarisi (System Architecture)

```mermaid
flowchart TD
    A([Ağ trafiği]) --> B["Paket yakalama<br/>Scapy · promiscuous mod · pasif izleme"]
    B --> C{"Katman A — Kural tabanlı<br/>Kaynak IP: 1 sn'de > 50 SYN?"}
    C -- Evet --> D["Paketi düşür + IP'yi engelle<br/>iptables / Windows Firewall"]
    D --> E[/"DoS / tarama logu"/]
    C -- Hayır --> F["Asenkron değerlendirme tamponu<br/>1,5 sn bekletme"]
    F --> G{"Kaynak bu sürede<br/>Katman A'da engellendi mi?"}
    G -- Evet --> H(["Kayıt sessizce atılır"])
    G -- Hayır --> I["Özellik çıkarımı<br/>9 UNSW-NB15 özelliği + StandardScaler"]
    I --> J{"Katman B — Random Forest<br/>Saldırı skoru > %30?"}
    J -- Hayır --> K(["Trafiğe izin ver"])
    J -- Evet --> L["Paketi düşür + IP'yi engelle"]
    L --> M[/"XAI logu<br/>model geneli önem + TreeSHAP ilk 3 katkı"/]
```

* **Katman A (deterministik):** Bir kaynak IP'den 1 saniye içinde 50'den fazla SYN paketi gelirse bu trafik DoS ya da agresif port taraması olarak sınıflandırılır ve ilgili IP doğrudan güvenlik duvarında engellenir. Bu trafik ML modülüne hiç ulaşmaz.
* **Katman B (olasılıksal):** Eşiğin altında kalan trafikten Pearson korelasyonuyla seçilmiş 9 özellik çıkarılır ve Random Forest ile skorlanır. Skor %30'u aşarsa kaynak engellenir.
* **Asenkron tampon:** Paketler Katman B'ye gönderilmeden önce 1,5 sn bekletilir; bu süre Katman A'nın 1 sn'lik penceresi ile 0,5 sn'lik yoklama aralığının toplamıdır. Böylece aynı kaynak için iki katman birden aksiyon almaz.
* **Açıklanabilirlik:** Her engelleme kararının logu iki düzeyde açıklama içerir: modelin genel özellik ağırlıkları ve o alarma özgü TreeSHAP katkıları (en büyük 3 özellik). SHAP hesabı yalnızca engelleme anında yapıldığından paket başına sınıflandırma süresini etkilemez.

---

## 📊 Öne Çıkan Sonuçlar (Key Results)

| Metrik (Random Forest, UNSW-NB15 test kümesi) | Değer |
|---|---|
| Accuracy | %88,17 |
| Precision | %97,23 |
| Recall | %85,03 |
| F1-Score | %90,73 |
| False Positive Rate | %5,15 |
| Paket başına çıkarım süresi | 3,50 ms |

* **Model seçimi:** Altı algoritma karşılaştırıldı. LSTM ve 1D-CNN biraz daha yüksek doğruluk verdi, ancak eğitim maliyetleri çok daha yüksekti ve doğal açıklanabilirlikleri yok. Random Forest bu yüzden doğruluk, hız ve açıklanabilirlik dengesi en iyi model olarak seçildi.
* **Canlı test:** Nmap `-T4/-T5` taramaları Katman A'da, `-T1` gizli taraması ise Katman B'de engellendi. Meşru web trafiği hiçbir yapılandırmada engellenmedi.
* **Snort / Suricata karşılaştırması:** Aynı trafik kayıtları üzerinde ve varsayılan kural setleriyle, iki imza tabanlı motor da gizli taramayı tespit edemedi. SENTINEL ise agresif taramayı herhangi bir ML çağrısı yapmadan 1,85 sn'de engelledi.

### Sınırlılıklar (Limitations)

* Canlı doğrulama, tek saldırgan düğümlü ve küçük ölçekli bir sanal ortamda yapıldı. Bu ortam mimarinin doğru çalıştığını gösterir, ancak sonuçlar istatistiksel olarak genellenemez.
* Pasif ve tek yönlü yakalama nedeniyle bazı özellikler (`dwin`, `rate`, `ct_state_ttl`) canlı trafikte eğitim verisindeki tanımlarından farklı biçimde üretiliyor. Bu nedenle çevrimdışı doğruluk değeri, canlı performans için kesin bir tahmin değil, bir gösterge olarak okunmalıdır.
* Değerlendirmede eğitimde görülmemiş saldırı aileleri kullanılmadı; dolayısıyla zero-day tespiti doğrudan ölçülmedi.

---

## 🔗 Yayın Bağlantısı (Publication Link)

* **IEEE Xplore:** https://ieeexplore.ieee.org/document/11779410
* **DOI:** [10.1109/(ISCTrkiye)72907.2026.11779410](https://doi.org/10.1109/%28ISCTrkiye%2972907.2026.11779410)
* **Yayımlandığı kitap:** 2026 19th International Conference on Information Security and Cryptology (ISCTürkiye)
* **Xplore'a eklenme tarihi:** 18 Kasım 2026

> Makalenin telif hakkı IEEE'ye aittir. Bu depo makalenin metnini, şekillerini veya tablolarını içermez; yukarıdaki özet ve diyagram yazarlar tarafından bu depo için ayrıca hazırlanmıştır. Deney ayrıntıları ve tam sonuçlar için lütfen IEEE Xplore'daki yayıncı sürümüne başvurunuz.

---

## 📚 Atıf (Citation / BibTeX)

Bu çalışmadan yararlanırsanız lütfen aşağıdaki şekilde atıf yapınız:

```bibtex
@inproceedings{milli2026sentinel,
  author    = {Milli, Musa and {\c{S}}en, Arda},
  title     = {{SENTINEL}: A Hybrid Rule-Based and Explainable {AI} Architecture for Internal Network Intrusion Detection and Prevention},
  booktitle = {2026 19th International Conference on Information Security and Cryptology (ISCT{\"u}rkiye)},
  address   = {Ankara, T{\"u}rkiye},
  publisher = {IEEE},
  year      = {2026},
  doi       = {10.1109/(ISCTrkiye)72907.2026.11779410},
  url       = {https://ieeexplore.ieee.org/document/11779410}
}
```

GitHub'daki **"Cite this repository"** butonu da aynı bilgiyi [`CITATION.cff`](./CITATION.cff) dosyasından APA ve BibTeX formatında üretir.

---

## 📜 Lisans (License)

Bu depodaki içerik (README, özet ve diyagram) [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) lisansı ile paylaşılmıştır. Makalenin kendisi bu lisansın kapsamında değildir; makalenin telif hakkı **© 2026 IEEE**'ye aittir.

---

## 📬 İletişim (Contact)

Sorumlu yazar: **Arda Şen** · senarda155@gmail.com
