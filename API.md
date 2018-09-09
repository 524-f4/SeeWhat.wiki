# 接口列表

## 1.获取周边影院API 

> url:/getSurroundCinemas

- input:

```javascript
{
    movieId: int
}
```

- output:

```javascript
{
    cinemas: []Cinemas
}
```

## 2.获取某场次票数和座位的API

> url /getSessioninfo

- input:

```javascript
{
    moviedId: int,
    cinemaId: int,
    sessionId: int,
}
```

- output:

```javascript
{
    votes: int,
    remainingNum: int,
    seat: []seat
}
```

## 3.根据用户id获取订单信息

> url:/getOrderInfor

- input:

```javascript
{
    userId: int
}
```

- ouput:

```javascript
{
    orders: []Order
}
```

## 4.根据userId获取用户信息

> url:/getUserInfor

- input:

```javascript
{
    userId: id,
}
```

- output:

```javascript
{
    userName: String,
    userPwd: String,
    userImg: String,
}
```

## 5.获取热映电影API

> url:/getHotMovie

- input:null

- output:

```javascript
{
    movieId: int,
    movieName: String,
    rating: float,
    actors: String,
    nearestCinemaCount: int,
    palyTimes: int,
    img: String
}
```

## 6.获取电影详情

> url:/getMovieDetail

- input:

```javascript
{
    movieId: int,
}
```

- output:

```javascript
{
    story: String
}
```