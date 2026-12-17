# Final Projesi Ekran Görüntüleri Rehberi

Vize ekran görüntüleri üst klasörde (`screenshots/01_...` – `06_...`) yer almaktadır. Final projesi için alınan ekran görüntülerini ilgili modül klasörüne aşağıdaki önerilen isimlerle kaydedin:

## `01-firewall-nat/`
* `01_aliases.png` — `Firewall -> Aliases` tanımlamaları
* `02_lan_dmz_rules.png` — `Firewall -> Rules -> LAN` ve `DMZ` kuralları
* `03_nat_port_forward.png` — `Firewall -> NAT -> Port Forward` ayarı
* `04_port_forward_test_states.png` — `curl` testi ve `Diagnostics -> States` / `Firewall Logs`

## `02-vpn-wireguard/`
* `01_wg_tunnel_peer.png` — `VPN -> WireGuard -> Tunnels` ve `Peers`
* `02_wg_interface_rules.png` — `WG0` arayüz IP ataması ve `WAN` / `WG0` kuralları
* `03_wg_status_handshake.png` — `VPN -> WireGuard -> Status` aktif handshake görünümü
* `04_wg_client_dmz_test.png` — İstemciden tünel üzerinden `10.0.3.100` erişim testi

## `03-ids-ips-suricata/`
* `01_suricata_interface_config.png` — Suricata `DMZ` arayüz ayarları ve kategoriler
* `02_suricata_custom_rules.png` — Özel kurallar (`SID 1000001-1000004`)
* `03_suricata_alerts_blocks.png` — Tetiklenen saldırı sonrası `Alerts` ve `Blocks` ekranı
* `04_packet_capture_wireshark.png` — `Diagnostics -> Packet Capture` veya Wireshark analizi
