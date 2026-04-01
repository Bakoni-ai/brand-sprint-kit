# Шаблоны задач Paperclip — «Бренд за 7 дней»

*JSON-шаблоны для создания задач в Paperclip. Подставьте реальные данные клиента вместо плейсхолдеров.*

---

## Как использовать

1. Скопируйте нужный JSON-блок
2. Замените все плейсхолдеры `{{НАЗВАНИЕ}}` реальными данными
3. Создайте задачу через Paperclip API или интерфейс
4. Агент «Бренд-дизайнер» выполнит задачу и вернёт файлы

---

## Задача 1 — Исследование аудитории и конкурентов

```json
{
  "task_name": "Исследование аудитории и конкурентов — {{COMPANY_NAME}}",
  "agent": "Бренд-дизайнер",
  "priority": "high",
  "description": "Проведи полное исследование для брендинга компании {{COMPANY_NAME}}. Выполни два анализа последовательно.",
  "instructions": [
    {
      "step": 1,
      "action": "Анализ целевой аудитории",
      "prompt_file": "prompts/01-research-audience.md",
      "inputs": {
        "brief": "{{BRIEF_TEXT}}",
        "chats": "{{CHATS_TEXT_OR_none}}"
      },
      "output_file": "{{PROJECT_FOLDER}}/foundation/audience-analysis.md"
    },
    {
      "step": 2,
      "action": "Конкурентный анализ",
      "prompt_file": "prompts/02-competitor-analysis.md",
      "inputs": {
        "client_brief": "{{BRIEF_TEXT}}",
        "competitors_list": "{{COMPETITORS_LIST}}",
        "apify_data": "{{APIFY_DATA_OR_none}}"
      },
      "output_file": "{{PROJECT_FOLDER}}/foundation/competitor-analysis.md"
    }
  ],
  "deliverables": [
    "foundation/audience-analysis.md — 2 сегмента с болями, языком и цитатами",
    "foundation/competitor-analysis.md — таблица позиционирования, свободные ниши, рекомендации"
  ],
  "estimated_time": "60-90 минут",
  "tags": ["research", "audience", "competitors", "day-1"]
}
```

---

## Задача 2 — Бренд-фундамент (миссия / видение / ценности)

```json
{
  "task_name": "Бренд-фундамент — {{COMPANY_NAME}}",
  "agent": "Бренд-дизайнер",
  "priority": "high",
  "description": "Проведи воркшоп миссии и создай полный бренд-фундамент для {{COMPANY_NAME}}.",
  "prerequisites": [
    "foundation/audience-analysis.md",
    "foundation/competitor-analysis.md"
  ],
  "instructions": [
    {
      "step": 1,
      "action": "Воркшоп миссии",
      "mode": "interactive_dialog",
      "prompt_file": "prompts/03-mission-workshop.md",
      "inputs": {
        "brief": "{{BRIEF_TEXT}}",
        "audience_analysis": "{{PATH_TO_AUDIENCE_FILE}}",
        "competitor_analysis": "{{PATH_TO_COMPETITOR_FILE}}"
      },
      "note": "Задавай вопросы ПОСЛЕДОВАТЕЛЬНО, один за раз. Ждать ответа человека на каждый вопрос.",
      "output_file": "{{PROJECT_FOLDER}}/foundation/mission-workshop-results.md"
    },
    {
      "step": 2,
      "action": "Генерация бренд-фундамента",
      "prompt_file": "prompts/04-brand-foundation.md",
      "inputs": {
        "brief": "{{BRIEF_TEXT}}",
        "audience_analysis": "{{PATH_TO_AUDIENCE_FILE}}",
        "competitor_analysis": "{{PATH_TO_COMPETITOR_FILE}}",
        "mission_workshop": "{{PATH_TO_MISSION_FILE}}",
        "selected_mission": "{{SELECTED_MISSION}}",
        "selected_tagline": "{{SELECTED_TAGLINE}}"
      },
      "output_file": "{{PROJECT_FOLDER}}/foundation/brand-foundation.md"
    }
  ],
  "deliverables": [
    "foundation/mission-workshop-results.md — 3 варианта миссии + 3 варианта слогана",
    "foundation/brand-foundation.md — полный бренд-фундамент со всеми элементами"
  ],
  "estimated_time": "90-120 минут",
  "tags": ["foundation", "mission", "values", "day-3"]
}
```

