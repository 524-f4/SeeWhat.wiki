## 1.获取周边影院API 

> url:/getSurroundCinemas

- input:

```
{
    "movieName":String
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
    "sessionNumber":int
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
Struct Seat{
    "row":int,
    "column":int
}
```
## 根据用户id获取订单信息
> url:/getOrderInfor

- input:
```
{
    "userId",int
}
```
- ouput:
```
{
    "orders":[]Order
}
```
###数据结构
```
Struct Order{
    "orderId":int,
    "orderNumber",String,
    "orderTime":String,
    "movieName":String,
    "cinemasName":int,
    "sessionNum":int,
    "startTime":String,
    "price":int,
    "seat":[]Seat
}
```