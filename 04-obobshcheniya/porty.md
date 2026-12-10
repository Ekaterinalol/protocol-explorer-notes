# Порты и способы переноса

[К оглавлению](../README.md)

Порты ниже — значения по умолчанию или параметры уроков. Они могут меняться в конфигурации. Число без указания транспорта неполно: TCP 443 и UDP 443 — разные варианты переноса. У сетевых и канальных механизмов не следует придумывать TCP/UDP-порты.

| Тема | Перенос | Порт или другой идентификатор | Примечание |
|---|---|---|---|
| [HTTP](../02-prilozheniya/http.md) | TCP в HTTP/1.1 | 80 | Открытый обмен |
| [HTTPS](../03-bezopasnost/https.md) | TCP+TLS в примере | 443 | Для HTTP/3 — QUIC/UDP |
| [WebSocket](../02-prilozheniya/websocket.md) | TCP, с TLS для wss | 80 ws, 443 wss | В примере Upgrade |
| [WebRTC](../02-prilozheniya/webrtc.md) | UDP для медиа, отдельная сигнализация | Согласуемые медиапорты | Единого фиксированного порта всего WebRTC нет |
| [SIP](../02-prilozheniya/sip.md) | UDP или TCP | 5060 в обзоре | RTP использует отдельные параметры |
| [RTSP](../02-prilozheniya/rtsp.md) | TCP для управления | 554 | В примере RTP/UDP отдельно |
| [RTMP](../02-prilozheniya/rtmp.md) | TCP | 1935 | RTMPS добавляет TLS |
| [QUIC / HTTP/3](../01-osnovy/quic.md) | UDP | 443 в HTTP/3-примере | TLS 1.3 интегрирован |
| [TCP](../01-osnovy/tcp.md) | Поверх IP | Зависит от приложения | Порты источника и назначения |
| [UDP](../01-osnovy/udp.md) | Поверх IP | Зависит от приложения | Порты не создают UDP-рукопожатия |
| [IP (IPv4)](../01-osnovy/ip.md) | IPv4 | TCP/UDP-порта нет | Вложенный протокол задаётся номером в IP |
| [BGP](../01-osnovy/bgp.md) | TCP | 179 | Прикладной обмен маршрутами |
| [IPv6](../01-osnovy/ipv6.md) | IPv6, ICMPv6 для ND | TCP/UDP-порта нет | SLAAC и поиск соседей |
| [DNS](../02-prilozheniya/dns.md) | UDP и TCP | 53 | В примере поиск A по UDP |
| [DNS over HTTPS](../03-bezopasnost/doh.md) | HTTPS | 443 | DoT отдельно использует 853 |
| [DNSSEC](../03-bezopasnost/dnssec.md) | DNS | 53 у обычной DNS-доставки | Это подписи DNS-данных |
| [DHCP](../02-prilozheniya/dhcp.md) | UDP | 67 сервер, 68 клиент | Начальный обмен может быть широковещательным |
| [ICMP](../01-osnovy/icmp.md) | IPv4 | IP-протокол 1 | Тип и код вместо портов |
| [IGMP](../01-osnovy/igmp.md) | IPv4 | IP-протокол 2 | Членство в мультикаст-группах |
| [NTP](../02-prilozheniya/ntp.md) | UDP | 123 | Четыре временные метки |
| [Ethernet](../01-osnovy/ethernet.md) | Кадры Ethernet | TCP/UDP-порта нет | MAC и EtherType |
| [PPPoE](../01-osnovy/pppoe.md) | PPP поверх Ethernet | TCP/UDP-порта нет | Важен ID сеанса, а не порт приложения |
| [Wi-Fi (WPA2)](../01-osnovy/wifi.md) | Радиокадры 802.11 | TCP/UDP-порта нет | Защита канального участка |
| [WPA3](../03-bezopasnost/wpa3.md) | 802.11, SAE/EAPOL | TCP/UDP-порта нет | Защита Wi-Fi |
| [RADIUS / 802.1X](../03-bezopasnost/radius.md) | UDP между точкой и сервером | 1812 для проверки входа | Не смешивать с EAPOL на радиоканале |
| [Captive Portal](../02-prilozheniya/portal.md) | HTTP, DNS и механизмы шлюза | Зависит от веб-службы | Не самостоятельный транспорт |
| [SMTP](../02-prilozheniya/smtp.md) | TCP с выбранной защитой | 465/587 клиент, 25 серверы | TLS сразу либо STARTTLS |
| [POP3](../02-prilozheniya/pop3.md) | TCP | 995 TLS, 110 STLS | Скачать и при необходимости удалить |
| [IMAP](../02-prilozheniya/imap.md) | TCP | 993 TLS, 143 STARTTLS | Серверные папки и флаги |
| [FTP](../02-prilozheniya/ftp.md) | TCP | 21 управление; данные согласуются | Пассивный порт в примере 50069 |
| [SMB](../02-prilozheniya/smb.md) | TCP | 445 | Подпись и шифрование различаются |
| [SSH](../03-bezopasnost/ssh.md) | TCP | 22 | Один сеанс, несколько каналов |
| [TLS/SSL](../03-bezopasnost/tls.md) | Поверх транспорта приложения | 443, 993 и другие | Собственного единственного порта нет |
| [HTTP Proxy](../02-prilozheniya/proxy.md) | TCP | Обычно 8080 или 3128 | CONNECT для HTTPS |
| [SOCKS5](../02-prilozheniya/socks.md) | TCP управления, поддержка UDP | Обычно 1080 | Сам протокол не шифрует |
| [Reverse Proxy](../02-prilozheniya/reverse.md) | HTTP/HTTPS между участками | 443 снаружи, 8080 внутри примера | Зависит от конфигурации |
| [WireGuard](../03-bezopasnost/wireguard.md) | UDP | Обычно 51820 | Порт настраивается |
| [IPsec (IKEv2 и ESP)](../03-bezopasnost/ipsec.md) | IKEv2, ESP, при NAT — UDP | 500 IKE, 4500 NAT-T; ESP — IP 50 | 50 — номер IP-протокола, а не порт |
| [Modbus/TCP](../02-prilozheniya/modbus.md) | TCP | 502 | TLS-вариант Security упомянут на 802 |

Источник: характеристики и сценарии [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/), 10.12.2026. Сводка не заменяет параметры конкретного развёртывания.
