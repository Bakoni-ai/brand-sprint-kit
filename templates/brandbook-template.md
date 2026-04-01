# Брендбук {{COMPANY_NAME}}

*Это исчерпывающее руководство по бренду. Последнее обновление: {{DATE}}.*

---

## Часть 1. Основы бренда

### Миссия

**Полная версия:**
«{{MISSION_FULL}}»

[ЗАПОЛНИТЬ: Развёрнутая миссия для брендбука и сайта]

**Короткая / публичная:**
«{{MISSION_SHORT}}»

[ЗАПОЛНИТЬ: Для профилей соцсетей, биографий, визитки]

**Эмоциональная:**
«{{MISSION_EMOTIONAL}}»

[ЗАПОЛНИТЬ: Для рекламы, баннеров, первого экрана лендинга]

---

### Видение

«{{VISION}}»

[ЗАПОЛНИТЬ: Образ желаемого будущего — вдохновляет команду и доносит масштаб]

---

### Ценности

1. **{{VALUE_1_NAME}}** — {{VALUE_1_DESCRIPTION}}

   [ЗАПОЛНИТЬ: Конкретный принцип, не абстрактное слово]

2. **{{VALUE_2_NAME}}** — {{VALUE_2_DESCRIPTION}}

   [ЗАПОЛНИТЬ]

3. **{{VALUE_3_NAME}}** — {{VALUE_3_DESCRIPTION}}

   [ЗАПОЛНИТЬ]

4. **{{VALUE_4_NAME}}** — {{VALUE_4_DESCRIPTION}}

   [ЗАПОЛНИТЬ]

5. **{{VALUE_5_NAME}}** — {{VALUE_5_DESCRIPTION}}

   [ЗАПОЛНИТЬ]

---

## Часть 2. Логотип

### Слоган (официальный)

**«{{TAGLINE}}»**

[ЗАПОЛНИТЬ: Один выбранный слоган с обоснованием выбора]

*Почему именно этот:*
{{TAGLINE_RATIONALE}}

[ЗАПОЛНИТЬ: 2–3 предложения почему выбран именно этот вариант]

---

### Составные части логотипа

- **{{LOGO_PART_1_NAME}}** — {{LOGO_PART_1_DESCRIPTION}}

  [ЗАПОЛНИТЬ: Описание первой части названия: цвет, шрифт, смысл]

- **{{LOGO_PART_2_NAME}}** — {{LOGO_PART_2_DESCRIPTION}}

  [ЗАПОЛНИТЬ: Акцентная часть названия]

- **{{LOGO_PART_3_NAME}}** — {{LOGO_PART_3_DESCRIPTION}}

  [ЗАПОЛНИТЬ: Если есть третий элемент: подзаголовок, суффикс типа LABS, CO и т.д.]

- **Иконка** — {{LOGO_ICON_DESCRIPTION}}

  [ЗАПОЛНИТЬ: Описание иконки: форма, смысл, направление, что символизирует]

---

### Описание логотипа

{{LOGO_DESCRIPTION}}

[ЗАПОЛНИТЬ: Словесное описание логотипа — как будто объясняете слепому. Форма иконки, шрифт, цвета, пропорции]

---

### Файлы логотипа

| Файл | Применение |
|---|---|
| `logo-primary.svg` | На тёмном фоне ({{PRIMARY_BACKGROUND}}) — основной |
| `logo-dark.svg` | На тёмных фонах (не основной) |
| `logo-light.svg` | На светлых фонах ({{SECONDARY_BACKGROUND}}) |
| `logo-icon.svg` | Квадратный формат без текста |
| `logo-icon-circle.svg` | Универсальный аватар |
| `icon-circle-dark.svg` | Круглый аватар: тёмный фон + {{ACCENT_COLOR_NAME}} ободок |
| `icon-circle-light.svg` | Круглый аватар: светлый фон + {{ACCENT_COLOR_NAME}} ободок |
| `icon-social-telegram.svg` | Аватар Telegram |
| `icon-social-instagram.svg` | Аватар Instagram |
| `icon-social-whatsapp.svg` | Аватар WhatsApp |
| `favicon-16.svg` | Фавикон 16×16 |
| `favicon-32.svg` | Фавикон 32×32 |

---

### Шрифт логотипа

{{HEADING_FONT}} — одинаково везде.

[ЗАПОЛНИТЬ: Один шрифт для всего логотипа. Указать начертание: Bold/SemiBold/Regular, источник загрузки]

---

### Правила использования

**Можно:**
- Размещать на одобренных цветах фона
- Масштабировать пропорционально
- Использовать монохромный вариант в ограниченных условиях

**Нельзя:**
- Менять пропорции (растягивать)
- Добавлять тени или обводки
- Менять цвета элементов логотипа
- Размещать на запрещённых фонах (см. colors/do-not-use.md)
- Использовать на фоне, близком по цвету к цветам логотипа

---

## Часть 3. Цветовая система

### Основная палитра

