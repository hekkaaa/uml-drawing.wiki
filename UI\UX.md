# Класс CheckValidName()
## Основные методы обработки событий элементов формы
- `Check(string name)` - проверяет входящее string значение на null и содержание символом. [**public**, return **string**]
- `CheckNotNull(string name)` - проверка на null, даже с пробелом;  [**public**, return **bool**]
- `CheckSymb(string name)` - проверяет есть ли в string символы _'*', '\\', '/', ':', '?', '<', '>', '|'_ [**public**, return **bool**]
### Метод формы текстового редактора
### Метод формы редактора цвета
### Методы меню
### Методы вызова диалоговых окон
* `private void exitToolStripMenuItem_Click(object sender, EventArgs e)`
* `private void createProjectToolStripMenuItem_Click(object sender, EventArgs e)`
* `private void loadProjectToolStripMenuItem_Click(object sender, EventArgs e)`
* `private void saveProjectToolStripMenuItem_Click(object sender, EventArgs e)`
* `private void saveAsImageToolStripMenuItem_Click(object sender, EventArgs e)`
# Окно загрузки окна
class SavesInfoFrom : Form
# Поля
private Handler _handler;
private Form1 _form;
### Методы
- `SavesInfoFrom_Load()` - Вызывает метод **SaveProject**. Запускает цикл для анимации **progressBar1**. Меняет имя убирая * из названия в главной форме    `_form.Text = "UML Creater" + $" - {_handler.NameProj}";`.

## Окно экспорта
class LoadProject : Form
### Поля
- private readonly MyBoxControl _boxControl;
- private readonly Form1 _form;
### Методы
- `button1_Click()` - Загружает проект.
- `button2_Click()` - Отмена.
- `LoadProject_Load()` - проверяет наличие файлов в папке.
- `ListProject_SelectionChangeCommitted`

## Окно создание проекта
class CreateForm : Form
### Поля
- public Handler Handler;
- private MyBoxControl _boxControl;
### Методы
- `buttonCreate_Click()`
- `buttonCancel_Click()`
- `textBoxCreate_TextChanged()`
- `CreateForm_Load()`

## Окна текстового редактора
## Класс MyBoxControl
### Поля
- private Handler _handler;
- private Component _selectedFigure;
- private Component _draggedFigure;
- public event EventHandler SelectedChanged;
- public List<Marker> Markers = new List<Marker>();
- private readonly Pen _selectRectPen;
- private Point _startDragPoint;
### Методы
- `OnPaint()`
- `Draw()`
- `OnMouseDown()`
- `CreateMarkers()`
- `UpdateMarkers()`
- `OnMouseMove()`
- `CalcAutoScrollPosition()`
- `OnMouseUp()`
- `FindFigureByPoint()`
- `AddFigure<FigureType>()`
- `SelectedBringToFront()`
- `SelectedSendToBack()`
- `SelectedAddLedgeLine()`
- `SelectedDelete()`
- `GetImage()`
- `OnKeyUp()`