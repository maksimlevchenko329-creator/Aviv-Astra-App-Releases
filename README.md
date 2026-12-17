# Aviv Astra - Releases

Публичный репозиторий официальных стабильных сборок проекта Aviv Astra.

## Каналы обновлений

- **Android**: подписанный APK в GitHub Release с тегом `vX.Y.Z`; манифест обновлений - [latest.json](./latest.json).
- **Windows Desktop**: установщик EXE в GitHub Release с тегом `desktop-vX.Y.Z`; отдельный манифест находится в `desktop/latest.json`.

Android и Desktop используют независимые манифесты и никогда не получают установщики друг друга.

## Установка

- Android: устанавливай APK из стабильного релиза или через встроенную проверку обновлений приложения.
- Windows: скачивай `Aviv-Astra-Desktop-Setup.exe` из Desktop-релиза. Клиент Desktop проверяет отдельный манифест, загружает EXE по HTTPS и проверяет SHA-256 перед запуском установщика.

## Требования к публикации

- Единая версия проекта синхронизируется между ботом, Android и Desktop.
- Android APK подписывается одним постоянным release keystore; иначе Android не сможет установить обновление поверх существующей установки.
- В Android `latest.json` публикуется только после загрузки APK и проверки совпадения SHA-256 с GitHub Release.
- Desktop `desktop/latest.json` публикуется только после загрузки EXE и проверки его SHA-256.
- Предварительные сборки из приватного репозитория разработки не являются стабильными релизами.
- Релиз Android/Desktop с PC pairing и передачей файлов блокируется, пока соответствующие маршруты не присутствуют в production-ветке бота; публикационный workflow проверяет это до загрузки файлов.
- Не публикуй секреты подписи, токены или keystore в этом репозитории.

## Исходный код

Исходный код находится в приватных репозиториях:
- [Aviv-Astra-App](https://github.com/maksimlevchenko329-creator/Aviv-Astra-App)
- [Aviv-Astra-Bot](https://github.com/maksimlevchenko329-creator/Aviv-Astra-Bot)
