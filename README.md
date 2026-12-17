# OpenWrt untuk HS AirPo WR200N

Proyek porting OpenWrt untuk router HS AirPo WR200N.

## Hardware (diketahui)

- SoC: MediaTek MT7628KN (ramips/mt76x8)
- WiFi: 2,4 GHz 802.11b/g/n, 300 Mbps, 2 antena 5 dBi
- Port: 1x WAN 10/100, 2x LAN 10/100
- Tombol: Reset/WPS
- Firmware bawaan: sxR-V19-en-c1 (26 Sep 2021), halaman upgrade 192.168.1.1
- Flash/RAM: BELUM DIKETAHUI - menunggu foto board (chip flash & RAM)

## Status

- [x] Identifikasi SoC dan firmware bawaan
- [ ] Foto board: ukuran flash & RAM, GPIO LED/tombol
- [ ] Dump firmware bawaan (backup partisi, terutama ART/EEPROM WiFi)
- [ ] Device tree (DTS) mt7628an_hsairpo_wr200n
- [ ] Profil image di target/linux/ramips/image/mt76x8.mk
- [ ] Compile image (sysupgrade + factory)
- [ ] Uji flash & recovery (TFTP/serial)

## Peringatan

Jangan flash firmware apa pun sebelum ukuran flash/RAM dan susunan partisi dipastikan. Salah firmware bisa membuat router brick. Selalu backup partisi ART sebelum menulis.
