<h1 align="center">Лаубах Милена Руслановна</h1>
<p align="center"><strong>Game Design · Quality Assurance · Web Development</strong></p>

<p align="center"><strong>Рассматриваю вакансии:</strong> Junior Game Designer · Game QA Tester · Junior QA Engineer · HTML/CSS Developer</p>

<p align="center">Telegram — <a href="https://t.me/Mtik13">@Mtik13</a></p>

## Обо мне

Занимаюсь разработкой браузерных игр: проектирую игровые механики и пользовательские интерфейсы, реализую проекты с использованием HTML, CSS и JavaScript. Прорабатываю игровые сценарии и визуальные концепции, подбираю и создаю референсы.

Уделяю особое внимание тестированию и качеству разрабатываемых проектов: проверяю функциональность, выявляю ошибки, составляю тестовые сценарии и анализирую результаты тестирования.

Продолжаю совершенствовать навыки веб-разработки, осваиваю Unity на практике, работая с игровыми сценами, и развиваю навыки 3D-моделирования в Blender.

Стремлюсь профессионально развиваться в сфере игровой разработки и участвовать в создании проектов, ориентированных на продуманные игровые механики, интуитивно понятный интерфейс и качественный пользовательский опыт.

## Профессиональные направления

### Game Design — Геймдизайн

- Разработка игровых механик. В [«Детективном судоку»](projects/detective-sudoku/README.md) подсказки связывают показания персонажей с планом помещения.
- Проектирование игровых правил, экономики и прогрессии.
- Проработка сценариев и персонажей.
- Создание прототипов и визуальных референсов.
- Подготовка игровой документации.

### Quality Assurance — Тестирование

- Ручное функциональное тестирование.
- Тест-дизайн и проверка граничных значений. [Пример из «Робо Кликера»](projects/clicker/CHECKS.md): при 84 монетах улучшение недоступно, при 85 покупка проходит.
- Работа с тест-кейсами и чек-листами.
- Выявление и документирование дефектов.
- Проверка пользовательских сценариев.

### Web Development — Веб-разработка