---

## Задача 3 — Визуальная айдентика (логотип + палитра + типографика)

```json
{
  "task_name": "Визуальная айдентика — {{COMPANY_NAME}}",
  "agent": "Бренд-дизайнер",
  "priority": "high",
  "description": "Создай HTML-логотип, цветовую палитру и типографику для {{COMPANY_NAME}}. Итерируй до утверждения клиентом.",
  "prerequisites": [
    "foundation/brand-foundation.md"
  ],
  "instructions": [
    {
      "step": 1,
      "action": "Первая итерация логотипа",
      "prompt_file": "prompts/05-logo-iteration.md",
      "inputs": {
        "company_name": "{{COMPANY_NAME}}",
        "tagline": "{{TAGLINE}}",
        "industry": "{{INDUSTRY}}",
        "brand_emotions": "{{BRAND_EMOTIONS}}",
        "primary_background": "{{PRIMARY_BG_HEX}}",
        "accent_color": "{{ACCENT_COLOR_HEX}}",
        "font_preference": "{{FONT_OR_auto}}",
        "style": "{{LOGO_STYLE}}",
        "icon_meaning": "{{ICON_MEANING}}",
        "dont": "{{LOGO_DONT}}"
      },
      "output_file": "{{PROJECT_FOLDER}}/logos/logo-iteration-1.html",
      "note": "После создания — отправить клиенту на фидбек. Минимум 3 итерации."
    },
    {
      "step": 2,
      "action": "Итерации логотипа",
      "mode": "iterative",
      "max_iterations": 5,
      "feedback_required": true,
      "output_pattern": "{{PROJECT_FOLDER}}/logos/logo-iteration-{{N}}.html",
      "final_output": "{{PROJECT_FOLDER}}/logos/logo-final.html"
    },
    {
      "step": 3,
      "action": "Цветовая палитра",
      "description": "Создай цветовую палитру на основе логотипа и бренд-фундамента. Проверь WCAG-контраст.",
      "output_file": "{{PROJECT_FOLDER}}/colors/palette.md",
      "requirements": [
        "Минимум 5 цветов: основной тёмный, основной светлый, акцент, нейтральный, текстовый",
        "HEX + RGB + CSS-переменные для каждого",
        "WCAG-проверка основных комбинаций",
        "Фон тёмный — тёмно-синий (не чёрный)",
        "Правило 60/30/10 задокументировано"
      ]
    },
    {
      "step": 4,
      "action": "Типографика",
      "description": "Выбери шрифты и создай размерную шкалу.",
      "output_file": "{{PROJECT_FOLDER}}/typography/typography.md",
      "requirements": [
        "Шрифт заголовков согласован с логотипом",
        "Шрифт текста — читаемый, из Google Fonts или Fontshare",
        "Размерная шкала H1-H2-H3-Body-Caption-Label",
        "Межстрочные интервалы и трекинг указаны",
        "CSS-переменные для шрифтов"
      ]
    },
    {
      "step": 5,
      "action": "Аватары для соцсетей",
      "prompt_section": "prompts/05-logo-iteration.md#social-icons",
      "output_file": "{{PROJECT_FOLDER}}/logos/social-icons.html",
      "variants": ["neutral", "instagram", "telegram", "whatsapp", "light"]
    }
  ],
  "deliverables": [
    "logos/logo-final.html — утверждённый логотип",
    "logos/social-icons.html — 5 вариантов аватаров",
    "colors/palette.md — полная цветовая система",
    "typography/typography.md — шрифтовая система"
  ],
  "estimated_time": "2-3 дня (с итерациями)",
  "tags": ["logo", "colors", "typography", "visual-identity", "day-4-5"]
}
```

---

## Задача 4 — Брендбук и голос и тон

