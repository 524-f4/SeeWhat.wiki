# 第三方API

[获取热映电影](https://api-m.mtime.cn/Showtime/LocationMovies.api?locationId=290)
[获取电影详情](https://ticket-api-m.mtime.cn/movie/detail.api?locationId=290&movieId=226992)

## 1.获取热映电影API

> url:/getHotMovie

- input:null

- output:

```javascript
{
    movieId: int,    //电影id
    movieName: string,    //电影名
    movieEnglishName: string    //电影英文名
    rating: float,    //评分
    actors: string,    //演员
    nearestCinemaCount: int,    //周边影院数
    nearestShowTimeCount: int,    //周边影院最近播放次数
    img: string，    //电影图片
    type: []string,    //电影的类型
    time: string,    //电影时长
    story： string    //电影简介
}
```