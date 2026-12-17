# Modül 3: IDS/IPS ve Trafik Analizi (Suricata)

Bu doküman, pfSense güvenlik duvarı üzerinde **Suricata** kullanarak Saldırı Tespit Sistemi (**IDS**) ve Saldırı Önleme Sistemi (**IPS**) yapılandırmasını, özel kural (custom rule) ile saldırı senaryosu testini ve paket düzeyinde trafik analizi adımlarını açıklar.

---

## 1. IDS ve IPS Farkı (pfSense Çalışma Modları)

| Özellik | IDS (Saldırı Tespit Sistemi) | IPS (Saldırı Önleme Sistemi) |
| :--- | :--- | :--- |
| **Temel Görev** | Şüpheli trafiği izler ve **Alert** üretir | Şüpheli trafiği tespit ettiği anda **Drop / Block** eder |
| **Trafiğe Etkisi** | Pasif (paketi kesmez) | Aktif (paketi düşürür veya IP'yi bloklar) |
| **pfSense Suricata Modu** | `Block Offenders` kapalı | `Legacy Mode` (firewall tablosuna ekler) veya `Inline IPS Mode` (`netmap`) |

> [!NOTE]
> **VirtualBox Uyumluluk Notu:** VirtualBox'taki Intel PRO/1000 (`em0`, `em1`, `em2`) sanal ağ kartları `netmap` (Inline IPS Mode) ile zaman zaman paket düşürme/takılma sorunları yaşayabilmektedir. Sanal laboratuvar ortamında kararlı çalışma için **Legacy Mode** seçilmesi ve gerekirse **Hardware Checksum Offloading** seçeneğinin (`System -> Advanced -> Networking`) devre dışı bırakılması önerilir.

---

## 2. Suricata Kurulumu ve Temel Yapılandırma

### Adım 1: Paketin Kurulması
1. **System -> Package Manager -> Available Packages** menüsünden `suricata` paketini aratın ve **Install** ile kurun.
2. Kurulum sonrası **Services -> Suricata** menüsü üzerinden yönetime geçin.

### Adım 2: Global Kural Seti Ayarları
**Menü:** `Services -> Suricata -> Global Settings`

* **Install ETOpen Emerging Threats rules:** İşaretli (ücretsiz ve güncel imza seti)
* **Update Interval:** `1 Day` (laboratuvarda manuel güncelleme için **Updates -> Update** kullanılır)
* **Save** yaptıktan sonra **Updates** sekmesine geçip **Update** butonuna basarak kuralların indirilmesini bekleyin.

### Adım 3: Dinlenecek Arayüzün Eklenmesi (`DMZ` veya `LAN`)
DMZ sunucusuna (`10.0.3.100`) yönelik tarama ve web saldırılarını yakalamak için Suricata'yı `DMZ` (veya `LAN`) arayüzüne ekleyelim:

**Menü:** `Services -> Suricata -> Interfaces -> Add`

1. **Interface Settings:**
   * **Enable:** İşaretli
   * **Interface:** `DMZ` *(alternatif olarak iç ağ saldırılarını izlemek için `LAN` da eklenebilir)*
   * **Description:** `DMZ-Suricata-IDS-IPS`
2. **Logging Settings:**
   * **Send Alerts to System Log:** İşaretli
3. **Alert and Block Settings (IDS -> IPS Geçişi):**
   * İlk test aşamasında (IDS modu) **Block Offenders** kutucuğunu **boş** bırakın; yalnızca `Alerts` sekmesinde uyarıları doğrulayın.
   * IPS moduna geçmek için **Block Offenders** kutucuğunu işaretleyin, **IPS Mode:** `Legacy Mode`, **Kill States:** İşaretli, **Which IP to Block:** `SRC` (veya `BOTH`) seçin.
4. **Categories Sekmesi:**
   * **Use IPS Policy** veya el ile `emerging-scan.rules`, `emerging-web_server.rules`, `emerging-icmp.rules` kategorilerini seçin (sanal makine RAM/CPU tüketimini düşük tutmak için tüm kategorileri aynı anda açmayın).
5. **Interfaces** listesinde yeşil **Start** ikonuna basarak Suricata servisini başlatın.

---

## 3. Örnek Özel Kural (Custom Rule) ve Saldırı Senaryosu

Standart imza setlerine ek olarak laboratuvara özel saldırı/test senaryoları tanımlamak için **Services -> Suricata -> Interfaces -> Edit (DMZ) -> Rules -> Category Selection: Custom Rules** alanına [`configs/suricata-custom.rules.example`](../configs/suricata-custom.rules.example) içindeki kurallar eklenir.

### Test Senaryoları

| SID | Senaryo | Tetikleyen Trafik | Beklenen Davranış |
| :--- | :--- | :--- | :--- |
| `1000001` | **ICMP Keşif / Ping Tespiti** | `LAN` -> `DMZ (10.0.3.100)` ICMP Echo Request | `BGT207 LAB: DMZ Sunucusuna ICMP Ping Tespiti` uyarısı |
| `1000002` | **Nmap / Şüpheli User-Agent Web Taraması** | `curl -A "Nmap Scripting Engine" http://10.0.3.100/` | `BGT207 LAB: Supheli User-Agent ile HTTP Taramasi` uyarısı |
| `1000003` | **Hassas Dosya Erişim Denemesi (`.env` / `/admin`)** | `curl http://10.0.3.100/.env` | `BGT207 LAB: DMZ Web Sunucusunda Hassas Dizin Denemesi` uyarısı (IPS aktifse bloklanır) |

> [!TIP]
> **IPS Modu Testi:** Önce IDS modunda (`Block Offenders` kapalı) 3 senaryoyu da çalıştırıp **Alerts** sekmesinde göründüğünü doğrulayın. Ardından IPS modunu açıp (`Block Offenders` işaretli) tekrar `curl -A "Nmap Scripting Engine" http://10.0.3.100/` komutunu çalıştırın; ilk veya sonraki isteklerin kesildiğini ve saldırgan IP'nin **Blocks** sekmesine düştüğünü gözlemleyin.

---

## 4. Trafik Analizi ve Olay İnceleme Adımları

### Adım 1: Suricata Alerts ve Blocks İncelemesi
* **Services -> Suricata -> Alerts** altında arayüz olarak `DMZ` seçilir:
  * **Date/Time**, **Action** (`alert` veya `drop`), **Src IP**, **Dst IP**, **Proto**, **GID:SID**, **Description** sütunları incelenir.
* **Services -> Suricata -> Blocks** altında engellenen kaynak IP'lerin listesi ve bloklanma sebebi görülür. Test sonrası kendi Kali makinenizin engelini kaldırmak için **Clear** veya satırdaki **X** ikonu kullanılır.

### Adım 2: Paket Yakalama (Packet Capture) ve Wireshark Analizi
Alert üreten trafiği paket içeriğiyle doğrulamak için:
1. pfSense üzerinde **Diagnostics -> Packet Capture** menüsüne gidin:
   * **Interface:** `DMZ`
   * **Address Family:** `IPv4`
   * **Protocol:** `TCP` veya `ICMP`
   * **Host Address:** `10.0.3.100`
   * **Count:** `100`
2. **Start** butonuna basın, Kali Linux üzerinden test komutunu (`curl -A "Nmap Scripting Engine" http://10.0.3.100/.env`) çalıştırın ve **Stop** deyin.
3. **Download Capture** ile `.pcap` dosyasını indirip **Wireshark** ile açın.
4. Wireshark filtre çubuğunda analiz yapın:
   * `http.request` (HTTP GET istekleri ve `User-Agent` başlığı)
   * `tcp.flags.syn == 1 && tcp.flags.ack == 0` (port taraması SYN paketleri)
   * `icmp` (ping keşif trafiği)

*(Alternatif olarak pfSense kabuğunda anlık izleme için: `tcpdump -ni em2 host 10.0.3.100`)*

### Adım 3: Yanlış Pozitif (False Positive) Yönetimi
Meşru bir trafik yanlışlıkla engellenirse:
1. **Alerts** sekmesinde ilgili uyarının yanındaki `+` (**Add to Suppress List**) butonuna basarak yalnızca belirli kaynak/hedef IP için kuralı bastırın.
2. Veya kuralı tamamen devre dışı bırakmak için **SID Mgmt** / **Rules** üzerinden ilgili SID'i disable edin ve Suricata servisini yeniden başlatın.

---

## 5. Ekran Görüntüsü Rehberi

Bu modül için alacağınız ekran görüntülerini [`screenshots/final/03-ids-ips-suricata/`](../screenshots/final/03-ids-ips-suricata/) klasörüne kaydedebilirsiniz:

* `01_suricata_interface_config.png` — Suricata `DMZ` arayüz ayarları ve kural kategorileri
* `02_suricata_custom_rules.png` — Özel kuralların (`SID 1000001-1000003`) eklenmesi
* `03_suricata_alerts_blocks.png` — Tetiklenen saldırı sonrası `Alerts` ve `Blocks` ekranı
* `04_packet_capture_wireshark.png` — `Diagnostics -> Packet Capture` veya Wireshark trafik analizi çıktısı
