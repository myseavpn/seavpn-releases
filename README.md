# Sea VPN — официальные релизы и контрольные суммы

Официальный сайт: [https://seavpn.uk](https://seavpn.uk/)  
Страница загрузок: [https://seavpn.uk/download/](https://seavpn.uk/download/)  
Канал новостей: [@myseavpn](https://t.me/myseavpn) · Поддержка: `support@seavpn.uk` · Telegram-бот: [@MySeavpn_bot](https://t.me/MySeavpn_bot)

В этом репозитории публикуются актуальные версии приложений **Sea VPN** и контрольные суммы **SHA-256** для проверки подлинности скачанных файлов.

## Актуальные версии (декабрь 2026)

| Платформа | Версия | Файл | Размер | SHA-256 |
|---|---|---|---|---|
| **Android** (8.0+) | `0.4.14` | [SeaVPN.apk](https://seavpn.uk/download/SeaVPN.apk) | 54 MB | `610a2e7c49313fae9eb06d0111550ad3418983c43558fa94aed83e1e0ac52f23` |
| **Windows x64** (10/11) | `0.3.36` | [SeaVPN-Setup-x64.exe](https://seavpn.uk/download/SeaVPN-Setup-x64.exe) | 12 MB | `8b6e0d45ae3bc6be1d71cf9563ac82c26e49c78287d3810f429aec7615185313` |
| **Windows ARM64** (10/11) | `0.3.36` | [SeaVPN-Setup-arm64.exe](https://seavpn.uk/download/SeaVPN-Setup-arm64.exe) | 9.7 MB | `673f9ae9ff3314e4bfc054759409c98df4d0f4c2a1ce817885cacc0f395f05b4` |
| **Windows x86** (10 32-bit) | `0.3.36` | [SeaVPN-Setup-x86.exe](https://seavpn.uk/download/SeaVPN-Setup-x86.exe) | 12 MB | `cc567b5f9fd450654c79ecb9cf4289208a5ed45d86a66f4bb4c19991c650b4a9` |
| **macOS** (13+, Apple Silicon & Intel) | `0.3.11` | [SeaVPN-macos.dmg](https://seavpn.uk/download/SeaVPN-macos.dmg) | 26 MB | `aa2f909719e9e37a733a8d578b6a2cb1bdaa052f599bf54807e7bb49fc5d5e15` |

## Как проверить файл перед установкой

**macOS / Linux:**
```bash
shasum -a 256 SeaVPN-macos.dmg
```

**Windows (PowerShell):**
```powershell
Get-FileHash .\SeaVPN-Setup-x64.exe -Algorithm SHA256
```

Хеш должен совпасть со значением из таблицы выше. Если файлы скачаны не с домена `seavpn.uk`, не устанавливайте их.

## Полезные ссылки

- [О сервисе Sea VPN](https://seavpn.uk/about/)
- [Стабильность и круглосуточный мониторинг](https://seavpn.uk/stabilnost/)
- [Тарифы и 3 дня бесплатно без карты](https://seavpn.uk/tarify/)
- [Оплата российской картой и через СБП](https://seavpn.uk/oplata-vpn-sbp-i-kartoj/)
- [Подключение на iPhone и iPad (Karing / Happ)](https://seavpn.uk/vpn-dlya-iphone/)
- [Справка и инструкции](https://seavpn.uk/guide/)
