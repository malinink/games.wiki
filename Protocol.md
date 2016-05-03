Протокол взаимодействия Client<-->WS  || WS<-->Laravel || Laravel<-->Client 

### JSON
```
{
    name: __NAME__,
    data: __DATA__
}
```

# Идентификация
## Запрос на получение токена / Получение токена
C -> L (Ajax)
POST /ajax/getToken [
]

L -> C
```
name: token
data: [
    state: success|failed,
    token: __TOKEN__ #success
]
```

## Идентификация токеном
C -> WS
```
name: authentication
data: [
    type: request
    token: __TOKEN__
]
```

## Сообщение об идентификации
WS -> C
```
name: authentication
data: [
    type: response
    result: success|failed
]
```

# Подписка

## Подписка на игру
C -> WS
```
name: subscribe,
data: [
    type: request,
    game: __ID__
]
```

## Подтверждение
WS -> C
```
name: subscribe,
data: [
    type: response,
    state: success|unavailable|failed,
    turn: __ID__ #success|unavailable
]
```
# Синхронизация

## Запрос на синхронизацию
C -> WS
```
name: synchronize
data: [
    type: request,
    game: __ID__,
    turn: __ID__
]
```
## Последовательность ходов
WS -> C
```
name: synchronize
data: [
    type: response,
    state: sucesss|failed
    turnes: [
        __TURN__,
        ...
    ] # success
]
```

# Ход
## Старт игры 
L -> WS, WS -> C 
```
name: init
data: [
   game: __ID__,
   turn: __ID__,
   users: [
      user1: [
         login, id, color
      ],
      user2: [
         login, id, color
      ]
   ],
   black: [
      [
         type, position, id
      ]
      ...
   ]
   white: [
      [
         type, position, id
      ]
      ...
   ]     
]
```
## Ход игрока / Отчет о совершенном ходе
C -> L (Ajax)
```
POST /ajax/turn/ [
    game
    figure
    x
    y
]
```
Q: как сдаться?

L -> C
```
name: turn
data: [
    state: success|failed,
]
```

## Ход в игре
L -> WS (TURN)
```
name: turn,
data: [
   game: __ID__,
   user: __ID__,
   turn: __ID__,
   prev: __ID__,
   event: check|mate|stalemate|surrender|none
   move: [
       [figure, x, y],
       ...
   ],
   remove: [
       [figure],
       ...
   ],
   change: [
       [figure, type],
       ...
   ]
]
```
## Ход в игре
WS -> C
```
TURN
```
# Последовательность действий
## Идентификация
Клиент отправляет ajax запрос Laravel на получение token, если запрос успешен клиент оправляет token на ws для аутентификации. В случае ошибки происходит ещё максимум 9 запросов через каждые 5 секунды - если они все возвращают ошибку - выдается сообщение об ошибке сервера. 
WS получает token, проверяет его соответствие в базе данных и в случае успешной аутентификации возвращает клиенту, что аутентификация прошла успешно. В противном случае - возвращает сообщение об ошибке.
## Подписка
Клиент отправляет ws запрос, с game_id игры, на которую хочет подписаться. Если ошибки не произошло (_failed_) ws возвращает клиенту id последнего хода.
## Синхронизация
Клиент отправляет ws запрос с game_id игры и id текущего для данного пользователя хода. Если ошибок не произошло ws возвращает последовательность ходов, совершенных до последнего хода в игре.
## Ход 
Клиент отправляет ajax запрос Laravel, содержащий информацию о ходе. Если ход валиден, возвращается сообщение о том, что код успешно передан, в противном случае - об ошибке. Затем Laravel отправляет ws информацию о ходе, ws - клиентам.
