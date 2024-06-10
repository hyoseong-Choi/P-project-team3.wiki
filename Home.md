## Demo


https://github.com/RyuKwanKon/AI_comentary_front/assets/97783148/abe54835-68da-4f38-96bb-f900fd0ab01b

# **Workflow**

### 1. 영상 분석 정보를 json 파일로 서버에 저장한다.

![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/00f27a79-a1b4-4e28-b114-1862c7076a1b)

### 2. 서버 실행 시 json 파일을 읽어 각 객체 정보를 가져오고, ChatGPT API를 이용하여 실제 스포츠 중계와 비슷한 해설 문장 생성 후 DB에 저장한다.

```
messages.add(new ChatMessage(SYSTEM.value(), "You are a basketball commentator" + "You're passionate nba commentator. " +`
                `"I'll give you keywords team, player name, time after game strted, player's location and player's actions " +`
                `"with these information you have to make a commentary with in 200 char " +`
                `"and all the players in this game are men " +`
                `"Take this information and make a commentary Like commentating a real basketball game and  Don't put quotation marks in your sentences "));
```

첫번째 메세지는 `ChatMessage` 객체의 Role 에 `ChatMessageRole.SYSTEM`을 입력하여 gpt에게 역할과 제약 조건을 부여한다.

```
messages.add(new ChatMessage(USER.value(), jsonArray.get(j).getAsJsonObject().get("player").getAsString() + ", " +
                        jsonArray.get(j).getAsJsonObject().get("team").getAsString() + ", " + jsonArray.get(j).getAsJsonObject().get("position").getAsString() + ", " +
                        jsonArray.get(j).getAsJsonObject().get("action").getAsString()));
```

두번째 메세지에는 json 파일에서 읽어온 GPT가 해설을 생성하는데 필요한 각 객체의 정보들을 넣어 준다.

```
ChatCompletionRequest chatCompletionRequest = ChatCompletionRequest.builder()
                        .messages(messages)
                        .model("gpt-3.5-turbo-1106")
                        .build();
```

GPT 모델은 `gpt-3.5-turbo-1106`로 지정한다.

```
List<ChatCompletionChoice> chatCompletionChoices = openAiService.createChatCompletion(chatCompletionRequest).getChoices();
                for (ChatCompletionChoice completionChoice : chatCompletionChoices) {
                    commentaryRepository.save(Commentary.createCommentary(
                            jsonArray.get(j).getAsJsonObject().get("time").getAsString(), completionChoice.getMessage().getContent()/*해설 내용*/));
                }
```

ChatGPT에 API요청을 보내고 응답으로 온 해설을 객체 정보에 들어있던 time 정보와 함께 저장한다

### 3. 클라이언트에서 영상과 해설 요청 시 평면화 되기 전 영상과 2D화 된 영상, 영상에 대한 해설을 제공한다.

평면화 되기 전 영상
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/b8f4aef0-ed7d-4254-9de1-8b257ac7590f)

2D화 된 영상
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/2a3a1c37-fc6e-41c4-9f18-fdbb4fcb87bb)

해설
```json
  {
    "time": "00:00",
    "content": "And the Nigerian team is off to a strong start with NGR in the corner, making a quick run towards the basket. What a display of speed and agility!"
  },
  {
    "time": "00:00",
    "content": "And here we have the USA and Nigeria facing off! It's the 3rd quarter and the USA player is making a run near the Nigerian corner. The Nigerian player swiftly intercepts and runs under the USA basketball goal! What a thrilling match!"
  },
  {
    "time": "00:00",
    "content": "Welcome back basketball fans! We're in the 3rd minute of the game with USA making a run under the Nigerian basketball goal. Oh! Look at that pass from the center of the court by the USA player. The energy on the court is electrifying!"
  },
  {
    "time": "00:01",
    "content": "And here we have the USA team's center making a quick pass to his teammate, setting up the play early in the game! The communication and teamwork are on display here."
  },
  {
    "time": "00:01",
    "content": "And the game is underway here in the center court! USA's player makes a quick pass to his teammate, showing some great teamwork early on. But wait, Nigeria intercepts with a pass from the corner! It's a fast-paced start to this match, folks!"
  }
```


## API 명세서
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/2c103cb6-1ef3-4266-963c-c48d423a847b)
| Name           | http method | API path                      | request                                                                                           | response |
|----------------|-------------|-------------------------------|---------------------------------------------------------------------------------------------------|----------|
| GPT로 해설 생성, 저장 | POST        | 52.79.167.196:8080/commentary | time:String(mm:ss), team: String, player: String, position:String, action: String, result: String |
| 해설 제공          | GET         | 52.79.167.196:8080/commentary | List&lt;Commentary&gt;[ { time:Localtime, content: String } ]                                     |
| 영상 송출          | GET         | 52.79.167.196:8080/video      | ResponseEntity&lt;ResourceRegion&gt;content-type = "video/mp4"                                    |
| 2d 영상 송출       | GET         | 52.79.167.196:8080/2d-video   | ResponseEntity&lt;ResourceRegion&gt;content-type = "video/mp4"                                    |