| Название | HEX | RGB | Применение |
|---|---|---|---|
| {{COLOR_1_NAME}} | {{PRIMARY_COLOR}} | {{PRIMARY_COLOR_RGB}} | {{COLOR_1_USE}} |
| {{COLOR_2_NAME}} | {{SECONDARY_COLOR}} | {{SECONDARY_COLOR_RGB}} | {{COLOR_2_USE}} |
| {{COLOR_3_NAME}} | {{ACCENT_COLOR}} | {{ACCENT_COLOR_RGB}} | {{COLOR_3_USE}} |
| {{COLOR_4_NAME}} | {{COLOR_4_HEX}} | {{COLOR_4_RGB}} | {{COLOR_4_USE}} |
| {{COLOR_5_NAME}} | {{COLOR_5_HEX}} | {{COLOR_5_RGB}} | {{COLOR_5_USE}} |

[ЗАПОЛНИТЬ: Минимум 4–5 цветов. Указать HEX, RGB, назначение каждого]

---

### Правило 60/30/10

- **60%** — основной фон ({{PRIMARY_COLOR}} или {{SECONDARY_COLOR}})
- **30%** — нейтральные тона
- **10%** — {{ACCENT_COLOR_NAME}}-акценты

[ЗАПОЛНИТЬ: Адаптировать под конкретную палитру]

---

### WCAG-контраст

| Комбинация | Коэффициент | Уровень |
|---|---|---|
| {{LIGHT_TEXT}} на {{PRIMARY_COLOR}} | {{CONTRAST_1}} | {{WCAG_LEVEL_1}} |
| {{DARK_TEXT}} на {{SECONDARY_COLOR}} | {{CONTRAST_2}} | {{WCAG_LEVEL_2}} |
| {{ACCENT_COLOR}} на {{PRIMARY_COLOR}} | {{CONTRAST_3}} | {{WCAG_LEVEL_3}} |

[ЗАПОЛНИТЬ: Проверить на webaim.org/resources/contrastchecker/. Цель — минимум AA (4.5:1) для основного текста]

---

### CSS-переменные

```css
:root {
  --color-primary: {{PRIMARY_COLOR}};
  --color-secondary: {{SECONDARY_COLOR}};
  --color-accent: {{ACCENT_COLOR}};
  --color-text-dark: {{DARK_TEXT_COLOR}};
  --color-text-light: {{LIGHT_TEXT_COLOR}};
  --color-neutral: {{NEUTRAL_COLOR}};
  --color-border: {{BORDER_COLOR}};
}
```

[ЗАПОЛНИТЬ: CSS-переменные для использования в HTML/CSS шаблонах]

---

### {{ACCENT_COLOR_NAME}} никогда не используется:

- Как цвет основного текста длинных абзацев
- Как фон целой секции
- {{ACCENT_COLOR_RESTRICTION_3}}

[ЗАПОЛНИТЬ: Специфические ограничения для акцентного цвета]

---

## Часть 4. Типографика

### Шрифты

#### Заголовки — {{HEADING_FONT}}
- Начертание: {{HEADING_WEIGHT}}
- Источник: {{HEADING_FONT_SOURCE}}
- Применение: H1, H2, заголовки секций, воркмарк

#### Основной текст — {{BODY_FONT}}
- Начертание: {{BODY_WEIGHT}}
- Источник: {{BODY_FONT_SOURCE}}
- Применение: абзацы, описания, интерфейс

#### Технический / акцентный — {{MONO_FONT}}
- Начертание: {{MONO_WEIGHT}}
- Источник: {{MONO_FONT_SOURCE}}
- Применение: {{MONO_USE_CASE}}

[ЗАПОЛНИТЬ: Если моно-шрифт не нужен — удалить раздел]

---

### Размерная шкала

| Тег | Размер | Межстрочный | Трекинг | Применение |
|---|---|---|---|---|
| H1 | {{H1_SIZE}} | {{H1_LINE_HEIGHT}} | {{H1_TRACKING}} | Главный заголовок |
| H2 | {{H2_SIZE}} | {{H2_LINE_HEIGHT}} | {{H2_TRACKING}} | Заголовок секции |
| H3 | {{H3_SIZE}} | {{H3_LINE_HEIGHT}} | {{H3_TRACKING}} | Подзаголовок |
| Body | {{BODY_SIZE}} | {{BODY_LINE_HEIGHT}} | {{BODY_TRACKING}} | Основной текст |
| Caption | {{CAPTION_SIZE}} | {{CAPTION_LINE_HEIGHT}} | {{CAPTION_TRACKING}} | Подписи |
| Label | {{LABEL_SIZE}} | {{LABEL_LINE_HEIGHT}} | {{LABEL_TRACKING}} | Кнопки, теги |

[ЗАПОЛНИТЬ: Стандартная шкала — 48/32/24/18/16/14/12px с соответствующими межстрочными]

---

## Часть 5. Целевая аудитория

### {{SEGMENT_1_NAME}}

