VS CODE의 TERMINAL을 켜주세요 !

## 협업을 위한 깃

## Django 시작하기
일단 Django를 설치한 가상환경을 켜 주세요!

윈도우
```cmd
> workon seminar
```
맥
```bash
$ pyenv activate seminar
```
이후 터미널에서 실행하는 명령은 cmd 기준으로 표기했으며, 운영체제별 명령어에 차이는 없습니다. 

프로젝트를 만들기 전에, 가장 상위 디렉토리로 이동합니다.
```cmd
(seminar) > cd
```
ls 명령어를 사용하면, 현재 디렉토리에 포함되는 디렉토리와 파일들을 터미널에서 확인할 수 있습니다.
```cmd
(seminar) > ls
```
원하는 디렉토리로 이동합니다. Desktop에 프로젝트를 만든다고 가정하고 진행하겠습니다.
```cmd
(seminar) > cd Desktop
```
현재 경로를 확인하기 위해서는 pwd 명령어를 사용합니다.
```cmd
(seminar) > pwd
```
깃 실습에서 생성된 snulion8th 폴더로 이동하고, 해당 폴더에 장고 프로젝트를 만들어봅시다.
```cmd
(seminar) > cd snulion8th
(seminar) > django-admin startproject snulion8th .    <--snulion8th 뒤에 한 칸 띄고 점을 꼭 !! 찍어주세요
```
일단 개발 서버를 켜서 로켓이 잘 뜨는지 확인해 주세요. 
```cmd
(seminar) > python manage.py runserver
```
웹브라우저에서 주소창에 localhost:8000을 입력합니다. 다음과 같은 화면이 생겼나요 ?

