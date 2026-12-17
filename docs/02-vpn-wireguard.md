# Modül 2: VPN Yapılandırması (WireGuard Road-Warrior Mimarisi)

Bu doküman, uzaktaki bir istemcinin (Road-Warrior) internet/WAN üzerinden pfSense güvenlik duvarına şifreli bir **WireGuard** tüneli kurarak iç ağdaki (`LAN - 10.0.2.0/24`) ve güvenli bölgedeki (`DMZ - 10.0.3.0/24`) kaynaklara güvenli erişim sağlaması için gerekli mimariyi, kurulum adımlarını ve konfigürasyon şablonunu içerir.

---

## 1. WireGuard Mimarisi ve Ağ Tasarımı

OpenVPN ile kıyaslandığında WireGuard çekirdek seviyesinde (kernel-space) veya Go/BPF tabanlı daha az kod satırı, sabit modern kriptografi (ChaCha20-Poly1305, Curve25519, BLAKE2s) ve düşük el sıkışma gecikmesi sunar.

### Mimari Diyagram

```mermaid
flowchart LR
    Client["Uzak VPN İstemcisi<br/>Tünel IP: 10.10.10.2/32"] -- "UDP 51820 (Şifreli WireGuard)" --> WAN["pfSense WAN (em0)"]
    subgraph pfSense ["pfSense Firewall"]
        WAN --> WG["WireGuard Tüneli (tun_wg0 / WG0)<br/>10.10.10.1/24"]
        WG --> LAN["LAN (em1)<br/>10.0.2.0/24"]
        WG --> DMZ["DMZ (em2)<br/>10.0.3.0/24"]
    end
    LAN --> Kali["Kali Linux İstemcisi"]
    DMZ --> Alpine["Alpine Web Sunucusu<br/>10.0.3.100:80"]
```

### IP ve Port Planı

| Bileşen | Arayüz / Tünel | IP / Alt Ağ | Açıklama |
| :--- | :--- | :--- | :--- |
| **pfSense WireGuard Sunucusu** | `tun_wg0` (`WG0`) | `10.10.10.1/24` | Tünel ağ geçidi |
| **Dinleme Portu** | `WAN (em0)` | `UDP / 51820` | Dış ağdan gelen WireGuard el sıkışmaları |
| **Uzak İstemci (Peer 1)** | `wg0` | `10.10.10.2/32` | Road-Warrior istemci |
| **Erişilecek Hedef Ağlar** | `LAN`, `DMZ` | `10.0.2.0/24`, `10.0.3.0/24` | Split-Tunnel veya Full-Tunnel (`0.0.0.0/0`) |

---

## 2. pfSense Üzerinde WireGuard Kurulumu

### Adım 1: WireGuard Paketinin Kurulması
1. pfSense WebGUI üzerinden **System -> Package Manager -> Available Packages** menüsüne gidin.
2. Arama kutusuna `WireGuard` yazın ve **Install** butonuna tıklayarak paketi kurun.
3. Kurulum sonrası **VPN -> WireGuard** menüsünün eklendiğini doğrulayın.

### Adım 2: WireGuard Tüneli (`tun_wg0`) Oluşturma
**Menü:** `VPN -> WireGuard -> Tunnels -> Add Tunnel`

* **Enable:** İşaretli
* **Description:** `Road-Warrior VPN Tunnel`
* **Listen Port:** `51820`
* **Interface Keys:** **Generate** butonuna basarak pfSense için `Private Key` ve `Public Key` çiftini oluşturun. (*Public Key'i istemci konfigürasyonunda kullanmak üzere not alın; Private Key'i asla paylaşmayın.*)
* **Save Tunnel** ile kaydedin.

### Adım 3: Tüneli Arayüz Olarak Atama (`WG0`)
Kuralları arayüz bazlı yönetebilmek için tüneli pfSense arayüzü olarak atayın:
1. **Interfaces -> Assignments** ekranına gidin.
2. *Available network ports* listesinden `tun_wg0` seçimini yapıp **+ Add** butonuna basın (genellikle `OPT2` olarak eklenir).
3. Yeni eklenen arayüze tıklayın:
   * **Enable:** İşaretli
   * **Description:** `WG0`
   * **IPv4 Configuration Type:** `Static IPv4`
   * **IPv4 Address:** `10.10.10.1` / `24`
   * **IPv4 Upstream gateway:** `None` (tünel arayüzüne gateway verilmez!)
4. **Save** ve **Apply Changes** uygulayın.

### Adım 4: WireGuard Ayarlarını Etkinleştirme
**Menü:** `VPN -> WireGuard -> Settings`
* **Enable WireGuard:** İşaretli
* **Save** uygulayın.

### Adım 5: İstemci Peer Tanımlama
**Menü:** `VPN -> WireGuard -> Peers -> Add Peer`

