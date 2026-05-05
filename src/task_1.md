# Задание 1. Изучение ресурса ISTQB

## 1. Сравнительная таблица разделов ISTQB

| Критерий | Certifications | SCR | Glossary |
|---|---|---|---|
| **Для кого** | Тестировщики всех уровней, планирующие карьерный рост | Работодатели и HR; сами сертифицированные специалисты | Тестировщики и все, кто работает с документацией по тестированию |
| **Для каких целей** | Выбор сертификации, изучение программы экзамена, скачивание силлабусов | Проверка наличия сертификата у специалиста | Поиск официальных определений терминов; единый понятийный аппарат в команде |
| **Частота использования** | Редко — при подготовке к экзамену или планировании карьеры | Эпизодически — при найме или по запросу работодателя | Регулярно — в обучении, документации, подготовке к экзаменам |

---

## 2. Определение понятия «тестирование»

### ISTQB (официальный глоссарий)
 Testing — The process consisting of all lifecycle activities, both static and dynamic, concerned with planning, preparation and evaluation of software products and related work products to determine that they satisfy specified requirements, to demonstrate that they are fit for purpose and to detect defects.

**Перевод:** Процесс, включающий все активности жизненного цикла — статические и динамические — связанные с планированием, подготовкой и оценкой программных продуктов с целью проверки соответствия требованиям, пригодности для использования и обнаружения дефектов.

### ANSI/IEEE Std. 1059
 Testing — A process of analyzing a software item to detect the differences between existing and required conditions (that is, defects/errors/bugs) and to evaluate the features of the software item.

 — [UHCL Software Testing Quick Guide](https://sceweb.uhcl.edu/helm/WEBPAGE-SWtesting/my_files/Quick%20Guide/software_testing__quick_guide.html)

### BrowserStack
 Software testing — the act of checking whether software meets its intended objectives and satisfies expectations.

 — [BrowserStack: Software Testing Standards](https://www.browserstack.com/guide/software-testing-standards)

### Сравнение определений

| Аспект | ISTQB | IEEE 1059 | BrowserStack |
|---|---|---|---|
| Охват | Весь жизненный цикл, статика + динамика | Только анализ программного элемента | «Акт проверки» — максимально широко |
| Статическое тестирование | Упомянуто явно | Отсутствует | Отсутствует |
| Планирование | Включено | Нет | Нет |
| Цели | Соответствие требованиям + пригодность + дефекты | Обнаружение дефектов + оценка характеристик | Соответствие целям и ожиданиям |

**Вывод:** Определение ISTQB наиболее полное — включает статическое тестирование, планирование и рабочие артефакты помимо самого ПО. IEEE 1059 сужает понятие до динамического анализа. BrowserStack даёт неформальное определение, пригодное для введения, но не для профессионального использования.

---

## 3. Разграничение «тестирования» от смежных понятий

Тестирование нередко путают с отладкой, QA, QC и верификацией/валидацией. Тестирование — это процесс *обнаружения* дефектов путём оценки продукта. Отладка (debugging) — это *устранение* уже найденных дефектов; это задача разработчика, а не тестировщика. QA — более широкий процесс, направленный на предотвращение дефектов через выстраивание правильных процессов; тестирование (QC) лишь проверяет готовый продукт. Верификация отвечает на вопрос «строим ли мы продукт правильно?», валидация — «правильный ли продукт мы строим?»; тестирование участвует в обоих, но не тождественно ни одному. Следование определениям ISTQB важно для командной работы: единый понятийный аппарат снижает риск недопонимания при написании тест-планов, репортов о дефектах и коммуникации с разработчиками.

---

*Источники: [ISTQB Glossary](https://glossary.istqb.org/), [ANSI/IEEE via UHCL](https://sceweb.uhcl.edu/helm/WEBPAGE-SWtesting/my_files/Quick%20Guide/software_testing__quick_guide.html), [BrowserStack](https://www.browserstack.com/guide/software-testing-standards)*
