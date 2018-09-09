## 获取周边影院API 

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

## 接口的数据类型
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
Struct Sessions{
    "sessionId":int,
    "startTime":String,
    "endTime":String,
    "price":float,
    "votes":int
}
```