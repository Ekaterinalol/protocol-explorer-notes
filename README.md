# Интернет-протоколы: структурированный конспект

Учебная база знаний по материалам [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/). Проект систематизирует **все 39 тем** русской версии сайта и **231 этап** учебных обменов: от подключения к сети до веба, почты, видеосвязи и VPN.

**Формат:** взаимосвязанные текстовые заметки Markdown, которые читаются прямо на GitHub. Каждая заметка содержит назначение, характеристики, пошаговый обмен, пример, важные ограничения и связанные темы. Установка программ и запуск кода не требуются.

## С чего начать

1. Ознакомиться с [картой связей](04-obobshcheniya/svyazi.md): как канальная сеть, IP, транспорт и приложения образуют общую систему.
2. Читать тематические заметки из оглавления ниже. В каждой есть ссылки на соседние понятия.
3. Сопоставить похожие механизмы в [сравнениях](04-obobshcheniya/sravneniya.md).
4. Пройти [пять сквозных сценариев](04-obobshcheniya/scenarii.md), чтобы связать отдельные протоколы с пользовательскими действиями.
5. Использовать [словарь](04-obobshcheniya/slovar.md), [порты и транспорт](04-obobshcheniya/porty.md) и [разбор пакетов](04-obobshcheniya/pakety.md) как справочные материалы.

## Структура и оглавление

| Папка | Содержание | Тем |
|---|---|---:|
| [01-osnovy](01-osnovy/README.md) | Канальный доступ, адресация, маршрутизация, диагностика и транспорт | 11 |
| [02-prilozheniya](02-prilozheniya/README.md) | Сетевые службы, веб, медиа, почта, файлы, прокси и OT | 19 |
| [03-bezopasnost](03-bezopasnost/README.md) | TLS, защита DNS и Wi-Fi, SSH и VPN | 9 |
| [04-obobshcheniya](04-obobshcheniya/README.md) | Связи, сравнения, сценарии, словарь и справочники | — |

### Основы сети

[Ethernet](01-osnovy/ethernet.md) · [Wi-Fi (WPA2)](01-osnovy/wifi.md) · [PPPoE](01-osnovy/pppoe.md) · [IP (IPv4)](01-osnovy/ip.md) · [IPv6](01-osnovy/ipv6.md) · [BGP](01-osnovy/bgp.md) · [ICMP](01-osnovy/icmp.md) · [IGMP](01-osnovy/igmp.md) · [TCP](01-osnovy/tcp.md) · [UDP](01-osnovy/udp.md) · [QUIC / HTTP/3](01-osnovy/quic.md)

### Прикладные протоколы и сервисы

[DNS](02-prilozheniya/dns.md) · [DHCP](02-prilozheniya/dhcp.md) · [NTP](02-prilozheniya/ntp.md) · [HTTP](02-prilozheniya/http.md) · [WebSocket](02-prilozheniya/websocket.md) · [WebRTC](02-prilozheniya/webrtc.md) · [SIP](02-prilozheniya/sip.md) · [RTSP](02-prilozheniya/rtsp.md) · [RTMP](02-prilozheniya/rtmp.md) · [Captive Portal](02-prilozheniya/portal.md) · [SMTP](02-prilozheniya/smtp.md) · [POP3](02-prilozheniya/pop3.md) · [IMAP](02-prilozheniya/imap.md) · [FTP](02-prilozheniya/ftp.md) · [SMB](02-prilozheniya/smb.md) · [HTTP Proxy](02-prilozheniya/proxy.md) · [SOCKS5](02-prilozheniya/socks.md) · [Reverse Proxy](02-prilozheniya/reverse.md) · [Modbus/TCP](02-prilozheniya/modbus.md)

### Безопасность

[HTTPS](03-bezopasnost/https.md) · [TLS/SSL](03-bezopasnost/tls.md) · [DNS over HTTPS](03-bezopasnost/doh.md) · [DNSSEC](03-bezopasnost/dnssec.md) · [WPA3](03-bezopasnost/wpa3.md) · [RADIUS / 802.1X](03-bezopasnost/radius.md) · [SSH](03-bezopasnost/ssh.md) · [WireGuard](03-bezopasnost/wireguard.md) · [IPsec (IKEv2 и ESP)](03-bezopasnost/ipsec.md)

## Источник и способ обработки

Материал изучен **10 декабря 2026 года**. Единственный источник содержания — русская версия [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/): обзоры, характеристики, объяснения шагов, схемы сети и последовательностей, таблицы учебных пакетов.

Конспект написан своими словами. Сохранены технические названия, команды и необходимые числовые примеры. Группы «Основы», «Приложения» и «Безопасность» соответствуют группам сайта; это тематическая классификация, а не уровни OSI. Карта связей, сравнительные таблицы и сквозные сценарии составлены для этого проекта.

Топология, адреса, размеры и времена иллюстрируют выбранные сценарии и не являются собственными измерениями реальной сети. В заметках различаются свойства механизма и частные параметры демонстрации. Упомянутые RFC и стандарты перенесены как указатели сайта; отдельная проверка полного текста всех спецификаций не выполнялась.

Полноту тематического охвата можно проверить по [реестру источника](04-obobshcheniya/istochnik-i-ohvat.md): 39 тем, три исходные группы, количество этапов и ссылка на каждую заметку. Повторяющиеся элементы интерфейса и каждый байт таблиц не дублируются: их смысл сохранён в конспекте и примерах.

## История работы

Проект развивался последовательными тематическими коммитами: основа и описание источника; базовые сетевые механизмы; службы, веб и медиа; остальные приложения; безопасность; взаимосвязи; итоговая навигация и проверка. История доступна во вкладке **Commits** репозитория. Даты коммитов отражают фактическое выполнение работы.
