Протокол взаимодействия Client<-->WS  || WS<-->Laravel || Laravel<-->Client 

### JSON
```
{
    name: __NAME__,
    data: __DATA__
}
```

# Идентификация
## Получение токена
url: /ajax/getToken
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

## Ход игрока 
C -> L

## Ход в игре
L -> WS

## Ход в игре
WS -> C

