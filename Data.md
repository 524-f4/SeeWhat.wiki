# 数据结构

```javascript

// 影院
Struct Cinemas{
    cinnemasId: int,
    cinemasName: String,
    cinemasPlace: String,
    sessions: []Sessions
}

// 场次
Struct Sessions{
    sessionId: int,
    sessionNumber: int,
    startTime: String,
    endTime: String,
    price: float,
    votes: int,
}

Struct Seat{
    row: int,
    column: int
}


Struct Order{
    orderId: int,
    status: boolean,
    orderNumber: String,
    orderTime: String,
    movieName: String,
    cinemasName: int,
    sessionNum: int,
    startTime: String,
    price: int,
    seat: []Seat,
}