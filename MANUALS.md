[На главную](README.md) · [Открыть тетрадь](practice/06_Manuals.ipynb)

# Как найти нужную команду в документации

**36 карточек для подготовки до тура.** Во время олимпиады пользуйся только тем, что разрешили организаторы.

Выбери урок и открой ссылку под вопросом. На телефоне нажми «Найти на странице» в меню браузера и вставь фразу рядом с Ctrl+F. На компьютере нажми Ctrl+F или ⌘F.

Раскрой пример. Прежде чем менять код в тетради, попробуй предсказать новый результат. Затем сверь ответ.

<a name="contents"></a>

## Оглавление

- [01. Как набрать больше баллов](#lesson-01)
- [02. Первые шаги в Jupyter](#lesson-02)
- [03. Переменные, числа и текст](#lesson-03)
- [04. Списки, условия и циклы](#lesson-04)
- [05. NumPy и расчёт по массиву](#lesson-05)
- [06. Оси массива и выбор минимума](#lesson-06)
- [07. Первая таблица в pandas](#lesson-07)
- [08. Отбор и проверка строк](#lesson-08)
- [09. Группы, связи и конверсия](#lesson-09)
- [10. Карта цен в Matplotlib](#lesson-10)
- [11. Среднее, медиана и разброс](#lesson-11)
- [12. Корреляция и парадокс Симпсона](#lesson-12)
- [13. Гипотезы и A/B-тест](#lesson-13)
- [14. Регрессия и проверка прогноза](#lesson-14)
- [15. Вероятность и ожидание](#lesson-15)
- [16. P&L и максимум прибыли](#lesson-16)
- [17. Как оформить и сдать ответ](#lesson-17)
- [18. Пробный тур и разбор ошибок](#lesson-18)

<a name="lesson-01"></a>

## 01. Как набрать больше баллов

### В задаче спрашивают о людях. Как убрать повторы?

[Python 3.13 ↗](https://docs.python.org/3.13/tutorial/datastructures.html#sets) · **Ctrl+F** `duplicate entries`

Один и тот же человек может появляться в таблице несколько раз. Список сохраняет все визиты. Множество `set` оставляет только разные номера, а `len` считает их количество.

<details>
<summary>Пример и задание</summary>

```python
visits = [8, 8, 3, 5, 3]
print(len(visits), len(set(visits)))
```

**Что получится**

```text
5 3
```

**Попробуй сам.** Человек с номером 5 заходит снова. Как изменится каждое число?

<details>
<summary>Сверить ответ</summary>

Получится 6 и 3. Визитов стало больше, а этот номер уже встречался.

</details>

</details>

### По условию надо сравнить доли. Что ставить в знаменатель?

[Python 3.13 ↗](https://docs.python.org/3.13/library/functions.html#sum) · **Ctrl+F** `sum(iterable`

Знак `>=` задаёт вопрос об одном числе. Сумма ответов True даёт число подошедших работ. Для доли среди всех работ дели именно на общее число работ.

<details>
<summary>Пример и задание</summary>

```python
scores = [6, 8, 10, 4, 8]
passed = sum(x >= 8 for x in scores)
print(passed, len(scores), 100 * passed / len(scores))
```

**Что получится**

```text
3 5 60.0
```

**Попробуй сам.** Поменяй «не ниже 8» на «выше 8». Сколько останется?

<details>
<summary>Сверить ответ</summary>

Останется одна работа из пяти, то есть 20%. Строгое сравнение `>` исключает обе восьмёрки.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 02 →](#lesson-02)

<a name="lesson-02"></a>

## 02. Первые шаги в Jupyter

### Как в Jupyter посмотреть параметры команды?

[Python 3.13 ↗](https://docs.python.org/3.13/library/functions.html#help) · **Ctrl+F** `help(`

Поставь имя функции внутри `help` без вызова этой функции. Сначала ищи строку с именами параметров, затем пояснение к нужному параметру. Потренируйся до тура. На площадке уточни правила для встроенной справки.

<details>
<summary>Пример и задание</summary>

```python
help(round)
print(round(12.347, 2))
```

**Что получится**

Сначала появится справка round с параметром `ndigits`. Последняя строка — 12.35.

**Попробуй сам.** Измени второй аргумент на 1. Какой разряд останется?

<details>
<summary>Сверить ответ</summary>

Вывод 12.3. Параметр `ndigits` задаёт число знаков после запятой для такого округления.

</details>

</details>

### Почему Jupyter не видит файл из соседней папки?

[Python 3.13 ↗](https://docs.python.org/3.13/library/pathlib.html#pathlib.Path.cwd) · **Ctrl+F** `Path.cwd`

Ядро ищет относительные файлы в своей рабочей папке. Посмотри, находится ли в ней учебная таблица, до чтения данных. Для самопроверки достаточно вывести результат `True` или `False`, без личных путей.

<details>
<summary>Пример и задание</summary>

```python
from pathlib import Path
here = Path.cwd()
print(here.is_dir())
print((here / "cafe_menu.csv").is_file())
```

**Что получится**

`True`, затем `True` в папке практикума с таблицей или `False` в другой папке без неё.

**Попробуй сам.** Как проверить существование файла в папке data внутри текущей?

<details>
<summary>Сверить ответ</summary>

Собери путь по частям. Выражение `(here / "data" / "cafe_menu.csv").is_file()` проверяет, есть ли там такой файл.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 03 →](#lesson-03)

<a name="lesson-03"></a>

## 03. Переменные, числа и текст

### Почему число выглядит правильно, но не складывается?

[Python 3.13 ↗](https://docs.python.org/3.13/library/functions.html#type) · **Ctrl+F** `type(object`

Кавычки скрывают важное различие. Сумма строк соединяет их, а сумма чисел выполняет арифметику. Уточни тип у исходной величины до преобразования.

<details>
<summary>Пример и задание</summary>

```python
a = "18"
print(type(a).__name__)
print(a + "2")
print(int(a) + 2)
```

**Что получится**

```text
str
182
20
```

**Попробуй сам.** Вместо 18 запиши строку `"18.5"`. Что поправить для сложения?

<details>
<summary>Сверить ответ</summary>

Вместо `int(a)` вызови `float(a)`. Для нового значения получишь 20.5. Прямое преобразование такой строки в int вызывает ValueError.

</details>

</details>

### Как прочитать цену с запятой и пробелом?

[Python 3.13 ↗](https://docs.python.org/3.13/library/stdtypes.html#str.replace) · **Ctrl+F** `str.replace`

За пробелом может скрываться разделитель тысяч. Удали его, замени десятичную запятую точкой, потом преобразуй строку в число. Убедись, что в твоём файле именно такой формат.

<details>
<summary>Пример и задание</summary>

```python
raw = "1 250,75"
clean = raw.replace(" ", "").replace(",", ".")
print(float(clean) * 2)
```

**Что получится**

```text
2501.5
```

**Попробуй сам.** Что произойдёт, если строка содержит ещё и ₽?

<details>
<summary>Сверить ответ</summary>

Символ валюты помешает преобразованию. Если валюта одна, сначала удали её через `.replace("₽", "")`. Смешанные валюты нужно привести к общим единицам.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 04 →](#lesson-04)

<a name="lesson-04"></a>

## 04. Списки, условия и циклы

### Как перебрать все варианты, включая последний?

[Python 3.13 ↗](https://docs.python.org/3.13/tutorial/controlflow.html#the-range-function) · **Ctrl+F** `end point`

В `range` правая граница исключается. Если задача требует перебрать все размеры от 2 до 5 включительно, поставь 6. Перед сложными расчётами напечатай сам список вариантов.

<details>
<summary>Пример и задание</summary>

```python
choices = list(range(2, 6))
print(choices)
print(sum(choices))
```

**Что получится**

```text
[2, 3, 4, 5]
14
```

**Попробуй сам.** Сделай шаг равным 2. Какие числа останутся?

<details>
<summary>Сверить ответ</summary>

В `range(2, 6, 2)` будут 2 и 4. Следующее число 6 уже совпадает с исключённой границей.

</details>

</details>

### Как пройти по списку и сохранить номера строк?

[Python 3.13 ↗](https://docs.python.org/3.13/library/functions.html#enumerate) · **Ctrl+F** `enumerate(`

Функция `enumerate` возвращает пары из номера и значения. Для ответа с привычной нумерацией можешь указать `start=1`. Если в условии даны собственные ID, используй их.

<details>
<summary>Пример и задание</summary>

```python
points = [7, 9, 5]
for number, value in enumerate(points, start=1):
    if value >= 7:
        print(number, value)
```

**Что получится**

```text
1 7
2 9
```

**Попробуй сам.** Убери `start=1`. Что изменится?

<details>
<summary>Сверить ответ</summary>

Значения останутся 7 и 9, номера станут 0 и 1. Именно так Python нумерует позиции в списке.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 05 →](#lesson-05)

<a name="lesson-05"></a>

## 05. NumPy и расчёт по массиву

### Как применить две разные цены по условию?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.where.html) · **Ctrl+F** `condition`

Представь кассира, которому дают две цены. Для каждого пассажира он выбирает первую при истинном условии и вторую при ложном. Результат имеет по одной цене на пассажира.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np
ages = np.array([14, 18, 19, 16])
fees = np.where(ages < 18, 60, 100)
print(fees.tolist())
print(fees.sum())
```

**Что получится**

```text
[60, 100, 100, 60]
320
```

**Попробуй сам.** Если скидка действует и в 18 лет, какой будет сумма?

<details>
<summary>Сверить ответ</summary>

При `ages <= 18` пассажир 18 лет платит на 40 меньше. Итог 280.

</details>

</details>

### Как получить среднее, когда один результат потерян?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.nanmean.html) · **Ctrl+F** `ignoring NaNs`

Функция `nanmean` считает среднее по известным числам. В ответе покажи, сколько осталось наблюдений. Если пропуски связаны с величиной показателя, такое среднее может быть смещено.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np
x = np.array([6, np.nan, 10])
print(np.count_nonzero(~np.isnan(x)))
print(np.nanmean(x))
```

**Что получится**

```text
2
8.0
```

**Попробуй сам.** Как изменится ответ при замене пропуска нулём?

<details>
<summary>Сверить ответ</summary>

Получится 16 / 3 ≈ 5,33. Мы добавили наблюдение с нулевым результатом. Это подходит, только если нулевое значение действительно известно.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 06 →](#lesson-06)

<a name="lesson-06"></a>

## 06. Оси массива и выбор минимума

### Как выбрать лучший результат в каждой строке?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.min.html) · **Ctrl+F** `axis`

Одна строка соответствует дому, каждый столбец — варианту маршрута. При `axis=1` исчезает измерение маршрутов. На выходе у каждого дома остаётся ровно одно время.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np
x = np.array([[8, 5, 9], [4, 7, 6]])
print(np.min(x, axis=1).tolist())
```

**Что получится**

```text
[5, 4]
```

**Попробуй сам.** Для `axis=0` сколько будет ответов и что они означают?

<details>
<summary>Сверить ответ</summary>

Три минимума по столбцам, `[4, 5, 6]`. Для каждого маршрута выбрали меньшее время среди двух домов.

</details>

</details>

### Как узнать номер лучшего маршрута при равенстве?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.argmin.html) · **Ctrl+F** `first occurrence`

Команда возвращает позицию, причём при равенстве — первую. Если для маршрутов заданы коды, найди их по этим позициям. Для задачи, где нужны все победители, используй сравнение с минимумом.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np
t = np.array([9, 4, 4])
ids = np.array([11, 42, 51])
print(ids[t.argmin()])
print(ids[t == t.min()].tolist())
```

**Что получится**

```text
42
[42, 51]
```

**Попробуй сам.** Переставь маршруты 42 и 51 при тех же временах. Изменится ли минимум?

<details>
<summary>Сверить ответ</summary>

Время останется 4. Первой будет позиция с кодом 51. При выводе всех победителей получишь `[51, 42]`.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 07 →](#lesson-07)

<a name="lesson-07"></a>

## 07. Первая таблица в pandas

### Как прочитать CSV и сохранить нули в начале кода?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.read_csv.html) · **Ctrl+F** `Use str or object`

Код 007 может обозначать магазин. Если превратить его в число, останется 7. В примере `StringIO` даёт pandas прочитать текст как файл, а `dtype` сохраняет коды как текст.

<details>
<summary>Пример и задание</summary>

```python
from io import StringIO
import pandas as pd

text = "shop,orders\n007,3\n012,5"
d = pd.read_csv(StringIO(text), dtype={"shop": str})
print(d["shop"].tolist())
print(d["orders"].sum())
```

**Что получится**

```text
['007', '012']
8
```

**Попробуй сам.** Убери `, dtype={"shop": str}` и снова запусти ячейку. Что будет с общей суммой заказов?

<details>
<summary>Сверить ответ</summary>

Коды превратятся в числа 7 и 12. Заказов по-прежнему 8, но при соединении с другим справочником текстовые коды могут уже не совпасть.

</details>

</details>

### Почему в матрице Excel пропала первая строка?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.read_excel.html) · **Ctrl+F** `no header`

В таблице расстояний данные могут начинаться прямо с первой строки. Создадим для проверки маленькую книгу в памяти через `BytesIO`. При чтении укажем лист по имени и передадим `header=None`, чтобы сохранить оба ряда чисел.

<details>
<summary>Пример и задание</summary>

```python
from io import BytesIO
import pandas as pd

book = BytesIO()
d = pd.DataFrame([[0, 7], [7, 0]])
d.to_excel(book, sheet_name="Пути", index=False,
           header=False)
book.seek(0)
t = pd.read_excel(book, sheet_name="Пути", header=None)
print(t.shape)
print(t.iloc[0, 1])
```

**Что получится**

```text
(2, 2)
7
```

**Попробуй сам.** Только в строке с `read_excel` убери `, header=None`. Как изменятся размер и значение в той же позиции?

<details>
<summary>Сверить ответ</summary>

Получится (1, 2) и 0. Первую строку из двух чисел pandas принял за названия столбцов, поэтому осталась лишь вторая строка исходной матрицы.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 08 →](#lesson-08)

<a name="lesson-08"></a>

## 08. Отбор и проверка строк

### Как выбрать строки по двум условиям и оставить цену?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.DataFrame.loc.html) · **Ctrl+F** `boolean array`

Сначала проверь каждое условие для всех строк. Знак `&` оставит совпадения по обоим условиям сразу. В `loc` после запятой укажи нужный столбец.

<details>
<summary>Пример и задание</summary>

```python
import pandas as pd

d = pd.DataFrame({"city": [1, 1, 2, 1],
                  "area": [38, 40, 56, 61],
                  "price": [84, 92, 130, 141]})
ok = (d["city"] == 1) & (d["area"] >= 40)
print(d.loc[ok, "price"].tolist())
```

**Что получится**

```text
[92, 141]
```

**Попробуй сам.** Поставь `>` вместо `>=` в условии для площади. Какая квартира выпадет из расчёта?

<details>
<summary>Сверить ответ</summary>

Останется `[141]`. Квартира за 92 имеет площадь ровно 40 м², поэтому строгую границу она уже не проходит.

</details>

</details>

### Как удалить строки без цены и сохранить остальные?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.DataFrame.dropna.html) · **Ctrl+F** `subset`

Сначала реши, какие столбцы нужны для ответа. Параметр `subset` задаёт столбцы, в которых pandas будет искать пропуски. Для средней цены отсутствие оценки покупателя не мешает.

<details>
<summary>Пример и задание</summary>

```python
import pandas as pd

d = pd.DataFrame({"price": [90, 150, None],
                  "rating": [5, None, 4]})
paid = d.dropna(subset=["price"])
print(len(paid), paid["price"].mean())
```

**Что получится**

```text
2 120.0
```

**Попробуй сам.** Замени `d.dropna(subset=["price"])` на `d.dropna()`. Сколько цен попадёт в среднее?

<details>
<summary>Сверить ответ</summary>

Останется одна цена, среднее станет 90. У покупки за 150 нет оценки. При проверке всех столбцов эта покупка исчезнет вместе со строкой без цены.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 09 →](#lesson-09)

<a name="lesson-09"></a>

## 09. Группы, связи и конверсия

### Как считать каждого покупателя один раз на этапе?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.core.groupby.DataFrameGroupBy.nunique.html) · **Ctrl+F** `unique elements`

Разбей журнал на группы по действию. Метод `nunique()` посчитает разные значения внутри каждой группы. Двойные скобки в `[["user"]]` сохраняют табличную форму, поэтому результат можно снова читать по строкам и столбцам.

<details>
<summary>Пример и задание</summary>

```python
import pandas as pd

d = pd.DataFrame({"step": ["in", "in", "in", "buy"],
                  "user": [3, 3, 8, 8]})
n = d.groupby("step")[["user"]].nunique()
print(n.loc["in", "user"], n.loc["buy", "user"])
```

**Что получится**

```text
2 1
```

**Попробуй сам.** Замени `nunique()` на `count()`. Что тогда покажет столбец для входов?

<details>
<summary>Сверить ответ</summary>

Получишь 3 входа и 1 покупку. Метод `count()` считает заполненные записи. Пользователь 3 вошёл дважды, но для расчёта доли людей его нужно учитывать один раз.

</details>

</details>

### Как соединить таблицы и заметить пропавший город?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.DataFrame.merge.html) · **Ctrl+F** `many_to_one`

У нескольких квартир может быть один код города. Проверка `validate="m:1"` требует, чтобы в справочнике справа код встретился максимум один раз. Режим `left` оставляет квартиры без пары, так что их можно посчитать.

<details>
<summary>Пример и задание</summary>

```python
import pandas as pd

a = pd.DataFrame({"city": [2, 2, 5]})
b = pd.DataFrame({"city": [2], "x": [40]})
z = a.merge(b, on="city", how="left", validate="m:1")
print(len(z), z["x"].isna().sum())
```

**Что получится**

```text
3 1
```

**Попробуй сам.** Замени `how="left"` на `how="inner"`. Куда делась квартира из города 5?

<details>
<summary>Сверить ответ</summary>

Вывод станет 2 0. Во второй таблице есть только город 2. При `inner` остаются лишь совпавшие строки, поэтому квартира без координат целиком выпадает из результата.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 10 →](#lesson-10)

<a name="lesson-10"></a>

## 10. Карта цен в Matplotlib

### Как поставить города на карту и показать цену цветом?

[Matplotlib 3.11.2 ↗](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.scatter.html) · **Ctrl+F** `cmap`

Передай в `scatter` координаты X и Y в одинаковом порядке. В `c` укажи цены в том же порядке, а в `s` площадь маркера в квадратных типографских пунктах. У `viridis` большие значения светлее.

<details>
<summary>Пример и задание</summary>

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(5, 3), layout="constrained")
dots = ax.scatter([0, 2, 4], [1, 3, 1],
                  c=[4, 9, 6], cmap="viridis", s=95)
ax.set(xlabel="X", ylabel="Y", aspect="equal")
ax.margins(0.10)
fig.colorbar(dots, ax=ax, label="Млн монет")
plt.show()
```

**Что получится**

Три точки образуют треугольник. Верхняя точка в (2, 3) самая светлая, её цена равна 9 млн монет.

**Попробуй сам.** Замени `c=[4, 9, 6]` на `c=[9, 4, 6]`. Изменится ли положение точек?

<details>
<summary>Сверить ответ</summary>

Координаты не изменятся. Самая высокая цена теперь у левой точки в (0, 1), поэтому именно она станет самой светлой.

</details>

</details>

### Как подписать цветовую шкалу и перенести её вниз?

[Matplotlib 3.11.2 ↗](https://matplotlib.org/stable/api/_as_gen/matplotlib.figure.Figure.colorbar.html) · **Ctrl+F** `orientation`

Сохрани результат `scatter` под именем `dots`. Передай его в `fig.colorbar`, чтобы шкала повторила соответствие цветов и чисел на рисунке. С помощью `label` укажи, что измерялось и в каких единицах.

<details>
<summary>Пример и задание</summary>

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(5, 3), layout="constrained")
dots = ax.scatter([1, 2, 3], [3, 1, 2],
                  c=[10, 25, 30], s=85)
ax.set(xlabel="X", ylabel="Y")
ax.margins(0.10)
fig.colorbar(dots, ax=ax, orientation="horizontal",
             label="Время в пути, мин")
plt.show()
```

**Что получится**

Под графиком появится горизонтальная шкала от 10 до 30 минут. Точка в (2, 1) соответствует 25 минутам.

**Попробуй сам.** Поменяй `horizontal` на `vertical`. Что изменится в числах и положении шкалы?

<details>
<summary>Сверить ответ</summary>

Шкала переместится вправо и станет вертикальной. Времена и цвета точек останутся прежними, поскольку данные и способ окраски те же.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 11 →](#lesson-11)

<a name="lesson-11"></a>

## 11. Среднее, медиана и разброс

### Как найти нижний и верхний квартили?

[NumPy 2.5 ↗](https://numpy.org/doc/stable/reference/generated/numpy.quantile.html) · **Ctrl+F** `linear`

Подай список измерений и две доли от 0 до 1. Вызов `np.quantile` вернёт границы центральной половины распределения. Вычти нижний квартиль из верхнего, чтобы измерить разброс этой части данных.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np

x = [3, 5, 7, 9, 25]
low, high = np.quantile(x, [0.25, 0.75])
print(low, high, high - low)
```

**Что получится**

```text
5.0 9.0 4.0
```

**Попробуй сам.** Замени последнее значение 25 на 250. Изменится ли межквартильный размах?

<details>
<summary>Сверить ответ</summary>

Он останется равным 4. Здесь при стандартном способе расчёта квартили занимают второе и четвёртое места в ряду из пяти чисел. Самое большое значение осталось на пятом месте.

</details>

</details>

### Почему стандартное отклонение получается разным?

[NumPy 2.5 ↗](https://numpy.org/doc/stable/reference/generated/numpy.std.html) · **Ctrl+F** `ddof`

Стандартное отклонение возвращает разброс в исходных единицах, например в минутах. В NumPy сумма квадратов отклонений делится на `N - ddof`, а затем берётся корень. Для описания всего набора используй `ddof=0`, для корня из исправленной выборочной дисперсии — `ddof=1`.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np

minutes = np.array([2, 4, 6])
print(round(np.std(minutes, ddof=0), 2))
print(round(np.std(minutes, ddof=1), 2))
```

**Что получится**

```text
1.63
2.0
```

**Попробуй сам.** Прибавь к каждому времени 10 минут, заменив массив на `[12, 14, 16]`. Как изменятся оба результата?

<details>
<summary>Сверить ответ</summary>

Оба останутся прежними. Среднее тоже увеличится на 10 минут, поэтому отклонения от него по-прежнему равны −2, 0 и 2. Сумма квадратов равна 8, а делители равны 3 и 2.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 12 →](#lesson-12)

<a name="lesson-12"></a>

## 12. Корреляция и парадокс Симпсона

### Почему при расчёте корреляции важны метки строк?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.Series.corr.html) · **Ctrl+F** `aligned internally`

Пусть индекс обозначает номер города. Метод `Series.corr` сначала сопоставит два ряда по этим номерам. Только потом он вычислит коэффициент Пирсона для получившихся пар.

<details>
<summary>Пример и задание</summary>

```python
import pandas as pd

x = pd.Series([1, 2, 3], index=[10, 20, 30])
y = pd.Series([4, 6, 8], index=[30, 20, 10])
print(round(x.corr(y), 2))
```

**Что получится**

```text
-1.0
```

**Попробуй сам.** Переставь только метки `y` в порядок `[10, 20, 30]`, сохранив числа 4, 6, 8. Какой знак получишь?

<details>
<summary>Сверить ответ</summary>

Теперь коэффициент равен +1. Для исходных меток пары были (1, 8), (2, 6), (3, 4). Переназначив номера вручную, мы изменили сами пары. В настоящей задаче сверяй идентификаторы с исходной таблицей.

</details>

</details>

### Как сравнить связь по группам и по всей таблице?

[pandas 2.3.3 ↗](https://pandas.pydata.org/pandas-docs/version/2.3.3/reference/api/pandas.core.groupby.DataFrameGroupBy.corr.html) · **Ctrl+F** `pairwise correlation`

Сначала вычисли корреляцию на всех строках. Затем `groupby` разделит наблюдения по классам, а `corr()` построит таблицу связей внутри каждого. В результате `loc` находит нужную строку по паре из названия класса и признака.

<details>
<summary>Пример и задание</summary>

```python
import pandas as pd

d = pd.DataFrame({"group": ["A"]*3 + ["B"]*3,
                  "x": [1, 2, 3, 5, 6, 7],
                  "y": [6, 7, 8, 1, 2, 3]})
print(round(d["x"].corr(d["y"]), 3))
r = d.groupby("group")[["x", "y"]].corr()
print(r.loc[("A", "x"), "y"], r.loc[("B", "x"), "y"])
```

**Что получится**

```text
-0.763
1.0 1.0
```

**Попробуй сам.** Подними последние три значения `y` на 9, чтобы получилось `[6, 7, 8, 10, 11, 12]`. Что теперь покажут коэффициенты?

<details>
<summary>Сверить ответ</summary>

Все три коэффициента станут равны +1. Внутри классов шаги остались прежними, зато теперь во всех шести строках действует одно правило `y = x + 5`. До изменения более высокие X второго класса сочетались с низкими Y.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 13 →](#lesson-13)

<a name="lesson-13"></a>

## 13. Гипотезы и A/B-тест

### Как проверить, различаются ли две конверсии?

[statsmodels ↗](https://www.statsmodels.org/stable/generated/statsmodels.stats.proportion.proportions_ztest.html) · **Ctrl+F** `number of successes`

В `count` укажи, сколько человек перешли на карточку, а в `nobs` укажи размеры двух независимых групп в том же порядке. В группе B перешли 48 из 300 человек, в A перешли 30 из 300. Сначала печатаем z для разности B − A, затем двустороннее p-значение.

<details>
<summary>Пример и задание</summary>

```python
from statsmodels.stats.proportion import proportions_ztest

clicks = [48, 30]
sizes = [300, 300]
z, p = proportions_ztest(clicks, sizes)
print(round(z, 3), round(p, 4))
```

**Что получится**

```text
2.185 0.0289
```

**Попробуй сам.** Поменяй `[48, 30]` на `[30, 48]`. Что изменится при заранее выбранном уровне значимости 5%?

<details>
<summary>Сверить ответ</summary>

Получишь −2,185 и 0,0289. Знак разности поменялся, а её величина по модулю осталась прежней. В обоих случаях p меньше 0,05, поэтому отвергаем гипотезу о равных конверсиях.

</details>

</details>

### Как сравнить среднюю выручку на пользователя?

[SciPy ↗](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_ind.html) · **Ctrl+F** `equal_var`

Каждое число в списке показывает выручку в рублях от одного пользователя за весь тест. Для двух независимых групп параметр `equal_var=False` включает t-тест Уэлча, который допускает разный разброс в группах. В таком маленьком примере для интерпретации p особенно важно, чтобы распределения в группах были близки к нормальным.

<details>
<summary>Пример и задание</summary>

```python
from scipy.stats import ttest_ind

a = [80, 90, 100, 110, 120]
b = [110, 120, 130, 140, 150]
test = ttest_ind(b, a, equal_var=False)
print(round(test.pvalue, 4))
```

**Что получится**

```text
0.0171
```

**Попробуй сам.** Замени b на `[30, 80, 130, 180, 230]`. Средняя выручка группы B по-прежнему равна 130 ₽. Как изменится вывод при уровне значимости 5%?

<details>
<summary>Сверить ответ</summary>

Получишь p = 0,4489 вместо 0,0171. Разница средних осталась равной 30 ₽, но разброс в B стал больше. Теперь оснований отвергнуть гипотезу о равенстве средних недостаточно.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 14 →](#lesson-14)

<a name="lesson-14"></a>

## 14. Регрессия и проверка прогноза

### Как получить уравнение прямой из OLS?

[statsmodels ↗](https://www.statsmodels.org/stable/generated/statsmodels.regression.linear_model.OLS.html) · **Ctrl+F** `An intercept`

Слово `intercept` обозначает свободный член. В OLS первым передай время доставки в минутах, вторым передай расстояние в километрах со столбцом единиц от `add_constant`. После `fit()` в `params` лежат свободный член и наклон прямой.

<details>
<summary>Пример и задание</summary>

```python
import statsmodels.api as sm

km = [1, 2, 3, 4]
minutes = [9, 13, 16, 22]
model = sm.OLS(minutes, sm.add_constant(km)).fit()
print(model.params.round(2))
print(round(model.rsquared, 3))
```

**Что получится**

```text
[4.5 4.2]
0.98
```

**Попробуй сам.** Добавь к каждому времени пять минут на упаковку. Замени `minutes` на `[14, 18, 21, 27]`. Какие числа останутся прежними?

<details>
<summary>Сверить ответ</summary>

Получишь прямую 9,5 + 4,2 × км и R² = 0,98. Каждая точка поднялась на пять минут, поэтому вырос только свободный член. Наклон, остатки и доля объяснённого разброса сохранились.

</details>

</details>

### Как узнать, какой прогноз точнее по RMSE?

[statsmodels ↗](https://www.statsmodels.org/stable/generated/statsmodels.tools.eval_measures.rmse.html) · **Ctrl+F** `Root mean squared error`

В `x1` и `x2` передай фактическое время доставки и прогноз для тех же заказов в том же порядке. Первая функция считает среднюю абсолютную ошибку MAE, вторая считает корень из среднего квадрата ошибок RMSE. Здесь обе ошибки измеряются в минутах.

<details>
<summary>Пример и задание</summary>

```python
from statsmodels.tools.eval_measures import meanabs, rmse

actual = [10, 14, 18, 22]
forecast = [10, 14, 18, 30]
print(meanabs(actual, forecast), rmse(actual, forecast))
```

**Что получится**

```text
2.0 4.0
```

**Попробуй сам.** Замени `forecast` на `[12, 16, 20, 24]`. Сравни один промах на 8 минут с четырьмя промахами по 2 минуты.

<details>
<summary>Сверить ответ</summary>

Получишь 2,0 и 2,0. Сумма абсолютных ошибок по-прежнему равна 8, а сумма квадратов снизилась с 64 до 16. По MAE прогнозы равны, по RMSE второй точнее.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 15 →](#lesson-15)

<a name="lesson-15"></a>

## 15. Вероятность и ожидание

### Как перебрать все пары времени ожидания?

[Python ↗](https://docs.python.org/3/library/itertools.html#itertools.product) · **Ctrl+F** `Cartesian product`

Функция `product` соединяет каждое время ожидания автобуса с каждым временем ожидания поезда. Здесь ожидания независимы, а все целые значения каждого ожидания равновероятны. Поэтому можно разделить число подходящих пар на число всех пар и сократить дробь через `Fraction`.

<details>
<summary>Пример и задание</summary>

```python
from itertools import product
from fractions import Fraction

pairs = list(product([1, 2, 3, 4], [1, 2, 3]))
good = [(x, y) for x, y in pairs if x + y <= 4]
print(len(good), len(pairs), Fraction(len(good), len(pairs)))
```

**Что получится**

```text
6 12 1/2
```

**Попробуй сам.** Замени `<=` на `<`. Сколько пар исчезнет, если ждать нужно строго меньше четырёх минут?

<details>
<summary>Сверить ответ</summary>

Останутся 3 пары из 12, вероятность равна 1/4. Пары (1, 3), (2, 2) и (3, 1) больше не подходят, потому что у каждой сумма равна четырём.

</details>

</details>

### Как вычислить среднее опоздание с учётом вероятностей?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.average.html) · **Ctrl+F** `weights`

В первый список запиши варианты опоздания в минутах. В `weights` передай вероятность каждого варианта в том же порядке. Проверь, что вероятности в сумме дают 1, поскольку функция сама делит результат на сумму весов и ты можешь не заметить ошибку.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np

delay = [0, 5, 20]
probabilities = [0.5, 0.4, 0.1]
print(np.average(delay, weights=probabilities))
```

**Что получится**

```text
4.0
```

**Попробуй сам.** Замени вероятности на `[0.5, 0.3, 0.2]`. Вероятность прийти вовремя осталась равной 50%. Изменится ли среднее опоздание?

<details>
<summary>Сверить ответ</summary>

Среднее вырастет с 4 до 5,5 минуты. Вероятность опоздать на 20 минут выросла с 10 до 20%, а вероятность опоздать на 5 минут снизилась с 40 до 30%. Прибавка равна 0,1 × (20 − 5) = 1,5 минуты.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 16 →](#lesson-16)

<a name="lesson-16"></a>

## 16. P&L и максимум прибыли

### Как посчитать валовую прибыль от двух видов наборов?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.dot.html) · **Ctrl+F** `inner product`

Для двух одномерных списков `dot` попарно перемножает числа и складывает результаты. Для каждого товара укажи количество проданных штук (`sold`), цену (`price`) и себестоимость единицы (`cost`) в одном и том же порядке. Из выручки вычти себестоимость проданных наборов, чтобы получить валовую прибыль.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np

sold = [30, 20]
price = [150, 200]
cost = [90, 140]
revenue = np.dot(sold, price)
cogs = np.dot(sold, cost)
print(revenue, cogs, revenue - cogs)
```

**Что получится**

```text
8500 5500 3000
```

**Попробуй сам.** Замени `cost` на `[90, 150]`. Как рост себестоимости второго набора отразится на выручке и валовой прибыли?

<details>
<summary>Сверить ответ</summary>

Выручка останется равной 8 500 ₽. Себестоимость продаж вырастет до 5 700 ₽, а валовая прибыль снизится до 2 800 ₽. На каждый из 20 наборов второго вида ушло на 10 ₽ больше.

</details>

</details>

### Как выбрать цену с наибольшей прибылью?

[Python ↗](https://docs.python.org/3/builtins/functions.html#max) · **Ctrl+F** `largest item`

В `key` передай имя функции `profit` без скобок. Функция `max` сравнит цены по прибыли и вернёт саму цену, поэтому прибыль по ней вычисляем ещё раз. В `np.arange` правая граница исключается, и последнее допустимое значение здесь равно 200 ₽.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np

def profit(price):
    sales = 400 - 2 * price
    return (price - 100) * sales - 2000

prices = np.arange(100, 201)
best = max(prices, key=profit)
print(best, profit(best))
```

**Что получится**

```text
150 3000
```

**Попробуй сам.** У продавца появилось ограничение на цену до 140 ₽ включительно. Замени `np.arange(100, 201)` на `np.arange(100, 141)`. Где теперь максимум?

<details>
<summary>Сверить ответ</summary>

Лучшая допустимая цена равна 140 ₽, прибыль составит 2 800 ₽. На участке от 100 до 140 ₽ прибыль растёт, а прежняя лучшая цена 150 ₽ уже недоступна.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 17 →](#lesson-17)

<a name="lesson-17"></a>

## 17. Как оформить и сдать ответ

### Как вывести долю с подписью и верной точностью?

[Python 3.13 ↗](https://docs.python.org/3.13/tutorial/inputoutput.html#formatted-string-literals) · **Ctrl+F** `Formatted String Literals`

В f-строке выражение в фигурных скобках вычисляется. Формат `.1%` превращает долю в проценты и выводит один знак после запятой. Не умножай на 100 второй раз.

<details>
<summary>Пример и задание</summary>

```python
paid, total = 13, 40
print(f"Купили {paid} из {total}. Доля {paid/total:.1%}")
```

**Что получится**

Купили 13 из 40. Доля 32.5%

**Попробуй сам.** Выведи два знака после запятой, не меняя исходные числа.

<details>
<summary>Сверить ответ</summary>

С форматом `.2%` увидишь 32.50%. Само значение отношения остаётся 0.325.

</details>

</details>

### Как сохранить график, не обрезав подписи?

[Matplotlib ↗](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.savefig.html) · **Ctrl+F** `bbox_inches`

Дай рисунку название, подпиши ось и сохрани с `bbox_inches="tight"`. Открой результат и проверь подписи вручную. Здесь файл остаётся в памяти, поэтому пример можно повторять без перезаписи файлов.

<details>
<summary>Пример и задание</summary>

```python
from io import BytesIO
import matplotlib.pyplot as plt
fig, ax = plt.subplots(figsize=(4, 2))
ax.bar(["A", "B"], [6, 9])
ax.set(title="Покупатели по группам", ylabel="Покупатели, чел.")
buffer = BytesIO()
fig.savefig(buffer, format="png", bbox_inches="tight")
print(buffer.tell() > 0)
plt.show()
```

**Что получится**

`True` и диаграмма с двумя столбцами, 6 и 9 человек.

**Попробуй сам.** Как сохранить готовый график в PDF на своём компьютере?

<details>
<summary>Сверить ответ</summary>

Выбери новое имя и вызови `fig.savefig("chart.pdf", bbox_inches="tight")`. После экспорта проверь график. Сдавай в формате из условия.

</details>

</details>

[↑ Оглавление](#contents) · [Урок 18 →](#lesson-18)

<a name="lesson-18"></a>

## 18. Пробный тур и разбор ошибок

### Как отличить ошибку от округления?

[Python 3.13 ↗](https://docs.python.org/3.13/library/math.html#math.isclose) · **Ctrl+F** `math.isclose`

Дробные числа могут храниться с очень маленькой погрешностью. Для сравнения с эталоном укажи обоснованный допуск. Сначала проверь единицы, формулу и размер выборки.

<details>
<summary>Пример и задание</summary>

```python
import math
x = 0.1 + 0.2
print(x == 0.3)
print(math.isclose(x, 0.3, rel_tol=0, abs_tol=1e-9))
```

**Что получится**

```text
False
True
```

**Попробуй сам.** Сравни 0.31 и 0.3 при том же допуске. Будет ли это округлением в пределах допуска?

<details>
<summary>Сверить ответ</summary>

Получится `False`. Разность 0.01 намного больше 0.000000001. Проверь вычисления, не подгоняй точность под результат.

</details>

</details>

### Как проверить сразу несколько вычисленных ответов?

[NumPy ↗](https://numpy.org/doc/stable/reference/generated/numpy.array_equal.html) · **Ctrl+F** `Same shape`

Когда ответы должны совпасть точно, `array_equal` проверяет и форму, и значения в соответствующих позициях. Перед проверкой установи одинаковый порядок групп. Для приближённых чисел пригодится `np.allclose` с обоснованным допуском.

<details>
<summary>Пример и задание</summary>

```python
import numpy as np
x = np.array([6, 7, 8])
y = np.array([8, 7, 6])
print(x.sum() == y.sum())
print(np.array_equal(x, y))
```

**Что получится**

```text
True
False
```

**Попробуй сам.** Если числа по группам переставлены, достаточно ли сравнить суммы?

<details>
<summary>Сверить ответ</summary>

Нет. Сумма равна 21 в обоих случаях, но первая и третья группы различаются. Сравни числа после сопоставления по названиям групп.

</details>

</details>

[↑ Оглавление](#contents)

---

[На главную](README.md) · [Открыть тетрадь](practice/06_Manuals.ipynb)
