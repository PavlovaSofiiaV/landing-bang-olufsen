# Bang & Olufsen — Landing Page

Адаптивний лендінг бренду аудіо- та відеотехніки **Bang & Olufsen** за макетом Figma (**Варіант № __**).  
**Стек:** Vite, Pug (`@vituum/vite-plugin-pug`), SCSS, PostCSS (`autoprefixer`, `cssnano`), `sharp`, Stylelint, Prettier, Husky.  
**Методологія:** BEM + SMACSS.

- **Макет:** [Figma](https://www.figma.com/design/xIVUXiPZ3hdpEFiIC0qbTL/BOSE-New-Version?node-id=6817-211&p=f&t=7pbnynUynCCQopph-0)
- **Демо (GitHub Pages):** [https://pavlovasofiiav.github.io/landing-bang-olufsen/](https://pavlovasofiiav.github.io/landing-bang-olufsen/)

---

## Команди

| Команда | Що робить |
| :--- | :--- |
| `npm install` | встановлює залежності проєкту |
| `npm run dev` | запускає dev-сервер Vite |
| `npm run build` | виконує продакшн-збірку у папку `dist/` |
| `npm run preview` | запускає локальний перегляд зібраної версії |
| `npm run lint` | перевіряє SCSS (Stylelint) та форматування (Prettier) |
| `npm run format` | автоматично форматує файли проєкту через Prettier |
| `npm run images` | оптимізує та генерує AVIF і WebP зображення через `sharp` (`scripts/optimize-images.mjs`) |

**Публікація:** GitHub Actions збирає проєкт і публікує папку `dist/` на GitHub Pages після кожного пушу в основну гілку.

---

## Дизайн-токени

### Сітка

| Фрейм | Колонки | Ширина колонки | Gutter | Поля |
| :--- | :---: | :---: | :---: | :---: |
| `320px` (Mobile) | `2` | `130px` | `20px` | `20px` |
| `744px` (Tablet) | `6` | `80px` | `24px` | `72px` |
| `1260px` (Desktop) | `12` | `63px` | `24px` | `120px` (контент `1020px`) |

**Брейкпоінти:** `tablet` — `744px`, `desktop` — `1260px` (Mobile First).

### Кольори

| Токен | Значення | Де використовується |
| :--- | :--- | :--- |
| `$color-bg-primary` | `#ffffff` | основний фон сторінки |
| `$color-bg-secondary` | `#f9f9f9` | фон карток та допоміжних блоків |
| `$color-bg-warm` | `#fcfaef` | теплий світло-бежевий фон секції «Timeless, for 50 years...» (`about`) |
| `$color-text-primary` | `#1b1b1b` | основний текст, заголовки, іконки |
| `$color-text-secondary` | `#7e7e83` | підписи у контактах, другорядний текст |
| `$color-text-inverse` | `#ffffff` | текст поверх темного фону (`hero`), текст на кнопках |
| `$color-accent` | `#f98921` | акцентна помаранчева кнопка у стані default, рамка фокусу |
| `$color-btn-hover` | `#1b1b1b` | фон кнопки у стані `:hover` |
| `$color-btn-pressed` | `#010810` | фон кнопки у стані `:active` (pressed) |
| `$color-input-bg` | `#f9f9f9` | фон полів форми |
| `$color-input-border-hover` | `#dbdbdb` | рамка поля форми при наведенні (`:hover`) |

### Типографіка та інше

- **Основний шрифт:** `Manrope` (ваги `400`, `700`), підключений асинхронно з Google Fonts.
- **Кнопка (`.button`):** `Manrope`, вага `700`, розмір `16px`, `line-height: 1.68`, висота `56px`, `border-radius: 8px`.
- **Радіуси заокруглення:** `$radius-sm: 8px` (кнопки, поля форми).
- **Анімації та переходи:** `$transition-base: 0.3s ease`.
- **Висота секції Hero:** `568px` (Mobile) / `993px` (Tablet) / `720px` (Desktop).

---

## Декомпозиція на BEM-блоки (Завдання 1)

**Layout-об'єкти (`l-`):** `l-container` (обмеження максимальної ширини `1260px` та горизонтальні поля), `l-grid` (модульна CSS Grid сітка).

**BEM-компоненти (`src/components/`):**

| Блок | Елементи | Модифікатори / Призначення |
| :--- | :--- | :--- |
| `header` | `__container`, `__actions`, `__phone`, `__burger` | верхня панель навігації (логотип, телефонний зв'язок, кнопка меню) |
| `menu` | `__header`, `__body`, `__nav`, `__contacts`, `__cta` | повноекранне навігаційне меню з контактами та CTA-кнопкою |
| `nav` | `__list`, `__item`, `__link` | список якірних навігаційних посилань |
| `hero` | `__media`, `__picture`, `__content`, `__title` | перший екран з адаптивним фоновим зображенням та `h1` |
| `recommended` | `__title`, `__list`, `__item` | секція рекомендованих товарів |
| `product-card` | `__media`, `__img`, `__title`, `__desc`, `__price` | повторно використовувана картка товару |
| `categories` | `__title`, `__list`, `__action` | секція категорій продукції (Навушники, Колонки, Телевізори) |
| `category-card` | `__media`, `__img`, `__title` | картка категорії з асиметричною сіткою зображень |
| `button` | — | універсальний компонент кнопки (`56px`, стани `:hover`, `:focus-visible`, `:active`) |
| `about` | `__banner`, `__content`, `__title`, `__text` | секція про історію та філософію бренду на теплому фоні `#fcfaef` |
| `contacts` | `__title`, `__grid`, `__form`, `__info`, `__item`, `__label`, `__value` | секція зворотного зв'язку та контактних даних |
| `contact-form` | `__field`, `__input`, `__textarea`, `__submit` | форма зворотного зв'язку з HTML5-валідацією |

---

## Архітектура стилів (Завдання 2)

**Методологія:** **BEM + SMACSS**. Кожен BEM-блок винесений в окремий SCSS-файл і підключається у точці входу `src/styles/main.scss`.

### Структура `src/styles/`

```text
abstracts/   змінні ($color-*,$grid-*), CSS-токени, міксини медіазапитів (@include mq)
base/        скидання стандартних стилів браузера (_reset.scss) та базові стилі (_base.scss)
layout/      структурні класи сітки та контейнерів (_grid.scss: .l-container, .l-grid)
modules/     ізольовані BEM-компоненти (_header.scss, _hero.scss, _product-card.scss тощо)
state/       стани інтерактивних елементів (відкриття меню, фокус, hover, pressed)
main.scss    єдина точка входу, що об'єднує всі шари через @use
```

## Якість та перевірка

### Pixel perfect (Завдання 5)

Звірка верстки з макетом Figma виконана методом накладання через розширення **PerfectPixel** на трьох контрольних брейкпоінтах (`320px`, `744px`, `1260px`) з допустимим відхиленням до `5px`. Перевірено збіг модульної сітки, зовнішніх і внутрішніх відступів, розмірів шрифтів та пропорцій зображень.

- **Mobile (`320px`)** — 2 колонки, поля `20px`, gutter `20px`:  
<img width="870" height="895" alt="image" src="https://github.com/user-attachments/assets/a08e5018-043c-45d0-b722-97141c316308" />
<img width="648" height="549" alt="image" src="https://github.com/user-attachments/assets/bda895b2-f4d6-43d7-a5cf-b1af4b9de5f9" />
<img width="563" height="652" alt="image" src="https://github.com/user-attachments/assets/3dcf2b9c-6f92-4b1d-847c-3e55c2391206" />


- **Tablet (`744px`)** — 6 колонок, поля `72px`, gutter `24px`:  
<img width="1280" height="603" alt="image" src="https://github.com/user-attachments/assets/6a6301fa-37fb-4467-b0cd-2225f140c39e" />
<img width="1280" height="606" alt="image" src="https://github.com/user-attachments/assets/241977d8-b036-4fa2-8d8a-90b685b9525e" />


- **Desktop (`1260px`)** — 12 колонок, поля `120px`, gutter `24px`:  
<img width="1270" height="756" alt="image" src="https://github.com/user-attachments/assets/1f9312e2-0505-4fee-a990-b19ec426d2fc" />
<img width="1263" height="878" alt="image" src="https://github.com/user-attachments/assets/f7750863-6e45-4405-b8b3-c6c799913b97" />
<img width="1222" height="716" alt="image" src="https://github.com/user-attachments/assets/f782d564-41ec-4896-b48d-f303764b631a" />


---

### W3C HTML Validator (Завдання 6)

Перевірка згенерованої HTML-розмітки задеплоєної сторінки через [W3C Markup Validation Service](https://validator.w3.org/): **0 помилок (`Errors`) та 0 попереджень (`Warnings`)**.

- **Результат валідації HTML:**  
<img width="1280" height="402" alt="image" src="https://github.com/user-attachments/assets/eb51f597-3127-4cf4-8bbc-a395d85dd55a" />

---

### PageSpeed Insights (Завдання 6)

Аудит продуктивності, доступності, найкращих практик та SEO виконано для живої сторінки на GitHub Pages у режимах **Mobile** та **Desktop**:

| Платформа | Performance | Accessibility | Best Practices | SEO |
| :--- | :---: | :---: | :---: | :---: |
| **Mobile** | **__** | **__** | **__** | **__** |
| **Desktop** | **__** | **__** | **__** | **__** |

> **Примітка щодо Accessibility:** якщо Lighthouse фіксує зауваження до контрастності другорядного тексту (`#7e7e83`) або акцентних кнопок (`#f98921` з білим текстом `#ffffff`), ці значення збережено без змін відповідно до затвердженої палітри макета Figma.

- **PageSpeed Insights — Mobile:**  
<img width="1280" height="740" alt="image" src="https://github.com/user-attachments/assets/c9ef02e2-6b66-4905-8c59-6e77658161c5" />

- **PageSpeed Insights — Desktop:**  
<img width="1280" height="644" alt="image" src="https://github.com/user-attachments/assets/3cb85fd2-0c63-4fc9-a76d-22945f259e85" />