```json
{
  "task_name": "Брендбук и голосовой гайд — {{COMPANY_NAME}}",
  "agent": "Бренд-дизайнер",
  "priority": "medium",
  "description": "Создай руководство по голосу бренда и скомпилируй полный брендбук.",
  "prerequisites": [
    "foundation/brand-foundation.md",
    "foundation/audience-analysis.md",
    "logos/logo-final.html",
    "colors/palette.md",
    "typography/typography.md"
  ],
  "instructions": [
    {
      "step": 1,
      "action": "Голосовой гайд",
      "prompt_file": "prompts/06-voice-guide.md",
      "inputs": {
        "brief": "{{BRIEF_TEXT}}",
        "brand_foundation": "{{PATH_TO_FOUNDATION_FILE}}",
        "chats_and_reviews": "{{CHATS_AND_REVIEWS_TEXT}}"
      },
      "output_file": "{{PROJECT_FOLDER}}/guidelines/voice-guide.md",
      "requirements": [
        "5 характеристик голоса с примерами",
        "Таблица «Вместо → Так» — минимум 8 строк",
        "Тон по каналам (7 каналов)",
        "Запрещённые слова — минимум 10",
        "Цитаты из реальных переписок"
      ]
    },
    {
      "step": 2,
      "action": "Брендбук",
      "template_file": "templates/brandbook-template.md",
      "inputs": {
        "all_previous_files": "{{PROJECT_FOLDER}}/foundation/*",
        "logo_description": "{{LOGO_DESCRIPTION}}",
        "palette": "{{PATH_TO_PALETTE}}",
        "typography": "{{PATH_TO_TYPOGRAPHY}}",
        "voice_guide": "{{PATH_TO_VOICE_GUIDE}}"
      },
      "output_file": "{{PROJECT_FOLDER}}/guidelines/brandbook.md",
      "note": "Заполни все плейсхолдеры {{}} реальными данными. Нет Lorem Ipsum в финале."
    }
  ],
  "deliverables": [
    "guidelines/voice-guide.md — полное руководство по голосу",
    "guidelines/brandbook.md — единый брендбук без плейсхолдеров"
  ],
  "estimated_time": "4-6 часов",
  "tags": ["brandbook", "voice", "guidelines", "day-6"]
}
```

---

## Задача 5 — Мокапы (лендинг + email + презентация + соцсети)