* **Tunnel:** `tun_wg0`
* **Description:** `RoadWarrior-Client-01`
* **Dynamic Endpoint:** İşaretli (istemci IP'si değişebileceği için)
* **Public Key:** İstemci cihazda üretilen `Public Key` buraya yapıştırılır.
* **Pre-shared Key:** *(Opsiyonel ama önerilir)* **Generate** ile ek simetrik anahtar üretilebilir.
* **Allowed IPs:** `10.10.10.2` / `32` (istemciye atanan tekil tünel IP'si)
* **Save Peer** ve **Apply Changes** uygulayın.

---

## 3. Güvenlik Duvarı ve Outbound NAT Ayarları

### 3.1. WAN Arayüzü Kuralı (Tünelin Kurulabilmesi İçin)
**Menü:** `Firewall -> Rules -> WAN -> Add`

* **Action:** `Pass`
* **Interface:** `WAN`
* **Protocol:** `UDP`
* **Source:** `Any`
* **Destination:** `WAN address`
* **Destination Port Range:** `51820` – `51820`
* **Description:** `Allow WireGuard VPN inbound`

### 3.2. WG0 Arayüzü Kuralları (Tünel İçi Trafik İzni)
**Menü:** `Firewall -> Rules -> WG0 -> Add`

* **Önerilen En Az Yetki (Split-Tunnel) Kuralları:**
  1. **DMZ Web Erişimi:** `Pass | IPv4 TCP | WG0 net -> 10.0.3.100 | Port 80`
  2. **LAN Erişimi (İhtiyaç varsa):** `Pass | IPv4 * | WG0 net -> LAN net | *`
  3. **İnternet Çıkışı (Full-Tunnel kullanılacaksa):** `Pass | IPv4 * | WG0 net -> * | *`

### 3.3. Outbound NAT (Full-Tunnel Senaryosu İçin)
Eğer VPN istemcisinin tüm internet trafiğini (`AllowedIPs = 0.0.0.0/0`) pfSense üzerinden çıkarmasını istiyorsanız:
1. **Firewall -> NAT -> Outbound** menüsüne gidin ve **Hybrid Outbound NAT** seçin.
2. **Add** diyerek yeni kural ekleyin:
   * **Interface:** `WAN`
   * **Source:** `10.10.10.0/24`
   * **Translation / Address:** `Interface Address`

---

## 4. İstemci Tarafı Kurulumu ve Konfigürasyon Şablonu

İstemci cihazda (Windows/Linux/macOS WireGuard uygulaması) yeni bir boş tünel oluşturulduğunda otomatik bir `PrivateKey` / `PublicKey` çifti üretilir. Hazır şablon için [`configs/wireguard-client.conf.example`](../configs/wireguard-client.conf.example) dosyasını kullanın.

### Şablon Özeti

```ini
[Interface]
PrivateKey = <CLIENT_PRIVATE_KEY>
Address = 10.10.10.2/32
DNS = 10.10.10.1

[Peer]
PublicKey = <PFSENSE_TUN_WG0_PUBLIC_KEY>
PresharedKey = <OPTIONAL_PRESHARED_KEY>
Endpoint = <PFSENSE_WAN_IP_OR_HOST>:51820
# Split-Tunnel: Yalnızca LAN ve DMZ ağlarını tünele yönlendir
AllowedIPs = 10.0.2.0/24, 10.0.3.0/24, 10.10.10.0/24
# Full-Tunnel için: AllowedIPs = 0.0.0.0/0
PersistentKeepalive = 25
```

> [!WARNING]
> Gerçek `PrivateKey` ve `PresharedKey` değerlerini hiçbir zaman GitHub reposuna commit etmeyin. Repoda yalnızca yer tutucu (`<...>`) içeren `.example` şablonunu tutun.

---

## 5. Bağlantı Doğrulama ve Test Adımları

1. **pfSense Arayüzünden El Sıkışma Kontrolü:**
   * **VPN -> WireGuard -> Status** sayfasında peer yanında **Latest Handshake** zamanının (ör. *5 seconds ago*) ve artan `Transfer (rx/tx)` sayaçlarının göründüğünü doğrulayın.
2. **Terminal Üzerinden Durum Kontrolü (pfSense Shell / `Diagnostics -> Command Prompt`):**
   ```sh
   wg show
   ```
3. **İstemciden İç Ağ ve DMZ Erişim Testi:**
   ```sh
   ping -c 3 10.10.10.1
   ping -c 3 10.0.2.1
   curl -I http://10.0.3.100
   ```
   * **Beklenen Sonuç:** VPN istemcisi üzerinden DMZ'deki Alpine web sunucusuna (`10.0.3.100`) HTTP `200 OK` erişimi sağlanmalıdır.

---

## 6. Ekran Görüntüsü Rehberi

Bu modül için alacağınız ekran görüntülerini [`screenshots/final/02-vpn-wireguard/`](../screenshots/final/02-vpn-wireguard/) klasörüne kaydedebilirsiniz:

* `01_wg_tunnel_peer.png` — `VPN -> WireGuard -> Tunnels` ve `Peers` yapılandırması
* `02_wg_interface_rules.png` — `WG0` arayüz IP ataması ve `WAN` / `WG0` firewall kuralları
* `03_wg_status_handshake.png` — `VPN -> WireGuard -> Status` üzerinde aktif handshake görünümü
* `04_wg_client_dmz_test.png` — İstemciden tünel üzerinden `10.0.3.100` erişim testi
