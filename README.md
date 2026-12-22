# -
Пример сайта для салона барбершопа.
<!DOCTYPE html>
<html lang="ru" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>БРИТВА & ДУБ — Мужской барбершоп в Москве</title>

  <!-- Google Fonts: Oswald & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&family=Oswald:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            bg: '#111110',
            surface: '#191816',
            border: '#2C2A27',
            ivory: '#F2EFE9',
            muted: '#9C968B',
            brass: '#C88A3B',
            brassHover: '#D89A4B',
          },
          fontFamily: {
            display: ['Oswald', 'sans-serif'],
            sans: ['Inter', 'sans-serif'],
          },
          borderRadius: {
            DEFAULT: '8px',
          }
        }
      }
    }
  </script>

  <!-- Lucide Icons CDN -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    body {
      background-color: #111110;
      color: #F2EFE9;
      font-family: 'Inter', sans-serif;
      -webkit-font-smoothing: antialiased;
    }

    .tabular-nums {
      font-variant-numeric: tabular-nums;
    }

    /* Винтажная перфорация для билета */
    .ticket-card {
      position: relative;
      background:
        radial-gradient(circle at 0 50%, #111110 10px, transparent 10.5px),
        radial-gradient(circle at 100% 50%, #111110 10px, transparent 10.5px),
        #191816;
    }

    /* Плавное появление контента */
    .fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* Тонкий скроллбар */
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #111110; }
    ::-webkit-scrollbar-thumb { background: #2C2A27; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #3E3B36; }

    /* Состояние аккордеона */
    .faq-content {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.28s ease;
    }
    .faq-item[data-open="true"] .faq-content {
      max-height: 240px;
    }
    .faq-item[data-open="true"] .faq-icon {
      transform: rotate(45deg);
    }
  </style>
</head>
<body class="bg-bg text-ivory selection:bg-brass/30 selection:text-ivory">

  <!-- ==================== 1. ШАПКА (STICKY) ==================== -->
  <header class="sticky top-0 z-40 border-b border-border bg-bg/95 backdrop-blur-sm">
    <div class="mx-auto flex max-w-6xl items-center justify-between px-5 py-4 md:px-8">
      <!-- Логотип -->
      <a href="#top" class="flex items-center gap-3 group">
        <div class="flex h-9 w-9 items-center justify-center rounded border border-brass/70 bg-surface text-brass transition-colors group-hover:bg-brass group-hover:text-bg">
          <i data-lucide="scissors" class="h-4 w-4"></i>
        </div>
        <div class="leading-none">
          <span class="block font-display text-lg font-semibold tracking-wider text-ivory">БРИТВА &amp; ДУБ</span>
          <span class="block text-[10px] uppercase tracking-[0.22em] text-muted mt-0.5">Москва • с 2019</span>
        </div>
      </a>

      <!-- Десктоп-навигация -->
      <nav class="hidden items-center gap-7 md:flex text-sm text-muted">
        <a href="#services" class="transition-colors hover:text-ivory">Услуги</a>
        <a href="#barbers" class="transition-colors hover:text-ivory">Барберы</a>
        <a href="#gallery" class="transition-colors hover:text-ivory">Работы</a>
        <a href="#reviews" class="transition-colors hover:text-ivory">Отзывы</a>
        <a href="#contacts" class="transition-colors hover:text-ivory">Контакты</a>
      </nav>

      <!-- Кнопка записи + Бургер -->
      <div class="flex items-center gap-3">
        <button
          onclick="openBookingModal()"
          class="hidden rounded bg-brass px-5 py-2.5 text-xs font-semibold uppercase tracking-wider text-bg transition-colors hover:bg-brassHover md:inline-flex items-center gap-2"
        >
          Записаться
        </button>
        <button
          id="mobileMenuBtn"
          aria-label="Открыть меню"
          class="flex h-10 w-10 items-center justify-center rounded border border-border bg-surface text-ivory md:hidden"
        >
          <i data-lucide="menu" class="h-5 w-5" id="burgerIcon"></i>
        </button>
      </div>
    </div>

    <!-- Мобильное меню -->
    <div id="mobileMenu" class="hidden border-t border-border bg-surface md:hidden">
      <nav class="flex flex-col px-5 py-4 space-y-3 text-sm">
        <a href="#services" class="mobile-link py-1.5 text-ivory/90 hover:text-brass">Услуги и цены</a>
        <a href="#barbers" class="mobile-link py-1.5 text-ivory/90 hover:text-brass">Команда барберов</a>
        <a href="#gallery" class="mobile-link py-1.5 text-ivory/90 hover:text-brass">Работы и атмосфера</a>
        <a href="#reviews" class="mobile-link py-1.5 text-ivory/90 hover:text-brass">Отзывы и FAQ</a>
        <a href="#contacts" class="mobile-link py-1.5 text-ivory/90 hover:text-brass">Контакты</a>
        <div class="pt-2 border-t border-border">
          <button
            onclick="toggleMobileMenu(); openBookingModal();"
            class="w-full rounded bg-brass py-3 text-xs font-semibold uppercase tracking-wider text-bg hover:bg-brassHover"
          >
            Записаться онлайн
          </button>
        </div>
      </nav>
    </div>
  </header>

  <main id="top">
    <!-- ==================== 2. HERO-БЛОК ==================== -->
    <section class="border-b border-border">
      <div class="mx-auto max-w-6xl px-5 py-16 md:px-8 md:py-24">
        <div class="grid items-center gap-12 lg:grid-cols-12">
          <!-- Левая колонка -->
          <div class="lg:col-span-7">
            <div class="mb-6 inline-flex items-center gap-2 rounded border border-border bg-surface px-3 py-1.5 text-xs uppercase tracking-widest text-brass">
              <span class="h-1.5 w-1.5 rounded-full bg-brass"></span>
              Малый Патриарший пер., 14
            </div>

            <h1 class="font-display text-4xl font-semibold uppercase leading-[1.06] tracking-tight text-ivory sm:text-5xl md:text-6xl">
              Классическая стрижка<br />и чистая геометрия
            </h1>

            <p class="mt-6 max-w-xl text-base leading-relaxed text-muted md:text-lg">
              Камерный мужской барбершоп в центре Москвы. Работаем ножницами и опасной бритвой, без лишнего пафоса, под винил и хороший кофе.
            </p>

            <div class="mt-8 flex flex-wrap items-center gap-3.5">
              <button
                onclick="openBookingModal()"
                class="inline-flex items-center justify-center gap-2 rounded bg-brass px-7 py-3.5 text-xs font-semibold uppercase tracking-wider text-bg transition-colors hover:bg-brassHover"
              >
                <i data-lucide="calendar" class="h-4 w-4"></i>
                Записаться онлайн
              </button>
              <a
                href="#services"
                class="inline-flex items-center justify-center gap-2 rounded border border-border bg-surface px-7 py-3.5 text-xs font-semibold uppercase tracking-wider text-ivory transition-colors hover:border-brass/60 hover:text-brass"
              >
                Смотреть прайс
              </a>
            </div>

            <!-- 3 факта в строку -->
            <div class="mt-12 grid grid-cols-1 gap-4 border-t border-border pt-7 sm:grid-cols-3 sm:gap-6">
              <div>
                <div class="font-display text-2xl font-semibold text-ivory tabular-nums">4.9 <span class="text-brass">★</span></div>
                <div class="mt-1 text-xs text-muted">Рейтинг на Яндекс Картах</div>
              </div>
              <div>
                <div class="font-display text-2xl font-semibold text-ivory tabular-nums">от 5 лет</div>
                <div class="mt-1 text-xs text-muted">Практика каждого мастера</div>
              </div>
              <div>
                <div class="font-display text-2xl font-semibold text-ivory">Бар &amp; винил</div>
                <div class="mt-1 text-xs text-muted">Эспрессо и односолодовый</div>
              </div>
            </div>
          </div>

          <!-- Правая колонка: винтажный билет -->
          <div class="lg:col-span-5">
            <div class="ticket-card rounded-lg border border-brass/50 p-1 shadow-sm">
              <div class="rounded border border-dashed border-brass/40 p-6 sm:p-8">
                <div class="flex items-center justify-between border-b border-border pb-4 text-[11px] uppercase tracking-[0.2em] text-muted">
                  <span>Пригласительный талон</span>
                  <span class="tabular-nums text-brass">№ 0419</span>
                </div>

                <div class="my-6 text-center">
                  <div class="text-xs uppercase tracking-[0.22em] text-muted">На первый визит</div>
                  <div class="mt-2 font-display text-6xl font-bold leading-none text-brass tabular-nums">−20%</div>
                  <p class="mt-3 text-sm text-ivory/90">
                    Действует на любую мужскую стрижку, оформление бороды или комплекс.
                  </p>
                </div>

                <div class="border-t border-border pt-5">
                  <div class="mb-3 flex items-center justify-between rounded border border-border bg-bg px-3.5 py-2.5 text-xs">
                    <span class="text-muted">Промокод:</span>
                    <span class="font-mono font-semibold tracking-widest text-ivory">FIRST20</span>
                  </div>
                  <button
                    onclick="applyPromoAndBook('FIRST20')"
                    class="w-full inline-flex items-center justify-center gap-2 rounded border border-brass bg-brass/10 py-3 text-xs font-semibold uppercase tracking-wider text-brass transition-colors hover:bg-brass hover:text-bg"
                  >
                    <i data-lucide="ticket" class="h-4 w-4"></i>
                    Применить при записи
                  </button>
                  <p class="mt-3 text-center text-[11px] text-muted">
                    Не суммируется с подарочными сертификатами
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 3. УСЛУГИ И ЦЕНЫ ==================== -->
    <section id="services" class="border-b border-border py-20 md:py-24">
      <div class="mx-auto max-w-6xl px-5 md:px-8">
        <div class="flex flex-col justify-between gap-6 md:flex-row md:items-end">
          <div>
            <span class="text-xs uppercase tracking-[0.22em] text-brass">Прайс-лист</span>
            <h2 class="mt-2 font-display text-3xl font-semibold uppercase tracking-tight text-ivory md:text-4xl">
              Услуги и цены
            </h2>
          </div>
          <p class="max-w-md text-sm text-muted">
            В стоимость каждой услуги входит консультация по форме, мытьё головы, укладка и напиток из бара.
          </p>
        </div>

        <!-- Вкладки -->
        <div class="mt-10 flex flex-wrap gap-2 border-b border-border pb-4" id="serviceTabs" role="tablist">
          <!-- Генерируется через JS -->
        </div>

        <!-- Список услуг -->
        <div id="serviceList" class="mt-6 grid gap-3 md:grid-cols-2">
          <!-- Генерируется через JS -->
        </div>
      </div>
    </section>

    <!-- ==================== 4. КОМАНДА БАРБЕРОВ ==================== -->
    <section id="barbers" class="border-b border-border py-20 md:py-24">
      <div class="mx-auto max-w-6xl px-5 md:px-8">
        <div class="mb-12">
          <span class="text-xs uppercase tracking-[0.22em] text-brass">Мастера</span>
          <h2 class="mt-2 font-display text-3xl font-semibold uppercase tracking-tight text-ivory md:text-4xl">
            Команда барберов
          </h2>
        </div>

        <div class="grid gap-6 md:grid-cols-3" id="barbersGrid">
          <!-- Генерируется через JS -->
        </div>
      </div>
    </section>

    <!-- ==================== 5. ГАЛЕРЕЯ РАБОТ / АТМОСФЕРА ==================== -->
    <section id="gallery" class="border-b border-border py-20 md:py-24">
      <div class="mx-auto max-w-6xl px-5 md:px-8">
        <div class="mb-12 flex flex-col justify-between gap-4 md:flex-row md:items-end">
          <div>
            <span class="text-xs uppercase tracking-[0.22em] text-brass">Атмосфера</span>
            <h2 class="mt-2 font-display text-3xl font-semibold uppercase tracking-tight text-ivory md:text-4xl">
              Работы и интерьер
            </h2>
          </div>
          <p class="max-w-sm text-sm text-muted">
            Тёмный дуб, кожаные кресла Takara Belmont и живой свет без лишнего глянца.
          </p>
        </div>

        <!-- Асимметричная сетка -->
        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4 lg:grid-rows-2">
          <!-- Карточка 1 (большая 2x2) -->
          <figure class="group relative overflow-hidden rounded border border-border bg-surface sm:col-span-2 lg:row-span-2 min-h-[280px] lg:min-h-[460px]">
            <img
              src="https://images.unsplash.com/photo-1585747860715-2ba37e788b70?auto=format&fit=crop&w=1000&q=80"
              alt="Интерьер барбершопа Бритва и Дуб"
              class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <figcaption class="absolute inset-0 flex items-end bg-gradient-to-t from-bg/90 via-bg/20 to-transparent p-5 opacity-90 transition-opacity group-hover:opacity-100">
              <div>
                <div class="font-display text-lg uppercase tracking-wide text-ivory">Основной зал</div>
                <div class="text-xs text-muted">Три кресла, спокойная музыка и дистанция</div>
              </div>
            </figcaption>
          </figure>

          <!-- Карточка 2 -->
          <figure class="group relative overflow-hidden rounded border border-border bg-surface min-h-[220px]">
            <img
              src="https://images.unsplash.com/photo-1599351431202-1e0f0137899a?auto=format&fit=crop&w=700&q=80"
              alt="Классическая мужская стрижка"
              class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <figcaption class="absolute inset-0 flex items-end bg-gradient-to-t from-bg/90 via-transparent to-transparent p-4 opacity-0 transition-opacity duration-300 group-hover:opacity-100">
              <div class="text-xs font-medium text-ivory">Классический фейд и текстура</div>
            </figcaption>
          </figure>

          <!-- Карточка 3 -->
          <figure class="group relative overflow-hidden rounded border border-border bg-surface min-h-[220px]">
            <img
              src="https://images.unsplash.com/photo-1503951914875-452162b0f3f1?auto=format&fit=crop&w=700&q=80"
              alt="Инструменты барбера"
              class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <figcaption class="absolute inset-0 flex items-end bg-gradient-to-t from-bg/90 via-transparent to-transparent p-4 opacity-0 transition-opacity duration-300 group-hover:opacity-100">
              <div class="text-xs font-medium text-ivory">Точная работа ножницами</div>
            </figcaption>
          </figure>

          <!-- Карточка 4 (широкая 2x1) -->
          <figure class="group relative overflow-hidden rounded border border-border bg-surface sm:col-span-2 min-h-[220px]">
            <img
              src="https://images.unsplash.com/photo-1621605815971-fbc98d665033?auto=format&fit=crop&w=1000&q=80"
              alt="Королевское бритьё и оформление бороды"
              class="h-full w-full object-cover transition-transform duration-500 group-hover:scale-105"
              loading="lazy"
            />
            <figcaption class="absolute inset-0 flex items-end bg-gradient-to-t from-bg/90 via-bg/20 to-transparent p-4 opacity-0 transition-opacity duration-300 group-hover:opacity-100">
              <div>
                <div class="font-display text-base uppercase tracking-wide text-ivory">Оформление бороды</div>
                <div class="text-xs text-muted">Распаривание полотенцем и опасная бритва</div>
              </div>
            </figcaption>
          </figure>
        </div>
      </div>
    </section>

    <!-- ==================== 6. ОТЗЫВЫ И FAQ ==================== -->
    <section id="reviews" class="border-b border-border py-20 md:py-24">
      <div class="mx-auto max-w-6xl px-5 md:px-8">
        <!-- Отзывы -->
        <div class="mb-12">
          <span class="text-xs uppercase tracking-[0.22em] text-brass">Репутация</span>
          <h2 class="mt-2 font-display text-3xl font-semibold uppercase tracking-tight text-ivory md:text-4xl">
            Отзывы клиентов
          </h2>
        </div>

        <div class="grid gap-6 md:grid-cols-3">
          <article class="flex flex-col justify-between rounded border border-border bg-surface p-6">
            <div>
              <div class="mb-4 flex items-center gap-1 text-brass">
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
              </div>
              <p class="text-sm leading-relaxed text-ivory/90">
                «Хожу к Алексею уже полтора года. Единственное место, где стрижка держит форму и через три недели без килограмма пасты. Отдельный плюс за тишину и нормальный фильтр-кофе.»
              </p>
            </div>
            <div class="mt-6 border-t border-border pt-4 text-xs">
              <div class="font-medium text-ivory">Дмитрий Соколов</div>
              <div class="mt-0.5 text-muted">Мужская стрижка • мастер Алексей Громов</div>
            </div>
          </article>

          <article class="flex flex-col justify-between rounded border border-border bg-surface p-6">
            <div>
              <div class="mb-4 flex items-center gap-1 text-brass">
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
              </div>
              <p class="text-sm leading-relaxed text-ivory/90">
                «Записался на королевское бритьё перед важной встречей. Никакого раздражения, идеальные линии у бороды и спокойный темп без суеты. Теперь стабильно заезжаю раз в месяц.»
              </p>
            </div>
            <div class="mt-6 border-t border-border pt-4 text-xs">
              <div class="font-medium text-ivory">Артём Мельников</div>
              <div class="mt-0.5 text-muted">Королевское бритьё • мастер Роман Белов</div>
            </div>
          </article>

          <article class="flex flex-col justify-between rounded border border-border bg-surface p-6">
            <div>
              <div class="mb-4 flex items-center gap-1 text-brass">
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
                <i data-lucide="star" class="h-4 w-4 fill-brass"></i>
              </div>
              <p class="text-sm leading-relaxed text-ivory/90">
                «Брал комплекс с тонированием бороды. Очень аккуратно подобрали оттенок, вообще не видно, что что-то красили — просто ухоженный, свежий вид. Ценник честный для центра.»
              </p>
            </div>
            <div class="mt-6 border-t border-border pt-4 text-xs">
              <div class="font-medium text-ivory">Игорь Волков</div>
              <div class="mt-0.5 text-muted">Стрижка + борода • мастер Павел Орлов</div>
            </div>
          </article>
        </div>

        <!-- FAQ Аккордеон -->
        <div class="mt-20 grid gap-10 lg:grid-cols-12">
          <div class="lg:col-span-4">
            <span class="text-xs uppercase tracking-[0.22em] text-brass">Вопросы</span>
            <h3 class="mt-2 font-display text-2xl font-semibold uppercase tracking-tight text-ivory md:text-3xl">
              Частые вопросы
            </h3>
            <p class="mt-3 text-sm text-muted">
              Если не нашли ответ — напишите нам в Telegram или позвоните, администратор ответит за пару минут.
            </p>
          </div>

          <div class="space-y-3 lg:col-span-8" id="faqAccordion">
            <div class="faq-item rounded border border-border bg-surface" data-open="false">
              <button class="faq-trigger flex w-full items-center justify-between gap-4 px-5 py-4 text-left text-sm font-medium text-ivory hover:text-brass transition-colors">
                <span>Как подготовиться к стрижке?</span>
                <i data-lucide="plus" class="faq-icon h-4 w-4 shrink-0 text-brass transition-transform duration-200"></i>
              </button>
              <div class="faq-content">
                <p class="px-5 pb-4 text-sm leading-relaxed text-muted">
                  Специально мыть голову перед визитом не нужно — мы сделаем это в салоне. Лучше приходить без сильной фиксации (лака или плотного воска), чтобы мастер сразу увидел естественный рост волос и форму.
                </p>
              </div>
            </div>

            <div class="faq-item rounded border border-border bg-surface" data-open="false">
              <button class="faq-trigger flex w-full items-center justify-between gap-4 px-5 py-4 text-left text-sm font-medium text-ivory hover:text-brass transition-colors">
                <span>Есть ли парковка рядом с барбершопом?</span>
                <i data-lucide="plus" class="faq-icon h-4 w-4 shrink-0 text-brass transition-transform duration-200"></i>
              </button>
              <div class="faq-content">
                <p class="px-5 pb-4 text-sm leading-relaxed text-muted">
                  Да, вдоль Малого Патриаршего переулка есть городская парковка. Для гостей на комплексные услуги от 4 000 ₽ мы придерживаем 2 бесплатных места во внутреннем дворе — просто предупредите администратора при записи.
                </p>
              </div>
            </div>

            <div class="faq-item rounded border border-border bg-surface" data-open="false">
              <button class="faq-trigger flex w-full items-center justify-between gap-4 px-5 py-4 text-left text-sm font-medium text-ivory hover:text-brass transition-colors">
                <span>Можно ли купить подарочный сертификат?</span>
                <i data-lucide="plus" class="faq-icon h-4 w-4 shrink-0 text-brass transition-transform duration-200"></i>
              </button>
              <div class="faq-content">
                <p class="px-5 pb-4 text-sm leading-relaxed text-muted">
                  Мы оформляем печатные сертификаты в крафтовом конверте с сургучной печатью на любую сумму от 2 500 ₽ или конкретную услугу. Также можем отправить электронный сертификат в Telegram в день обращения.
                </p>
              </div>
            </div>

            <div class="faq-item rounded border border-border bg-surface" data-open="false">
              <button class="faq-trigger flex w-full items-center justify-between gap-4 px-5 py-4 text-left text-sm font-medium text-ivory hover:text-brass transition-colors">
                <span>Стрижёте ли вы детей?</span>
                <i data-lucide="plus" class="faq-icon h-4 w-4 shrink-0 text-brass transition-transform duration-200"></i>
              </button>
              <div class="faq-content">
                <p class="px-5 pb-4 text-sm leading-relaxed text-muted">
                  Да, принимаем мальчиков от 6 до 12 лет. Для них действует отдельный тариф «Детская стрижка» (1 800 ₽), а для визитов с отцом мы собрали выгодный комплекс «Отец + Сын».
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 7. КОНТАКТЫ ==================== -->
    <section id="contacts" class="py-20 md:py-24">
      <div class="mx-auto max-w-6xl px-5 md:px-8">
        <div class="grid gap-8 lg:grid-cols-12">
          <!-- Инфо-карточка -->
          <div class="flex flex-col justify-between rounded border border-border bg-surface p-7 sm:p-9 lg:col-span-5">
            <div>
              <span class="text-xs uppercase tracking-[0.22em] text-brass">Локация</span>
              <h2 class="mt-2 font-display text-3xl font-semibold uppercase tracking-tight text-ivory">
                Ждём в гости
              </h2>

              <dl class="mt-8 space-y-5 text-sm">
                <div class="flex items-start gap-3.5">
                  <i data-lucide="map-pin" class="mt-0.5 h-4 w-4 shrink-0 text-brass"></i>
                  <div>
                    <dt class="text-xs uppercase tracking-wider text-muted">Адрес</dt>
                    <dd class="mt-1 text-ivory">Москва, Малый Патриарший пер., 14<br /><span class="text-xs text-muted">м. Маяковская (6 мин) / м. Тверская (9 мин)</span></dd>
                  </div>
                </div>

                <div class="flex items-start gap-3.5">
                  <i data-lucide="clock" class="mt-0.5 h-4 w-4 shrink-0 text-brass"></i>
                  <div>
                    <dt class="text-xs uppercase tracking-wider text-muted">Режим работы</dt>
                    <dd class="mt-1 text-ivory tabular-nums">Ежедневно, 10:00 — 22:00</dd>
                  </div>
                </div>

                <div class="flex items-start gap-3.5">
                  <i data-lucide="phone" class="mt-0.5 h-4 w-4 shrink-0 text-brass"></i>
                  <div>
                    <dt class="text-xs uppercase tracking-wider text-muted">Телефон</dt>
                    <dd class="mt-1">
                      <a href="tel:+74951482210" class="text-ivory tabular-nums hover:text-brass transition-colors">+7 (495) 148-22-10</a>
                    </dd>
                  </div>
                </div>
              </dl>
            </div>

            <div class="mt-8 grid grid-cols-2 gap-3 border-t border-border pt-6">
              <a
                href="https://t.me/"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 rounded border border-border bg-bg py-3 text-xs font-medium uppercase tracking-wider text-ivory transition-colors hover:border-brass hover:text-brass"
              >
                <i data-lucide="send" class="h-3.5 w-3.5"></i>
                Telegram
              </a>
              <a
                href="https://wa.me/74951482210"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex items-center justify-center gap-2 rounded border border-border bg-bg py-3 text-xs font-medium uppercase tracking-wider text-ivory transition-colors hover:border-brass hover:text-brass"
              >
                <i data-lucide="message-circle" class="h-3.5 w-3.5"></i>
                WhatsApp
              </a>
            </div>
          </div>

          <!-- Стилизованная векторная схема проезда -->
          <div class="relative overflow-hidden rounded border border-border bg-surface lg:col-span-7 min-h-[340px]">
            <svg viewBox="0 0 700 400" class="h-full w-full object-cover" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Схема проезда к барбершопу Бритва и Дуб">
              <rect width="700" height="400" fill="#141311" />
              <!-- Кварталы -->
              <rect x="30" y="30" width="160" height="100" rx="4" fill="#1B1A17" stroke="#2C2A27" />
              <rect x="230" y="30" width="210" height="100" rx="4" fill="#1B1A17" stroke="#2C2A27" />
              <rect x="480" y="30" width="190" height="100" rx="4" fill="#1B1A17" stroke="#2C2A27" />
              <rect x="30" y="170" width="160" height="190" rx="4" fill="#1B1A17" stroke="#2C2A27" />
              <rect x="480" y="170" width="190" height="190" rx="4" fill="#1B1A17" stroke="#2C2A27" />
              <!-- Пруд -->
              <rect x="255" y="195" width="160" height="115" rx="14" fill="#182124" stroke="#2C383B" stroke-width="1.5" />
              <text x="335" y="256" fill="#5D757A" font-family="Inter, sans-serif" font-size="11" text-anchor="middle" letter-spacing="1.5">ПАТРИАРШИЙ ПРУД</text>
              <!-- Дороги -->
              <path d="M0 150 H700" stroke="#2C2A27" stroke-width="18" />
              <path d="M210 0 V400" stroke="#2C2A27" stroke-width="16" />
              <path d="M460 0 V400" stroke="#2C2A27" stroke-width="16" />
              <path d="M0 340 H700" stroke="#2C2A27" stroke-width="12" />
              <!-- Подписи улиц -->
              <text x="335" y="154" fill="#9C968B" font-family="Inter, sans-serif" font-size="11" text-anchor="middle" letter-spacing="1">МАЛЫЙ ПАТРИАРШИЙ ПЕРЕУЛОК</text>
              <text x="206" y="88" fill="#9C968B" font-family="Inter, sans-serif" font-size="10" text-anchor="middle" transform="rotate(-90 206 88)">СПИРИДОНЬЕВСКИЙ ПЕР.</text>
              <text x="456" y="260" fill="#9C968B" font-family="Inter, sans-serif" font-size="10" text-anchor="middle" transform="rotate(-90 456 260)">МАЛАЯ БРОННАЯ УЛ.</text>
              <!-- Метро -->
              <circle cx="565" cy="68" r="10" fill="#191816" stroke="#C88A3B" stroke-width="1.5" />
              <text x="565" y="72" fill="#C88A3B" font-family="Oswald, sans-serif" font-size="11" text-anchor="middle">М</text>
              <text x="582" y="72" fill="#9C968B" font-family="Inter, sans-serif" font-size="11">Маяковская</text>
              <!-- Метка барбершопа -->
              <circle cx="385" cy="128" r="22" fill="#C88A3B" fill-opacity="0.18" />
              <circle cx="385" cy="128" r="9" fill="#C88A3B" stroke="#111110" stroke-width="2.5" />
              <rect x="305" y="74" width="160" height="36" rx="6" fill="#111110" stroke="#C88A3B" stroke-width="1.2" />
              <text x="385" y="96" fill="#F2EFE9" font-family="Oswald, sans-serif" font-size="13" text-anchor="middle" letter-spacing="1.2">БРИТВА &amp; ДУБ • Д. 14</text>
            </svg>
            <div class="absolute bottom-4 right-4 rounded border border-border bg-bg/90 px-3 py-1.5 text-[11px] text-muted backdrop-blur-sm">
              Вход со стороны переулка, 1 этаж
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Футер -->
  <footer class="border-t border-border bg-bg py-8">
    <div class="mx-auto flex max-w-6xl flex-col items-center justify-between gap-4 px-5 text-xs text-muted sm:flex-row md:px-8">
      <div>© 2026 Барбершоп «БРИТВА &amp; ДУБ». Москва.</div>
      <div class="flex items-center gap-6">
        <a href="#services" class="hover:text-ivory transition-colors">Услуги</a>
        <a href="#barbers" class="hover:text-ivory transition-colors">Барберы</a>
        <a href="#contacts" class="hover:text-ivory transition-colors">Контакты</a>
      </div>
    </div>
  </footer>

  <!-- ==================== МОДАЛЬНОЕ ОКНО ОНЛАЙН-ЗАПИСИ ==================== -->
  <div id="bookingModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-bg/85 p-4 backdrop-blur-sm" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <div class="relative w-full max-w-xl max-h-[92vh] overflow-y-auto rounded-lg border border-border bg-surface p-6 sm:p-8 shadow-2xl">
      <!-- Кнопка закрытия -->
      <button
        onclick="closeBookingModal()"
        aria-label="Закрыть окно"
        class="absolute right-5 top-5 flex h-8 w-8 items-center justify-center rounded border border-border text-muted transition-colors hover:border-brass hover:text-ivory"
      >
        <i data-lucide="x" class="h-4 w-4"></i>
      </button>

      <!-- Шаг 1: Форма -->
      <div id="bookingFormContainer">
        <div class="pr-8">
          <span class="text-[11px] uppercase tracking-[0.2em] text-brass">Онлайн-запись</span>
          <h3 id="modalTitle" class="mt-1 font-display text-2xl font-semibold uppercase tracking-wide text-ivory">
            Бронь кресла
          </h3>
        </div>

        <form id="bookingForm" class="mt-6 space-y-5" novalidate>
          <!-- Услуга -->
          <div>
            <label for="serviceSelect" class="mb-1.5 block text-xs uppercase tracking-wider text-muted">Услуга</label>
            <select id="serviceSelect" class="w-full rounded border border-border bg-bg px-3.5 py-2.5 text-sm text-ivory outline-none transition-colors focus:border-brass">
              <!-- Заполняется через JS -->
            </select>
          </div>

          <!-- Барбер -->
          <div>
            <label for="barberSelect" class="mb-1.5 block text-xs uppercase tracking-wider text-muted">Мастер</label>
            <select id="barberSelect" class="w-full rounded border border-border bg-bg px-3.5 py-2.5 text-sm text-ivory outline-none transition-colors focus:border-brass">
              <!-- Заполняется через JS -->
            </select>
          </div>

          <!-- Дата (7 дней) -->
          <div>
            <div class="mb-1.5 text-xs uppercase tracking-wider text-muted">Дата</div>
            <div id="dateButtons" class="grid grid-cols-4 gap-2 sm:grid-cols-7">
              <!-- Генерируется через JS -->
            </div>
          </div>

          <!-- Время -->
          <div>
            <div class="mb-1.5 text-xs uppercase tracking-wider text-muted">Время</div>
            <div id="timeButtons" class="grid grid-cols-4 gap-2">
              <!-- Генерируется через JS -->
            </div>
          </div>

          <!-- Имя и телефон -->
          <div class="grid gap-4 sm:grid-cols-2">
            <div>
              <label for="clientName" class="mb-1.5 block text-xs uppercase tracking-wider text-muted">Имя</label>
              <input
                type="text"
                id="clientName"
                placeholder="Александр"
                class="w-full rounded border border-border bg-bg px-3.5 py-2.5 text-sm text-ivory placeholder-muted/50 outline-none transition-colors focus:border-brass"
              />
            </div>
            <div>
              <label for="clientPhone" class="mb-1.5 block text-xs uppercase tracking-wider text-muted">Телефон</label>
              <input
                type="tel"
                id="clientPhone"
                placeholder="+7 (999) 000-00-00"
                class="w-full rounded border border-border bg-bg px-3.5 py-2.5 text-sm text-ivory placeholder-muted/50 outline-none tabular-nums transition-colors focus:border-brass"
              />
            </div>
          </div>

          <!-- Промокод и итог -->
          <div class="rounded border border-border bg-bg p-4">
            <div class="flex items-center justify-between gap-3">
              <div class="flex items-center gap-2">
                <i data-lucide="tag" class="h-4 w-4 text-brass"></i>
                <input
                  type="text"
                  id="promoInput"
                  placeholder="Промокод"
                  class="w-28 bg-transparent text-xs uppercase tracking-wider text-ivory placeholder-muted/60 outline-none"
                />
              </div>
              <button
                type="button"
                onclick="checkPromo()"
                class="text-xs font-medium text-brass hover:underline"
              >
                Применить
              </button>
            </div>
            <div id="promoNote" class="mt-2 hidden text-[11px] text-brass"></div>
            <div class="mt-3 flex items-baseline justify-between border-t border-border pt-3">
              <span class="text-xs uppercase tracking-wider text-muted">К оплате в салоне:</span>
              <div class="text-right">
                <span id="originalPrice" class="mr-2 hidden text-xs text-muted line-through tabular-nums"></span>
                <span id="finalPrice" class="font-display text-2xl font-semibold text-ivory tabular-nums">2 500 ₽</span>
              </div>
            </div>
          </div>

          <!-- Ошибка валидации -->
          <div id="formError" class="hidden rounded border border-red-900/60 bg-red-950/30 px-3.5 py-2 text-xs text-red-300"></div>

          <button
            type="submit"
            class="w-full rounded bg-brass py-3.5 text-xs font-semibold uppercase tracking-wider text-bg transition-colors hover:bg-brassHover"
          >
            Подтвердить запись
          </button>
        </form>
      </div>

      <!-- Шаг 2: Экран подтверждения -->
      <div id="bookingSuccess" class="hidden py-6 text-center fade-in">
        <div class="mx-auto mb-5 flex h-14 w-14 items-center justify-center rounded-full border border-brass/50 bg-brass/10 text-brass">
          <i data-lucide="check" class="h-7 w-7"></i>
        </div>
        <h3 class="font-display text-2xl font-semibold uppercase tracking-wide text-ivory">
          Ждём вас, <span id="confirmName"></span>!
        </h3>
        <p class="mt-2 text-sm text-muted">
          Запись сохранена. Мы напомним о визите за 2 часа по SMS.
        </p>

        <div class="mt-6 rounded border border-border bg-bg p-5 text-left text-sm space-y-2.5">
          <div class="flex justify-between gap-4">
            <span class="text-muted">Услуга</span>
            <span id="confirmService" class="font-medium text-ivory text-right"></span>
          </div>
          <div class="flex justify-between gap-4">
            <span class="text-muted">Мастер</span>
            <span id="confirmBarber" class="font-medium text-ivory text-right"></span>
          </div>
          <div class="flex justify-between gap-4">
            <span class="text-muted">Дата и время</span>
            <span id="confirmDateTime" class="font-medium text-ivory tabular-nums text-right"></span>
          </div>
          <div class="flex justify-between gap-4 border-t border-border pt-2.5">
            <span class="text-muted">Итого</span>
            <span id="confirmTotal" class="font-display text-lg font-semibold text-brass tabular-nums"></span>
          </div>
        </div>

        <button
          onclick="closeBookingModal()"
          class="mt-6 w-full rounded border border-border bg-surface py-3 text-xs font-semibold uppercase tracking-wider text-ivory transition-colors hover:border-brass hover:text-brass"
        >
          Вернуться на сайт
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT ==================== -->
  <script>
    // ---------- ДАННЫЕ ----------
    const serviceCategories = [
      { id: 'haircuts', label: 'Стрижки' },
      { id: 'beard', label: 'Борода и бритьё' },
      { id: 'combos', label: 'Комплексы' },
      { id: 'care', label: 'Уход' },
    ];

    const services = [
      // Стрижки
      { id: 'h1', cat: 'haircuts', name: 'Мужская стрижка', desc: 'Классическая техника ножницами и машинкой с мытьём и укладкой', duration: '60 мин', price: 2500 },
      { id: 'h2', cat: 'haircuts', name: 'Стрижка машинкой', desc: 'Две-три насадки, чистая окантовка и охлаждающий тоник', duration: '35 мин', price: 1600 },
      { id: 'h3', cat: 'haircuts', name: 'Удлинённая стрижка', desc: 'Построение формы для средней и большой длины волос', duration: '75 мин', price: 2900 },
      { id: 'h4', cat: 'haircuts', name: 'Детская стрижка', desc: 'Аккуратная форма для мальчиков от 6 до 12 лет', duration: '45 мин', price: 1800 },

      // Борода и бритьё
      { id: 'b1', cat: 'beard', name: 'Моделирование бороды', desc: 'Геометрия под форму лица, распаривание и контуринг бритвой', duration: '45 мин', price: 1800 },
      { id: 'b2', cat: 'beard', name: 'Королевское бритьё', desc: 'Горячее полотенце, густая пена, опасная бритва и бальзам', duration: '50 мин', price: 2200 },
      { id: 'b3', cat: 'beard', name: 'Бритьё головы', desc: 'Идеальная гладкость опасной бритвой с увлажнением кожи', duration: '45 мин', price: 2000 },
      { id: 'b4', cat: 'beard', name: 'Коррекция усов', desc: 'Точная стрижка ножницами и укладка воском', duration: '20 мин', price: 800 },

      // Комплексы
      { id: 'c1', cat: 'combos', name: 'Стрижка + Борода', desc: 'Полный образ за один визит: форма головы и чёткая борода', duration: '90 мин', price: 3900 },
      { id: 'c2', cat: 'combos', name: 'Стрижка + Королевское бритьё', desc: 'Классическая стрижка и традиционное влажное бритьё', duration: '105 мин', price: 4200 },
      { id: 'c3', cat: 'combos', name: 'Отец + Сын', desc: 'Параллельная или последовательная стрижка для двоих', duration: '90 мин', price: 3800 },
      { id: 'c4', cat: 'combos', name: 'Полный перезапуск', desc: 'Стрижка, борода, чёрная маска и уход за лицом', duration: '120 мин', price: 5100 },

      // Уход
      { id: 'u1', cat: 'care', name: 'Камуфляж седины', desc: 'Естественное приглушение седины на голове или бороде', duration: '30 мин', price: 1500 },
      { id: 'u2', cat: 'care', name: 'Уход для лица с маской', desc: 'Очищение паром, скраб, чёрная маска и питательный крем', duration: '30 мин', price: 1400 },
      { id: 'u3', cat: 'care', name: 'Восковое удаление волос', desc: 'Чистая обработка одной зоны (уши, нос или межбровье)', duration: '15 мин', price: 600 },
      { id: 'u4', cat: 'care', name: 'Мытьё и укладка', desc: 'Освежение образа перед встречей с подбором стайлинга', duration: '20 мин', price: 900 },
    ];

    const barbers = [
      {
        id: 'aleksey',
        name: 'Алексей Громов',
        role: 'Топ-барбер',
        exp: 'Стаж 9 лет',
        quote: '«Хорошая стрижка не требует долгих сборов утром — она сама ложится в форму.»',
        photo: 'https://images.unsplash.com/photo-1534030347209-467a5b0ad3e6?auto=format&fit=crop&w=700&q=80',
      },
      {
        id: 'roman',
        name: 'Роман Белов',
        role: 'Мастер опасного бритья',
        exp: 'Стаж 7 лет',
        quote: '«Борода должна подчёркивать скулы, а не жить своей отдельной жизнью.»',
        photo: 'https://images.unsplash.com/photo-1506794778202-cad84cf45f1d?auto=format&fit=crop&w=700&q=80',
      },
      {
        id: 'pavel',
        name: 'Павел Орлов',
        role: 'Старший барбер',
        exp: 'Стаж 6 лет',
        quote: '«Работаю спокойно и без спешки: проверяю каждый переход под разным светом.»',
        photo: 'https://images.unsplash.com/photo-1500648767791-00dcc994a43e?auto=format&fit=crop&w=700&q=80',
      },
    ];

    const timeSlots = ['10:30', '12:00', '13:30', '15:00', '16:30', '18:00', '19:30', '21:00'];

    // ---------- СОСТОЯНИЕ ----------
    let activeCategory = 'haircuts';
    let selectedDate = '';
    let selectedTime = timeSlots[2];
    let promoApplied = false;

    const formatPrice = (num) => num.toLocaleString('ru-RU') + ' ₽';

    // ---------- РЕНДЕР УСЛУГ ----------
    function renderServiceTabs() {
      const container = document.getElementById('serviceTabs');
      container.innerHTML = serviceCategories.map(cat => {
        const isActive = cat.id === activeCategory;
        return `
          <button
            role="tab"
            aria-selected="${isActive}"
            onclick="setCategory('${cat.id}')"
            class="rounded px-4 py-2 text-xs font-semibold uppercase tracking-wider transition-colors ${
              isActive
                ? 'bg-brass text-bg'
                : 'border border-border bg-surface text-muted hover:border-brass/50 hover:text-ivory'
            }"
          >
            ${cat.label}
          </button>
        `;
      }).join('');
    }

    function renderServiceList() {
      const container = document.getElementById('serviceList');
      const filtered = services.filter(s => s.cat === activeCategory);
      container.innerHTML = filtered.map(item => `
        <div class="fade-in flex items-center justify-between gap-4 rounded border border-border bg-surface p-5 transition-colors hover:border-brass/50">
          <div class="min-w-0">
            <div class="flex flex-wrap items-baseline gap-2.5">
              <h3 class="font-medium text-ivory">${item.name}</h3>
              <span class="text-xs text-muted tabular-nums">${item.duration}</span>
            </div>
            <p class="mt-1 text-xs leading-relaxed text-muted">${item.desc}</p>
          </div>
          <div class="flex shrink-0 flex-col items-end gap-2">
            <span class="font-display text-xl font-medium text-ivory tabular-nums">${formatPrice(item.price)}</span>
            <button
              onclick="openBookingModal({ serviceId: '${item.id}' })"
              class="rounded border border-border bg-bg px-3.5 py-1.5 text-[11px] font-medium uppercase tracking-wider text-brass transition-colors hover:border-brass hover:bg-brass hover:text-bg"
            >
              Выбрать
            </button>
          </div>
        </div>
      `).join('');
    }

    function setCategory(catId) {
      activeCategory = catId;
      renderServiceTabs();
      renderServiceList();
    }

    // ---------- РЕНДЕР БАРБЕРОВ ----------
    function renderBarbers() {
      const container = document.getElementById('barbersGrid');
      container.innerHTML = barbers.map(b => `
        <article class="flex flex-col overflow-hidden rounded border border-border bg-surface transition-colors hover:border-brass/40">
          <div class="relative aspect-[4/3] overflow-hidden bg-bg">
            <img src="${b.photo}" alt="${b.name}" class="h-full w-full object-cover object-top" loading="lazy" />
            <span class="absolute bottom-3 left-3 rounded border border-border bg-bg/90 px-2.5 py-1 text-[11px] text-ivory backdrop-blur-sm tabular-nums">
              ${b.exp}
            </span>
          </div>
          <div class="flex flex-1 flex-col justify-between p-6">
            <div>
              <div class="text-xs uppercase tracking-widest text-brass">${b.role}</div>
              <h3 class="mt-1 font-display text-2xl font-medium text-ivory">${b.name}</h3>
              <p class="mt-3 text-sm italic leading-relaxed text-muted">${b.quote}</p>
            </div>
            <button
              onclick="openBookingModal({ barberId: '${b.id}' })"
              class="mt-6 w-full rounded border border-border bg-bg py-2.5 text-xs font-semibold uppercase tracking-wider text-ivory transition-colors hover:border-brass hover:text-brass"
            >
              Записаться к мастеру
            </button>
          </div>
        </article>
      `).join('');
    }

    // ---------- МОДАЛЬНОЕ ОКНО ----------
    function initBookingOptions() {
      const sSelect = document.getElementById('serviceSelect');
      sSelect.innerHTML = services.map(s =>
        `<option value="${s.id}">${s.name} (${s.duration}) — ${formatPrice(s.price)}</option>`
      ).join('');
      sSelect.addEventListener('change', updatePriceDisplay);

      const bSelect = document.getElementById('barberSelect');
      bSelect.innerHTML = `<option value="any">Любой свободный мастер</option>` +
        barbers.map(b => `<option value="${b.id}">${b.name} — ${b.role}</option>`).join('');

      // Даты на 7 дней вперёд
      const dateContainer = document.getElementById('dateButtons');
      const days = ['Вс', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб'];
      const today = new Date();
      let buttonsHtml = '';

      for (let i = 0; i < 7; i++) {
        const d = new Date(today);
        d.setDate(today.getDate() + i);
        const dayName = i === 0 ? 'Сегодня' : days[d.getDay()];
        const dayNum = String(d.getDate()).padStart(2, '0');
        const monthNum = String(d.getMonth() + 1).padStart(2, '0');
        const val = `${dayNum}.${monthNum}`;
        if (i === 0) selectedDate = val;

        buttonsHtml += `
          <button
            type="button"
            data-date="${val}"
            onclick="selectDate('${val}')"
            class="date-btn rounded border px-1.5 py-2 text-center transition-colors ${
              i === 0 ? 'border-brass bg-brass/15 text-ivory' : 'border-border bg-bg text-muted hover:border-brass/50'
            }"
          >
            <span class="block text-[10px] uppercase">${dayName}</span>
            <span class="mt-0.5 block text-xs font-semibold tabular-nums">${val}</span>
          </button>
        `;
      }
      dateContainer.innerHTML = buttonsHtml;

      // Слоты времени
      renderTimeButtons();
    }

    function renderTimeButtons() {
      const timeContainer = document.getElementById('timeButtons');
      timeContainer.innerHTML = timeSlots.map(t => `
        <button
          type="button"
          onclick="selectTime('${t}')"
          class="rounded border py-2 text-xs font-medium tabular-nums transition-colors ${
            t === selectedTime
              ? 'border-brass bg-brass text-bg font-semibold'
              : 'border-border bg-bg text-ivory/90 hover:border-brass/60'
          }"
        >
          ${t}
        </button>
      `).join('');
    }

    function selectDate(val) {
      selectedDate = val;
      document.querySelectorAll('.date-btn').forEach(btn => {
        const active = btn.dataset.date === val;
        btn.className = `date-btn rounded border px-1.5 py-2 text-center transition-colors ${
          active ? 'border-brass bg-brass/15 text-ivory' : 'border-border bg-bg text-muted hover:border-brass/50'
        }`;
      });
    }

    function selectTime(val) {
      selectedTime = val;
      renderTimeButtons();
    }

    function updatePriceDisplay() {
      const sId = document.getElementById('serviceSelect').value;
      const service = services.find(s => s.id === sId) || services[0];
      const origEl = document.getElementById('originalPrice');
      const finalEl = document.getElementById('finalPrice');

      if (promoApplied) {
        const discounted = Math.round(service.price * 0.8);
        origEl.textContent = formatPrice(service.price);
        origEl.classList.remove('hidden');
        finalEl.textContent = formatPrice(discounted);
      } else {
        origEl.classList.add('hidden');
        finalEl.textContent = formatPrice(service.price);
      }
    }

    function checkPromo() {
      const input = document.getElementById('promoInput').value.trim().toUpperCase();
      const note = document.getElementById('promoNote');
      note.classList.remove('hidden');

      if (input === 'FIRST20') {
        promoApplied = true;
        note.textContent = 'Промокод FIRST20 применён — скидка 20% учтена.';
        note.className = 'mt-2 text-[11px] text-brass';
      } else if (!input) {
        promoApplied = false;
        note.classList.add('hidden');
      } else {
        promoApplied = false;
        note.textContent = 'Промокод не найден. Попробуйте FIRST20.';
        note.className = 'mt-2 text-[11px] text-red-400';
      }
      updatePriceDisplay();
    }

    function openBookingModal(opts = {}) {
      const modal = document.getElementById('bookingModal');
      document.getElementById('bookingFormContainer').classList.remove('hidden');
      document.getElementById('bookingSuccess').classList.add('hidden');
      document.getElementById('formError').classList.add('hidden');

      if (opts.serviceId) {
        document.getElementById('serviceSelect').value = opts.serviceId;
      }
      if (opts.barberId) {
        document.getElementById('barberSelect').value = opts.barberId;
      }
      if (opts.promo) {
        document.getElementById('promoInput').value = opts.promo;
        checkPromo();
      }

      updatePriceDisplay();
      modal.classList.remove('hidden');
      modal.classList.add('flex');
      document.body.style.overflow = 'hidden';
    }

    function applyPromoAndBook(code) {
      openBookingModal({ promo: code });
    }

    function closeBookingModal() {
      const modal = document.getElementById('bookingModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
      document.body.style.overflow = '';
    }

    // Закрытие по клику на фон или Escape
    document.getElementById('bookingModal').addEventListener('click', (e) => {
      if (e.target.id === 'bookingModal') closeBookingModal();
    });
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') closeBookingModal();
    });

    // ---------- МАСКА ТЕЛЕФОНА ----------
    document.getElementById('clientPhone').addEventListener('input', (e) => {
      let digits = e.target.value.replace(/\D/g, '');
      if (digits.startsWith('8')) digits = '7' + digits.slice(1);
      if (!digits.startsWith('7') && digits.length > 0) digits = '7' + digits;
      digits = digits.slice(0, 11);

      let formatted = '';
      if (digits.length > 0) formatted = '+7';
      if (digits.length > 1) formatted += ' (' + digits.slice(1, 4);
      if (digits.length >= 4) formatted += ') ' + digits.slice(4, 7);
      if (digits.length >= 7) formatted += '-' + digits.slice(7, 9);
      if (digits.length >= 9) formatted += '-' + digits.slice(9, 11);

      e.target.value = formatted;
    });

    // ---------- ВАЛИДАЦИЯ И ОТПРАВКА ----------
    document.getElementById('bookingForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = document.getElementById('clientName').value.trim();
      const phone = document.getElementById('clientPhone').value.trim();
      const errorBox = document.getElementById('formError');

      if (name.length < 2) {
        errorBox.textContent = 'Пожалуйста, укажите ваше имя.';
        errorBox.classList.remove('hidden');
        return;
      }
      if (phone.replace(/\D/g, '').length < 11) {
        errorBox.textContent = 'Введите корректный номер телефона полностью.';
        errorBox.classList.remove('hidden');
        return;
      }

      errorBox.classList.add('hidden');
      const service = services.find(s => s.id === document.getElementById('serviceSelect').value);
      const barberVal = document.getElementById('barberSelect').value;
      const barberName = barberVal === 'any'
        ? 'Любой свободный мастер'
        : barbers.find(b => b.id === barberVal).name;
      const total = promoApplied ? Math.round(service.price * 0.8) : service.price;

      document.getElementById('confirmName').textContent = name;
      document.getElementById('confirmService').textContent = service.name;
      document.getElementById('confirmBarber').textContent = barberName;
      document.getElementById('confirmDateTime').textContent = `${selectedDate}, ${selectedTime}`;
      document.getElementById('confirmTotal').textContent = formatPrice(total);

      document.getElementById('bookingFormContainer').classList.add('hidden');
      document.getElementById('bookingSuccess').classList.remove('hidden');
    });

    // ---------- МОБИЛЬНОЕ МЕНЮ ----------
    const mobileMenu = document.getElementById('mobileMenu');
    const mobileMenuBtn = document.getElementById('mobileMenuBtn');
    function toggleMobileMenu() {
      mobileMenu.classList.toggle('hidden');
    }
    mobileMenuBtn.addEventListener('click', toggleMobileMenu);
    document.querySelectorAll('.mobile-link').forEach(link => {
      link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
    });

    // ---------- FAQ АККОРДЕОН ----------
    document.querySelectorAll('.faq-trigger').forEach(trigger => {
      trigger.addEventListener('click', () => {
        const item = trigger.closest('.faq-item');
        const isOpen = item.getAttribute('data-open') === 'true';
        document.querySelectorAll('.faq-item').forEach(el => el.setAttribute('data-open', 'false'));
        if (!isOpen) item.setAttribute('data-open', 'true');
      });
    });

    // ---------- ИНИЦИАЛИЗАЦИЯ ----------
    renderServiceTabs();
    renderServiceList();
    renderBarbers();
    initBookingOptions();
    lucide.createIcons();
  </script>
</body>
</html>
