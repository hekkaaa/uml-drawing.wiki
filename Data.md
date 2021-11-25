# Формат сохранения данных:
- json

***

# Библиотека API:
## Методы:

- `CreateElement()` - создание элемента для GUI.
- `CreateProj()` - Создает экземпляр класса для хранения элементов.
- `RemoveElem(LiveData obj, int id)` - Удаляем объект по его ID в проекте.
***
НЕ РЕАЛИЗОВАННО:

- `GetInfo()` - с помощью перезагрузок ищем информацию в таблице по **схеме** или конкретному **элементу**.
- `SetInfo()` - с помощью перезагрузок внесение изменений в схему или данные по объекту
- `LoadProject()` - Загрузка сохранённого проекта проекта. [**public**, return **true** or **Exception**]



## Подробнее о методах:
### `CreateProj()` [NOstatic]

**Имеет 2 перегрузки:**
- `CreateProj()` - возвращает пустой экземпляр `LiveData`. [**public**, return **LiveData**]
- `CreateProj(string nameprodject, object obj)` - Создает экземпляр класса `LiveData`. Заполняет поле `nameprodject` переданным string значением и добавляет в поле `_liveDataProjects` переданный объект, предварительно приводя его к типу **LiveDataElem**. [**public**, return **LiveData**]

**Пример:**

API.ApiData test = new API.ApiData();

var h = test.CreateElem();

h.name = "Array1";

var s = test.CreateProj("Mangust", h);

Console.WriteLine(s.nameproject);

Console.WriteLine(s.LiveDataProjects[0].name);

**На консоли будет:**

`Mangust`

`Array1`




### `CreateElem()` [NOstatic]
создает экземпляр класса `LiveDataElem `и возвращает его. [**public**, return **LiveDataElem**]

### `RemoveElem(LiveData obj, int id)`[NOstatic]
Нужно обязательно прокинуть экземпляр класса проекта. Далее метод ломится в класс `LiveData` => метод `RemoveEl(int id)`, он циклом проходит по всем элементам пока не найдет указанный id или не найдет. Далее возвращает bool true или exception (если элемента нет).

***

# Библиотека BlackBOX
Содержит классы для хранения экземпляров проекта, самого проекта в реальном времени, а так же классы для работы с сохранением и преобразованием в json.

## class `LiveData` [Nostatic]


### Поля:
- public string nameproject { get; set; }
- List<LiveDataElem> _liveDataProjects = new List<LiveDataElem> { };

### Перегрузки конструктора:
- `public LiveData()` [**public**]
- `public LiveData(string name, object obj)` - присваивает имя `nameproject `и добавляет **obj** в `_liveDataProjects `. [**public**]

### Свойства:
- LiveDataProjects - обращается к `_liveDataProjects `.

### Методы:
- `RemoveEl(int id)` - удаляет по указанному ID элемент в экземпляре проекта. Возвращает **true** или **Exception**. Вызывается из `ApiData.RemoveElem(LiveData obj, int id)`. [**internal**, return **bool**]

## class `LiveDataElem` [Nostatic]
***
### Поля:

_public int id { get; set; }_

_public string name { get; set; }_

_public Type type { get; set; }_

_public double lenX { get; set; }_

_public double lenY { get; set; }_

_double widthX { get; set; }_

_double heightX { get; set; }_

_double widthY { get; set; }_

_double heightY { get; set; }_

_Type backcolor { get; set; }_

_Type fontcolor { get; set; }_

_int thickness { get; set; }_

_Type typefont { get; set; }_

_string text { get; set; }_

# Логика хранения:
Database (папка)
- name_project1.json (имя файла и есть имя проекта)
- ** (other project)
- defaultElem.json (стандартные элементы)

## Пример хранения элементов
[ТЫК](https://disk.yandex.ru/i/OgQOzQJ_umagGw)



Please stand by...