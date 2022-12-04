<p align="center">
 <img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/banner.jpg" alt="Баннер"/>
</p>

**<p align="center"> <a href="https://github.com/DEViantUA/EnkaNetworkCard/wiki/EnkaNetworkCard-EN">English version</a> | <a href="https://github.com/DEViantUA/EnkaNetworkCard/tree/main/Example">Примеры</a>  | <a href = "https://discord.gg/SJ3d9x4e"> Discord <a> </p>**

# EnkaNetworkCard
Оболочка для [EnkaNetwork.py](https://github.com/mrwan200/EnkaNetwork.py) для создания карточек персонажей в Python.

## Навигация
* Установка
* Зависимости
* Запуск в асинхрон
* Исправление ошибки async
* ENC
* Классы/Методы/Аргументы и их описание.
* Поддерживаемые языки
* Демонстрация результатов

## Установка:

### Синхронная версия:
```
pip install enkanetworkcard
```

### Асинхронная версия:
```
pip install aioenkanetworkcard
```

### Зависимости:
  Зависимости, которые необходимо установить для работы библиотеки:
  * Pillow
  * requests
  * io
  * math
  * threading
  * datetime
  * random
  * enkanetwork
  * logging

## Запуск:
``` python
from enkanetworkcard import encbanner
import asyncio

ENC = encbanner.EnkaGenshinGeneration() 
encR = asyncio.run(client.enc(uids = "811455610"))
result = ENC.start(encR encR)
print(result)

```
## Запуск в асинхрон:

``` python
from aioenkanetworkcard import enkbanner
import asyncio

async def card():
    ENC = encbanner.EnkaGenshinGeneration()
    encR = await client.enc(uids = "811455610")
    return await ENC.start(enc = encR)
result = asyncio.run(card()) 

print(result)
```
_Спасибо за пример и совет: [Gaurav Mandal](https://github.com/GauravM512)_

## Исправления ошибки с async:
Windows могут столкнуться с ошибкой: ```RuntimeError: Event loop isclosed```, если это произойдет, то вы должны установить переменную ```FIX_ASYNCIO_WIN = True```

### Example
``` python 
from enkanetworkcard import encbanner

ENC = encbanner.EnkaGenshinGeneration() 
ENC.FIX_ASYNCIO_WIN = True
```

## ENC:
```enc``` - Асинхронная функция для получения информации от enkanetwork.py и оформления ее в нужном формате.
### Example
``` python
from enkanetworkcard import encbanner
import asyncio
ENC = encbanner.EnkaGenshinGeneration() 
encR = asyncio.run(client.enc(uids = "811455610"))
```

## Получить витрину персонажей:
```profile``` - Полезная функция для разработчиков ботов. Получайте информацию о персонажах из витрины, для их дальнейшего использования.

### Пример
``` python
from enkanetworkcard import encbanner
import asyncio

ENC = encbanner.EnkaGenshinGeneration()
encR = asyncio.run(client.enc(uids = "811455610"))
resultProfile = ENC.profile(enc = encR, image = False)
result = ENC.start(enc = encR, name = resultProfile["charactersArg"])

print(result)
```
Функция: ```profile``` возвращает: ```characters```, ```charactersArg```, ```img```
- ```characters``` - Информация о персонажах.
- ```charactersArg``` - Список имен персонажей, для их дальнейшего использования в ```start()```
- ```img``` - Сгенерированное изображение витрины.

## Классы/Методы/Аргументы и их описание.:
Основный класс: <code>EnkaGenshinGeneration</code> содержит следующие аргументы: <code>lang</code>,<code>img</code>,<code>charterImg</code>,<code>name</code>,<code>adapt</code>,<code>randomImg</code>,<code>hide</code>,<code>dowload</code>,<code>namecard</code>,<code>splash</code>

### Описание аргументов класса:
* <code>lang</code> - Для изменения языка, поддерживаемые языки можно найти ниже (По умолчанию Русский)
* Значение: str
* Example str: ```EnkaGenshinGeneration(lang = "en")```
-----
* <code>img</code> - Задает ваше изображение для баннеров.
* Значение str: Ссылка на изображение или путь к файлу.
* Значение PIL.ImageFile: изображение открытое с помощью Image.open()
* Значение list: Ссылка на изображение, путь к файлу либо PIL.ImageFile
* Пример str путь к файлу: ```EnkaGenshinGeneration(img = "img.png")```
* Пример str ссылка на изображение: ```EnkaGenshinGeneration(img = "https//...image.png")```
* Пример PIL.ImageFile: ```EnkaGenshinGeneration(img = Image.open("img.png"))```
* Пример list: ```EnkaGenshinGeneration(img = [Image.open("img.png"), "img.png", "https//...image.png"])``` - list работает только с аргументом: ```randomImg```.
-----
* <code>charterImg</code> - Установите каждому персонажу персональное изображение
* Значение dict - Работает со всеми значениями из <code>img</code> кроме list
* Пример dict: ```EnkaGenshinGeneration(charterImg = {"Кли": Image.open("img.png"), "Альбедо": "img.png", "Сяо": "https//...image.png"})```
-----
* <code>name</code> - Нужен, если вы хотите получить определенных персонажей.
* Значение: str
* Пример str для одного персонажа: ```EnkaGenshinGeneration(name = "Klee")```
* Пример str для двух и больше персонажей: ```EnkaGenshinGeneration(name = "Klee, Albedo, ...")```
-----
* <code>adapt</code> - Адаптирует фон под пользовательское изображения.
* Значение: bool
* Пример bool: ```EnkaGenshinGeneration(img = "img.png", adapt = True)```
-----
* <code>randomImg</code> - Случайный выбор изображения из списка аргумента: <code>img</code> .
* Значение: bool
* Пример bool: ```EnkaGenshinGeneration(img = [Image.open("img.png"), "img.png"], randomImg = True)``` - Если аргумент <code>img</code> не список, то данный аргумент игнорируется.
-----
* <code>hide</code> - Прячет UID на карточке персонажа.
* Значение: bool
* Пример bool: ```EnkaGenshinGeneration(hide = True)```
-----
* <code>dowload</code> - вернет результат обработки в формате PIL.ImageFile если параметр не задан, возвращается None, а результат сохраняется в каталог в папку: ```EnkaImg```)
* Значение: bool
* Пример bool: ```EnkaGenshinGeneration(dowload = True)```
-----
* <code>namecard</code> - Заменяет фон изображения карты игрока изображениями персонажей. (Используется только для второго шаблона.)
* Значение: bool
* Пример bool: ```EnkaGenshinGeneration(dowload = True)```
-----
* <code>splash</code> - Отображает сплеш-арты персонажей в костюмах
* Values: bool
* Example bool: ```EnkaGenshinGeneration(splash= True)```

-----
Основная функция класса: <code>start</code> принимает аргумент ```enc```,```template``` и ```name```.
### Описание аргументов функции:
* ```enc``` - The result returned by EnkaGenshinGeneration().enc()
* ```encR = async.run(EnkaGenshinGeneration().enc(uids = 757562748))```
* ```EnkaGenshinGeneration().start(enc = encR)```

-----
* ```template``` - Изменяет шаблон карты персонажа.
* Значение: int
* Пример int: ```EnkaGenshinGeneration().start(uids = ..., template = 2)```
-----
* <code>name</code> - Нужен, если вы хотите получить определенных персонажей.
* Значение: str
* Пример str для одного персонажа: ```EnkaGenshinGeneration(name = "Klee")```
* Пример str для двух и больше персонажей: ```EnkaGenshinGeneration(name = "Klee, Albedo, ...")```

Дополнительная функция класса: <code>profile</code> принимает ```enc```, ```image``` аргументы.
* ```enc``` - Результат, возвращаемый EnkaGenshinGeneration().enc()
* ```encR = async.run(EnkaGenshinGeneration().enc(uids = 757562748))```
* ```EnkaGenshinGeneration().profile(enc = encR)```
-----
* ```image``` - Создайте изображение витрины. (True по умолчанию)
* Значение: bool
* Пример bool: ```EnkaGenshinGeneration().profile(uid = 757562748б, image = False)```


## Поддерживаемые языки
| Язык|  Код | Язык |  Код |
|-------------|---------|-------------|---------|
|  English    |     en  |  русский    |     ru  |
|  Tiếng Việt |     vi  |  ไทย        |     th  |
|  português  |     pt  | 한국어      |     kr  |
|  日本語      |     jp  | 中文        |     zh  |
|  中文        |     zh  | Indonesian |     id  |
|  français   |     fr  | español    |     es  |
|  deutsch    |     de  | Taiwan     |    cht  |
|  Chinese    |    chs  |      |      |

## Демонстрация результатов:

### Результат пользовательских изображений с адаптацией. (template= 1)
<img src= "https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example1.png" width='300' alt="Example1"/> <img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example2.png" width='300' alt="Example2"/>  
### Обычный результат. (template = 1)
<img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example3.png" width='300' alt="Example3"/> <img src= "https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example4.png"  width='300' alt="Example4"/>

### Результат пользовательских изображений с адаптацией (template= 2).
<img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example5.png.png" width='300' alt="namecard = True"/> <img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example6.png.png" width='300' alt="namecard = False"/> 

### Обычный результат. (template= 2).
<img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example8.png.png" width='300' alt="namecard = True"/> <img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example7.png.png" width='300' alt="namecard = False"/>  
