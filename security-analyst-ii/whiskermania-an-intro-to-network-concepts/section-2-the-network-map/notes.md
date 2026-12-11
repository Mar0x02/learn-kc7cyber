# Notes - Section 2: The Network Map

## Fakta penting dari narasi
- IP address = alamat tiap device di network, format `10.10.16.5` (4 angka 0-255 dipisah titik).
- IP address dipakai buat identifikasi device mana yang ngelakuin apa di network logs.
- Private IP range (internal, gak reachable langsung dari internet): `10.0.0.0-10.255.255.255`, `172.16.0.0-172.31.255.255`, `192.168.0.0-192.168.255.255`. Selain itu = public.
- Post-it Jamie lain: `185.174.137.42 - WHO IS THIS? Check again.` — dilingkarin 2x, tulisan makin panik. IP ini public, kemungkinan jadi thread investigasi lanjutan di section ini.
- Catatan Jamie lain di laci: "Internal DNS: 10.10.1.7 - all queries go here first" dan "Why is 10.10.16.x talking to 185.174.137.42? That's not normal." — Jamie nge-track traffic dari workstations (`10.10.16.x`) ke IP eksternal mencurigakan `185.174.137.42`, curiga ada yang gak beres.
- Firewall ngontrol traffic antar zone (security checkpoint, allow/block tiap koneksi): workstation bisa reach internet, tapi internet gak bisa langsung reach workstation.
- Catatan Jamie lagi: "Check firewall logs. Something is getting through that shouldn't." — makin nguatin dugaan ada traffic abnormal lolos firewall, kemungkinan terkait IP `185.174.137.42`.
- Network segmentation: network di-split jadi 5 VLAN/zone (`vlan` di `DeviceInfo`): `workstations` (36 device), `servers` (9), `dmz` (6), `restricted` (1), `perimeter` (1).
- Tiap VLAN/zone punya IP range sendiri (liat IP aja udah tau zone-nya): DMZ `10.10.0.x`, Servers `10.10.1.x`, Restricted `10.10.2.x`, Workstations `10.10.16.x`.
- Device di VLAN `dmz` (`DeviceInfo`): Proxy-Server `10.10.0.1`, WebServer01 `10.10.0.2`, DonationPortal `10.10.0.3`, KittenCamServer `10.10.0.4`, VPN-Gateway `10.10.0.5`, Web-Server `10.10.0.6`.
- Device di VLAN `servers` (`DeviceInfo`): Internal-Firewall `10.10.1.1`, MailServer01 `10.10.1.2`, FileServer01 `10.10.1.3`, AdoptionDB `10.10.1.4`, MedicalRecords `10.10.1.5`, HRSystem `10.10.1.6`, DNS-Server `10.10.1.7`, DHCP-Server `10.10.1.8`, Exchange-Server `10.10.1.9`.
- DonationPortal dianggap kritis (nonprofit, Whiskermania = puncak donasi). Jamie stres soal traffic ke donation system sebelum resign — kemungkinan thread investigasi lanjutan.
- Device di VLAN `restricted`: DomainController `10.10.2.1` (handle semua authentication network — kalau ini di-compromise, "game over").