```json
{
  "task_name": "Мокапы — {{COMPANY_NAME}}",
  "agent": "Бренд-дизайнер",
  "priority": "medium",
  "description": "Создай полный набор HTML-мокапов для {{COMPANY_NAME}}. Все мокапы должны использовать утверждённые цвета, шрифты и логотип.",
  "prerequisites": [
    "logos/logo-final.html",
    "colors/palette.md",
    "typography/typography.md",
    "guidelines/voice-guide.md",
    "guidelines/brandbook.md"
  ],
  "brand_variables": {
    "primary_bg": "{{PRIMARY_BG_HEX}}",
    "secondary_bg": "{{SECONDARY_BG_HEX}}",
    "accent": "{{ACCENT_HEX}}",
    "text_dark": "{{DARK_TEXT_HEX}}",
    "text_light": "{{LIGHT_TEXT_HEX}}",
    "heading_font": "{{HEADING_FONT}}",
    "body_font": "{{BODY_FONT}}",
    "company_name": "{{COMPANY_NAME}}",
    "tagline": "{{TAGLINE}}",
    "mission_short": "{{MISSION_SHORT}}"
  },
  "instructions": [
    {
      "step": 1,
      "action": "Лендинг-мокап",
      "output_file": "{{PROJECT_FOLDER}}/templates/website/landing.html",
      "sections": [
        "Hero: логотип + слоган + CTA-кнопка",
        "Проблема: 3 боли целевой аудитории",
        "Решение: 3 ключевых преимущества",
        "Как это работает: 3 шага",
        "Отзывы / социальное доказательство",
        "CTA-секция: призыв к действию",
        "Футер: логотип + контакты"
      ],
      "requirements": [
        "Responsive: работает на 375px, 768px, 1280px",
        "Тёмная тема (основная) + светлые акценты",
        "Все шрифты из CDN",
        "Нет Lorem Ipsum — реальный контент из брифа и фундамента"
      ]
    },
    {
      "step": 2,
      "action": "Email-шаблоны",
      "outputs": [
        {
          "file": "{{PROJECT_FOLDER}}/templates/email/email-welcome.html",
          "type": "Приветственное письмо",
          "note": "Table-based layout для совместимости email-клиентов"
        },
        {
          "file": "{{PROJECT_FOLDER}}/templates/email/email-newsletter.html",
          "type": "Еженедельный дайджест",
          "note": "3 блока контента + CTA"
        }
      ]
    },
    {
      "step": 3,
      "action": "Шаблон презентации",
      "output_file": "{{PROJECT_FOLDER}}/templates/presentations/presentation.html",
      "slides": [
        "01 Обложка: логотип + название + слоган",
        "02 Повестка / содержание",
        "03 Проблема (боль аудитории)",
        "04 Рынок (размер, тренды)",
        "05 Решение (продукт/услуга)",
        "06 Как это работает (схема)",
        "07 Ценностное предложение",
        "08 Целевая аудитория",
        "09 Конкурентный анализ (таблица)",
        "10 Ценообразование / тарифы",
        "11 Команда",
        "12 Кейсы / результаты",
        "13 Следующие шаги / CTA",
        "Финальный слайд: контакты"
      ],
      "requirements": [
        "Все слайды на одной HTML-странице",
        "Единый стиль: цвета + шрифты бренда",
        "Разметка секций: id='slide-01' и т.д.",
        "Responsive на 1280×720 как минимум"
      ]
    },
    {
      "step": 4,
      "action": "Шаблоны соцсетей",
      "outputs": [
        {
          "file": "{{PROJECT_FOLDER}}/templates/social/post-square.html",
          "size": "1080×1080px",
          "type": "Пост Instagram / ВКонтакте"
        },
        {
          "file": "{{PROJECT_FOLDER}}/templates/social/post-story.html",
          "size": "1080×1920px",
          "type": "Сторис Instagram / Telegram"
        },
        {
          "file": "{{PROJECT_FOLDER}}/templates/social/telegram-cover.html",
          "size": "1280×512px",
          "type": "Обложка Telegram-канала"
        }
      ]
    }
  ],
  "deliverables": [
    "templates/website/landing.html — полный лендинг-мокап",
    "templates/email/email-welcome.html — приветственное письмо",
    "templates/email/email-newsletter.html — дайджест",
    "templates/presentations/presentation.html — 14 слайдов",
    "templates/social/post-square.html — квадратный пост",
    "templates/social/post-story.html — сторис",
    "templates/social/telegram-cover.html — обложка Telegram"
  ],
  "estimated_time": "6-8 часов",
  "tags": ["mockups", "landing", "email", "presentation", "social", "day-7"]
}
```

---

## Мастер-задача — Полный бренд за 7 дней

```json
{
  "task_name": "Бренд за 7 дней — {{COMPANY_NAME}}",
  "agent": "Бренд-дизайнер",
  "priority": "high",
  "description": "Создать полный фирменный стиль для {{COMPANY_NAME}} за 7 рабочих дней по методологии Brand Sprint Kit.",
  "subtasks": [
    "task-1-research",
    "task-2-foundation",
    "task-3-visual-identity",
    "task-4-brandbook-voice",
    "task-5-mockups"
  ],
  "client_info": {
    "company_name": "{{COMPANY_NAME}}",
    "industry": "{{INDUSTRY}}",
    "brief_file": "{{BRIEF_FILE_PATH}}",
    "project_folder": "{{PROJECT_FOLDER_PATH}}",
    "tariff": "{{TARIFF_START_FULL_ECOSYSTEM}}"
  },
  "timeline": {
    "day_1_2": "Исследование аудитории и конкурентов",
    "day_3": "Воркшоп миссии и бренд-фундамент",
    "day_4_5": "Логотип (итерации), палитра, типографика",
    "day_6": "Голос и тон, брендбук",
    "day_7": "Мокапы и финальная проверка"
  },
  "quality_gates": [
    "После Дня 2: клиент утверждает анализ аудитории",
    "После Дня 3: клиент утверждает миссию и слоган",
    "После Дня 5: клиент утверждает логотип и палитру",
    "После Дня 7: финальная проверка по quality-checklist.md"
  ]
}
```
