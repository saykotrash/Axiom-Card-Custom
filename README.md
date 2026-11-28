# Axiom-Card-Custom
RU: ⁠Веб-генератор PnL-оверлеев поверх видео и фото с экспортом в PNG/видео (RU/EN).⁠  EN: ⁠Web PnL overlay studio over video and images with PNG/video export (RU/EN).⁠
# AXIOM PnL Overlay Studio

[Русский](#русский) | [English](#english)

---

## Русский

Интерактивный веб-инструмент на чистом HTML, CSS и JavaScript для создания кастомных PnL-оверлеев поверх видео, фото или чёрного фона с экспортом в PNG и видео.

### Возможности
* **Переключение языка (`RU / EN`):** мгновенная смена языка интерфейса в шапке панели управления.
* **Пресеты форматов:** переключение между `16:9` (оригинал), `9:16` (вертикальный формат под Reels/TikTok/Shorts) и `1:1` (квадрат), а также автоподстройка пропорций под загруженное видео.
* **Гибкий фон сцены:** поддержка фонового видео (с управлением воспроизведением, громкостью, звуком и затемнением), фонового фото или чистого чёрного фона.
* **Настройка карточки и метрик:** редактирование тикера, никнейма, аватара (по ссылке или файлу), домена в футере, значений `Invested`, `PNL (%)`, прибыли и `Position`, а также авторасчёт показателей и переключение значков/логотипа.
* **Экспорт PNG и видео:** рендер статичного кадра в высоком разрешении (`.png`) и запись сцены с оверлеем и звуковой дорожкой через `Canvas` + `AudioContext` + `MediaRecorder`.
* **Полноэкранный режим:** скрывает панель управления для чистого просмотра или записи экрана.

### Использование
1. Откройте `.html`-файл в браузере (локально или на любом статическом хостинге).
2. При необходимости переключите язык интерфейса кнопкой **`RU / EN`** в правом верхнем углу панели.
3. Выберите формат сцены и загрузите фоновое видео или фото (либо оставьте чёрный фон).
4. Заполните данные сделки, аватар и при необходимости включите авторасчёт.
5. Нажмите **«Скачать PNG»** для получения статичного кадра или **«Скачать видео»** для сохранения ролика с наложенным оверлеем.

### Примечания
* Экспорт видео выполняется на стороне клиента через `MediaRecorder` и `AudioContext`; итоговый контейнер и кодек зависят от поддержки конкретного браузера и устройства.
* Для максимальной плавности при публикации в коротких видеоформатах готовый файл при необходимости можно дополнительно пересобрать в видеоредакторе с фиксированным FPS.

---

## English

An interactive single-file web tool built with vanilla HTML, CSS, and JavaScript for creating custom PnL overlays on top of video, photo, or black backgrounds with PNG and video export.

### Features
* **Language Switcher (`RU / EN`):** Instant UI language toggle between Russian and English right from the control panel header.
* **Aspect-Ratio Presets:** Switch between `16:9` (Original), `9:16` (Vertical for Reels/TikTok/Shorts), and `1:1` (Square), plus automatic aspect-ratio matching when a video is uploaded.
* **Flexible Scene Background:** Supports background video (with playback controls, volume, mute toggle, and background dimming), background image, or solid black background.
* **Card & Metrics Customization:** Edit ticker symbol, handle, 1:1 avatar (via URL or local image), footer domain, `Invested`, `PNL (%)`, profit, and `Position`, with optional auto-calculation and toggleable corner icons/branding.
* **PNG & Video Export:** High-resolution static frame export (`.png`) and live stage recording with overlay and audio via `Canvas` + `AudioContext` + `MediaRecorder`.
* **Fullscreen Mode:** Hides the control panel for clean previewing or native screen recording.

### Usage
1. Open the `.html` file in a browser (locally or on any static hosting provider).
2. Switch the UI language anytime using the **`RU / EN`** button in the top-right corner of the controls.
3. Choose an aspect-ratio preset and upload a background video or image (or keep the black background).
4. Fill in the trade details and avatar, and toggle auto-calculation if needed.
5. Click **Download PNG** for a static frame or **Download Video** to record and save the video with the overlay applied.

### Notes
* Video export runs client-side using `MediaRecorder` and `AudioContext`; the resulting container and codec depend on browser and device support.
* For optimal playback smoothness on short-form video platforms, you can optionally re-encode the exported clip at a constant frame rate in a video editor before uploading.
