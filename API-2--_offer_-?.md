### //This API notes may be, sould be and will be explained and corrected
### //BUT Please do not remove something general and huge
### //And do not impair it pls
## -=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-
# General API discription
## # //General bone
```javascript
req / resp = {
    id: int,
    session_id: uuid, //add1
    action: ("INIT" | "AUTH" | "GET" | "SET" | ...),
    type: ("USER" | "SESSION" | ...), //add1
    target: ("session_id" | ...), //add2
    data: ([single value] | {...}), //add3
    from: ("server" | "client"), //It's useless, i think
    error: (0 | undefined | str | ("database_not_responded" | ...))
}
```
## // Below's note is explaining req/resp requirements so better 
## // // //
## //  Actions:
## //      Types:
## //          Targets:
## //              Values: [data types]
## // // //
## //  INIT
## // //
## //  AUTH
## // //
## //  SET
## //  GET
## //      USER
## //          user_info
## //              json
## //      SESSION
## //          session_id
## //              uuid
## // // //

## // Some notation from me
## // // //
## //I'd prefer:
## //
## //Change:
## //  type > target
## //  target > subtarget
## //Or
## //  type > section
## //
## //Remove:
## //  from
## // // // //
## // So, we can name them even hellround1, hellround2 and hellround3
## // It's just first, second and third action arguments
## // Therefore, we should name them more logically, or just 'easy-iterable' (like hellround1, hellround2 and hellround3)


-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=--=-
# //Examples

## //  "INIT"
### //Request:
```javascript
req = {
    id: int,
    action: "INIT",
    from: "client" //It's useless, i think
}
```
### //Successful resp:
```javascript
resp = {
    id: int,
    action: "SET",
    type: "SESSION",
    target: "session_id",
    data: uuid,
    from: "server", //It's useless, i think
    error: 0
}
```
### //Prefered variant 1:
```javascript
resp = {
    id: int,
    action: "SET",
    target: "SESSION",
    subtarget: "session_id",
    data: uuid,
    from: "server", //It's useless, i think
    error: 0
}
```
### //Prefered variant 2:
```javascript
resp = {
    id: int,
    action: "SET",
    section: "SESSION",
    target: "session_id",
    data: uuid,
    from: "server", //It's useless, i think
    error: 0
}
```

## //  "AUTH"
### //Here session_id is same, it's not changing. Just additional returning to be more logically correct 
### //Request 1:
```javascript
req = {
    id: int,
    session_id: uuid,
    action: "AUTH",
    from: "client" //It's useless, I think
}
```
### //Successful resp 1:
```javascript
resp = {
    id: int,
    action: "AUTH",
    type: "TELEGRAM",
    session_id: uuid,
    from: "server", //It's useless, I think
    error: 0
}
```
### // Here the client will contact with the bot. The bot will set information of the user to databese or return it to the main server script and it will set it the database.
### // Then server call client
### // ! Here, I'd prefer to client will be periodically ascing for status of the task. But... If not, then ok. Will try to realize websocket-like user-to-server&server-to-user data transfering.
### //Request 2:
```javascript
req = {
    id: int,
    action: "AUTH", ### // А вот тут, становится видно, почему лучше топить за объектно-ориентированную парадигму (в нешем контексте). 
###     //Ибо если мы ставим SET, то этот запрос, если сохранять каноничность, 'по заголовкам', никак не будет отличаться от обычной операции устанвоки какого либо параметра
###     //Мы можем либо перегрузить (не в стандартном смысле) action "AUTH", прописывая для него то, что уже прописано для SET. Либо нам придется отличать запрос авторизации от
###     //запроса установки какого-либо параметра по наличию поля user_info или какой подобный костыль
###     //Что же, предположим, мы прописали для AUTH ещё один SET
###     //А если разделить запросы на несколько. То появляются проблемы, связанные с асинхронностью.
###     //Вам ещё не кажется, что лучше было реализовывать по старой схеме? Клиент спросил, серв ответил. Запросы обрабатывать разделяя по целевым объектам, разделам?...
    type: "SESSION",
    target: "session_id",
    session_id: uuid,
    action: "AUTH",
    from: "server" //It's useless, I think
}
```
### //Successful resp 2:
```javascript
resp = {
    id: int,
    session_id: uuid,
    from: "client", //It's useless, i think
    error: 0
}
```


## //  [change user telegram_id] //just example, I don't know now will user be able to change telegram_id
### //Request:
```javascript
req = {
    id: int,
    session_id: uuid,
    action: "SET",
    type: "USER",
    target: "telegram_id",
    data: int,
    from: "client" //It's useless, i think
}
```
### //Successful resp:
```javascript
resp = {
    id: int,
    from: "server", //It's useless, i think
    error: 0
}
```
### //Error resp: [bad session_id]
```javascript
resp = {
    id: int,
    from: "server", //It's useless, i think
    error: "bad_session_id"
}
```
// ^ At this error client should use error hander, which will set session_id to blank and initialize authorization

## // A 'let's think' letter
## // //
## // I'd prefer to realize a paradigm where the server is just answering to the user
## // But, that's not so
## // For some simplification let's sacrifice some abstraction
## // SET and GET actions are acting directly at parameters (json provides instructions for them, for directly acting)
## // In another case, if we wouldn't sacrifice abstraction then we potentially will be more safer (json provides just parameters for objects/sections handlers)


## // И все таки. Ориентироваться на SET и GET - полная хуита. ИМХО
## // Ориентируясь на Объекты, Разделы, у нас не будет появляться всякого разного бреда. У нас все будет четко разделено.
## // Не будет возникать вот такой ебаной дилемы:
## //      У нас при авторизации при запросе от сервера устанавливаются параметры для юзера... 
## //      Нам их устанавливать через SET? А тогда дальнейший ход авторизации прикручивать как костыль
## //      (к примеру, определять что после этого запроса надо продолжить регитсрацию, по наличию у него параметра user_info),
## //      или все же прописывать в AUTH, отдельный SET, т.е. дублировать код?
