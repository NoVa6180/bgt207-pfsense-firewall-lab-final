# BGT207 Güvenlik Duvarı Çözümleri: pfSense Laboratuvar Projesi (Vize + Final)

Bu depo, **BGT207 Güvenlik Duvarı Çözümleri** dersi kapsamında VirtualBox üzerinde **pfSense** güvenlik duvarı kullanılarak oluşturulan uçtan uca ağ güvenliği laboratuvarını içerir:
* **Vize Aşaması:** pfSense kurulumu, `WAN` / `LAN` / `DMZ` ağ segmentasyonu, DHCP yapılandırması ve temel `LAN -> DMZ` engelleme kuralı.
* **Final Aşaması:** Gelişmiş kural yönetimi ve NAT/Port Yönlendirme, **WireGuard** Road-Warrior VPN mimarisi ve **Suricata** IDS/IPS ile trafik analizi.

---

## Depo Yapısı

```text
.
├── README.md                              # Ana proje dokümantasyonu (Vize + Final) ve teslim kontrol listesi
├── docs/
│   ├── 01-firewall-nat.md                 # Modül 1: Kural yönetimi, Alias, DMZ izolasyonu ve NAT/Port Forwarding
│   ├── 02-vpn-wireguard.md                # Modül 2: WireGuard VPN mimarisi, kurulum ve doğrulama adımları
│   └── 03-ids-ips-suricata.md             # Modül 3: Suricata IDS/IPS kurulumu, özel kurallar ve trafik analizi
├── configs/
│   ├── firewall-nat-rules.csv             # Tüm arayüzler (WAN, LAN, DMZ, WG0) için örnek kural ve NAT tablosu
│   ├── wireguard-client.conf.example      # WireGuard Road-Warrior istemci konfigürasyon şablonu
│   └── suricata-custom.rules.example      # Suricata özel saldırı tespit/önleme (SID 1000001-1000004) kuralları
└── screenshots/
    ├── 01_interfaces_assigned.png         # Vize ekran görüntüleri
    ├── ...
    └── final/                             # Final ekran görüntüleri için modül alt klasörleri
        ├── README.md                      # Önerilen ekran görüntüsü dosya adları rehberi
        ├── 01-firewall-nat/
        ├── 02-vpn-wireguard/
        └── 03-ids-ips-suricata/
```

---

# Bölüm I: Vize Projesi — pfSense ile DMZ ve Ağ Segmentasyonu

Bu aşamada VirtualBox üzerinde pfSense güvenlik duvarı kurarak üç farklı ağ bacağı (WAN, LAN ve DMZ) oluşturdum. Amacım, iç ağdaki (LAN) bir makine ile dışarıya açık servislerin bulunduğu güvenli bölge (DMZ) arasındaki paket trafiğini kontrol etmek ve güvenlik kuralları yazarak erişimi kısıtlamaktı.

## Kullandığım Sanal Makineler ve IP Yapılandırması

* **pfSense (Firewall):** Tüm ağ trafiğini yöneten ana ağ geçidi.
  * WAN: Dış internet bağlantısı (NAT)
  * LAN: `10.0.2.1/24` (İç ağ)
  * DMZ: `10.0.3.1/24` (İzole sunucu ağı)
