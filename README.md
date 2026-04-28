<!doctype html>
<html lang="bg">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Ресторант Шевица – Автентична българска кухня в Пловдив</title>
<meta name="description" content="Ресторант Шевица в Капана, Пловдив – автентична българска кухня, домашна атмосфера и топло гостоприемство. Резервации: 087 784 2288." />
<meta name="author" content="Ресторант Шевица" />
<meta property="og:title" content="Ресторант Шевица – Пловдив, Капана" />
<meta property="og:description" content="Автентична българска кухня в сърцето на Капана." />
<meta property="og:type" content="restaurant" />
<meta property="og:locale" content="bg_BG" />
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Inter:wght@300;400;500;600&display=swap" />
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        fontFamily: {
          display: ['"Cormorant Garamond"', 'Georgia', 'serif'],
          body: ['Inter', 'system-ui', 'sans-serif'],
        },
        colors: {
          background: 'oklch(0.96 0.02 80)',
          foreground: 'oklch(0.20 0.03 40)',
          primary: { DEFAULT: 'oklch(0.42 0.17 25)', foreground: 'oklch(0.97 0.02 80)' },
          secondary: { DEFAULT: 'oklch(0.92 0.025 75)', foreground: 'oklch(0.25 0.04 40)' },
          muted: { DEFAULT: 'oklch(0.93 0.02 80)', foreground: 'oklch(0.45 0.03 50)' },
          accent: { DEFAULT: 'oklch(0.70 0.14 70)', foreground: 'oklch(0.20 0.03 40)' },
          border: 'oklch(0.85 0.02 70)',
        },
        boxShadow: {
          elegant: '0 20px 60px -20px oklch(0.20 0.03 40 / 0.25)',
        },
      },
    },
  };
</script>
<style>
  html { scroll-behavior: smooth; }
  body { font-family: Inter, system-ui, sans-serif; background: oklch(0.96 0.02 80); color: oklch(0.20 0.03 40); }
  h1,h2,h3,h4 { font-family: "Cormorant Garamond", Georgia, serif; font-weight: 500; letter-spacing: -0.01em; }
  .font-display { font-family: "Cormorant Garamond", Georgia, serif; }
