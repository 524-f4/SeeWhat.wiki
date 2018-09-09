# 接口列表

## 1.获取周边影院API

> url:/getSurroundCinemas

- input:

```javascript
{
    movieId: int   //电影id
}
```

- output:

```javascript
{
    cinemas: []Cinemas  //周边所有影院
}
```

## 2.获取某场次票数和座位的API

> url /getSessioninfo

- input:

```javascript
{
    movieId: int,    //电影id
    cinemaId: int,    //影院id
    sessionId: int,    //场次id
}
```

- output:

```javascript
{
    votes: int,    //剩余票数
    seat: []Seat    //所有座位
}
```

## 3.根据用户id获取订单信息

> url:/getOrderInfor

- input:

```javascript
{
    userId: int    //用户id
}
```

- ouput:

```javascript
{
    orders: []Order    //所有订单
}
```

## 4.根据userId获取用户信息

> url:/getUserInfor

- input:

```javascript
{
    userId: id,    //用户id
}
```

- output:

```javascript
{
    userName: string,    //用户名
    userPwd: string,    //用户密码
    userImg: string,    //用户头像
}
```