- HTML, CSS и JS.
- Создание сайтов и браузерных приложений. На [сайте Crossroads: Two Fates](https://laubakhmilena.github.io/crossroads-two-fates/) есть галерея моделей и дневник разработки.
- Работа с пользовательскими интерфейсами.
- Адаптивная вёрстка, Flexbox и Grid.

## Избранные проекты

| Кадр | Игра и материалы по дизайну | Работа над проектом |
| --- | --- | --- |
| <img width="180" alt="План помещения" src="https://raw.githubusercontent.com/laubakhmilena/detective-sudoku/main/docs/screenshots/gameplay.webp"> | [Детективное судоку](projects/detective-sudoku/README.md) · логическая головоломка | Правила подсказок, 12 авторских дел и разбор пограничных случаев: когда соседняя клетка подходит под условие, а когда нет. |
| <img width="180" alt="Магазин" src="projects/clicker/screenshots/02-gameplay-upgrade.webp"> | [Робо Кликер 2.0](projects/clicker/README.md) · инкрементальная игра | Экономика улучшений, баланс между доходом от кликов и роботов, интерфейс магазина. |
| <img width="180" alt="Девять полей" src="https://raw.githubusercontent.com/laubakhmilena/tic-tac-toe-chaos/main/docs/screenshots/02-strategic-field.webp"> | [Крестики Нолики Хаос](projects/tic-tac-toe-chaos/README.md) · тактическая игра | Механика исчезающих знаков, режимы игры и сценарии ручной проверки. |

## Тестирование и качество

- **Ручные проверки.** Проверяю правила рассадки в «Детективном судоку», партии в «Хаосе» и покупки в «Робо Кликере». Описываю шаги, ожидаемый результат и найденные ошибки.
- **Граничные случаи.** В [отдельной браузерной проверке «Робо Кликера»](projects/clicker/CHECKS.md) при 84 монетах улучшение не покупается, а при 85 покупка проходит.
- **Автотесты.** Определяю сценарии и ожидаемые результаты, а для написания и запуска автотестов использую Codex. [Автотест генератора «Детективного судоку»](projects/QA.md#детективное-судоку) проверил 300 новых задач: в каждой найдено одно решение.

[Сценарии, отчёты и результаты](projects/QA.md)

## Дополнительные игры

| Игра | Кратко |
| --- | --- |
| [Судоку без спешки](https://github.com/laubakhmilena/Sudoku_without_haste) | Четыре режима судоку, заметки и сохранение партии. |
| [Крестики-нолики: Новая Эра](https://github.com/laubakhmilena/Krestik-nolik-new-era) | Партии вдвоём или против бота с тремя уровнями сложности. |
| [Пылесос Пыслей](https://github.com/laubakhmilena/Vacuum_cleaner) | Аркада с комбо: собирай полезные предметы и покупай улучшения для пылесоса. |
| [JezzBall](https://github.com/laubakhmilena/JezzBall) | Захват территории: отсекай часть поля линией, пока её не пересёк шар. |

[Сборки, результаты и ограничения проверок](projects/QA.md#дополнительные-игры)

## Проекты в разработке

### Crossroads: Two Fates

В сказочном лесу исчезают дороги. Иван-царевич ищет путь к людям, а Баба-яга выясняет, почему повреждена печать и к чему приведёт её открытие.

Продумала историю первой главы и развилку, подобрала референсы для персонажей и окружения. С помощью Codex собрала меню и тестовую сцену в Unity. Проверяю модели в движении и с разных ракурсов.

**Стадия:** готовы меню и тестовая сцена. Первая глава и выбор пути пока описаны в сценарии; публичной игровой сборки нет.

[![Тестовое меню Unity](projects/crossroads-two-fates/screenshots/01-unity-menu.webp)](projects/crossroads-two-fates/README.md)

*Кадр из тестовой сборки Unity: главное меню.*

[Страница проекта](projects/crossroads-two-fates/README.md) · [Модели Blender](https://github.com/laubakhmilena/Blender/blob/main/crossroads-two-fates/README.md)

### Oceanarium Paradise

Изометрический 2D-симулятор. Игрок начинает с небольшого зала у озера. Идея игры — постепенно обустраивать экспозиции, ухаживать за обитателями и расширять океанариум.

Выбрала открытый зал, чтобы интерьер читался с той же камеры, что и территория. Продумала строительную сетку, направления расширения и оформление берега.

**Стадия:** в локальной сборке можно осмотреть зал, приблизить камеру и открыть соседний участок. Размещение аквариумов, уход за рыбами и экономика пока в планах.

[![Зал у озера](projects/oceanarium-paradise/screenshots/04-playable-hall.webp)](projects/oceanarium-paradise/README.md)

*Кадр из локальной сборки: зал у озера и участки расширения.*

[Страница проекта](projects/oceanarium-paradise/README.md)

## Веб-разработка

### Crossroads: Two Fates — сайт игры

Адаптивный сайт с галереей моделей и дневником разработки. Онлайн-версия использует HTML, CSS и JS; в локальной версии есть панель редактирования дневника на PHP и SQLite.

[Открыть сайт](https://laubakhmilena.github.io/crossroads-two-fates/) · [Исходники и инструкция запуска](https://github.com/laubakhmilena/crossroads-two-fates#readme)

<p>
  <a href="https://laubakhmilena.github.io/crossroads-two-fates/#portfolio"><img src="https://raw.githubusercontent.com/laubakhmilena/crossroads-two-fates/main/screenshots/site-portfolio-desktop.webp" width="550" alt="Раздел портфолио Crossroads на компьютере"></a>
  <a href="https://laubakhmilena.github.io/crossroads-two-fates/"><img src="https://raw.githubusercontent.com/laubakhmilena/crossroads-two-fates/main/screenshots/site-mobile.webp" width="190" alt="Главная страница Crossroads на телефоне"></a>
</p>

### Учебные работы

- [HTML: анкета курса и семантическая страница](https://laubakhmilena.github.io/-HTML/) · [Исходники](https://github.com/laubakhmilena/-HTML)
- [CSS: цвет и позиционирование](https://laubakhmilena.github.io/CSS-progect/) · [Исходники](https://github.com/laubakhmilena/CSS-progect)

## 3D-портфолио

Использую Blender для моделей персонажей и окружения: проверяю, как читаются силуэты и материалы в игровом кадре и как модель выглядит в движении.

### Самостоятельные учебные работы

Замок из блоков и низкополигональный лес. На этих сценах отрабатывала простые формы, материалы и свет.

<p>
  <a href="https://github.com/laubakhmilena/Blender/tree/main/%D0%97%D0%B0%D0%BC%D0%BE%D0%BA"><img width="260" src="https://raw.githubusercontent.com/laubakhmilena/Blender/main/%D0%97%D0%B0%D0%BC%D0%BE%D0%BA/%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%8B/%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82-1.png" alt="Замок из блоков"></a>
  <a href="https://github.com/laubakhmilena/Blender/tree/main/%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D1%8C%D1%8F_2"><img width="260" src="https://raw.githubusercontent.com/laubakhmilena/Blender/main/%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D1%8C%D1%8F_2/%D0%A1%D0%BA%D1%80%D0%B8%D0%BD%D1%88%D0%BE%D1%82%D1%8B/%D0%94%D0%B5%D1%80%D0%B5%D0%B2%D1%8C%D1%8F_2_%D1%80%D0%B5%D0%BD%D0%B4%D0%B5%D1%80.png" alt="Низкополигональный лес"></a>
</p>

### Crossroads: модели с помощью ИИ

Для сложных моделей использую Codex: подбираю референсы, ставлю задачи по форме и деталям, сравниваю ракурсы и проверяю движение. Здесь рабочие рендеры Blender, не концепты и не кадры из игры.

<p>
  <a href="https://github.com/laubakhmilena/Blender/blob/main/crossroads-two-fates/characters/ivan/README.md"><img width="260" src="https://raw.githubusercontent.com/laubakhmilena/Blender/main/crossroads-two-fates/characters/ivan/renders/ivan.webp" alt="Иван-царевич"></a>
  <a href="https://github.com/laubakhmilena/Blender/blob/main/crossroads-two-fates/characters/wolf/README.md"><img width="260" src="https://raw.githubusercontent.com/laubakhmilena/Blender/main/crossroads-two-fates/characters/wolf/renders/wolf.webp" alt="Серый волк"></a>
  <a href="https://github.com/laubakhmilena/Blender/blob/main/crossroads-two-fates/environment/walking-hut/README.md"><img width="260" src="https://raw.githubusercontent.com/laubakhmilena/Blender/main/crossroads-two-fates/environment/walking-hut/renders/walking-hut.webp" alt="Избушка на курьих ножках"></a>
  <a href="https://github.com/laubakhmilena/Blender/blob/main/crossroads-two-fates/environment/autumn-tree/README.md"><img width="260" src="https://raw.githubusercontent.com/laubakhmilena/Blender/main/crossroads-two-fates/environment/autumn-tree/renders/autumn-tree.webp" alt="Осеннее дерево"></a>
</p>

[Полная галерея Blender: модели, ракурсы и пробы анимации](https://github.com/laubakhmilena/Blender#readme)

## Технологии и инструменты

| Задача | Инструменты и опыт |
| --- | --- |
| Веб-разработка | HTML, CSS, JS, Flexbox и Grid. В локальной версии сайта Crossroads использую PHP и SQLite. |
| Браузерные игры | HTML, CSS, JS и Canvas 2D. |
| Игровые сцены и 3D | Unity и Blender на базовом уровне: тестовые сцены и простые модели. |
| Программирование | Python: основы программирования и обработки данных. |
| Тестирование и работа с проектами | Ручные проверки в браузере, тест-кейсы и чек-листы; Git и GitHub для исходников и документации. |

## Подход к разработке и использование ИИ

Начинаю с идеи: определяю правила, продумываю интерфейс и основные действия игрока. Затем собираю браузерную версию и вручную проверяю, как работают сценарии и ведёт себя игра в пограничных случаях.

Codex использую для сложной логики и автотестов, а также как помощника в Unity и Blender. Формулирую задачу и ожидаемый результат, проверяю, что получилось, и уточняю требования, если поведение или внешний вид отличаются от задуманного.

## Контакты

Открыта к предложениям о работе, стажировкам и сотрудничеству в направлениях Game Design, Quality Assurance и Web Development.

[Telegram — @Mtik13](https://t.me/Mtik13)