</style>
</head>
<body>
<div class="min-h-screen">
  <!-- Nav -->
  <header class="absolute top-0 left-0 right-0 z-20">
    <nav class="mx-auto flex max-w-7xl items-center justify-between px-6 py-6 md:px-10">
      <a href="#top" class="flex items-center gap-2 text-primary-foreground">
        <span class="font-display text-2xl font-semibold tracking-wide">Шевица</span>
      </a>
      <ul class="hidden gap-8 text-sm font-medium text-primary-foreground/90 md:flex">
        <li><a href="#about" class="transition hover:text-accent">За нас</a></li>
        <li><a href="#menu" class="transition hover:text-accent">Меню</a></li>
        <li><a href="#reviews" class="transition hover:text-accent">Отзиви</a></li>
        <li><a href="#contact" class="transition hover:text-accent">Контакти</a></li>
      </ul>
      <a href="tel:+359877842288" class="hidden rounded-sm border border-primary-foreground/40 px-4 py-2 text-xs font-medium uppercase tracking-widest text-primary-foreground transition hover:bg-primary-foreground hover:text-primary md:inline-block">Резервация</a>
    </nav>
  </header>

  <!-- Hero -->
  <section id="top" class="relative flex min-h-screen items-center justify-center overflow-hidden">
    <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1600&q=80" alt="Интериор на ресторант Шевица" class="absolute inset-0 h-full w-full object-cover" />
    <div class="absolute inset-0 bg-gradient-to-b from-black/70 via-black/50 to-black/80"></div>
    <div class="relative z-10 mx-auto max-w-3xl px-6 text-center">
      <p class="mb-6 text-xs font-medium uppercase tracking-[0.4em] text-accent">Пловдив · Капана · от сърцето</p>
      <h1 class="font-display text-5xl font-medium leading-[1.05] text-primary-foreground md:text-7xl lg:text-8xl">
        Вкусът на<br /><span class="italic text-accent">българското</span> огнище
      </h1>
      <p class="mx-auto mt-8 max-w-xl text-base leading-relaxed text-primary-foreground/80 md:text-lg">
        Ресторант Шевица е място, където традиционните рецепти се срещат с топлото гостоприемство на Пловдив. Всяко ястие е изтъкано с любов – като шевиците по бабините ризи.
      </p>
      <div class="mt-10 flex flex-col items-center justify-center gap-3 sm:flex-row sm:gap-5">
        <a href="tel:+359877842288" class="rounded-sm bg-primary px-8 py-4 text-sm font-medium uppercase tracking-widest text-primary-foreground shadow-lg transition hover:opacity-90">Резервирай маса</a>
        <a href="#menu" class="rounded-sm border border-primary-foreground/50 px-8 py-4 text-sm font-medium uppercase tracking-widest text-primary-foreground transition hover:bg-primary-foreground hover:text-primary">Разгледай менюто</a>
      </div>
      <div class="mt-12 flex items-center justify-center gap-2 text-sm text-primary-foreground/80">
        <span class="text-accent">★★★★★</span><span>4.8 / 5 · 377 отзива в Google</span>
      </div>
    </div>
  </section>

  <!-- About -->
  <section id="about" class="mx-auto max-w-6xl px-6 py-24 md:px-10 md:py-32">
    <div class="grid items-center gap-16 md:grid-cols-2">
      <div>
        <p class="mb-4 text-xs font-medium uppercase tracking-[0.4em] text-primary">За Шевица</p>
        <h2 class="font-display text-4xl leading-tight md:text-5xl">Нишка по нишка,<br /><span class="italic">вкус след вкус.</span></h2>
        <div class="mt-6 h-px w-16 bg-primary"></div>
        <p class="mt-8 text-base leading-relaxed text-muted-foreground md:text-lg">В сърцето на Капана, на улица „Кирил Попов" 2, ще откриете уютно място, където всяко ястие разказва история. Рецептите са предадени от поколение на поколение – от кавърмата в гювеч до домашната баница, изпечена сутрин рано.</p>
        <p class="mt-4 text-base leading-relaxed text-muted-foreground md:text-lg">Името ни идва от шевицата – символ на българската душа, традиция и трудолюбие. Такава е и нашата кухня.</p>
      </div>
      <div class="relative">
        <img src="https://images.unsplash.com/photo-1606787366850-de6330128bfc?auto=format&fit=crop&w=1000&q=80" alt="Традиционна българска шевица" loading="lazy" class="aspect-[4/5] w-full rounded-sm object-cover shadow-elegant" />
        <div class="absolute -bottom-6 -left-6 hidden bg-primary px-8 py-6 text-primary-foreground md:block">
          <p class="font-display text-4xl">4.8</p>
          <p class="text-xs uppercase tracking-widest">Google рейтинг</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Menu -->
  <section id="menu" class="bg-secondary py-24 md:py-32">
    <div class="mx-auto max-w-6xl px-6 md:px-10">
      <div class="mb-16 text-center">
        <p class="mb-4 text-xs font-medium uppercase tracking-[0.4em] text-primary">Менюто</p>
        <h2 class="font-display text-4xl leading-tight md:text-5xl">Истински български <span class="italic">вкусове</span></h2>
        <div class="mx-auto mt-6 h-px w-16 bg-primary"></div>
      </div>
      <div id="menu-grid" class="grid gap-10 md:grid-cols-3"></div>
      <div class="mt-16 text-center">
        <p class="text-sm text-muted-foreground">Менюто се сменя сезонно според свежите продукти от местни производители.</p>
      </div>
    </div>
  </section>

  <!-- Signature dish -->
  <section class="mx-auto max-w-6xl px-6 py-24 md:grid md:grid-cols-2 md:gap-16 md:px-10 md:py-32">
    <img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&w=1000&q=80" alt="Манатарки в сметанов сос" loading="lazy" class="aspect-[4/5] w-full rounded-sm object-cover" />
    <div class="mt-10 flex flex-col justify-center md:mt-0">
      <p class="mb-4 text-xs font-medium uppercase tracking-[0.4em] text-primary">Любимото ястие</p>
      <h2 class="font-display text-4xl leading-tight md:text-5xl">Манатарки,<br /><span class="italic">събрани призори.</span></h2>
      <div class="mt-6 h-px w-16 bg-primary"></div>
      <p class="mt-8 text-base leading-relaxed text-muted-foreground md:text-lg">Нашите гости най-често ги препоръчват – ароматни горски манатарки, задушени бавно в гъст сметанов сос, с нотки на чесън и пресен магданоз. Поднасят се с топъл питен хляб.</p>
      <img src="https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=1400&q=80" alt="Богата българска трапеза" loading="lazy" class="mt-10 w-full rounded-sm object-cover" />
    </div>
  </section>

  <!-- Reviews -->
  <section id="reviews" class="bg-primary py-24 text-primary-foreground md:py-32">
    <div class="mx-auto max-w-6xl px-6 md:px-10">
      <div class="mb-16 text-center">
        <p class="mb-4 text-xs font-medium uppercase tracking-[0.4em] text-accent">Отзиви</p>
        <h2 class="font-display text-4xl leading-tight md:text-5xl">Какво казват нашите <span class="italic">гости</span></h2>
        <div class="mx-auto mt-6 h-px w-16 bg-accent"></div>
      </div>
      <div id="reviews-grid" class="grid gap-10 md:grid-cols-3"></div>
    </div>
  </section>

  <!-- Contact -->
  <section id="contact" class="mx-auto max-w-6xl px-6 py-24 md:px-10 md:py-32">
    <div class="grid gap-16 md:grid-cols-2">
      <div>
        <p class="mb-4 text-xs font-medium uppercase tracking-[0.4em] text-primary">Намерете ни</p>
        <h2 class="font-display text-4xl leading-tight md:text-5xl">Заповядайте <span class="italic">при нас</span></h2>
        <div class="mt-6 h-px w-16 bg-primary"></div>
        <dl class="mt-10 space-y-8">
          <div>
            <dt class="text-xs font-medium uppercase tracking-widest text-muted-foreground">Адрес</dt>
            <dd class="mt-2 font-display text-xl">ул. „Кирил Попов" 2<br />Капана, Център · Пловдив 4000</dd>
          </div>
          <div>
            <dt class="text-xs font-medium uppercase tracking-widest text-muted-foreground">Телефон</dt>
            <dd class="mt-2 font-display text-xl"><a href="tel:+359877842288" class="transition hover:text-primary">087 784 2288</a></dd>
          </div>
          <div>
            <dt class="text-xs font-medium uppercase tracking-widest text-muted-foreground">Работно време</dt>
            <dd class="mt-2 space-y-1 text-base">
              <div class="flex justify-between gap-8"><span>Понеделник – Неделя</span><span class="text-muted-foreground">до 23:00 ч.</span></div>
              <div class="flex justify-between gap-8"><span>За вкъщи</span><span class="text-muted-foreground">до 22:00 ч.</span></div>
            </dd>
          </div>
        </dl>
        <div class="mt-10 flex flex-wrap gap-3">
          <a href="tel:+359877842288" class="rounded-sm bg-primary px-6 py-3 text-sm font-medium uppercase tracking-widest text-primary-foreground transition hover:opacity-90">Обади се</a>
          <a href="https://maps.google.com/?q=Shevitsa+Restaurant+Plovdiv" target="_blank" rel="noopener noreferrer" class="rounded-sm border border-primary px-6 py-3 text-sm font-medium uppercase tracking-widest text-primary transition hover:bg-primary hover:text-primary-foreground">Упътване</a>
        </div>
      </div>
      <div class="overflow-hidden rounded-sm border border-border shadow-elegant">
        <iframe title="Карта – Ресторант Шевица" src="https://www.google.com/maps?q=Shevitsa+Restaurant+Plovdiv+ul.+Kiril+Popov+2&output=embed" class="h-[500px] w-full" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>
      </div>
    </div>
  </section>

  <footer class="border-t border-border bg-secondary py-12">
    <div class="mx-auto flex max-w-6xl flex-col items-center justify-between gap-6 px-6 text-center md:flex-row md:px-10 md:text-left">
      <div>
        <p class="font-display text-2xl">Ресторант Шевица</p>
        <p class="mt-1 text-sm text-muted-foreground">Автентична българска кухня · Пловдив</p>
      </div>
      <p class="text-xs text-muted-foreground">© <span id="yr"></span> Шевица. Всички права запазени.</p>
    </div>
  </footer>
