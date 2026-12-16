[На главную](README.md) · [К главам](chapters/README.md)

# Где искать ответ

30 источников для подготовки. Вопрос, команда или параметр в описании подсказывают, что искать через Ctrl+F или ⌘F. На площадке пользуйся только теми средствами, которые прямо разрешены. Версии библиотек могут отличаться от самой новой документации.

## Как прочитать справку за минуту

Допустим, список поездок находится на втором листе Excel. Открой страницу read_excel, найди sheet_name и посмотри на значение по умолчанию. Листы нумеруются с нуля, поэтому второй лист читается с параметром `sheet_name=1`. Проверь названия колонок и первые две строки. Если номера листов могут меняться, укажи название листа в кавычках.

## Финал

### 1. Как пройдёт очный тур

[ВШЭ · шаг 4](https://dano.hse.ru/final_2026) · [Глава 1](chapters/01.md)

Найди шаг 4. Здесь место проведения, длительность и ссылка на список ПО. Сведения о доступе в интернет на проектном этапе относятся к другому формату.

### 2. Что можно иметь на рабочем месте

[Регламент DANO · с. 9–10](https://dano.hse.ru/mirror/pubs/share/1160419880#page=9) · [Глава 1](chapters/01.md)

Прочитай пункты 9.5, 9.10 и 9.11. Проверь исключения для разрешённых средств и правило про черновики. Пункт 11.2 касается анонимности.

### 3. Самостоятельная работа и запрет ИИ

[Положение · с. 6](https://olymp.hse.ru/mirror/pubs/share/1177293691.pdf#page=6) · [Глава 1](chapters/01.md)

Смотри пункты 3.9–3.11. Следуй указаниям организаторов. Сторонняя помощь и инструменты ИИ во время тура запрещены.

### 4. Какие программы будут на компьютере

[ВШЭ · список ПО](https://dano.hse.ru/mirror/pubs/share/1219061438.pdf) · [Глава 2](chapters/02.md)

На первой странице ищи JupyterLab и библиотеки Python, на второй — Excel и LibreOffice. Наличие браузера не определяет, какие сайты разрешены.

### 5. На чём тренироваться и где сверить ответ

[ВШЭ · архив](https://dano.hse.ru/library/past_tasks) · [Глава 1](chapters/01.md)

Выбери сезон и заключительный этап. Сначала выпиши, что спрашивают, реши один подпункт с таймером и лишь затем загляни в критерии.

### 6. Где за объяснение дают баллы

[Критерии 2025 · задача 4](https://dano.hse.ru/mirror/pubs/share/1219138818#page=15) · [Глава 1](chapters/01.md)

На с. 15–18 сравни карту без шкалы и со шкалой, описание одного и двух центров, объяснение трёх корреляций. Это критерии прошлого финала.

### 7. Как выглядит настоящее решение

[ВШЭ · работы финалистов](https://dano.hse.ru/result#2025) · [Глава 1](chapters/01.md)

Раскрой 2025/26 и найди таблицу работ победителей. Оцени, насколько легко от условия перейти к ответу и проверить числа. Даже у победителя отдельный пункт может быть решён с ошибкой.

### 8. Где посмотреть оформление вероятности и голосования

[ВШЭ · архив ZIP, около 17 МБ](https://dano.hse.ru/mirror/pubs/share/1230263232) · [Глава 15](chapters/15.md)

Из папки внутри ZIP открой RAR с шестью PDF. В «Задача 1.pdf» на с. 1 изучи разбиение на случаи в пункте б. В «Задача 3.pdf» на с. 2–3 сравни выводы о голосах и прибыли, обрати внимание на ничью. PDF рядом с RAR — презентация команды.

## Код

### 9. Как запустить ячейку и оформить пояснение

[JupyterLab · Notebooks](https://jupyterlab.readthedocs.io/en/stable/user/notebook.html) · [Глава 2](chapters/02.md)

Ищи слова Code и Markdown. Сделай две ячейки подряд. В первой выведи 12 / 20, во второй напиши, какая доля получилась.

### 10. Числа, кавычки и срезы

[Python 3.13 · Introduction](https://docs.python.org/3.13/tutorial/introduction.html) · [Глава 2](chapters/02.md)

В разделах Numbers, Text и Lists найди, как работают /, // и отрицательный индекс. Предскажи, что выведет `[7, 9, 12][-1]`.

### 11. Условия, циклы и функции

[Python 3.13 · Control flow](https://docs.python.org/3.13/tutorial/controlflow.html) · [Глава 3](chapters/03.md)

Начни с if, for и range. В примере цикла поменяй верхнюю границу и проверь, попала ли она в ответ. Затем найди Defining Functions.

### 12. Как читать справку о функции

[Python 3.13 · help](https://docs.python.org/3.13/library/functions.html#help) · [Глава 2](chapters/02.md)

На тренировке набери `help(round)`. Вверху увидишь параметры, ниже — поведение. На площадке уточни, какие виды встроенной справки разрешены.

### 13. Массивы, размеры и условия

[NumPy · для начинающих](https://numpy.org/doc/stable/user/absolute_beginners.html) · [Глава 5](chapters/05.md)

Найди shape, indexing и slicing. Разбери на четырёх числах, чем отличаются `x > 5` и `x[x > 5]`.

### 14. Как найти позицию ближайшего объекта

[NumPy · argmin](https://numpy.org/doc/stable/reference/generated/numpy.argmin.html) · [Глава 5](chapters/05.md)

Найди axis и первый пример с двумерным массивом. Закрой вывод, посчитай позиции вручную и проверь, что происходит при ничьей.

### 15. Сводная таблица без Python

[Microsoft Excel · по-русски](https://support.microsoft.com/ru-ru/office/создание-сводной-таблицы-для-анализа-данных-листа-a9a84538-bfe9-40a9-a8e9-f99134456576) · [Глава 7](chapters/07.md)

Перетащи название категории в строки, а числовое поле в значения. Через параметры поля замени сумму на среднее. Проверь одну группу вручную.

## Таблицы

### 16. Как быстро осмотреть таблицу

[pandas 2.3.3 · 10 minutes](https://pandas.pydata.org/pandas-docs/version/2.3.3/user_guide/10min.html) · [Глава 7](chapters/07.md)

Ищи Viewing data, Selection, Missing data. Сначала предскажи, что соответствует одной строке, затем проверь head, shape, dtypes.

### 17. Как выбрать лист Excel

[pandas · read_excel](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.read_excel.html) · [Глава 7](chapters/07.md)

Найди sheet_name. Число 0 означает первый лист. Попробуй передать имя второго листа и проверь, что прочитаны нужные столбцы.

### 18. Почему CSV попал в один столбец

[pandas · read_csv](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.read_csv.html) · [Глава 7](chapters/07.md)

Поищи sep, decimal и encoding. Сначала посмотри на разделитель в первой строке. Только потом укажи его при чтении.

### 19. Как получить одну строку на группу

[pandas · GroupBy](https://pandas.pydata.org/pandas-docs/version/2.3.3/user_guide/groupby.html) · [Глава 8](chapters/08.md)

В Aggregation сравни size, count и mean. Размер группы включает все строки. Подсчёт count по столбцу пропускает пустые значения.

### 20. Как не размножить строки при объединении

[pandas · merge](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.DataFrame.merge.html) · [Глава 8](chapters/08.md)

Найди how и validate. Если присоединяешь одну цену к множеству заказов, проверь уникальность ключа справа через `validate="m:1"`.

### 21. Как выбрать вид графика

[Matplotlib · Plot types](https://matplotlib.org/stable/plot_types/index.html) · [Глава 10](chapters/10.md)

Для сравнения групп открой bar, для связи двух чисел — scatter, для распределения — hist. Объясни, что считает одна точка или высота столбца.

### 22. Как задать координаты, размер и цвет

[Matplotlib · scatter](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.scatter.html) · [Глава 10](chapters/10.md)

Найди параметры x, y, s, c. Буква s управляет площадью точки, c — цветом. Если цвет передаёт число, нужна понятная шкала.

## Статистика

### 23. Почему среднее средних может обмануть

[NumPy · average](https://numpy.org/doc/stable/reference/generated/numpy.average.html) · [Глава 11](chapters/11.md)

Найди weights. Если объединяешь средние двух классов, поставь веса, равные числу учеников в каждом классе.

### 24. Как сравнить корреляции для разных групп

[pandas · corr](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.DataFrame.corr.html) · [Глава 12](chapters/12.md)

Узнай, как выбирается метод. Для двух колонок проверь пропуски и число пар. Отдельно построй рассеяние внутри каждой группы.

### 25. Что означают r и p в проверке связи

[SciPy · pearsonr](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html) · [Глава 12](chapters/12.md)

В Returns найди statistic и pvalue. Первый описывает направление и силу линейной связи, второй относится к проверке гипотезы.

### 26. Как проверить разницу средних

[SciPy · ttest_ind](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) · [Глава 13](chapters/13.md)

Проверь, что группы независимы. Найди equal_var=False для теста Уэлча и alternative для выбора направления. Направление задай до просмотра результата.

### 27. Как сравнить две конверсии

[statsmodels · proportions_ztest](https://www.statsmodels.org/stable/generated/statsmodels.stats.proportion.proportions_ztest.html) · [Глава 9](chapters/09.md)

Найди count и nobs. Нужны количества успехов и размеры групп в одном порядке. Проверь независимость и достаточность числа успехов и неуспехов.

### 28. Как оценить прямую по данным

[statsmodels · OLS](https://www.statsmodels.org/stable/generated/statsmodels.regression.linear_model.OLS.html) · [Глава 14](chapters/14.md)

В примере ищи add_constant. При передаче матрицы признаков свободный член сам не появляется. Объясни, на сколько меняется прогноз при росте X на единицу.

### 29. Как сравнить ошибки прогнозов

[scikit-learn · Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) · [Глава 14](chapters/14.md)

Ищи mean_absolute_error и mean_squared_error. Сравни модели на одинаковых отложенных наблюдениях. Проверь, в каких единицах измерена ошибка.

### 30. Как выбрать цену из допустимых вариантов

[NumPy · argmax](https://numpy.org/doc/stable/reference/generated/numpy.argmax.html) · [Глава 16](chapters/16.md)

Составь массив прибыли для всех допустимых цен. По позиции максимума получи цену. Проверь, нет ли ещё одной такой же прибыли.