**Кто это:**
{{AUDIENCE_DESCRIPTION}}

[ЗАПОЛНИТЬ: Краткое описание сегмента — 2–3 предложения]

**Главная боль:**
{{SEGMENT_1_PAIN}}

**Что получает от бренда:**
{{SEGMENT_1_VALUE}}

---

### {{SEGMENT_2_NAME}}

**Кто это:**
{{SEGMENT_2_DESCRIPTION}}

**Главная боль:**
{{SEGMENT_2_PAIN}}

**Что получает от бренда:**
{{SEGMENT_2_VALUE}}

---

## Часть 6. Голос и тон

### Характер бренда

{{BRAND_CHARACTER}}

[ЗАПОЛНИТЬ: Одна метафора — кем является бренд как человек]

**Одно слово бренда:** {{BRAND_WORD}}

---

### Как мы звучим

✅ {{VOICE_ATTR_1}}
✅ {{VOICE_ATTR_2}}
✅ {{VOICE_ATTR_3}}
✅ {{VOICE_ATTR_4}}
✅ {{VOICE_ATTR_5}}

❌ {{VOICE_ANTI_1}}
❌ {{VOICE_ANTI_2}}
❌ {{VOICE_ANTI_3}}
❌ {{VOICE_ANTI_4}}
❌ {{VOICE_ANTI_5}}

[ЗАПОЛНИТЬ: По 5 характеристик «как» и «не как». Конкретно, не «профессионально» и «качественно»]

---

### Обращение

{{VOICE_ADDRESSING}}

[ЗАПОЛНИТЬ: «Вы» / «ты» и обоснование. Что категорически не используем]

---

### Тон по каналам

| Канал | Тон | Пример |
|---|---|---|
| Блог / статьи | {{BLOG_TONE}} | «{{BLOG_EXAMPLE}}» |
| Instagram / посты | {{SOCIAL_TONE}} | «{{SOCIAL_EXAMPLE}}» |
| Telegram-канал | {{TELEGRAM_TONE}} | «{{TELEGRAM_EXAMPLE}}» |
| Email | {{EMAIL_TONE}} | «{{EMAIL_EXAMPLE}}» |
| Реклама | {{ADS_TONE}} | «{{ADS_EXAMPLE}}» |
| Поддержка | {{SUPPORT_TONE}} | «{{SUPPORT_EXAMPLE}}» |

[ЗАПОЛНИТЬ: Тон должен реально различаться по каналам]

---

### Запрещённые слова и фразы

{{FORBIDDEN_WORDS_LIST}}

[ЗАПОЛНИТЬ: Конкретный список слов, специфичных для ниши клиента. 10–15 пунктов]

---

## Часть 7. Применение

### Цифровые носители

| Носитель | Логотип | Основной фон | Акцент |
|---|---|---|---|
| Сайт (hero) | `logo-primary.svg` | {{PRIMARY_COLOR}} | {{ACCENT_COLOR}} |
| Сайт (светлая секция) | `logo-light.svg` | {{SECONDARY_COLOR}} | {{ACCENT_COLOR}} |
| Email-шаблон | PNG 300px | {{SECONDARY_COLOR}} | {{ACCENT_COLOR}} |
| Instagram пост | `icon-social-instagram.svg` | {{PRIMARY_COLOR}} | {{ACCENT_COLOR}} |
| Telegram канал | `icon-social-telegram.svg` | {{PRIMARY_COLOR}} | {{ACCENT_COLOR}} |

---

### Физические носители

[ЗАПОЛНИТЬ при необходимости: визитки, брошюры, вывески, упаковка]

---

## Часть 8. Паттерны и графические элементы

### Основной паттерн

{{PATTERN_DESCRIPTION}}

[ЗАПОЛНИТЬ: Описание геометрического паттерна бренда — форма, шаг, цвет, применение]

**Применение:** {{PATTERN_USE}}

**Запрещено:** {{PATTERN_FORBIDDEN}}

---

## Часть 9. Иконки для социальных сетей

| Сеть | Файл | Ободок |
|---|---|---|
| Telegram | `icon-social-telegram.svg` | {{TELEGRAM_BORDER_COLOR}} |
| Instagram | `icon-social-instagram.svg` | Instagram gradient |
| WhatsApp | `icon-social-whatsapp.svg` | #25D366 |
| LinkedIn | `icon-social-linkedin.svg` | #0A66C2 |

[ЗАПОЛНИТЬ: Цвет ободка Telegram зависит от платформы. Остальные — стандартные цвета платформ]

---

## Контакты и утверждение

Все новые материалы, использующие элементы бренда, должны быть проверены на соответствие этому брендбуку.

**Ответственный за бренд:** {{BRAND_OWNER}}

**Контакт для вопросов:** {{BRAND_CONTACT}}

---

*{{COMPANY_NAME}} · Брендбук · Версия {{VERSION}} · {{DATE}}*

*Создан с использованием методологии «Бренд за 7 дней»*
