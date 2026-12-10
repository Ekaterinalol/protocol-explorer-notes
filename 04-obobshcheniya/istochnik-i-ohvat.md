# Источник и полнота охвата

[К оглавлению](../README.md)

**Источник:** [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/), русская версия, 10.12.2026.

Изучены обзор, характеристики и все шаги каждого из 39 уроков. В конспекте сохранён порядок этапов; содержание переформулировано и связано ссылками. Количество этапов относится к пояснениям урока, а не к числу пакетов. Темы, названные на сайте «протоколами», включают также технологии и архитектурные механизмы, например Captive Portal и Reverse Proxy.

Чтобы сверить заметку с сайтом, откройте меню «Протоколы», выберите её название и просмотрите обзор и пронумерованные шаги. Для связи с первоисточником в конце каждой заметки указаны тема и дата. Веб-адрес источника один; отдельные вымышленные URL для уроков не используются.

| № | Группа сайта | Тема конспекта | Этапов |
|---:|---|---|---:|
| 1 | Приложения | [HTTP](../02-prilozheniya/http.md) | 5 |
| 2 | Безопасность | [HTTPS](../03-bezopasnost/https.md) | 6 |
| 3 | Приложения | [WebSocket](../02-prilozheniya/websocket.md) | 6 |
| 4 | Приложения | [WebRTC](../02-prilozheniya/webrtc.md) | 8 |
| 5 | Приложения | [SIP](../02-prilozheniya/sip.md) | 6 |
| 6 | Приложения | [RTSP](../02-prilozheniya/rtsp.md) | 6 |
| 7 | Приложения | [RTMP](../02-prilozheniya/rtmp.md) | 6 |
| 8 | Основы | [QUIC / HTTP/3](../01-osnovy/quic.md) | 6 |
| 9 | Основы | [TCP](../01-osnovy/tcp.md) | 6 |
| 10 | Основы | [UDP](../01-osnovy/udp.md) | 5 |
| 11 | Основы | [IP (IPv4)](../01-osnovy/ip.md) | 5 |
| 12 | Основы | [BGP](../01-osnovy/bgp.md) | 8 |
| 13 | Основы | [IPv6](../01-osnovy/ipv6.md) | 6 |
| 14 | Приложения | [DNS](../02-prilozheniya/dns.md) | 5 |
| 15 | Безопасность | [DNS over HTTPS](../03-bezopasnost/doh.md) | 5 |
| 16 | Безопасность | [DNSSEC](../03-bezopasnost/dnssec.md) | 6 |
| 17 | Приложения | [DHCP](../02-prilozheniya/dhcp.md) | 6 |
| 18 | Основы | [ICMP](../01-osnovy/icmp.md) | 6 |
| 19 | Основы | [IGMP](../01-osnovy/igmp.md) | 6 |
| 20 | Приложения | [NTP](../02-prilozheniya/ntp.md) | 5 |
| 21 | Основы | [Ethernet](../01-osnovy/ethernet.md) | 6 |
| 22 | Основы | [PPPoE](../01-osnovy/pppoe.md) | 6 |
| 23 | Основы | [Wi-Fi (WPA2)](../01-osnovy/wifi.md) | 5 |
| 24 | Безопасность | [WPA3](../03-bezopasnost/wpa3.md) | 5 |
| 25 | Безопасность | [RADIUS / 802.1X](../03-bezopasnost/radius.md) | 8 |
| 26 | Приложения | [Captive Portal](../02-prilozheniya/portal.md) | 6 |
| 27 | Приложения | [SMTP](../02-prilozheniya/smtp.md) | 6 |
| 28 | Приложения | [POP3](../02-prilozheniya/pop3.md) | 5 |
| 29 | Приложения | [IMAP](../02-prilozheniya/imap.md) | 5 |
| 30 | Приложения | [FTP](../02-prilozheniya/ftp.md) | 6 |
| 31 | Приложения | [SMB](../02-prilozheniya/smb.md) | 8 |
| 32 | Безопасность | [SSH](../03-bezopasnost/ssh.md) | 6 |
| 33 | Безопасность | [TLS/SSL](../03-bezopasnost/tls.md) | 6 |
| 34 | Приложения | [HTTP Proxy](../02-prilozheniya/proxy.md) | 7 |
| 35 | Приложения | [SOCKS5](../02-prilozheniya/socks.md) | 4 |
| 36 | Приложения | [Reverse Proxy](../02-prilozheniya/reverse.md) | 6 |
| 37 | Безопасность | [WireGuard](../03-bezopasnost/wireguard.md) | 6 |
| 38 | Безопасность | [IPsec (IKEv2 и ESP)](../03-bezopasnost/ipsec.md) | 6 |
| 39 | Приложения | [Modbus/TCP](../02-prilozheniya/modbus.md) | 6 |

**Итог:** основы — 11 тем, приложения — 19, безопасность — 9; всего **39 тем и 231 этап**.

## Дополнительные понятия внутри уроков

ARP и NAT раскрываются в IP и Ethernet; SLAAC и Neighbor Discovery — в IPv6; STUN, TURN, ICE, SDP, DTLS и SRTP — в WebRTC; RTP — также в SIP и RTSP; FTPS и SFTP — в FTP; PMK, GTK и SAE — в Wi-Fi/WPA3; EAP и EAPOL — в RADIUS; IKEv2 и ESP — в IPsec. Эти понятия включены в заметки и словарь, но не выданы за дополнительные самостоятельные уроки сайта.

## Что добавлено при систематизации

- Ссылки между темами с пояснением характера связи.
- Сопоставление похожих механизмов по единой системе критериев.
- Пять сценариев, объединяющих несколько уроков.
- Отдельное различение конфиденциальности, подлинности и целостности.
- Разбор ограничений учебных чисел и различия портов, номеров протоколов IP и канальных адресов.

Текст не является копией интерфейса или полным архивом сайта. Он представляет содержательный конспект всех представленных тем.
