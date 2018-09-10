# 第三方API

[获取热映电影](https://api-m.mtime.cn/Showtime/LocationMovies.api?locationId=290)
[获取电影详情](https://ticket-api-m.mtime.cn/movie/detail.api?locationId=290&movieId=226992)

## 1.获取热映电影API

> url:/getHotMovie

- input:null

- output:

```javascript
{
    movieId: int,
    movieName: string,
    rating: float,
    actors: string,
    nearestCinemaCount: int,
    palyTimes: int,
    img: string
}
```

## 2.获取电影详情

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
    story: string
}
```