</div>

<script>
  document.getElementById('yr').textContent = new Date().getFullYear();

  const menu = [
    { title: "Манатарки в сметанов сос", desc: "Горски манатарки, гъста сметана, магданоз, топъл хляб на плоча.", price: "18 лв" },
    { title: "Кавърма в гювеч", desc: "Бавно задушено свинско с лук, чушки и домашни подправки.", price: "22 лв" },
    { title: "Шопска салата", desc: "Домати, краставици, чушки, лук и изобилие от сирене по шопски.", price: "12 лв" },
    { title: "Домашна баница", desc: "Тънки кори, извара и масло – печена всяка сутрин.", price: "9 лв" },
    { title: "Агнешко по овчарски", desc: "Крехко агнешко с мащерка и джоджен от Родопите.", price: "28 лв" },
    { title: "Мляко с ориз", desc: "Домашен десерт с канела – както го правеше баба.", price: "7 лв" },
  ];
  document.getElementById('menu-grid').innerHTML = menu.map(i => `
    <article class="group border-b border-border pb-6 transition hover:border-primary">
      <div class="flex items-baseline justify-between gap-4">
        <h3 class="font-display text-xl md:text-2xl">${i.title}</h3>
        <span class="font-display text-lg text-primary">${i.price}</span>
      </div>
      <p class="mt-2 text-sm leading-relaxed text-muted-foreground">${i.desc}</p>
    </article>`).join('');

  const reviews = [
    { quote: "Горещо препоръчвам този ресторант. Всичко – от атмосферата до храната и обслужването – беше на най-високо ниво. Опитахме манатарките и бяха невероятни.", name: "Justin Kremer", when: "преди 6 месеца" },
    { quote: "Мястото е абсолютно прекрасно! Не мога да го препоръчам достатъчно. Храната и атмосферата са автентични, обслужването – на върха.", name: "Гери Михайлова", when: "преди месец" },
    { quote: "Попаднахме на това ново отворено място случайно – и честно казано, какво откритие! Истински български вкусове в сърцето на Капана.", name: "stargirl", when: "преди 5 месеца" },
  ];
  document.getElementById('reviews-grid').innerHTML = reviews.map(r => `
    <figure class="border-l-2 border-accent pl-6">
      <div class="mb-4 text-accent">★★★★★</div>
      <blockquote class="font-display text-lg italic leading-relaxed">„${r.quote}"</blockquote>
      <figcaption class="mt-6 text-sm">
        <div class="font-medium">${r.name}</div>
        <div class="text-primary-foreground/60">${r.when} · Google</div>
      </figcaption>
    </figure>`).join('');
</script>
</body>
</html>
