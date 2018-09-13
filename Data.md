# 数据结构

```javascript

// 电影
struct Movie{
    id: int,                    //索引值, 系统存储数据的id
    movieId: int,               //电影id
    movieName: string,          //电影名
    movieEnglishName: string    //电影英文名
    rating: float,              //评分
    actors: string,             //演员
    nearestCinemaCount: int,    //周边影院数
    nearestShowTimeCount: int,  //周边影院最近播放次数
    img: string，               //电影图片
    type: []string,             //电影的类型
    time: string,               //电影时长
}

// 影院
Struct Cinemas{
    cinnemasId: int,        //影院id
    cinemasName: string,    //影院名
    cinemasPlace: string,   //影院地点
    sessions: []Sessions    //所有场次
}

// 场次
Struct Sessions{
    sessionId: int,        //场次id
    sessionNumber: int,    //场次名
    startTime: string,     //开始时间
    endTime: string,       //结束时间
    price: float,          //售价
    votes: int,            //剩余票数
}

//座位
Struct Seat{
    seatNumber: int,    //座位号
    status: bool        //为真可选，为假不可选
}

//订单
Struct Order{
    orderId: int,          //订单id
    status: bool,          //真-已付款 假-未付款
    orderNumber: string,   //订单号
    orderTime: string,     //订单时间
    movieName: string,     //电影名
    cinemasName: int,      //影院名
    sessionNum: int,       //场次号
    startTime: string,     //开始时间
    price: int,            //应付多少
    seat: []Seat,          //已选座位
}