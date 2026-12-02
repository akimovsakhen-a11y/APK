# Учёт финансов — Android-приложение

Ваш HTML-сайт упакован в Android-приложение через Capacitor.
Данные хранятся на телефоне (localStorage), интернет не нужен.

## Способ 1. Собрать APK без установки чего-либо (GitHub Actions)
1. Создайте репозиторий на github.com и загрузите в него ВСЁ содержимое этой папки
   (включая скрытую папку `.github`).
2. Откройте вкладку **Actions** → **Build APK** → **Run workflow**.
3. Через ~5 минут скачайте артефакт `finance-tracker-apk` → внутри `app-debug.apk`.
4. Перекиньте APK на телефон и установите (разрешите «установку из неизвестных источников»).

## Способ 2. Собрать на своём компьютере
Нужны: Node.js 20+, JDK 21, Android Studio (или Android SDK).
```
npm install
npx cap add android
npm run icons
npx cap sync android
npm run apk
```
APK появится в `android/app/build/outputs/apk/debug/app-debug.apk`.
Или `npm run open` — откроется Android Studio (Build → Build APK).

## Способ 3. Без APK — установка как PWA
Выложите папку `www` на любой HTTPS-хостинг (GitHub Pages, Netlify, Cloudflare Pages),
откройте ссылку в Chrome на телефоне → меню ⋮ → «Установить приложение».

## Что изменено в вашем HTML
- безопасные отступы под вырез камеры и системные панели;
- экспорт CSV в приложении открывает меню «Поделиться» (в браузере — скачивание, как раньше);
- манифест, иконки и офлайн-кэш для PWA.

## Публикация в Google Play
Debug-APK подходит для личного использования. Для Play Market нужен подписанный
release-AAB: в Android Studio Build → Generate Signed Bundle.
