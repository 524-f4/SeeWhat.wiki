## 1.获取周边影院API 

> url:/getSurroundCinemas

- input:

```
{
    "movieId":int
}
```

- output:
```
{
    "cinemas":[]Cinemas
}
```

### 数据类型
- DataType

```
影院
Struct Cinemas{
    "cinnemasId":int,
    "cinemasName":String,
    "cinemasPlace":String,
    "sessions":[]Sessions
}
```

```
场次
Struct Sessions{
    "sessionId":int,
    "startTime":String,
    "endTime":String,
    "price":float,
    "votes":int
}
```

## 2.获取某场次票数和座位的API

> url /getSessioninfo

- input:
```
{
    "moviedId":int,
    "cinemaId",int,
    "sessionId",int,
}
```
-output:
```
{
    "votes":int,
    "remainingNum":int,
    "seat":[]seat
}
```
### 数据类型
```
{
    "row":int,
    "column":int
}
```
##