![image](https://user-images.githubusercontent.com/43427306/74297717-0f420800-4d8b-11ea-83ab-b488a8aaeeca.png)<br>

자 이제 VS CODE의file>open...에서 방금 만든 snulion8th 폴더를 선택해서 열어주세요.

만들어진 프로젝트의 구조는 다음과 같이 생겼습니다. 

![image](https://user-images.githubusercontent.com/43427306/74297817-503a1c80-4d8b-11ea-86e7-664560270605.png)<br>`snulion8th` 폴더 안에 이름이 같은 `snulion8th` 폴더와 `manage.py` 파일이 생겼습니다. 

`settings.py` 에서는 할 수 있는 일들이 많습니다. 우리 프로젝트의 언어와 시간대를 한국에 맞추어 봅시다. 

이렇게 쓰여 있는 코드 두 줄을
```python
# settings.py
...
LANGUAGE_CODE =  'en-us'

TIME_ZONE =  'UTC'
...
```
이렇게 바꿔 주시면 됩니다!
```python
# settings.py
...
LANGUAGE_CODE =  'ko-kr'

TIME_ZONE =  'Asia/Seoul'
...
```
저장한 후 페이지를 새로고침해 보면
![image](https://user-images.githubusercontent.com/43427306/74297891-8aa3b980-4d8b-11ea-81af-3e8eca0e0510.png)
프로젝트의 언어가 한국어로 바뀐 것을 확인할 수 있습니다. 

### 새 앱 만들기
> **Django 앱이란?** 프로젝트를 기능 단위로 쪼갠 덩어리

`feedpage`라는 이름의 앱을 만들어 봅시다. 만들기 전에 control-C를 눌러 서버를 잠시 꺼 주세요!
```cmd
(seminar) > django-admin startapp feedpage
```
`snulion8th/settings.py`에 이 프로젝트에서 `feedpage`라는 앱을 사용할 것이라고 알려 줍시다.
```python
# settings.py
...
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'feedpage.apps.FeedpageConfig',  #추가
]
...
```
자 다음으로는 다음 시간에 배울 MTV를 아주 살짝 맛볼텐데요, 지금은 그냥 그러려니 하고 따라와주세요 :)

#### template
![image](https://user-images.githubusercontent.com/43427306/74299303-92655d00-4d8f-11ea-955c-483b85eacb4d.png)<br>`feedpage` 폴더 안에 `templates` 폴더를 만들고, 다시 그 안에 `feedpage` 폴더를 만든 다음 `index.html` 파일을 만들어 줍니다. 
> **왜 굳이 `feedpage`라는 폴더를 또 만드나요?**
> 
> `feedpage/templates/feedpage` 라고 만들 필요 없이, 그냥 `feedpage/templates` 에 넣어도 되지 않을까? 라고 생각할지도 모릅니다. 그러나 이것은 별로 좋은 생각이 아닙니다. Django 는 이름이 일치하는 첫번째 template 을 선택하는데, 만약 동일한 template 이름이 다른 어플리케이션에 있을 경우 Django 는 이 둘간의 차이를 구분하지 못합니다. Django 에게 정확한 template 을 지정하기 위해서 가장 편리한 방법은 _이름공간_ 으로 구분짓는 것인데, 어플리케이션의 이름으로 된 디렉토리에 이러한 template 들을 넣으면 됩니다. [출처](https://docs.djangoproject.com/ko/2.1/intro/tutorial03/)

`index.html` 안에는 쓰고 싶은 말을 써 줍시다. 지금까지 공부한 html 지식을 활용해 보아요! 
```html
<h1>Hello World!</h1>
```
#### view
다음으로는 Django에게 방금 만든 Hello World를 보여 달라고 요청하는 view를 만들어 봅시다.
```python
# feedpage/view.py
...
def index(request):
    return render(request, 'feedpage/index.html')
```
#### url
```python
# snulion8th/urls.py
...
from django.contrib import admin
from django.urls import path
import feedpage.views      #추가

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', feedpage.views.index, name='index'),   #추가
]
```
여기까지 작업한 내용을 저장해주세요(auto save를 켜두면 편리해요 ! )
다음 명령으로 서버를 다시 켜봅시다.
```bash
$ python manage.py runserver
```
그리고 localhost:8000에 들어가서 방금 index.html에 적은 코드가 뜨는 것을 확인해 주세요.
![image](https://user-images.githubusercontent.com/22510942/54982555-6bbefc00-4fee-11e9-9aa9-59c59029e85b.png)

## Github에 내 프로젝트 올리기
자 이제 작업한 내용을 github에 올려봅시다.
먼저 현재 위치에서 `.gitignore`라는 이름의 파일을 만들어 줍니다. 파일 안에는 아래와 같은 내용들을 적어 주세요.<br>
* [`.gitignore`가 왜 필요한가요?](https://help.github.com/en/articles/ignoring-files#create-a-local-gitignore)<br>
* 참고) https://gitignore.io/api/django
```.gitignore
*.log
*.pot
*.pyc
__pycache__/
local_settings.py
db.sqlite3
media
```
다음에는 같은 위치에서 `README.md`라는 파일을 만들어 줍니다. `.md` 확장자로 끝나는 파일을 마크다운*markdown*이라고 부릅니다. <br>
* [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)<br>
* [`README.md`가 왜 필요한가요?](https://help.github.com/en/articles/about-readmes)

`README.md` 파일에 쓰고 싶은 내용을 적어 줍시다. 
```md
# snulion8th
My first Django project!
```

***

이제 지금까지 만든 프로젝트를 깃허브에 올려 봅시다. 
```cmd
(seminar) > git add .
(seminar) > git commit -m "1-django_project-seminar"
(seminar) > git push
```
다시 여러분의 `snulion7th` 리포지토리 페이지로 가 보면, 여러분이 방금 만든 프로젝트의 코드가 올라와 있는 것을 보실 수 있을 거예요! 

***

## html 팁
### `<head>` 태그
코드카데미 html 과제를 하면서 `<head>`와 `<body>` 태그에 대해 배우셨을 거예요. 그런데 우리의 `index.html` 파일에는 Hello World 한 줄만 있습니다. 그래도 페이지가 잘 뜨는 이유는, html5를 지원하는 브라우저에서는 `<head>`태그를 써 주지 않으면 브라우저가 알아서 생성해서 삽입해 주기 때문입니다. 하지만 필수 태그들은 항상 빼놓지 말고 써 주는 것이 좋습니다.

`index.html` 파일을 아래와 같이 바꿔 줍시다. 
```html
<!-- index.html -->

<!DOCTYPE html>
<html>
  <head>
    <meta charset='utf-8'>
    <title>snulion</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```
세미나가 진행되고 나면 `<head>` 태그 안에 더 많은 코드를 넣을 수 있게 될 거예요. 

수정한 프로젝트를 다시 github에 올려 봅시다.
```shell
(seminar) > git add .
(seminar) > git commit -m "1-html_tip-seminar"
(seminar) > git push
```

***

### semantic html
앞으로 개발을 하다 보면 모든 html 요소들을 만들 때 `<div>`를 쓰고 싶어지게 되실 텐데..! html 태그의 종류는 생각보다 다양합니다. 그리고 그 다양한 태그들을 적절한 때 적절하게 사용하는 것이 매우 중요합니다.

물론 어떤 태그들은 css를 가지고도 같은 효과를 낼 수 있습니다.
```html
<p><span style="vertical-align: super;">hello</span>world</p>
```
```html
<p><sup>hello</sup>world</p>
```
하지만 전자보다 후자를 써야 하는 이유가 몇 가지 있습니다. 
1. 개발의 편리함
2. 검색 엔진 최적화
3. 모바일 대응
4. 웹 접근성 향상

***


## 정적 웹 페이지와 동적 웹 페이지
페이스북이나 인스타그램 같은 서비스에는 피드가 여러 개 있습니다. 그런 피드들은 어떻게 만들어지는 걸까요?

html 코드를 수정해서 피드를 만들어 봅시다. 
```html
<h1>Feed Page</h1>
<div style="border: 1px solid blue">
  <h2>첫 번째 피드</h2>
  <p>
    Lorem ipsum dolor sit amet, consectetur adipiscing elit. Aliquam fermentum sit amet massa quis vehicula.
  </p>
</div>
<div style="border: 1px solid blue">
  <h2>두 번째 피드</h2>
  <p>
    Vivamus suscipit ultricies elit, ullamcorper faucibus nibh suscipit id. Etiam efficitur mattis scelerisque. Nam quis nisl laoreet, porttitor lacus a, varius lorem.
  </p>
</div>
```
하지만 우리가 페이스북에 피드를 올릴 때 페이스북 코드를 일일이 수정하지는 않지요!

우리가 페이스북에서처럼 피드를 보여주고, 만들고, 수정하고, 삭제하기 위해서는 **MTV**의 **M**, 즉 **Model**이 필요합니다. 
아까 헬로월드를 띄울 때 **T**emplate(`templates` 폴더)과 **V**iew(`views.py`)는 이미 사용했었죠. MTV가 무엇인지, Model, Template, View가 무엇인지는 다음 시간에 배울 예정입니다!
## 과제
**필수 과제**
* 

**선택 과제**
* 