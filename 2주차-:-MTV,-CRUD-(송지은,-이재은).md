## MTV 개념 설명
[MTV, CRUD 뿌시기](https://drive.google.com/file/d/1_Sf0NHRT5KblLDGxWyILVw0KnW27wKlI/view?usp=sharing)

## MTV 패턴 실습
#### 시작 전에
`feeds/`로 시작하는 url로 들어오는 요청은 모두 feedpage 앱에서 처리하도록 합시다. 장고에서는 반드시 경로의 끝에 `/`를 써 주어야 합니다.  
```python
# ./snulion8th/urls.py 
...
from django.contrib import admin
from django.urls import path
import feedpage.views
from django.conf.urls import include # 새로 추가

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', feedpage.views.index, name='index'),
    path('feeds/', include('feedpage.urls')), # 항상 끝에도 쉼표를 붙여 줍시다
]
```
include() 함수는 다른 URLconf 들을 참조할 수 있도록 도와줍니다. Django 가 함수 include() 를 만나게 되면, URL 의 그 시점까지 일치하는 부분을 잘라내고, 남은 문자열 부분을 후속 처리를 위해 include 된 URLconf 로 전달합니다. <br><br>
이제 에디터에서 혹은 터미널에서 `feedpage/urls.py` 를 생성합니다.
```python
# ./feedpage/urls.py
from django.urls import path
from feedpage import views

urlpatterns = [
    path('', views.index, name='index'),
]
```
#### Model
```python
# ./feedpage/models.py
from django.db import models
from django.utils import timezone # 장고는 created_at과 updated_at을 알아서 만들어 주지 않음. id는 만들어 줌

# Create your models here.
class Feed(models.Model): # 모델 클래스명은 단수형을 사용 (Feeds(x) Feed(O))
    # id는 자동 추가
    title = models.CharField(max_length=256)
    content = models.TextField()
    created_at = models.DateTimeField(default=timezone.now)
    updated_at = models.DateTimeField(blank=True, null=True)

    def update_date(self): # 나중에 수정할 때 사용
        self.updated_at = timezone.now()
        self.save()

    def __str__(self):
        return self.title
```
<details>
<summary>MTV 패턴에서 "속성"과 "행동"을 보았습니다. Feed의 "속성"과 "행동"은 무엇일까요?</summary>
<br>
<div markdown="1">
Feed의 "속성": title, content, created_at, updated_at <br>
Feed의 "행동": update_date(self), __str__(self)
</div>
</details>


#### View
```python
# ./feedpage/views.py
from django.shortcuts import render
from .models import Feed # 추가. (참고: .models == feedpage.models)

def index(request): # 원래 있던 index 함수 수정.
    feeds = Feed.objects.all()
    return render(request, 'feedpage/index.html', {'feeds': feeds})
```

render의 세 번째 인자인 {'feeds': feeds} 는 context(optional)로서, dict type 객체를 사용하고 있습니다.<br>
view에서 사용하던 python 변수를 html 템플릿으로 넘겨주는 역할을 합니다.(key: 템플릿 변수, value: view의 python 변수)

#### Template
```html
<!-- ./feedpage/templates/feedpage/index.html -->
...
<body>
    <h1>feed page</h1>
    {% for feed in feeds %} 
      <div style="border: 1px solid grey;">
        <a href="/feeds/{{ feed.id }}">더보기</a>
        <p>{{ feed.title }}</p>
        <p>{{ feed.content }}</p>
      </div>
    {% endfor %} <!-- for를 end시킨다는 뜻! 여기서는 들여쓰기로 끝을 못 내니 -->
</body>
...
```

이제 콘솔에서 migrate를 해 줍시다. (-> models.py 다음에 있는 게 낫지 않을까 생각 - 지은) 
> **migrate를 하는 이유?** <br><br>
> 재은이가 알려줄 거임 <br><br>

```bash
$ python manage.py makemigrations  # 내가 짠 파이썬 코드를 DB가 알아들을수 있게 번역하는 명령어
$ python manage.py migrate  # migrate는 DB에 그 내용을 적용하라는 명령어
```
#### seeding <br>
하지만 서버를 켜서 확인해 봐도 제목밖에 안 보입니다. 아직 feed 데이터가 없기 때문이에요! Django 쉘에서 직접 데이터를 추가해 봅시다. 
```bash
$ python manage.py shell
>>> from feedpage.models import Feed
>>> Feed.objects.all()
>>> Feed.objects.create(title='title1', content='hello1')
>>> Feed.objects.get(id=1)
...
>>> exit()
```
다시 서버를 켜서 피드 목록이 잘 뜨는지 확인해 봅시다. 
```bash
$ python manage.py runserver
```
<details>
<summary>시드 데이터를 일일이 만들기 귀찮다면?</summary>
<br>
<div markdown="1">
이럴 때 쓰는게 faker 라는 패키지입니다.
코딩을 할 때 필수적으로 알아야하는 것은 아니지만, 
가짜 데이터를 마구 생성해주는 기능을 가지고 있어서 
방대한 데이터로 웹사이트를 시뮬레이션 하는 것이 필요할 때 특히 유용하게 쓰일 수 있겠죠. 

가상환경에 들어와 있는 상태에서, 터미널에 다음과 같이 입력해 주세요.
```bash
$ pip install faker
```
잘 설치가 되었다면 faker가 어떻게 돌아가는지 한 번 구경해 볼게요.
```bash
$ python manage.py shell
```
```python
>>> from faker import Faker 
>>> myfake = Faker()
>>> myfake.name()
'Danielle Wilson'
>>> myfake.address()
'930 Adams Junction Apt. 939\nDennisshire, GA 59836'
>>> myfake.text()
'Head expert station American among attack. Resource kitchen public list production by such information. Room world guess animal anyone always.'
```

한국어도 가능합니다.
```python
>>> myfake_kr = Faker('ko_KR')
>>> myfake_kr.address()
'서울특별시 종로구 역삼로 (유진최동)'
>>> myfake_kr.name()
'안수진'
```
그러면 이제 한국어로 임의의 Feed를 생성할 수도 있습니다.
```python
>>> from feedpage.models import Feed
>>> Feed.objects.create(title=myfake_kr.bs(), content=myfake_kr.text())
<Feed: 장려하는 24/7 매트릭스>
```
이제 쉘을 끄겠습니다.
```python
>>> exit()
```
다시 서버를 켜서 faker로 만든 피드를 확인합니다. 
```bash
$ python manage.py runserver
```
피드 100개, 1000개를 한꺼번에 만들고 싶다면 어떻게 할까요? 
```python
# feedpage/models.py
...
from faker import Faker # 추가

class Feed(models.Model):
    ...
    def seed(count): # 추가
            myfake = Faker('ko_KR')
            for i in range(count):
                Feed.objects.create(
                    title=myfake.bs(),
                    content=myfake.text()
                )
...
```
```bash
$ python manage.py shell
>>> from feedpage.models import Feed
>>> Feed.seed(20)
>>> exit()
```
다시 서버를 켜서 새로 생긴 피드 20개를 확인해 봅시다!

[faker 더 알아보기](https://github.com/joke2k/faker) <br>
위의 링크로 들어가시면 더 많은 faker 메소드들을 보실 수 있습니다.
</div>
</details>

## CRUD 구현하기
> **CRUD란?** <br><br>
> 대부분의 컴퓨터 소프트웨어가 가지는 기본적인 데이터 처리 기능인 Create(생성), Read(읽기), Update(갱신), Delete(삭제)를 묶어서 일컫는 말이다. 사용자 인터페이스가 갖추어야 할 기능(정보의 참조/검색/갱신)을 가리키는 용어로서도 사용된다. (출처: 위키피디아) <br><br>

#### Create(new)
`index.html` 파일에 새 feed를 만들 수 있는 페이지로 가는 경로를 추가합니다.
```html
# feedpage/templates/feedpage/index.html
...
<body>
    <h1>feed page</h1>
    <a href="/feeds/new">new feed</a> 
...
```
하지만 아직 `/new` 경로가 존재하지 않죠. `feedpage/urls.py`에서 새 경로를 추가해 봅시다. 
```python
# feedpage/urls.py
...
urlpatterns = [
    path('', views.index, name='index'),
    path('new/', views.new, name='new'), # 추가
]
```
`/new`로 들어오는 요청을 처리해 주는 함수를 만들어 주세요. 
```python
# feedpage/views.py
...
def new(request):
    return render(request, 'feedpage/new.html')
```
에디터에서 혹은 터미널에서 `feedpage/templates/feedpage/new.html` 파일을 생성해 주세요. 
```html
<!-- ./feedpage/templates/feedpage/new.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
    <h1>new feed</h1>
    <form action="/feeds/" method="POST">
      {% csrf_token %}
      <p>title</p>
      <input name="title" /> <br />
      <p>content</p>
      <input name="content" /> <br />
      <input type="submit" value="submit" />
    </form>
  </body>
</html>
```

> **http 메소드란?** 클라이언트와 서버 사이에 이루어지는 요청(Request)과 응답(Response) 데이터를 전송하는 방식
```python
# feedpage/views.py
from django.shortcuts import render
from .models import Feed
from django.shortcuts import redirect # 추가
...
# index 함수 코드 변경
def index(request):
    if request.method == 'GET': # index
        feeds = Feed.objects.all()
        return render(request, 'feedpage/index.html', {'feeds': feeds})
    elif request.method == 'POST': # create(form을 이용하여 submit한 형태) 
        title = request.POST['title']
        content = request.POST['content']
        Feed.objects.create(title=title, content=content)
        return redirect('/feeds') 
```
참고로 
```python
Feed.objects.create(title=title, content=content)
```
이 코드를
```python
new_feed = Feed(title=title, content=content)
new_feed.save()
```
이렇게 바꾸셔도 똑같이 작동합니다.

> **render? redirect?** <br><br>
> render는 템플릿을 불러오고, redirect는 url로 이동


#### Read(show)
```python
# feedpage/urls.py
...
urlpatterns = [
    path('', views.index, name='index'),
    path('new/', views.new, name='new'),
    path('<int:id>/', views.show, name='show'), # 추가
    # path를 불러온 후, <converter:name> 형태로 사용
]
```
```python
# feedpage/views.py
...
def show(request, id):
    if request.method == 'GET': # show
        feed = Feed.objects.get(id=id)
        return render(request, 'feedpage/show.html', {'feed': feed})
```
에디터 혹은 터미널에서 `feedpage/templates/feedpage/show.html` 생성
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
    <div>
      <a href="/feeds">home</a>
      <p>{{ feed.title }}</p>
      <p>{{ feed.content }}</p>
    </div>
  </body>
</html>
```

#### Update(edit)
index.html에 edit 페이지로 가는 a 태그를 추가합니다. <br> 
이때, 선택한 특정 feed의 edit 페이지로 가기 위해 feed.id 사용 {{ django python 문법 준수 }}
```python
# feedpage/templates/feedpage/index.html
...
      <div style="border: 1px solid grey;">
        <a href="/feeds/{{ feed.id }}">더보기</a>
        <a href="/feeds/{{feed.id}}/edit">edit</a> #추가
```
feed 내용 수정 위해 input 추가
```python
# feedpage/templates/feedpage/edit.html
...
  <h1>edit feed</h1>
    <form action="/feeds/{{ feed.id }}/" method="POST">
      {% csrf_token %}
      <p>title</p>
      <input name="title" value={{ feed.title }} /> <br />
      <p>content</p>
      <input name="content" value={{ feed.content }} /> <br />
      <input type="submit" value="수정하기" />
    </form>
```

```python
# feedpage/urls.py
...
path('<int:id>/edit', views.edit, name='edit'), # 추가
```

```python
# feedpage/views.py
...
def show(request,id): 
    if request.method == 'GET':
        feed=Feed.objects.get(id=id)
        return render(request,'feedpage/show.html',{'feed':feed})
    elif request.method == 'POST': #추가
        feed=Feed.objects.get(id=id)
        feed.title=request.POST['title']
        feed.content=request.POST['content']
        feed.save()
        return redirect('/feeds/'+str(id)) 
...
def edit(request, id):
    feed = Feed.objects.get(id=id)
    return render(request, 'feedpage/edit.html', {'feed': feed})
```

#### Delete(delete)
> 현재 html form은 GET, POST만 지원합니다. 
```python
# feedpage/urls.py
...
urlpatterns = [
    path('', views.index, name='index'),
    path('new/', views.new, name='new'),
    path('<int:id>/', views.show, name='show'),
    path('<int:id>/delete', views.delete, name='delete'), # 추가
]
```
```python
# feedpage/views.py
...
def delete(request, id):
    feed = Feed.objects.get(id=id)
    feed.delete()
    return redirect('/feeds')
```
```html
<!-- feedpage/templates/feedpage/index.html -->
<h1>feed page</h1>
<a href="/feed/new">new feed</a>
{% for feed in feeds %}
  <div style="border: 1px solid grey;">
    <a href="/feeds/{{ feed.id }}">더보기</a>
    <a href="/feeds/{{feed.id}}/edit">edit</a>
    <a href="/feeds/{{ feed.id }}/delete">삭제</a> <!-- 추가 -->
...
```
> 생각해 볼 것: 그럼 delete 메소드는 어떻게 쓸 수 있을까?

#### 템플릿 상속
`index.html`, `new.html`, `show.html` 세 파일에서 중복되는 코드가 많이 있습니다. html 파일을 만들 때마다 그것들을 일일이 써 줘야 하는 것은 매우 귀찮은 일이기 때문에, Django에서는 **템플릿 상속**이라는 기능을 제공합니다. 

`templates` 폴더 바로 아래에 `base.html`이라는 파일을 만들어 주세요. 그리고  재사용할 코드를 적어 줍시다. 
```html
<!-- feedpage/templates/base.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
  {% block content %}
  {% endblock %}
  </body>
</html>
```
`index.html`, `new.html`, `show.html`에서 `base.html`파일과 중복되는 코드를 지우고 남은 코드 위아래에 다음과 같은 코드를 적어 줍시다.
```html
{% extends 'base.html' %}

{% block content %}
<-- 보여줄 코드 -->
{% endblock content %}
```
`base.html`에서 `<body>` 태그 안의 코드들도 상속받을 수 있습니다. 깃허브나 스택오버플로우에서 볼 수 있는 헤더를 만들어 봅시다.
```html
<!-- feedpage/templates/base.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>snulion</title>
  </head>
  <body>
  <!-- 추가 -->
  <header style="width: 100%; background-color: mediumslateblue; color: white; text-align: left;">Snulion Feed Page</header>

...
```
> **질문:** 헤더 주변에 왜 공백이 생기는 걸까요?
