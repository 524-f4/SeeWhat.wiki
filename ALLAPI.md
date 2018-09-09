# 第三方API
[获取热映电影](https://api-m.mtime.cn/Showtime/LocationMovies.api?locationId=290)
[获取电影详情](https://ticket-api-m.mtime.cn/movie/detail.api?locationId=290&movieId=226992)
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
    "cinemaId":int,
    "sessionId":int,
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
## 3.根据用户id获取订单信息
> url:/getOrderInfor

- input:
```
{
    "userId":int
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
    "status":boolean,
    "orderNumber":String,
    "orderTime":String,
    "movieName":String,
    "cinemasName":int,
    "sessionNum":int,
    "startTime":String,
    "price":int,
    "seat":[]Seat
}
```

## 4.根据userId获取用户信息`
> url:/getUserInfor
- input:
```
{
    "userId":id,
}
```
- output:
```
{
    "userName":String,
    "userPwd":String,
    "userImg":String 
}
```

## 5.获取热映电影API

> url:/getHotMovie

- input:null

- output:
```
{
    "movieId":int,
    "movieName":String,
    "rating":float,
    "actors":String,
    "nearestCinemaCount":int,
    "palyTimes":int,
    "img":String
}
```

## 6.获取电影详情
> url:/getMovieDetail

- input:
```
{
    "movieId":int,
}
```
- output:
```
{
    "story":String
}
```