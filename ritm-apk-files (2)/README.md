# PulseFlow — Сборка Android APK через GitHub

В этом архиве находятся обновлённые файлы приложения **PulseFlow** с новым английским названием, переработанным логотипом и автоматической сборкой APK через GitHub Actions.

## Состав архива
- `www/index.html` — приложение **PulseFlow** с обновлённым логотипом, шрифтом Manrope / Plus Jakarta Sans и векторными SVG-иконками.
- `package.json` — зависимости Capacitor.
- `capacitor.config.json` — конфигурация Android-приложения (`com.pulseflow.organizer`, имя `PulseFlow`).
- `.github/workflows/build-apk.yml` — воркфлоу сборки APK на серверах GitHub.
