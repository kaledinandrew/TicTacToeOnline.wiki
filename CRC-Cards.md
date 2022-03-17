## CRC-cards


### User
Класс обозначает пользователя, содержит его характеристики и базовые методы, необходимые для игры.

*Fields:*
- Id
- Nickname
- Symbol (X or O)
- Rating

*Methods:*
- Start a session
- Finish a session
- Place symbol

Взаимодействует: [SessionListener](), [Console]()


### Console (client)

*Fields:*
- Session: [GameSession]()

*Methods:*
- Connect to a session
- Update field (with new info from GameSession)
- Place X or O in empty cell (см. `User.Place`)
- Show result of a session
- Show field - отображает игровое поле на консоль

Взаимодействует: [User](), [GameField](), [SessionListener]()


### GameField
Класс обозначает игровое поле

*Fields:*
- Size
- Field

*Methods:*
- drawOnUpdate()

Взаимодействует: [SessionListener](), [User](), [Rules]()

### Rules
Класс содержит свод правил для победы, поражения, ничьи. 

*Fields:*
- WhenVictory
- WhenDraw
- WhenLose

*Methods:*
- checkForWinning/checkForLoosing()

Взаимодействует: [GameField]()


### interface SessionListener
Это интерфейс, нужен для применения паттерна "наблюдатель". С его помощью клиент опрашивает сессию об изменениях поля.

*Methods:*
- getUpdate()
- postUpdate()


### GameSession
Класс обозначает одну игру (сессию), содержит информацию о том, кто играет, на каком поле, а также данные о продолжительности игры и результате.

*Fields:*
- Mode (PvP or PvE)
- PlayersIds
- Field
- Duration
- Result

*Methods:*
- Check if session is finished

Взаимодействует: [User](), [SessionListener](), [Console](), [Database]().


### UserDatabase
Хранилище информации об игроках

Взаимодействует: [User](), [GameSession]()


### GameHistoryDatabase
Хранилище информации о проведенных играх

Взаимодействует: [User](), [GameSession]()