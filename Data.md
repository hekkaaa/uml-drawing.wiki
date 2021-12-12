# Формат сохранения данных:
- Бинарный файл

***

# Библиотека API:
## Методы:

- `CreateProj()` - Создает экземпляр класса для хранения элементов.
- `LoadProject()` - Загружает проект с файла.
- `SaveProject()` - сохранение проекта.
***

## Подробнее о методах:
### `CreateProj()` [NOstatic]
- `CreateProj(string nameprodject)` - Создает экземпляр класса `LiveData`. Заполняет поле `nameprodject` переданным string значением и добавляет в поле `_liveDataProjects` переданный объект, предварительно приводя его к типу **LiveDataElem**. [**public**, return **LiveData**]

### `LoadProject(string nameproject)` [NOstatic]
Обращается внутренней "_магии_" BlackBox, конкретно к **WorkData.Load(string namefile)** прокидывая ему имя проекта которое хочет загрузить. Возвращает уже готовый **LiveData** экземпляр с загруженными полями и элементами.
**Имеет Exception:** FileNotFoundException, InvalidOperationException, DirectoryNotFoundException.
[**public**, return **LiveData** or **Exception**]

###  `SaveProject(string nameproject, LiveData obj)` [NOstatic]
Обращается к **WorkJson.SaveJson(nameproject, obj)** передавая имя проекта и объект **LiveData **. Файла далее сохраняется в UML бинарным файлом по имени проекта. 
**Имеет Exception:** DirectoryNotFoundException, Exception.
[**public**, return **bool** or **Exception**]


***

# Библиотека BlackBOX
Содержит классы для хранения экземпляров проекта, самого проекта в реальном времени, а так же классы для работы с сохранением и преобразованием в бинарный файл.

## class `LiveData` [Nostatic]

### Поля:
- public string nameproject { get; set; }
- List<LiveDataElem> _listObjectFigure = new List<LiveDataElem>;

### Перегрузки конструктора:
- `public LiveData()` [**public**]
- `public LiveData(string name, object obj)` - присваивает имя `nameproject `и добавляет **obj** в `_liveDataProjects `. [**public**]
- `public LiveData(string name)` - присваивает имя nameproject.

### Свойства:
- ListObjectFigure - обращается к `_listObjectFigure`.

## class `LiveDataElem` [Nostatic]
***
### Свойства\Поля:

public int _id { get; set; }
public Color _penColor { get; set; }
public string CompName { get; set; }
public float _penWidth { get; set; }
...
Их там очень много.

### Внутренний класс 
class SerializableGraphicPath : ISerializable [**public**]
### Методы **SerializableGraphicPath**
-  SerializableGraphicPath(SerializationInfo info, StreamingContext context) [**private**]
- GetObjectData(SerializationInfo info, StreamingContext context) [**public void** ]


## class `WorkData` [static]
### Методы:
- `Load(string namefile)` -  принимает название файла который нужно прочитать и распарсить. [**internal**, return **LiveData**]
- `Save(string namefile, List<LiveDataElem> components)` -  принимает список подготовленных объектов текущего проекта и делает сериализацию (Serialize) в файл в качестве бинарного файла с указанным названием **namefile** с расширением .uml[**internal**, return **LiveData**]


## class `SystemFiles` [static]
### Методы:
- `CheckDirectory()` - Проверяет есть ли папка project в директории где запускается exe файл. [**public**, return **bool**]
- `CreateDirectoryProject(bool obj)` - Читает bool. Если прилетает false создает в папку "project" в директории рядом с exe. [**public**, return **bool**]
- `GetNameFileProject()` - Возвращает имена всех файлов **БЕЗ расширения** хранящихся в папке .\project\. [**public**, return **string[]**] 
- `CheckDublicateName(string namepj)` - Проверяет имена файлов на совпадения с указанным. [**public**, return **bool**]
***

# Логика хранения:
Создается файла project при создании первого проекта рядом с exe файлом. _name_project1.uml_ (имя файла и есть имя проекта).
Путь читается через запрос к классу .NET **Directory.GetCurrentDirectory()**. Полная реализация осуществлена в методе **CheckDirectory()** класса **SystemFiles**.


## Тут будет UML схема работы.
[ТЫК](https://disk.yandex.ru/i/OgQOzQJ_umagGw)
