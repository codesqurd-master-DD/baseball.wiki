

## Base URL
- http://54.180.73.20:8080

## 1. 게임 관련 URL
- ⭐️ 해당 URL 요청에 대한 응답 형식은 크게 response와 message로 구성되어 있음
- `message`는 큰 의미가 없기 때문에 요청 시 삭제 가능
- `response : {요청 데이터}` 형식이 불필요 하다면 마찬가지로 삭제 가능(순수하게 요청한 데이터만 넘겨줄 수 있음)

```json
{
  "response" : {요청한 데이터},
  "message" : "success"
}
```
### 1-1. 전체 대진표 목록 출력
- url : `/game` (http://54.180.73.20:8080/game)
```json
{
 "response":
  [
    {
      "gameId":1,
      "home":
         {
            "teamId":13,
            "teamName":"Los Angeles Angels",
            "selected":false
         },
      "away":
         {
            "teamId":20,
            "teamName":"Oakland Athletics",
            "selected":false}
         },
    {
      "gameId":2,
      "home":
         {
            "teamId":16,
            "teamName":"Milwaukee Brewers",
            "selected":false
         },
      "away":
         {
            "teamId":22,
            "teamName":"Pittsburgh",
            "selected":false}
         },
    ...
  ],
 "message" : "success"
}
```
### 1-2. 대진표 목록 일부 출력
- url : `/game/{index}` (http://54.180.73.20:8080/game/{index})
- 4개 단위로 게임 대진표 출력
- index 시작은 *1*부터
- ( example )
  - /game/1 요청 시, game id 1~4까지 
  - /game/2 요청 시, game id 5~8까지
```json
{
 "response":
  [
    {
      "gameId":1,
      "home":
         {
            "teamId":13,
            "teamName":"Los Angeles Angels",
            "selected":false
         },
      "away":
         {
            "teamId":20,
            "teamName":"Oakland Athletics",
            "selected":false}
         },
    {
      "gameId":2,
      "home":
         {
            "teamId":16,
            "teamName":"Milwaukee Brewers",
            "selected":false
         },
      "away":
         {
            "teamId":22,
            "teamName":"Pittsburgh",
            "selected":false}
         },
    {
      "gameId":3,
      "home":
         {
            "teamId":28,
            "teamName":"Texas Rangers",
            "selected":false
         },
      "away":
         {
            "teamId":8,
            "teamName":"Cleveland Indians",
            "selected":false}
         }
    }
  ],
 "message" : "success"
}

```


