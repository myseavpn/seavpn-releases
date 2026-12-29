# Sea VPN — официальные релизы и контрольные суммы

Официальный сайт: [https://seavpn.uk](https://seavpn.uk/)  
Страница загрузок: [https://seavpn.uk/download/](https://seavpn.uk/download/)  
Канал новостей: [@myseavpn](https://t.me/myseavpn) · Поддержка: `support@seavpn.uk` · Telegram-бот: [@MySeavpn_bot](https://t.me/MySeavpn_bot)

В этом репозитории публикуются актуальные версии приложений **Sea VPN** и контрольные суммы **SHA-256** для проверки подлинности скачанных файлов.

## Актуальные версии (29 декабря 2026)

| Платформа | Версия | Файл | Размер | SHA-256 |
|---|---|---|---|---|
| **Android** (8.0+) | `0.4.19` | [SeaVPN.apk](https://seavpn.uk/download/SeaVPN.apk) | 54 MB | `6d8a8e2c3788f14ac9e5a043053141255175e462cdd839cd4812f881174aadaf` |
| **Windows x64** (10/11) | `0.3.40` | [SeaVPN-Setup-x64.exe](https://seavpn.uk/download/SeaVPN-Setup-x64.exe) | 12 MB | `5d54eacd5d3582f6d66046545fa875cc29749d7daccd86c62e51336d9420f48a` |
| **Windows ARM64** (10/11) | `0.3.40` | [SeaVPN-Setup-arm64.exe](https://seavpn.uk/download/SeaVPN-Setup-arm64.exe) | 9.7 MB | `101a89a90fc4ef4bfd173b931b00a0968fe21cdc6e51c3dde9dfaaa622a38d7b` |
| **Windows x86** (10 32-bit) | `0.3.40` | [SeaVPN-Setup-x86.exe](https://seavpn.uk/download/SeaVPN-Setup-x86.exe) | 12 MB | `a7ed898a4452c0c29481529e82f075d89294898fdcb6df52ac996ad593277839` |
| **macOS** (13+, Apple Silicon & Intel) | `0.3.15` | [SeaVPN-macos.dmg](https://seavpn.uk/download/SeaVPN-macos.dmg) | 26 MB | `b7871287304409e2649a74170b469df3f3fd2b4ab26585c766b78859c90a21ce` |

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
- [Подключение на iPhone и iPad (v2RAGE / Happ)](https://seavpn.uk/vpn-dlya-iphone/)
- [Справка и инструкции](https://seavpn.uk/guide/)
