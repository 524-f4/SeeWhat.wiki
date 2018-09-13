# 接口列表

## 0.获取影院列表

> url: `/movie/list`

- input:

```javascript
{}
```
- output:

```javascript
{
    movies: []Movie    // 电影列表
}
```

## 1.获取周边影院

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

## 2.获取某场次票数和座位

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
    userPwd: string,     //用户密码
    userImg: string,     //用户头像
}
```

## 5.提交订单

> url:/postOrder

- input
```javascript
{
    userName: string,    //用户名
    movieName: string,    //电影名
    cinemaId: int,    //影院id
    sessionId: int,    //场次id
    seat: []seat    //已选座位
}
```
- output
```javascript
{
    orderId: string,    //订单序列号
    orderTime: string,    //订单时间
    status: bool    //订单状态
}
```

## 6.用户登录

> url:/userLogin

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

> url:/userRegister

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