# A/B Testing and Conversion Analysis

## Project Overview

This project uses SQL, Python, and Tableau to analyze four A/B tests from an online store. It compares four metrics between two groups, measures relative changes, and evaluates statistical significance using the methodology specified in the training assignment.

An interactive Tableau dashboard displays group metrics, relative changes, and significance markers for each test.

## Objectives

- Compare payment information, shipping information, checkout, and account creation metrics between Groups 1 and 2.
- Automate calculations across tests and metrics using a mapping dictionary, arrays, and loops.
- Present the results in an interactive dashboard with a test selector and clearly marked statistically significant differences.

## Dataset

The analysis covers November 1, 2020 through January 27, 2021. A SQL query produces 800,996 aggregated rows with nine columns from the `DA` training dataset in Google BigQuery.

- `ab_test` identifies the test and group assigned to each session.
- `session` and `session_params` provide session dates, countries, devices, continents, and traffic channels.
- `event_params` contains recorded events.
- `account_session` links sessions to accounts.
- `order` is included in the source extraction, but order metrics are not used in this analysis.

The extracted data includes additional event types. Only the following four metrics are selected for statistical analysis:

| Metric | Calculation |
| --- | --- |
| `add_payment_info / session` | Payment information events divided by sessions |
| `add_shipping_info / session` | Shipping information events divided by sessions |
| `begin_checkout / session` | Checkout initiation events divided by sessions |
| `new_accounts / session` | Sessions linked to account creation divided by sessions |

Event counts include repeated occurrences within a session, as required by the assignment reference. For the first three metrics, percentage formatting represents events per 100 sessions rather than the percentage of sessions with at least one event.

## Tools & Technologies

- Google BigQuery and SQL for extracting and aggregating data
- Python in Google Colab, with pandas and NumPy for data preparation and calculations
- statsmodels for the two-sided z-test
- Matplotlib and seaborn for charts and heatmaps
- Tableau Public for the interactive dashboard

## Analysis Process

1. Extracted session, test assignment, event, and account data. Checked the dataset structure, missing values, date range, and available test groups.
2. Aggregated sessions and the four selected metrics separately for each test and group.
3. Used a metric dictionary, arrays, and loops to calculate group rates, relative changes, z-statistics, p-values, and significance flags.
4. Checked the account creation result for Test 4 against a separate direct calculation. All five checked values matched the loop output.
5. Visualized relative changes across tests and compared account creation rates between groups.
6. Exported 16 comparisons to CSV and built a Tableau dashboard with a test filter, group comparisons, and significance markers.

## Statistical Method

Group 2 is compared with Group 1. Relative change is calculated as:

`(Group 2 metric / Group 1 metric − 1) × 100%`

To reproduce the training reference, the analysis uses `proportions_ztest` with a two-sided alternative. Significance is determined using the unrounded p-value and a threshold of `p < 0.05`. No multiple-comparison correction is applied.

Repeated events within a session may be dependent and are not binary conversion outcomes. Therefore, the z-test results for event-based metrics follow the educational methodology and should be interpreted with this limitation. A production analysis would require a statistical approach suited to repeated event counts.

## Key Findings

Under the assignment methodology, 6 of the 16 comparisons were statistically significant.

- **Test 1:** Group 2 showed increases in payment information events per session of **12.54%** (p = 0.0001), shipping information events per session of **6.56%** (p = 0.0092), and checkout initiation events per session of **6.66%** (p = 0.0029). The account creation difference was not statistically significant.
- **Test 2:** No statistically significant differences were detected for the four selected metrics. This does not establish that the groups are equivalent.
- **Test 3:** Checkout initiation events per session decreased by **3.35%** in Group 2 (p = 0.0120). The other three differences were not statistically significant.
- **Test 4:** Checkout initiation events per session decreased by **2.35%** (p = 0.0459). The account creation rate declined from **8.55% to 8.26%**, a relative decrease of **3.36%** (p = 0.0175).

All reported changes are relative changes unless stated otherwise. P-values are rounded for display.

## Project Files

