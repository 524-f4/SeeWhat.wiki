# 接口列表

base_usl : www.klusfq.cn

## 0.获取影院列表

> url: `/movie/list`

- input:

```javascript
{
    boundaryId: int,    // 索引分割id, 上一次请求返回的lastId, 第一次为0
}
```
- output:

```javascript
{
    movies: []Movie,    // 电影列表
    lastId: int         // 每次取8部电影, 这是最后第八部电影的索引值(不是movieId)
    isLast: bool        // 是否到底, true则没有后续内容, false表示可以加载更多
}
```

## 1.获取周边影院

> url: `/cinima/surround`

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

## 2.获取某场次票数和座位

> url `/session/detail`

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

> url: `/order/detail`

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

> url: `/user/info`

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
    userPwd: string,     //用户密码
    userImg: string,     //用户头像
}
```

## 5.提交订单

> url: `/order/create`

- input
```javascript
{
    userName: string,  //用户名
    movieId: int,      //电影id
    cinemaId: int,     //影院id
    sessionId: int,    //场次id
    seatId: int        //已选座位
}
```
- output
```javascript
{
    orderId: string,      //订单序列号
    orderTime: string,    //订单时间
    status: bool          //订单状态
}
```

## 6.用户登录

> url: `/user/login`

- input
```javascript
{
    userName: string,    //用户名
    userPasswd: string     //密码
}
```
- output
```javascript
{
    result: bool    //登录结果
}
```

## 7.用户注册

> url: `/user/register`

- input
```javascript
{
    userName: string,    //用户名
    userPasswd: string     //密码
}
```
- output
```javascript
{
    result: bool    //注册结果
}
```