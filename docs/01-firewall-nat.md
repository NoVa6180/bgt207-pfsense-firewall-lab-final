# Modül 1: Kural Yönetimi ve NAT (Firewall Rules & Port Forwarding)

Bu doküman, vize aşamasında kurulan **pfSense (WAN / LAN / DMZ)** laboratuvar topolojisinin devamı olarak gelişmiş güvenlik duvarı kural yönetimini, ağ segmentasyonu izolasyonunu ve NAT / Port Yönlendirme (Port Forwarding) yapılandırmasını kapsar.

---

## 1. Laboratuvar Ağ Bağlamı (Vize Topolojisinin Devamı)

| Arayüz | Sanal Bağdaştırıcı | IP / Alt Ağ | Rol |
| :--- | :--- | :--- | :--- |
| **WAN** | `em0` | DHCP (VirtualBox NAT) | Dış ağ / İnternet çıkışı |
| **LAN** | `em1` | `10.0.2.1/24` | İç ağ (Kali Linux istemcisi) |
| **DMZ** | `em2` | `10.0.3.1/24` | İzole sunucu ağı (Alpine Linux HTTP sunucusu: `10.0.3.100`) |

---

## 2. pfSense Kural İşleme Mantığı

pfSense üzerindeki paket filtreleme motoru (**pf - Packet Filter**) kuralları belirli bir öncelik sırasıyla uygular:

1. **Yukarıdan Aşağıya İlk Eşleşme (Top-Down, First-Match):** Kurallar arayüz bazında yukarıdan aşağıya taranır. Eşleşen ilk kural uygulanır ve altındaki kurallara bakılmaz.
2. **Örtük Reddetme (Implicit Deny):** Hiçbir kural ile eşleşmeyen tüm gelen (ingress) trafik arayüz seviyesinde varsayılan olarak engellenir (`Default deny all`).
3. **Durum Bilgili İnceleme (Stateful Inspection):** `Pass` kuralı ile izin verilen bir bağlantının dönüş paketleri durum tablosunda (*State Table*) tutulur ve karşı arayüzde ek kural yazılmadan otomatik olarak geçirilir.
4. **Arayüz Yönü:** Kurallar paketin **giriş yaptığı (ingress)** arayüz altına yazılır (ör. LAN'dan DMZ'ye giden trafik için kural `LAN` sekmesine eklenir).

---

## 3. Alias (Takma Ad) Tanımlamaları

Kural yönetimini sadeleştirmek ve tek noktadan güncelleyebilmek için **Firewall -> Aliases -> IP** üzerinden aşağıdaki alias tanımları yapılır:

| Alias Adı | Tür | Değer | Açıklama |
| :--- | :--- | :--- | :--- |
| `RFC1918_Networks` | Network(s) | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Özel IP blokları (DMZ izolasyonu için) |
| `DMZ_Web_Server` | Host(s) | `10.0.3.100` | Alpine Linux HTTP sunucusu |
| `Web_Ports` | Port(s) | `80`, `443` | Standart web servis portları |
| `Admin_Workstation` | Host(s) | `10.0.2.15` *(veya Kali LAN IP'si)* | pfSense WebGUI / SSH yönetim istemcisi |

---

## 4. Temel Güvenlik Duvarı Kuralları

### 4.1. DMZ İzolasyonu (DMZ -> LAN Engelleme)

DMZ'deki bir sunucu ele geçirildiğinde saldırganın iç ağa (LAN) sıçramasını (*lateral movement*) önlemek için **Firewall -> Rules -> DMZ** sekmesinde özel ağlara erişim engellenmelidir:

1. **Kural 1 (DNS İzni - Gerekliyse):** DMZ sunucusunun yalnızca pfSense üzerinden DNS çözebilmesi için `Pass | UDP/TCP | DMZ net -> DMZ address | Port 53`.
2. **Kural 2 (İç Ağları Engelle):** `Block | IPv4 * | DMZ net -> RFC1918_Networks | * | Log: Açık`.
3. **Kural 3 (İnternet Çıkışı - Opsiyonel):** Paket güncellemesi (`apk update`) gerekiyorsa `Pass | IPv4 TCP/UDP | DMZ net -> !RFC1918_Networks | Port 80,443`. (Gerekmiyorsa DMZ'den dışarı çıkış da tamamen kapatılabilir.)

### 4.2. LAN -> DMZ ve LAN -> WAN Kuralları

Vize çalışmasında `10.0.3.100:80` erişimini test amacıyla `LAN` üzerinde engellemiştik. Final yapısında kontrollü segmentasyon şu şekilde kurulur (**Firewall -> Rules -> LAN**):

1. **Anti-Lockout Kuralı:** pfSense WebGUI erişiminin (`80/443`) kesilmemesi için `Admin_Workstation -> LAN address` izni korunur.
2. **DMZ Sunucusuna Kontrollü Erişim:** Vize testindeki blok kuralı yerine ihtiyaca göre ya yalnızca yönetim/HTTP izni verilir ya da belirli istemcilere sınırlandırılır.
3. **LAN -> DMZ Diğer Tüm Trafik:** Güvenlik politikası gereği yetkisiz taramaları engellemek için yalnızca izin verilen portlar dışındaki `LAN net -> DMZ net` trafiği bloklanır ve loglanır.
4. **LAN -> WAN İnternet Çıkışı:** `Default allow LAN to any` kuralı en altta tutulur (ya da yalnızca gerekli protokollerle sınırlandırılır).

---

## 5. Örnek Kural Tablosu (Tüm Arayüzler)

Bu tablonun CSV şablonu [`configs/firewall-nat-rules.csv`](../configs/firewall-nat-rules.csv) dosyasında yer almaktadır.

| Sıra | Arayüz | Action | Protocol | Source | Destination | Dest. Port | Log | Açıklama |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| 1 | `WAN` | `Block` | `*` | `RFC1918_Networks` | `WAN net` | `*` | Evet | WAN üzerinden özel IP spoofing engeli (Bogon/RFC1918) |
| 2 | `WAN` | `Pass` | `TCP` | `*` | `DMZ_Web_Server` (`10.0.3.100`) | `80` | Evet | Port Forward (NAT) ile otomatik oluşan DMZ HTTP izni |
| 3 | `WAN` | `Pass` | `UDP` | `*` | `WAN address` | `51820` | Evet | Modül 2 WireGuard VPN gelen bağlantı izni |
| 4 | `LAN` | `Pass` | `TCP` | `Admin_Workstation` | `LAN address` | `443` | Hayır | pfSense yönetim paneli erişimi (Anti-Lockout) |
| 5 | `LAN` | `Pass` | `TCP` | `Admin_Workstation` | `DMZ_Web_Server` | `80` | Evet | Yetkili istemciden DMZ web sunucusuna erişim |
| 6 | `LAN` | `Block` | `IPv4 *` | `LAN net` | `DMZ net` | `*` | Evet | Yetkisiz LAN -> DMZ trafiğini engelle ve logla |
| 7 | `LAN` | `Pass` | `IPv4 *` | `LAN net` | `*` | `*` | Hayır | LAN istemcilerinin genel internet çıkışı |
| 8 | `DMZ` | `Pass` | `TCP/UDP` | `DMZ net` | `DMZ address` | `53` | Hayır | DMZ sunucusu için yerel DNS sorgu izni |
| 9 | `DMZ` | `Block` | `IPv4 *` | `DMZ net` | `RFC1918_Networks` | `*` | Evet | DMZ'den LAN ve diğer iç ağlara erişimi kesin engelle |
| 10 | `DMZ` | `Pass` | `TCP` | `DMZ_Web_Server` | `*` | `80, 443` | Hayır | Alpine paket güncellemeleri için dış web çıkışı |

---

## 6. NAT ve Port Yönlendirme (Port Forwarding)

### 6.1. Inbound NAT / Port Forward (WAN -> DMZ Web Sunucusu)

Dış ağdaki (veya VirtualBox host makinesindeki) bir kullanıcının `WAN` arayüzünün `8080` portuna yaptığı HTTP isteğini DMZ'deki Alpine Linux sunucusunun `80` portuna (`10.0.3.100:80`) yönlendirmek için:

**Menü:** `Firewall -> NAT -> Port Forward -> Add`

| Alan | Değer | Açıklama |
| :--- | :--- | :--- |
| **Interface** | `WAN` | İsteğin geleceği dış arayüz |
| **Address Family** | `IPv4` | Protokol ailesi |
| **Protocol** | `TCP` | HTTP trafiği |
| **Destination** | `WAN address` | pfSense'in WAN IP adresi |
| **Destination Port Range** | `8080` – `8080` | Dışarıdan erişilecek port (çakışmayı önlemek için `8080`) |
| **Redirect Target IP** | `10.0.3.100` | DMZ'deki Alpine Linux IP'si |
| **Redirect Target Port** | `80` | Alpine üzerinde çalışan HTTP portu |
| **Description** | `NAT: WAN:8080 -> DMZ Alpine HTTP:80` | Kural açıklaması |
| **NAT Reflection** | `Enable (Pure NAT)` | İç ağdan WAN IP ile test yapılacaksa etkinleştirilir |
| **Filter Rule Association** | `Add associated filter rule` | WAN sekmesinde eşleşen `Pass` kuralını otomatik oluşturur |

> [!IMPORTANT]
> VirtualBox ortamında WAN arayüzü `NAT` modundaysa host makineden test edebilmek için VirtualBox -> pfSense VM Settings -> Network -> Adapter 1 (NAT) -> **Port Forwarding** altına `Host 127.0.0.1:18080 -> Guest :8080` kuralı eklenebilir ya da WAN ağı `Host-Only` / `Bridged` olarak yapılandırılabilir.

### 6.2. Outbound NAT (Giden Trafik Çevirisi)

**Menü:** `Firewall -> NAT -> Outbound`

* Varsayılan mod **Automatic outbound NAT** iken `LAN (10.0.2.0/24)` ve `DMZ (10.0.3.0/24)` ağları WAN IP adresine otomatik PAT/NAT yapılır.
* Modül 2'de WireGuard (`10.10.10.0/24`) eklendiğinde **Hybrid Outbound NAT** moduna geçilerek tünel alt ağının da WAN üzerinden internete çıkışı için manuel outbound NAT kuralı eklenir.

---

## 7. Doğrulama ve Test Adımları

### Adım 1: DMZ İzolasyon Testi (DMZ -> LAN Engeli)
Alpine Linux (`10.0.3.100`) üzerinden LAN ağındaki Kali Linux'a veya LAN ağ geçidine (`10.0.2.1`) ping / TCP bağlantı testi yapın:
```sh
ping -c 3 10.0.2.1
nc -zv -w 3 10.0.2.15 22
```
* **Beklenen Sonuç:** Paketler zaman aşımına uğramalı ve pfSense **Status -> System Logs -> Firewall** altında `DMZ` arayüzünde kırmızı `Block` kaydı görünmelidir.

### Adım 2: Port Forwarding (WAN -> DMZ) Testi
Dış ağdan (veya host makineden tanımlanan port üzerinden) HTTP isteği gönderin:
```sh
curl -i http://<WAN_IP>:8080
```
* **Beklenen Sonuç:** Alpine Linux (`10.0.3.100:80`) üzerindeki web yanıtı dönmelidir.
* **pfSense Kontrolü:** **Diagnostics -> States** ekranında `WAN_IP:8080 -> 10.0.3.100:80` durum kaydı doğrulanır.

---

## 8. Ekran Görüntüsü Rehberi

Bu modül için alacağınız ekran görüntülerini [`screenshots/final/01-firewall-nat/`](../screenshots/final/01-firewall-nat/) klasörüne aşağıdaki isimlerle kaydedebilirsiniz:

* `01_aliases.png` — `Firewall -> Aliases` tanımlamaları
* `02_lan_dmz_rules.png` — `Firewall -> Rules -> LAN` ve `DMZ` kuralları
* `03_nat_port_forward.png` — `Firewall -> NAT -> Port Forward` ayarı
* `04_port_forward_test_states.png` — `curl` testi ve `Diagnostics -> States` / `Firewall Logs` doğrulaması