- [Analysis notebook](Portfolio_Project_2.ipynb) — SQL query, Python calculations, validation, charts, and conclusions. Rerunning the query in Colab requires access to the BigQuery training dataset.
- [A/B test results](ab_test_results.csv) — 16 comparisons containing group rates, relative changes, z-statistics, p-values, and significance flags.
- [A/B Test Results — Tableau Public](https://public.tableau.com/app/profile/oleksandra.karpalova/viz/PortfolioProject2_17948482189280/ABTestResults) — interactive group comparisons and relative changes for the selected test. Stars mark statistically significant differences under the applied methodology.

## Conclusions

Test 1 showed increases in three event-based metrics, while Tests 3 and 4 showed decreases in selected metrics. Test 2 had no statistically significant differences among the four metrics.

The workflow automates calculations across tests and metrics and provides a consistent dataset for visualization. The findings apply to the selected metrics and should be interpreted within the limitations of the training methodology.

---

# Аналіз A/B-тестів і конверсійних метрик

## Опис проєкту

У проєкті за допомогою SQL, Python і Tableau проаналізовано чотири A/B-тести інтернет-магазину. Порівняно чотири метрики між двома групами, визначено їхні відносні зміни та оцінено статистичну значущість за методикою навчального завдання.

Інтерактивний дашборд у Tableau відображає показники груп, відносні зміни та позначки значущості для кожного тесту.

## Мета проєкту

- Порівняти показники додавання платіжних даних, даних доставки, початку оформлення замовлення та створення акаунта між групами 1 і 2.
- Автоматизувати розрахунки для всіх тестів і метрик за допомогою словника, масивів і циклів.
- Представити результати в інтерактивному дашборді з вибором тесту та явним позначенням статистично значущих відмінностей.

## Набір даних

Аналіз охоплює період із 1 листопада 2020 року до 27 січня 2021 року. SQL-запит формує 800 996 агрегованих рядків із дев’ятьма колонками на основі навчального набору `DA` у Google BigQuery.

- `ab_test` містить номер тесту та групу, до якої належить сесія.
- `session` і `session_params` містять дати сесій, країни, пристрої, континенти та канали трафіку.
- `event_params` містить зафіксовані події.
- `account_session` пов’язує сесії з акаунтами.
- `order` включено до вихідного SQL-запиту, але показники замовлень у цьому аналізі не використовуються.

Вихідний датасет містить додаткові типи подій. Для статистичного аналізу відібрано лише чотири метрики:

| Метрика | Розрахунок |
| --- | --- |
| `add_payment_info / session` | Кількість подій додавання платіжних даних / кількість сесій |
| `add_shipping_info / session` | Кількість подій додавання даних доставки / кількість сесій |
| `begin_checkout / session` | Кількість подій початку оформлення замовлення / кількість сесій |
| `new_accounts / session` | Кількість сесій, пов’язаних зі створенням акаунта / кількість сесій |

Відповідно до референсу завдання враховано повторні спрацювання подій у межах сесії. Для перших трьох метрик відсотковий формат показує кількість подій на 100 сесій, а не частку сесій, у яких подія відбулася хоча б один раз.

## Інструменти та технології

- Google BigQuery та SQL для отримання й агрегації даних
- Python у Google Colab, pandas і NumPy для підготовки даних та розрахунків
- statsmodels для двостороннього z-тесту
- Matplotlib і seaborn для графіків і теплових карт
- Tableau Public для інтерактивного дашборду

## Процес аналізу

1. Отримано дані про сесії, участь у тестах, події та акаунти. Перевірено структуру датасету, пропуски, діапазон дат і наявність груп у кожному тесті.
2. Підсумовано кількість сесій і значення чотирьох вибраних метрик окремо для кожного тесту та групи.
3. За допомогою словника метрик, масивів і циклів розраховано показники груп, відносні зміни, z-статистики, p-value та позначки значущості.
4. Результат для створення акаунта в тесті №4 перевірено окремим прямим розрахунком. Усі п’ять перевірених значень збіглися з результатами циклу.
5. Побудовано теплову карту відносних змін і графік порівняння частки сесій зі створенням акаунта між групами.
6. Експортовано 16 порівнянь у CSV та створено дашборд у Tableau з фільтром тесту, порівнянням груп і позначками значущості.

## Статистичний метод

Групу 2 порівнюємо з групою 1. Відносну зміну розраховано за формулою:

`(Показник групи 2 / показник групи 1 − 1) × 100%`

Для відтворення навчального референсу використано `proportions_ztest` із двосторонньою альтернативою. Значущість визначено за неокругленим p-value та порогом `p < 0.05`. Поправку на множинні порівняння не застосовано.

Повторні події в межах однієї сесії можуть бути залежними та не є бінарними результатами конверсії. Тому результати z-тесту для подієвих метрик відповідають навчальній методиці й потребують урахування цього обмеження. Для практичного застосування потрібен статистичний підхід, придатний для повторних подій.

## Основні результати

За методикою завдання статистично значущі відмінності виявлено у 6 із 16 порівнянь.

- **Тест №1:** у групі 2 кількість подій додавання платіжних даних на сесію зросла на **12,54%** (p = 0,0001), даних доставки — на **6,56%** (p = 0,0092), початку оформлення замовлення — на **6,66%** (p = 0,0029). Відмінність у створенні акаунтів була статистично незначущою.
- **Тест №2:** для чотирьох вибраних метрик статистично значущих відмінностей не виявлено. Це не доводить еквівалентність груп.
- **Тест №3:** кількість подій початку оформлення замовлення на сесію знизилася на **3,35%** у групі 2 (p = 0,0120). Інші три відмінності були статистично незначущими.
- **Тест №4:** кількість подій початку оформлення замовлення на сесію знизилася на **2,35%** (p = 0,0459). Частка сесій зі створенням акаунта зменшилася з **8,55% до 8,26%**, або на **3,36%** відносно групи 1 (p = 0,0175).

Усі зазначені зміни є відносними, якщо не вказано інше. Значення p-value округлено для відображення.

## Файли проєкту

- [Ноутбук з аналізом](Portfolio_Project_2.ipynb) — SQL-запит, розрахунки в Python, перевірка результатів, графіки та висновки. Для повторного виконання запиту в Colab потрібен доступ до навчального набору даних у BigQuery.
- [Результати A/B-тестів](ab_test_results.csv) — 16 порівнянь із показниками груп, відносними змінами, z-статистиками, p-value та позначками значущості.
- [A/B Test Results — Tableau Public](https://public.tableau.com/app/profile/oleksandra.karpalova/viz/PortfolioProject2_17948482189280/ABTestResults) — інтерактивне порівняння груп і відносних змін для вибраного тесту. Зірочки позначають статистично значущі відмінності за використаною методикою.

## Висновки

У тесті №1 зросли три подієві метрики, тоді як у тестах №3 і №4 знизилися окремі показники. У тесті №2 статистично значущих відмінностей за чотирма метриками не виявлено.

Розрахунки автоматизовано для всіх тестів і метрик, а результати підготовлено в єдиному форматі для візуалізації. Висновки стосуються вибраних показників і враховують обмеження навчальної методики.
