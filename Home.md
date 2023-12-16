# **Workflow**

### 1. 영상 분석 정보를 json 파일로 서버에 저장한다.

![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/00f27a79-a1b4-4e28-b114-1862c7076a1b)

### 2. 서버 실행 시 json 파일을 읽어 각 객체 정보를 가져오고, ChatGPT API를 이용하여 실제 스포츠 중계와 비슷한 해설 문장 생성 후 DB에 저장한다.

![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/78142e34-a023-44c4-ac66-b0d53b5c7479)

첫번째 메세지는 `ChatMessage` 객체의 Role 에 `ChatMessageRole.SYSTEM`을 입력하여 gpt에게 역할과 제약 조건을 부여한다.

![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/e3231c0d-255a-448e-925c-972879da368c)

두번째 메세지에는 json 파일에서 읽어온 GPT가 해설을 생성하는데 필요한 각 객체의 정보들을 넣어 준다.

![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/58650b1c-61d3-424d-b6c6-c3d6390a0d4f)

GPT 모델은 `gpt-3.5-turbo-1106`로 지정한다.

![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/1cee9826-4a89-4c9c-88f2-390f0c1a445d)

ChatGPT에 API요청을 보내고 응답으로 온 해설을 객체 정보에 들어있던 time 정보와 함께 저장한다

### 3. 클라이언트에서 영상과 해설 요청 시 평면화 되기 전 영상과 2D화 된 영상, 영상에 대한 해설을 제공한다.

평면화 되기 전 영상
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/b8f4aef0-ed7d-4254-9de1-8b257ac7590f)

2D화 된 영상
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/2a3a1c37-fc6e-41c4-9f18-fdbb4fcb87bb)

해설
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/0f459b17-a93d-43b1-95fd-908ee1becbe7)


## API 명세서
![image](https://github.com/hyoseong-Choi/P-project-team3/assets/105284587/2c103cb6-1ef3-4266-963c-c48d423a847b)


