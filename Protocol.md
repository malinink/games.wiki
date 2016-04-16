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
    token: __TOKEN__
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


```

