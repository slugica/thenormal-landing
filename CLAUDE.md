# Normal Landing Page

**Сайт:** thenormal.app
**Локальный путь:** `/Users/audiopizza/Desktop/profacts/landing-cards/`

## Тестирование

```bash
cd /Users/audiopizza/Desktop/profacts/landing-cards && python3 -m http.server 8000
```
- Локально: http://localhost:8000
- С телефона: http://192.168.1.76:8000

## Структура

- `index.html` — основной файл лендинга
- `privacy.html` — Privacy Policy (Termly)
- `terms.html` — Terms of Use (Termly)
- `AppIcon.png` — иконка приложения
- `MainScreen.png`, `Categories.png`, `ProfileScreen.png`, `ThemesScreen.png` — скриншоты приложения
- `fact1-4.JPG` — карточки с фактами для hero секции
- `reference/` — скриншоты конкурента (theiam.app, motivation.app)

## Текущее состояние

### Готово:
- Header с логотипом и кнопкой Download
- Hero секция с заголовком "You're more normal than you think."
- Tagline "Facts about everyday life."
- **Hero карточки с параллаксом** (как у motivation.app):
  - 8 карточек разбросаны по экрану (4 слева, 4 справа)
  - Размеры в vw единицах (масштабируются с экраном)
  - Правая колонка движется в ~1.8x быстрее левой
  - Адаптивные брейкпоинты:
    - >991px: карточки 18vw
    - ≤991px: карточки 22vw
    - ≤767px: карточки 28vw, сдвинуты вниз
    - ≤479px: карточки скрыты
- 3 Feature секции (Facts, Categories, Themes) с телефонными mockup'ами
- Benefits секция (4 карточки)
- Marquee с бегущей строкой
- Download CTA
- Footer
- Тёмная цветовая схема (чёрный фон, белый текст)
- Адаптивность (мобильная версия)

### TODO:
- [x] Страница `/privacy` — Privacy Policy (Termly HTML) ✓
- [x] Страница `/terms` — Terms of Use (Termly HTML) ✓
- [ ] Деплой на thenormal.app

## Референсы

- **theiam.app** — структура и layout
- **motivation.app** — параллакс эффект карточек в hero

## Стиль

- Шрифт: Inter (sans-serif)
- Фон: #000000
- Текст: #ffffff
- Вторичный текст: rgba(255, 255, 255, 0.6)
- Border: rgba(255, 255, 255, 0.1)
- Radius: 24px
