## 1. 구성환경(Requirement)
* Python 3.0.0 Up
* Django 2.0.0 Up

Python 2.X 버전대를 사용하여도 상관없으나, Django 2.0.0 이상 버전을 사용할 수 없습니다. 참고하시면 되겠습니다.



## 2. 프로젝트 시작
### 개발의 편의성을 위해 파이참을 사용하였습니다.(여기서는 터미널 작업관련해서도 공지합니다.)

* 파이참 커뮤니티 또는 터미널 작업 시,

파이참 커뮤니티/터미널 작업 시, 한 번에 Django가 설치되지 않기 떄문에 터미널에서 Django 를 설치해줘야합니다.

따라서 가상환경에서 `pip install django` 를 터미널(CMD)에 입력하면 됩니다. 

설치가 완료되면, 본격적으로 프로젝트를 만들어봅니다.


`django-admin startproject hotel` 이라고 입력하면 hotel 이라는 프로젝트가 만들어집니다.


* 파이참 유료 버전 시,

최초 파이참 프로젝트 생성 시, 한 번에 생성됩니다. (자동이기 때문에 로딩이 조금 필요합니다.)

***

## 3. 프로젝트 구상

쉽게 말해 여러분들이 어떤 공부를 하든, 어떤식으로 만들어야겠다는 구상이 필요합니다. 제가 Django를 공부하면서 터득했던 방법은 다음과 같습니다.

호텔 예약 서비스를 만든다고 가정합니다.

1. 서비스는 '호텔 예약 서비스'
2. 필요한 기능
 * 호텔 등록 하기
 * 호텔 리스트 보여주기
 * 회원가입
 * 로그인
 * 예약하기
 * 예약 확인 하기

3. 디자인
4. 마무리

간단하게 위 4가지 단계를 거친다고 생각하면 됩니다. Django 뿐만 아니라 새로운 언어를 공부하실 때 특정한 무언가를 만들어보면서 해당 기능과 언어를 숙달할 수 있습니다. `특정 서비스 -> 기능 -> 구현 -> 디자인` 이라는 반복 프로세스를 통해 여러분들이 공부하고 있는 것들을 문서를 보지않고도 할 수 있도록 반복학습합니다.

우선 공부를 하기 위해서, **2. 필요한 기능** 에 집중하도록 합니다. 

하나씩 해결해나가면 됩니다. 큰 틀로 분류해보도록 하겠습니다.

* 호텔 등록 / 리스트 보이기
* 회원가입 / 로그인
* 예약하기 / 예약 확인

위에서 분류한 기준으로 프로젝트 개발을 해보도록 하겠습니다.

***

## 4.1 프로젝트 진행
```
manage.py
hotel/
    __init__.py
    settings.py
    urls.py
    wsgi.py
```
프로젝트 생성 후 폴더는 위와 같은 구조를 가지고 있습니다. 하나 하나 설명해야할게 엄청 많지만 간단하게 몇가지만 알고 넘어갑시다.

`settings.py` 와 `urls.py` 만 일단 파일을 열어봅시다.

### **1. settings.py**

**보안 및 디버깅 모드**
```
# SECURITY WARNING: don't run with debug turned on in production!
DEBUG = True

ALLOWED_HOSTS = []
```
영어로도 쓰여있듯이, 프로덕션에서는 DEBUG모드를 False로 변경해줘야합니다. (테스트 상에서는 True)

ALLOWED_HOSTS는 프로덕션에서 사용되는 도메인, ip를 추가해주면 됩니다.(등록된 것 외에는 작동되지 않습니다.)

전체 IP를 등록할 떄는 "*" 을 등록하면 됩니다.

**App관리**
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```
우리가 생성/추가 할 app들을 이곳에 추가합니다. 습관을 위해서 app을 생성하면 바로 추가하도록 합니다.

**데이터베이스(DB)**
```
# Database
# https://docs.djangoproject.com/en/2.0/ref/settings/#databases

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```
Django 는 기보적으로 sqlite3를 지원합니다. 


**언어 및 시간대 설정**
```
# Internationalization
# https://docs.djangoproject.com/en/2.0/topics/i18n/

LANGUAGE_CODE = 'en-us'

TIME_ZONE = 'UTC'

USE_I18N = True

USE_L10N = True

# USE_TZ = True
```
Django Admin 페이지 언어 설정을 한국어로 바꿔줍니다. `LANGUAGE_CODE = 'ko'`로 바꿔줍니다.
`TIME_ZONE = 'Asia/Seoul'`로 시간대를 한국 서울 시간으로 바꿔줍니다.

### **2. urls.py**

**url 관리**

파일에더 쓰여있듯이 django에서는 url을 다음과 같이 관리합니다.

1. Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')

- django 프로젝트 내의 app을 생성하면서 동시에 url을 추가하는 방법(일반적인 흔한 방법)

2. Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')

- 함수형태가 아닌, 클래스형인 방법

**3. Including another URLconf**

    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))

- 주로 사용하는 방법으로 각각의 app 마다 `urls.py` 생성해서 `include`로 불러와 관리하기


3번째 방법을 사용하면서 각각의 app의 `urls.py`에서 1번 방법을 통해 url을 관리하도록 하겠습니다.


## 4.2.1 app 만들기[호텔 등록]

*1. 호텔등록*

터미널에 다음 명령어를 입력합니다.

`python manage.py startapp reserve`

여기서 reserve는 app 이름입니다. 위에서 언급했듯이 app을 만들면 `settings.py`의 INSTALLED_APPS에 추가하도록 합니다.

```
INSTALLED_APPS=[
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'reserve'
]
```
그리고 reserve 폴더를 열어봅니다.
```
manage.py
hotel/
reserve/
    migrations/
        __init__.py
    __init__.py
    admin.py
    apps.py
    models.py
    tests.py
    views.py
