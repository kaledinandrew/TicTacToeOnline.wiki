## CRC-cards

### interface SessionListener
Это интерфейс, нужен для применения паттерна "наблюдатель". 

*Methods:*
- onUpdate (undefined) - переопределяется в классах, реализующих интерфейс

### User
Класс обозначает пользователя, содержит его характеристики и базовые методы, необходимые для игры.

*Fields:*
- Symbol: char (O or X)
- Id: int
- Nickname: str
- Rating: optional

*Methods:*
- Start a session
- Finish a session
- Place

*!!!* Методы `Place` принимают на вход [GameField](), внутри у [GameField]() вызывают метод `onUpdate`.

Взаимодействует: [GameField](), [GameSession](), [Console]().

*Примечание: возможен вариант с наследованием и разделением класса на два: Player (живой игрок) и Bot (для PvE).*

### GameField [implements]() SessionListener
Класс обозначает игровое поле -- основной объект, с которым взаимодействуют игроки.

*Fields:*
- Size: tuple(int, int)
- Field: matrix[optional] with X and O positions
- Rule: [Rules]()

*Methods:*
- onUpdate (Overriding)

Взаимодействует: [Rules](), [User](), [GameSession]().

### Rules
Класс содержит свод правил для победы, поражения, ничьи. Является родительским классом для классов-наследников StandardRules и CustomRules. Применим полиморфизм.

*Fields:*
- WhenVictory: optional
- WhenDraw: optional
- WhenLose: optional

Взаимодействует: [GameField]().

### Rules::StandardRules
Класс содержит свод правил для стандартного размера поля 3x3. Класс наследуется от [Rules]().

*Fields:*
См. класс [Rules]().

### Rules::CustomRules
Класс содержит свод правил для нестандартного размера поля (отличного от 3x3). Класс наследуется от [Rules]().

*Fields:*
См. класс [Rules]().

### GameSession [implements]() SessionListener
Класс обозначает одну игру (сессию), содержит информацию о том, кто играет, на каком поле, а также данные о продолжительности игры и результате.

*Fields:*
- mode: str (PvP or PvE)
- PlayersId: pair<int, int> (second=None if mode=PvE)
- Field: [GameField]()
- Duration: java time type
- Result: optional

*Methods:*
- Check if session is finished
- onUpdate (Overriding)

Взаимодействует: [User](), [GameField](), [Console](), [Database]().

### Console (client)

*Fields:*
- Session: [GameSession]()

*Methods:*
- Connect to a session
- Update field (with new info from GameSession) - вызывает внутри `Field.onUpdate`
- Place X or O in empty cell (см. `User.Place`) - внутри вызывает `Update field`
- Show result of a session (game)
- Show field - отображает игровое поле на консоль

Взаимодействует: [User]() (по Id а-ля первичный ключ), [GameField]().

### Database
Класс, где хранится информация об играх.

*Methods:*
- Sort
- Add

Взаимодействует: [User](), [GameSession]().

### ToDo:
-- В GameSession рекомендую применить паттерн "наблюдатель", чтобы клиент не опрашивал сессию о состоянии поля, а сессия ему присылала информацию "поле изменилось, вот в таких-то клеточках надо нарисовать X и O".
При этом внутри GameSession можно (и даже пока рекомендуется!) оставить поллинг, просто рассылать слушателям оповещения о диффах, если поле в GameSession не совпало с полем сервера. Сложные схемы с пушами можно будет пробовать, когда уже будет простое решение с поллингом И будет свободное время для экспериментов :-)