* **Kali Linux (LAN İstemcisi):** Testleri yaptığım iç ağ makinesi (DHCP'den otomatik IP aldı).
* **Alpine Linux (DMZ Web Sunucusu):** DMZ bacağına bağladığım hafif Linux makinesi (`10.0.3.100` IP'sini aldı). Üzerinde 80 portunda basit bir HTTP servisi çalıştırdım.

## 1. Ağ Arayüzleri ve DHCP Ayarları

İlk olarak pfSense üzerinde sanal bağdaştırıcıları atadım: `em0` portunu WAN, `em1` portunu LAN ve `em2` portunu DMZ olarak tanımladım.

![Arayüz Atamaları](screenshots/01_interfaces_assigned.png)

Makinelerin otomatik IP alabilmesi için hem LAN hem de DMZ bacaklarında DHCP sunucularını aktif ettim:
* LAN tarafı `10.0.2.10 - 10.0.2.100` aralığında IP dağıtıyor.
* DMZ tarafı `10.0.3.10 - 10.0.3.100` aralığında IP dağıtıyor.

![LAN DHCP Ayarı](screenshots/02_lan_ip_dhcp.png.PNG)
![DMZ DHCP Ayarı](screenshots/03_dmz_ip_dhcp.png)

## 2. Varsayılan Erişim Testi (Kural Öncesi)

Alpine makinesinde `nc` kullanarak 80 portundan web yayını başlattım. pfSense üzerinde varsayılan olarak LAN'dan her yere çıkış açık olduğu için (`Default allow LAN to any rule`), Kali Linux makinemden Firefox'u açıp `http://10.0.3.100` adresine gittiğimde sayfaya sorunsuz erişebildim:

![Başarılı Web Erişimi](screenshots/04_lan_to_dmz_success.png.PNG)

## 3. Güvenlik Duvarı Engelleme Kuralı ve Testi

İç ağdan DMZ üzerindeki web servisine yetkisiz erişimi engellemek için pfSense paneline girip **Firewall -> Rules -> LAN** sekmesine gittim. En üst sıraya şu engelleme kuralını ekledim:
* **Action:** `Block`
* **Interface:** `LAN`
* **Protocol:** `TCP`
* **Source:** `LAN net`
* **Destination:** `10.0.3.100`
* **Destination Port:** `80 (HTTP)`
* **Log:** İşaretlendi (Engellenen paketlerin kaydını tutmak için)

Kuralı kaydedip aktif ettikten sonra Kali Linux üzerinden tekrar `http://10.0.3.100` adresine gitmeyi denedim. Sayfa artık açılmadı ve bağlantı zaman aşımına (Timeout) uğradı:

![Erişim Engellendi](screenshots/05_lan_to_dmz_blocked.png)

## 4. Güvenlik Duvarı Log Kayıtları

Yazdığım engelleme kuralının çalışıp çalışmadığını doğrulamak için pfSense arayüzünden **Status -> System Logs -> Firewall** sayfasına girdim. Logları incelediğimde `LAN` arayüzü üzerinden `10.0.3.100:80` hedefine giden paketlerin eklediğim kural tarafından engellendiğini doğruladım:

![pfSense Block Logları](screenshots/06_pfsense_block_log.png)

---

# Bölüm II: Final Projesi — Gelişmiş Güvenlik Duvarı Modülleri

Vize aşamasında kurulan `WAN` / `LAN` / `DMZ` omurgası üzerine final projesi kapsamında eklenen 3 ana modül aşağıda özetlenmiştir. Detaylı kurulum adımları, mimari açıklamalar ve test senaryoları için ilgili dokümantasyon dosyalarına geçebilirsiniz.

| Modül | Kapsam | Dokümantasyon | Örnek Konfigürasyon | Ekran Görüntüsü Klasörü |
| :--- | :--- | :--- | :--- | :--- |
| **1. Kural Yönetimi ve NAT** | Alias tanımları, `DMZ -> LAN` izolasyonu, `WAN:8080 -> 10.0.3.100:80` Port Forward, Outbound NAT, tam kural tablosu | [docs/01-firewall-nat.md](docs/01-firewall-nat.md) | [configs/firewall-nat-rules.csv](configs/firewall-nat-rules.csv) | [screenshots/final/01-firewall-nat/](screenshots/final/01-firewall-nat/) |
| **2. VPN Yapılandırması (WireGuard)** | Road-Warrior mimarisi (`10.10.10.0/24`), `tun_wg0` / `WG0` arayüz ataması, peer tanımları, `UDP/51820` & tünel kuralları | [docs/02-vpn-wireguard.md](docs/02-vpn-wireguard.md) | [configs/wireguard-client.conf.example](configs/wireguard-client.conf.example) | [screenshots/final/02-vpn-wireguard/](screenshots/final/02-vpn-wireguard/) |
| **3. IDS/IPS ve Trafik Analizi (Suricata)** | `DMZ` arayüzünde Suricata kurulumu, IDS -> Legacy IPS modu, özel saldırı tespit kuralları ve `Packet Capture` / Wireshark analizi | [docs/03-ids-ips-suricata.md](docs/03-ids-ips-suricata.md) | [configs/suricata-custom.rules.example](configs/suricata-custom.rules.example) | [screenshots/final/03-ids-ips-suricata/](screenshots/final/03-ids-ips-suricata/) |

---

# Final Teslim Gereksinimleri Kontrol Listesi

Teslim (ve `git push`) öncesinde aşağıdaki maddelerin tamamlandığını doğrulayın:

## A. Vize Temeli (Mevcut ve Tamamlanmış)
- [x] VirtualBox üzerinde pfSense (`WAN` / `LAN` / `DMZ`) kurulumu ve arayüz atamaları (`em0`, `em1`, `em2`)
- [x] `LAN` (`10.0.2.0/24`) ve `DMZ` (`10.0.3.0/24`) DHCP sunucu yapılandırması
- [x] Alpine Linux DMZ web sunucusu (`10.0.3.100:80`) ve Kali Linux istemci erişim/engelleme testleri
- [x] Vize ekran görüntülerinin (`screenshots/01_...` – `06_...`) eklenmesi

## B. Modül 1 — Kural Yönetimi ve NAT
- [x] Dokümantasyon ve örnek kural tablosunun hazırlanması (`docs/01-firewall-nat.md`, `configs/firewall-nat-rules.csv`)
- [ ] pfSense üzerinde `RFC1918_Networks`, `DMZ_Web_Server`, `Admin_Workstation` Alias tanımlarının uygulanması
- [ ] `DMZ -> LAN` izolasyon kuralının eklenmesi ve `ping`/`nc` ile engellendiğinin doğrulanması
- [ ] `WAN:8080 -> 10.0.3.100:80` Port Forward (NAT) kuralının oluşturulması ve dış erişimin test edilmesi
- [ ] Ekran görüntülerinin `screenshots/final/01-firewall-nat/` klasörüne eklenmesi

## C. Modül 2 — VPN Yapılandırması (WireGuard)
- [x] Mimari dokümantasyon ve istemci şablonunun hazırlanması (`docs/02-vpn-wireguard.md`, `configs/wireguard-client.conf.example`)
- [ ] pfSense üzerinde WireGuard paketinin kurulması, `tun_wg0` (`10.10.10.1/24`) ve `WG0` arayüzünün yapılandırılması
- [ ] `WAN` (`UDP/51820`) ve `WG0` firewall kurallarının eklenmesi
- [ ] Uzak istemciden tünel bağlantısının kurulması (`Latest Handshake` ve `10.0.3.100` erişim testi)
- [ ] Ekran görüntülerinin `screenshots/final/02-vpn-wireguard/` klasörüne eklenmesi *(gerçek `PrivateKey` değerlerinin repoya eklenmediğini kontrol edin)*

## D. Modül 3 — IDS/IPS ve Trafik Analizi (Suricata)
- [x] Suricata dokümantasyonu ve özel kural şablonunun hazırlanması (`docs/03-ids-ips-suricata.md`, `configs/suricata-custom.rules.example`)
- [ ] pfSense üzerinde Suricata kurulumu, ETOpen kurallarının güncellenmesi ve `DMZ` arayüzünde başlatılması
- [ ] Özel kuralların (`SID 1000001-1000004`) eklenip `curl` / `nmap` ile Alert (IDS) ve Block (IPS) üretildiğinin test edilmesi
- [ ] `Diagnostics -> Packet Capture` / Wireshark ile paket analizinin yapılması
- [ ] Ekran görüntülerinin `screenshots/final/03-ids-ips-suricata/` klasörüne eklenmesi