```

호텔 등록하기 위해서는 호텔 등록 시 정보가 필요합니다. 예를 들어,

**호텔 정보**

* 호텔 이름(name)
* 가격(price)
* 주소(address)
* 등급(rank)

간단하게 4가지 정보를 입력받아 저장한다고 생각합니다. 각각의 정보는 데이터베이스(model)에서 속성을 뜻하게 됩니다.

이러한 행위를 모델을 정의한다고 합니다.

이제 `reserve`폴더의 `models.py`파일을 열어봅니다.

### models.py

모델을 만드는 행위를 쉽게 말해 '객체'를 만든다고 하면 됩니다. 쿠키를 만들 때 쿠키틀을 만드는 작업입니다. 파이썬에서 객체를 만들 때 class를 사용합니다.

```
from django.db import models

class hotel(models.Model):
    name = models.CharField(max_length=100)
    price = models.IntegerField(default=10000)
    address = models.TextField()
    rank = models.CharField(max_length=100)

    def __str__(self):
        return "%s" %(self.name)
```

앞서 정의한 hotel 이라는 모델에 해당하는 속성들을 정의해줍니다. 모델의 속성들에 대해 필드를 정의합니다. 여기서 사용한 `CharField`는 짧은 문자열을 의미합니다. `CharField`를 사용할 때는 무조건 최대 길이값을 설정해줘야합니다. `IntegerField`는 정수형 숫자를 의미합니다. 보다 많은 필드에 대한 정보는 [링크](https://docs.djangoproject.com/en/2.0/ref/models/fields/#model-field-types)에서 확인할 수 있습니다.

```
def __str__(self):
    return "%s" %(self.name)
```
앞서 설명하였듯이 '객체'를 만들기 때문에 데이터베이스로 부터 저장된 데이터들을 객체로 불러와 사용할 수 있습니다. 하지만 관리자(admin) 페이지에서 각 객체를 쉽게 보기 위해 각각의 저장된 데이터를 객체로써 보는게 아닌, 호텔이름으로 보여줄 수 있습니다. 객체이기 때문에 각 속성으로 접근할 수 있기 때문입니다. 파이썬 2.x 버전이기 때문에 __str__ 로 함수를 만듭니다. 그리고 return 값으로 str을 반환하고 각 객체를 self 로 받기 때문에 `.name`로 호텔의 속성인 이름에 접근해 해당 str 값을 반환하여 보여주게됩니다.

이 부분은 실제 관리자 페이지에 접속해서 확인할수 있습니다.


*데이터베이스(DB)*

모델을 만들었으니 실제 데이터베이스와 동기화해줘야합니다.(완벽한 뜻은 아닙니다.) 다음 명령어를 기억해둡시다.

```
python manage.py makemigrations
python manage.py migrate
```

*python manage.py makemigrations*

app 폴더내에 보면 migrations 폴더에 위에서 만든 model의 객체를 DB화시켜준다고 생각하면 됩니다.(쉽게 쉽게 생각합시다.)

*python manage.py migrate*

migrations 폴더에 생성된 파일들을 실제 DB화 동기화 시켜준다고 생각하면 됩니다.

따라서 순서는 makemigrations -> migrate 입니다.

`python manage.py makemigrations` 명령어를 입력하면, migrations 폴더에 새로운 파일이 생성됩니다.

해당 파일이 생성되었으면, `python manage.py migrate`을 입력합니다.

간단하게 모델을 이용해 데이터베이스의 테이블을 만들어보았습니다.

### admin.py

이제 `reserve`폴더의 `admin.py`파일을 열어봅니다.

admin.py 파일은 해당 app admin 페이지의 section 입니다. 앞서 만든 model을 등록해봅시다.

```
from django.contrib import admin
from .models import *

admin.site.register(hotel)
```

앞서 만든 hotel이라는 모델을 불러오려면 경로를 설정해줘야하므로 `from .models import *` 을 작성해줘야합니다.

`from .models import *`에서 `.` 은 현재 폴더를 말합니다. `*`는 전체를 의미합니다.

*관리자 페이지*

관리자 페이지에 접속하기 위해서는 관리자 아이디를 등록해야합니다. 터미널에 다음 명령어를 입력해 생성해줍니다.

```python manage.py createsuperuser```


그리고 프로젝트를 실행해봅니다.

*파이참 커뮤니티 / 터미널 작업 시,*

터미널에서 `python manage.py runserver` 명령어를 입력하고 오류가 없다면 정상적인 로컬 호스트 주소가 나옵니다.

*파이참 유료버전 시,*

1시 방향 메뉴에 초록색 화살표 모양의 아이콘을 클릭하거나, 터미널에서 `python manage.py runserver` 명령어를 입력하고 오류가 없다면 정상적인 로컬 호스트 주소가 나옵니다.


