## 기본 세팅하기

### Channel
채팅방을 구현하기위해 Channel에 대해 알아보자. 아래는 channel의 Docs 링크이다.  
[channels](https://channels.readthedocs.io/en/latest/introduction.html)  
문서에 따르면, Channels은 Django 프로젝트에서 HTTP뿐만 아니라 WebSockets, MQTT, chatbots 등을 다룰 수 있게 해준다고 나와있다.  
또한 channel layers가 있는 이벤트기반 구조를 포함해 프로세스들간 통신을 쉽게 해주고 Django 프로젝트를 다른 프로세스들로 나눌 수 있다고 한다.  
Django는 보통 클라이언트의 요청을 받고 응답을 보내기 위해 View를 호출한다. (반이중방식: 동시에 전송 불가능)  
하지만 WebSockets은 전이중방식(동시에 전송 가능)이기에  

일단 channels를 사용하기 위해 설치해보자.  
```shell
pip install -U channels
```
설치 후, channel을 app에 연결시켜준다.  
Channels은 분리된 runserver 명령어를 제공하기에 충돌이 일어날 수 있어  
이를 충돌을 막기위해 맨 위에 적어주는 것이 좋다.  
**settings.py**  
```python
INSTALLED_APPS = [
    'channels',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.sites',
    ...
]
```
그 후 routing을 만든다. 
**routing.py** 프로젝트 폴더에 있는 파일.  
```python
from channels.routing import ProtocolTypeRouter

application = ProtocolTypeRouter({
    # Empty for now (http->django views is added by default)
})
```
마지막으로, ASGI_APPLICATION을 프로젝트의 라우팅 객체를 가리키도록 설정한다.
**settings.py**  
```python
ASGI_APPLICATION = "프로젝트명.routing.application"
```
