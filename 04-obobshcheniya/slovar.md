# Словарь понятий

[К оглавлению](../README.md) · [Карта связей](svyazi.md)

Определения привязаны к значению термина в рассмотренных уроках.

| Термин | Значение | Основная заметка |
|---|---|---|
| ACK | Подтверждение; в TCP указывает следующий ожидаемый байт | [TCP](../01-osnovy/tcp.md) |
| AD | Флаг DNS-ответа о проверенных данных | [DNSSEC](../03-bezopasnost/dnssec.md) |
| AEAD | Шифрование с аутентификацией, сочетающее конфиденциальность и проверку изменения | [TLS](../03-bezopasnost/tls.md) |
| ALPN | Согласование прикладного протокола в защищённом установлении | [TLS](../03-bezopasnost/tls.md) |
| AMF0 | Двоичный формат команд в показанном RTMP | [RTMP](../02-prilozheniya/rtmp.md) |
| ARP | Поиск MAC по IPv4-адресу в локальной сети | [IP](../01-osnovy/ip.md) |
| AS | Автономная система, сеть с собственной политикой маршрутизации | [BGP](../01-osnovy/bgp.md) |
| AS_PATH | Последовательность номеров AS в объявлении BGP | [BGP](../01-osnovy/bgp.md) |
| A / AAAA | DNS-записи IPv4- и IPv6-адреса | [DNS](../02-prilozheniya/dns.md) |
| Base64 / base64url | Представления двоичных данных текстом; не шифрование | [SMTP](../02-prilozheniya/smtp.md), [DoH](../03-bezopasnost/doh.md) |
| Beacon / Probe | Объявление сети и активное обнаружение Wi-Fi | [Wi-Fi](../01-osnovy/wifi.md) |
| Best effort | Доставка без обещания получения и порядка | [IP](../01-osnovy/ip.md) |
| CCMP | Механизм защиты кадров WPA2 с использованием AES | [Wi-Fi](../01-osnovy/wifi.md) |
| CHAP | Аутентификация ответом на вызов без прямой пересылки пароля | [PPPoE](../01-osnovy/pppoe.md) |
| Cipher suite | Набор согласуемых криптографических параметров | [TLS](../03-bezopasnost/tls.md) |
| Close notify | Защищённое уведомление о завершении TLS | [TLS](../03-bezopasnost/tls.md) |
| Coil | Дискретное значение включено/выключено в Modbus | [Modbus](../02-prilozheniya/modbus.md) |
| Connection ID | Идентификатор соединения QUIC, допускающий смену сетевого пути | [QUIC](../01-osnovy/quic.md) |
| CONNECT | Запрос на создание туннеля к указанному адресу и порту | [HTTP Proxy](../02-prilozheniya/proxy.md) |
| CSeq | Номер запроса/ответа в RTSP | [RTSP](../02-prilozheniya/rtsp.md) |
| DORA | Discover, Offer, Request, ACK — основной обмен DHCP | [DHCP](../02-prilozheniya/dhcp.md) |
| DKIM | Подпись почтового сообщения, проверяемая принимающим сервером в сценарии | [SMTP](../02-prilozheniya/smtp.md) |
| SPF / DMARC | Механизмы проверки отправителя и политики обработки почты, упомянутые при доставке | [SMTP](../02-prilozheniya/smtp.md) |
| DNSKEY | Открытый ключ зоны DNS | [DNSSEC](../03-bezopasnost/dnssec.md) |
| DS | Связь с ключом дочерней зоны через его хеш в родительской | [DNSSEC](../03-bezopasnost/dnssec.md) |
| DTLS | Защищённый обмен для датаграмм; в WebRTC создаёт ключи SRTP | [WebRTC](../02-prilozheniya/webrtc.md) |
| EAP | Семейство методов аутентификации для сетевого допуска | [RADIUS](../03-bezopasnost/radius.md) |
| EAPOL | Перенос EAP на канальном участке клиент—точка | [RADIUS](../03-bezopasnost/radius.md) |
| EAP-TLS | Проверка сторон сертификатами с использованием TLS внутри EAP | [RADIUS](../03-bezopasnost/radius.md) |
| ESP | Защищённый перенос IPsec; IP-протокол 50 | [IPsec](../03-bezopasnost/ipsec.md) |
| EtherType | Поле Ethernet, обозначающее тип вложенного протокола | [Ethernet](../01-osnovy/ethernet.md) |
| FCS | Контрольное поле кадра Ethernet для обнаружения повреждения | [Ethernet](../01-osnovy/ethernet.md) |
| File ID / Tree ID | Идентификаторы открытого файла и общего ресурса SMB | [SMB](../02-prilozheniya/smb.md) |
| FIN / SYN | Флаги TCP, связанные с завершением и установлением соединения | [TCP](../01-osnovy/tcp.md) |
| Glue | Адресные DNS-записи, помогающие найти серверы дочерней зоны | [DNS](../02-prilozheniya/dns.md) |
| GTK / IGTK | Групповой ключ данных и ключ защиты групповых кадров управления Wi-Fi | [Wi-Fi](../01-osnovy/wifi.md), [WPA3](../03-bezopasnost/wpa3.md) |
| Holding register | 16-битный регистр Modbus, доступный соответствующим функциям | [Modbus](../02-prilozheniya/modbus.md) |
| HMI / PLC (ПЛК) | Человеко-машинный интерфейс / программируемый логический контроллер | [Modbus](../02-prilozheniya/modbus.md) |
| HSTS | Политика последующего обращения к сайту по HTTPS | [HTTPS](../03-bezopasnost/https.md) |
| ICE | Проверка и выбор рабочего медиапути между кандидатами WebRTC | [WebRTC](../02-prilozheniya/webrtc.md) |
| IDLE | Режим IMAP, позволяющий серверу сообщать об изменениях | [IMAP](../02-prilozheniya/imap.md) |
| IKEv2 | Согласование параметров, ключей и идентификации IPsec | [IPsec](../03-bezopasnost/ipsec.md) |
| IPCP / LCP | Согласование IP-настроек / параметров PPP-соединения | [PPPoE](../01-osnovy/pppoe.md) |
| Keepalive | Поддержание или проверка состояния; конкретный смысл зависит от протокола | [BGP](../01-osnovy/bgp.md), [WireGuard](../03-bezopasnost/wireguard.md) |
| Kerberos / NTLM | Способы аутентификации, упомянутые при доступе SMB | [SMB](../02-prilozheniya/smb.md) |
| KEXINIT / NEWKEYS | Согласование алгоритмов SSH / включение новых ключей | [SSH](../03-bezopasnost/ssh.md) |
| known_hosts / authorized_keys | Доверенные ключи хостов / разрешённые пользовательские ключи SSH | [SSH](../03-bezopasnost/ssh.md) |
| MAC | Канальный адрес интерфейса, 48 бит в рассмотренных сетях | [Ethernet](../01-osnovy/ethernet.md) |
| MIC | Проверочное значение для подтверждения целостности и знания ключа в Wi-Fi | [Wi-Fi](../01-osnovy/wifi.md) |
| MSS | Максимальный объём данных TCP-сегмента, согласуемый для передачи | [PPPoE](../01-osnovy/pppoe.md) |
| MTU | Максимальный размер сетевого пакета для данного участка/интерфейса | [PPPoE](../01-osnovy/pppoe.md) |
| Multicast | Отправка потока группе, которую сеть размножает для подписчиков | [IGMP](../01-osnovy/igmp.md) |
| MX | DNS-запись принимающего почтового сервера домена | [SMTP](../02-prilozheniya/smtp.md) |
| NAS | Сетевое хранилище в файловом сценарии сайта | [SMB](../02-prilozheniya/smb.md) |
| NAT / NAT-T | Преобразование адресов / способ прохождения IPsec через NAT | [IP](../01-osnovy/ip.md), [IPsec](../03-bezopasnost/ipsec.md) |
| Neighbor Discovery | Поиск соседей и маршрутизаторов IPv6 на основе ICMPv6 | [IPv6](../01-osnovy/ipv6.md) |
| Nonce | Случайное или уникальное значение для конкретного обмена | [Wi-Fi](../01-osnovy/wifi.md), [IPsec](../03-bezopasnost/ipsec.md) |
| Offload / re-encryption / passthrough | Завершение TLS на прокси / второй TLS до backend / пропуск без расшифрования | [Reverse Proxy](../02-prilozheniya/reverse.md) |
| PAP | Вариант парольной аутентификации PPP, альтернативный CHAP в обзоре | [PPPoE](../01-osnovy/pppoe.md) |
| PASV | Согласование серверного порта данных в пассивном FTP | [FTP](../02-prilozheniya/ftp.md) |
| PMK | Ключевой материал, на основе которого создаются ключи Wi-Fi-сеанса | [Wi-Fi](../01-osnovy/wifi.md), [RADIUS](../03-bezopasnost/radius.md) |
| PMF | Защита кадров управления Wi-Fi | [WPA3](../03-bezopasnost/wpa3.md) |
| QPACK | Сжатие заголовков HTTP/3 | [QUIC](../01-osnovy/quic.md) |
| RPKI | Механизм подтверждения, какая AS вправе объявлять префикс | [BGP](../01-osnovy/bgp.md) |
| RRSIG | Подпись набора DNS-записей | [DNSSEC](../03-bezopasnost/dnssec.md) |
| RTP / RTCP | Перенос медиа / управляющие отчёты о медиапередаче | [RTSP](../02-prilozheniya/rtsp.md) |
| RTT | Время кругового обмена, туда и обратно | [QUIC](../01-osnovy/quic.md), [NTP](../02-prilozheniya/ntp.md) |
| SA / SPI | Ассоциация защиты / индекс выбора ассоциации ESP | [IPsec](../03-bezopasnost/ipsec.md) |
| SACK | Указание отдельно полученных блоков TCP при наличии пропуска | [TCP](../01-osnovy/tcp.md) |
| SAE | Подтверждение общего пароля с выработкой ключа в WPA3-Personal | [WPA3](../03-bezopasnost/wpa3.md) |
| SDP | Описание медиа, кодеков и параметров сеанса | [WebRTC](../02-prilozheniya/webrtc.md), [SIP](../02-prilozheniya/sip.md) |
| Seen | Флаг прочитанного сообщения IMAP | [IMAP](../02-prilozheniya/imap.md) |
| Session ticket | Данные для возобновления защищённого сеанса | [TLS](../03-bezopasnost/tls.md) |
| SFTP / FTPS | Файловый протокол поверх SSH / FTP с TLS | [FTP](../02-prilozheniya/ftp.md) |
| SFU | Сервер пересылки медиапотоков в групповых звонках | [WebRTC](../02-prilozheniya/webrtc.md) |
| SLAAC | Самостоятельное создание IPv6-адреса по объявленному префиксу | [IPv6](../01-osnovy/ipv6.md) |
| SNI | Имя сервера в ClientHello; без дополнительной защиты может быть видно на пути | [TLS](../03-bezopasnost/tls.md), [DoH](../03-bezopasnost/doh.md) |
| SRTP | Защищённый перенос RTP-медиа | [WebRTC](../02-prilozheniya/webrtc.md) |
| SSID | Имя Wi-Fi-сети | [Wi-Fi](../01-osnovy/wifi.md) |
| STARTTLS / STLS | Команды перехода существующего открытого сеанса на TLS | [SMTP](../02-prilozheniya/smtp.md), [POP3](../02-prilozheniya/pop3.md) |
| Stratum | Ступень NTP-сервера относительно первичного источника времени | [NTP](../02-prilozheniya/ntp.md) |
| STUN / TURN | Определение внешнего адреса и проверки / ретрансляция медиа | [WebRTC](../02-prilozheniya/webrtc.md) |
| TIME-WAIT | Состояние после активного закрытия TCP | [TCP](../01-osnovy/tcp.md) |
| TLD | Зона верхнего уровня DNS, например .com | [DNS](../02-prilozheniya/dns.md) |
| TTL | В IP — ограничение числа переходов; в DNS — срок кэширования | [IP](../01-osnovy/ip.md), [DNS](../02-prilozheniya/dns.md) |
| Via / X-Forwarded-For | Сведения о посредниках / исходном адресе при проксировании | [HTTP Proxy](../02-prilozheniya/proxy.md) |
| VLAN | Логически выделенная локальная сеть; может назначаться при входе | [RADIUS](../03-bezopasnost/radius.md) |
| 0-RTT / 1-RTT | Ранние данные возобновления / обмен с одним круговым проходом в соответствующем контексте | [QUIC](../01-osnovy/quic.md) |

Источник понятий: [Protocol Explorer](https://protocol-explorer-alpha.vercel.app/), 10.12.2026. Краткие формулировки предназначены для чтения этого конспекта; подробности находятся в связанных заметках.
