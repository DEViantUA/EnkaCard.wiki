<p align="center">
 <img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/banner.jpg" alt="Баннер"/>
</p>

# EnkaNetworkCard
Оболочка для [EnkaNetwork.py](https://github.com/mrwan200/EnkaNetwork.py) для создания карточек персонажей в Python.

## Навигация
* Установка
* Зависимости
* Запуск
* Классы/Методы/Аргументы и их описание.
* Поддерживаемые языки
* Демонстрация результатов

## Установка:

```
pip install enkanetworkcard
```
Або скопируйте данный репозиторий.

### Зависимости:
  Зависимости, которые необходимо установить для работы библиотеки:
  * googletrans-3.1.0a0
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

ENC = encbanner.EnkaGenshinGeneration() 

result = ENC.start(uids = 724281429)

print(result)

```

## Классы/Методы/Аргументы и их описание.:
Основный класс: <code>EnkaGenshinGeneration</code> содержит следующие аргументы: <code>lang</code>,<code>img</code>,<code>charterImg</code>,<code>name</code>,<code>adapt</code>,<code>randomImg</code>,<code>hide</code>,<code>dowload</code>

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
* <code>name</code> - Needed if you want to get certain characters.
* Значение: str
* Example str one character: ```EnkaGenshinGeneration(name = "Klee")```
* Example str two or more characters: ```EnkaGenshinGeneration(name = "Klee, Albedo, ...")```
-----
* <code>adapt</code> - Adapt background to custom image.
* Значение: bool
* Example bool: ```EnkaGenshinGeneration(img = "img.png", adapt = True)```
-----
* <code>randomImg</code> - Random selection of custom images from the list.
* Значение: bool
* Example bool: ```EnkaGenshinGeneration(img = [Image.open("img.png"), "img.png"], randomImg = True)``` - If img is not a list, then randomImg is ignored.
-----
* <code>hide</code> - Hide the UID on the character card.
* Значение: bool
* Example bool: ```EnkaGenshinGeneration(hide = True)```
-----
* <code>dowload</code> - Will return ready images for further work with them. (If not specified, then the finished results will be saved in the directory of the executable file in the folder and return None: ```EnkaImg```)
* Значение: bool
* Example bool: ```EnkaGenshinGeneration(dowload = True)```
-----
The main function of the class: <code>start</code> takes a ```uids``` argument
### Function argument description::
* ```uids``` - Game UID in the game Genshin Impact.
* Значение: int, str
* Example int: ```EnkaGenshinGeneration().start(uids = 757562748)```
* Example str one UID: ```EnkaGenshinGeneration().start(uids = "757562748")```
* Example str two or more UID: ```EnkaGenshinGeneration().start(uids = "757562748,544523587,874385763")```


## Поддерживаемые языки
| Languege    |  Code   |
|-------------|---------|
|  English    |     en  |
|  русский    |     ru  |
|  Tiếng Việt |     vi  |
|  ไทย        |     th  |
|  português  |     pt  |
|  한국어      |     kr  |
|  日本語      |     jp  |
|  中文        |     zh  |
|  Indonesian |     id  |
|  français   |     fr  |
|  español    |     es  |
|  deutsch    |     de  |
|  Taiwan     |    cht  |
|  Chinese    |    chs  |

## Демонстрация результатов:

### Результат пользовательских изображений с адаптацией..
<img src= "https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example1.png" width='300' alt="Example1"/> <img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example2.png" width='300' alt="Example2"/>  
### Обычный результат.
<img src="https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example3.png" width='300' alt="Example3"/> <img src= "https://raw.githubusercontent.com/DEViantUA/EnkaNetworkCard/main/img/Example4.png"  width='300' alt="Example4"/> 
