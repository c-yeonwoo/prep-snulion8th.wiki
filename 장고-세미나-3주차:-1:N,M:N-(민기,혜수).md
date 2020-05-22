## 오늘 강의 소개

이제 우리는 User와 Feed를 만들고(Create), 불러오고(Read), 수정하고(Update), 삭제(Destroy)할 수 있습니다.
회원가입과 로그인도 가능합니다.
이것만 할 줄 아면 이론적으로는 모든 웹서비스를 만들 수 있습니다!

그러나 복잡한 구조를 가진 서비스의 경우 하나를 더 알면 더 효율적으로 구현하고 실수도 줄일 수 있습니다. 바로 **모델 간의 관계맺기**입니다.

모델 간의 관계맺기를 배우기 전에 *데이터베이스*와 *ORM*에 대해서도 잠깐 알아볼게요.

오늘의 세미나를 잘 따라오시면,

- 피드에 댓글을 달고 삭제할 수 있습니다.
- 로그인 했을 때만 글을 작성하고, 자신이 작성한 글만 수정/삭제하게 할 수 있습니다.
- 피드에 '좋아요(Like)'를 누르고, '좋아요' 개수와 내가 좋아한 게시물들을 볼 수 있습니다.
- 다른 유저들을 팔로우 하고 팔로워 수를 표시할 수 있습니다.

# 개념 공부

## 데이터베이스

> 걍 엑셀 파일

데이터베이스는 '각 열의 너비가 고정된' 엑셀파일입니다.
한번 `migration` 을 통해서 만들어지면 다시 migration을 해주지 않는 이상 열은 수정할 수 없고, 행 단위의 수정만 가능합니다.

한 테이블은 한 엑셀시트에 대응합니다.
지금까지 만든 모델들은 다음과 같이 나타낼 수 있어요.

### User

![users table](https://user-images.githubusercontent.com/19246445/56641734-eee87600-66b0-11e9-9756-dbeae483dd74.png)

### Profile

![profiles table](https://user-images.githubusercontent.com/19246445/56641735-ef810c80-66b0-11e9-8cb1-90495e16135e.png)

### Feed

![feeds table](https://user-images.githubusercontent.com/19246445/56641738-ef810c80-66b0-11e9-86d2-9aa2892bda05.png)

## ORM

![django orm](https://djangobook.com/wp-content/uploads/Django_ORM_600.png)

데이터베이스는 *SQL*이라는 언어를 통해서 조작됩니다.
그런데 우리는 그런 언어 모르고도 데이터베이스를 잘 조작해왔습니다.
이건 *ORM* 덕분인데요. 

**실제 실행되는 쿼리**

```sql
INSERT INTO `feeds` (`title`, `content`) VALUES ('피드제목', '피드내용')
```

**우리가 쓰는 코드**

```python
Feed.objects.create(title='피드제목', content='피드내용')
```

ORM이란, 복잡한 데이터베이스 구문을 직접 입력할 필요없이 직관적인 방식으로 사용할 수 있게 하는 도우미입니다.
장고에도 내장되어 있어서, 자동으로 번역해서 쿼리를 실행한 후 데이터를 가져다 줍니다.

## 관계 종류

### OneToOne

첫 출현: [3주차 세미나 참고](https://github.com/yeonnseok/prep-snulion8th/wiki/3%EC%A3%BC%EC%B0%A8:-User-Authentication(%EC%B5%9C%EC%97%B0%EC%84%9D,-%EC%86%A1%EC%A7%80%EC%9D%80))

테이블을 확장하기 위한 관계입니다. 테이블의 한 행에 다른 테이블의 한 행이 1:1로 대응됩니다. 아래와 같은 경우에 사용될 수 있습니다.

- 한 테이블에 데이터를 몰아넣는 게 효율적이지 않을 때
- 보안을 위해 일부 데이터를 따로 관리하고자 할 때

저번 세미나 때 구현해봤던, User와 Profile의 관계가 OneToOne 관계입니다. 한 명의 유저가 하나의 프로필을 갖고, 하나의 프로필은 오직 한 명의 유저에게만 귀속됩니다.

### OneToMany

> 한 Feed에 여러 개의 코멘트를 달고 싶다면 어떻게 할까요?

#### comments 라는 필드를 만들어서 저장하기 (오답)

위에서 데이터베이스 테이블은 '각 열의 너비가 고정되어 있다'라고 이야기했습니다.

##### 문제점

1. 코멘트가 10개 달릴 걸 예상하고 10개 * 1000글자 크기의 열을 만들었습니다. 그런데 이 크기를 초과하는 코멘트가 달린다면?
2. 넉넉하게 100개 * 10000글자 크기의 열을 만들었습니다. 그런데 100개의 피드 중 몇 개를 제외하고는 코멘트가 거의 달리지 않는다면?

#### comment를 저장하는 테이블을 만들어서 관계 맺기 (정답)

코멘트를 별도의 테이블에 저장하되, 이 코멘트가 어디 달린 코멘트인지 정보를 각 코멘트가 갖고 있도록 합니다.

##### 생각해보기

###### authors

| id   | name   |
| ---- | ------ |
| 1    | 사자 |
| 2    | 호랑이 |

###### books

| id   | author_id | title                           |
| ---- | --------- | ------------------------------- |
| 1    | 2         | 쉽게 배우는 알고리즘            |
| 2    | 1         | 해리포터와 마법사의 돌          |
| 3    | 2         | 영어공부 절대로 하지마라!       |
| 4    | 1         | 유지보수하기 어렵게 코딩하는 법 |
| 5    | 1         | 보노보노처럼 살다니 다행이야    |

- 사자 작가가 쓴 책은 뭘까요?
- 호랑이 작가가 쓴 책은 뭘까요?
- '쉽게 배우는 알고리즘'의 저자는 누구일까요?

### ManyToMany

#### OneToMany로 대응이 어려운 경우

위의 사례에서는 관계가 일방적이었습니다.
한 피드는 여러 개의 코멘트를 갖고, 한 코멘트는 하나의 피드에만 속합니다.
하나의 완전히 동일한 코멘트가 여러 피드에 동시에 달리거나, 한 코멘트가 여러 개의 피드에 동시에 속하는 경우는 없었죠.

만약 여럿과 여럿의 관계가 필요하다면 어떨까요?

영화와 등장하는 배우를 알려주는 서비스를 만들려고 합니다.
어벤저스에는 스칼렛 요한슨, 로버트 다우니 주니어 등의 배우가 등장합니다.
그러면 One(영화) To Many(배우) 관계겠군요!
그러면 배우에 `movie_id`가 들어가야하겠습니다.
그런데 스칼렛 요한슨이 출연한 영화는 어벤저스 뿐만 아니라 루시, 공각기동대도 있습니다.
그러면 `movies`라는 칼럼을 만들어야 할까요? `movie1_id`, `movie2_id`, ... 칼럼을 더 만들까요? OneToMany에서 겪은 문제에 다시 마주칩니다.

#### 해결방안

사이를 중개하는 모델`castings`을 만듭니다.

**movies**

| id   | title                       |
| ---- | --------------------------- |
| 1    | 어벤저스                    |
| 2    | 루시                        |
| 3    | 공각기동대: 고스트 인 더 쉘 |
| 4    | 올드보이                    |

**actors**

| id   | name                 |
| ---- | -------------------- |
| 1    | 스칼렛 요한슨        |
| 2    | 로버트 다우니 주니어 |
| 3    | 최민식               |
| 4    | 강혜정               |

**castings**

| movie_id | actor_id | role             |
| -------- | -------- | ---------------- |
| 1        | 1        | 블랙 위도우      |
| 2        | 1        | 루시             |
| 1        | 2        | 아이언맨         |
| 3        | 1        | 미라 킬리언 소령 |
| 4        | 3        | 오대수           |
| 2        | 3        | 미스터 장        |
| 4        | 4        | 미도             |

피드에 좋아요를 누르는 것도 같은 케이스입니다! `Feed`와 `User` 사이에 `Like`라는 모델이 중개해줘야할 것 같네요. 쉬면서 한번 생각해볼까요?

### 용어

알아두면 좋지만 별 거 아닙니다. 너무 집착하지 말 것!

#### Primary Key

테이블의 한 행을 고유하게 식별할 수 있는 정보이며, 절대 바뀌지 않습니다. 주민등록번호 같은거라고 생각하시면 됩니다. (그런데 사실 주민등록번호는 Primary Key로는 부적합해요)

대부분의 경우 숫자를 사용하고, 장고에서는 `id` 라는 정수 Primary Key를 자동으로 만들어줍니다.

#### Foreign Key

어떤 테이블이 가지고 있는 다른 테이블의 Primary Key입니다.

OneToMany의 사례에서는 `author_id` 가 Foreign Key겠죠?

# 핸즈온 1. OneToMany

핸즈온에서는 `1:N`, `M:N` 관계를 직접 다루어 보려고 해요.

`1:N`관계는 `ForeignKey`를 이용한 댓글 구현, `M:N`관계는 `ManyToManyField`를 이용한 좋아요와 팔로우 기능을 추가해볼거에요! 

**본격적인 핸즈온 세션 시작에 앞서 migration과 DB를 날려주세요!**

- 윈도우인 경우
  1. 가장 상위 폴더의 `db.sqlite3` 파일과
  2. `snulion7th` 프로젝트 안(메인 프로젝트)의 `__pycache__` 폴더안의 내용을 지워줍니다.
  3. 각 앱 폴더 안의 `migrations` 폴더 안에서, `__init__.py`를 제외한 파이썬 파일들을 지워 줍니다. 
- 맥의 경우
  - db.sqlite3 파일을 삭제해 줍니다.
  - 터미널에서 아래와 같은 명령어를 실행합니다.

```bash
$ find . -path "*/migrations/*.py" -not -name "__init__.py" -delete
$ find . -path "*/migrations/*.pyc"  -delete
```

## FeedComment

![웹 1920 – 1](https://user-images.githubusercontent.com/31411284/56836838-5a019a80-68b3-11e9-86dd-fd537063969d.png)
> `FeedComment` 모델을 추가하고, 생성과 삭제를 구현해 봅시다.

### Model

`Feed` 클래스 코드 밑에 `FeedComment` 클래스를 작성해 줍니다. _(파이썬 컨벤션: 클래스명은 `PascalCase`)_

```py
# ./feedpage/models.py
...
class FeedComment(models.Model):
    content = models.TextField()
    feed = models.ForeignKey(Feed, on_delete=models.CASCADE)
    created_at = models.DateTimeField(default=timezone.now)

    def __str__(self):
        return str(self.id)
```

<details>
  <summary>파스칼 표기법이란 무엇일까요?</summary><br>
  <ol>
    <strong>파이썬 컨벤션!</strong><br>
      파이썬에서는 클래스의 이름을 `PascalCase`로 만들어주는 컨벤션이 있습니다. 즉 단어의 시작을 대문자로 해두는 것! 이밖에도 여러 컨벤션들이 있는데, 궁금하면 <a href="https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/">링크</a>를 보도록 해요!

  </ol>
</details>



모델 간의 `1:N` 관계를 설정해 주는 `ForeignKey()` 메소드가 등장했습니다. 장고에서는 이 한 줄로 간단하게 `1:N`의 관계 설정이 끝납니다.
앞서 세미나에서 설명한 것처럼 `Foreignkey`라는 것은 `1:N`관계를 구성하기 위해서 필요한 요소로, 즉 1이 되는 모델의 `primary key` 값입니다.
특정 `Feed`의 아이디를 가지고 있는 여러가지 `FeedComment`들, 즉 하나의 글에 여러가지 댓글이 달리게 되는 것 입니다. 

- `ForeignKey` 메소드 쓰는 법 <br>
  - `Feed` `1:n`에서 1이 되는 모델을 가리킵니다. (`Feed` : `FeedComment` = 1 : n)
  - `on_delete=models.CASCADE` FeedComment가 참조하는 Feed가 삭제될 시 해당 `FeedComment`들의 존속여부를 결정합니다. CASCADE는 삭제된 Feed를 참조하는` FeedComment`들도 모두 삭제하라는 의미입니다. <br>

<details>
  <summary>CASCADE란 뭘까요?</summary><br>
  <ol>
    SQL에서 쓰는  `ON DELETE CASCADE`를 장고에서 쓰는 방식입니다. 반대로 `FeedComment` 를 삭제한다고 해서 이 `FeedComment`가 참조하고 있는 `Feed`가 삭제되는 것은 아닙니다. 참조하고 있는 `tuple`(여기서는 생성된 각각의 모델 인스턴스를 의미합니다!!)이 삭제되는 경우만 해당 `tuple`을 참조하는 다른 `tuple`들이 모두 삭제됩니다. 간단히 말해 글이 삭제되면 댓글도 모두 삭제된다는 뜻! 궁금하면 <a href="https://docs.djangoproject.com/en/2.2/ref/models/fields/">링크</a>에 가서 `CASCADE`를 찾아보도록 해요! <a href = "https://www.opentutorials.org/course/2614/15110">SQL문법</a>에 대해서 꼭 이해할 필요는 없지만 알아두면 유익하답니다!
  </ol>
</details>

이제 `migrate`를 해 줍니다. 

```bash
$ python manage.py makemigrations
$ python manage.py migrate
```

### Seed

`migrate`가 잘 되었는지 확인해봅시다.
장고 쉘에 들어가서 `FeedComment` 데이터를 추가해 봅시다.

```bash
$ python manage.py shell
```

우리는 Foreign key로 Feed의 id를 잡아주었고, feed라는 필드를 만들어주었으니 생성시에도 feed를 가져와서 생성해볼게요! 
예를 들어 아이디가 1인 `feed`에 댓글을 달고 싶으면 생성시 `feed=Feed.objects.get(id=1)` 이런식으로요!

```bash
>>> from feedpage.models import Feed, FeedComment 
>>> Feed.objects.create(title="feed 1", content="content 1")
>>> FeedComment.objects.create(feed=Feed.objects.get(id=1), content = 'feed comment 1')
>>> FeedComment.objects.create(feed=Feed.objects.get(id=1), content = 'feed comment 2')
...
```

이때 shell에서 `OperationalError: no such table: feedpage_feedcomment`와 같은 에러가 나시는 분들은, shell을 끄고 `db.sqlite3`을 삭제한 후 다음과 같이 입력해주세요!
```bash
$ python manage.py makemigrations
$ python manage.py migrate --run-syncdb
```

또한 우리는 feed_id 라는 용어로 FeedComment를 생성 할 수 있습니다.
feed라는 ForeignKey를 받을때 그 feed의 id라는 뜻으로 해당 피드아이디와 1:n관계를 맺어 생성하겠다는 뜻입니다!

```bash
...
>>>FeedComment.objects.create(feed_id=1, content='feed comment 3')
...
```

쉘을 끄고 서버를 켜서 글에 댓글들이 잘 달렸나 확인해 봅니다. 

```bash
>>> exit()
$ python manage.py runserver
```

아직 템플릿에서 댓글을 보여주도록 하지 않았기 때문에 댓글이 보일리가 없죠 !! 그럼 댓글이 보이도록 해보겠습니다.

### Template

이제 `Template`를 만져봅시다.
저번 주에 만든 `index.html` 파일에 `FeedComment`를 보여 주는 코드를 추가합시다.

```html
<!-- ./feedpage/templates/feedpage/index.html -->
...
    <p>{{ feed.title }}</p>
    <p>{{ feed.content }}</p>
    <!-- 여기서부터 새로 추가한 코드 -->
    {% for c in feed.feedcomment_set.all %}
      <p>{{ c.content }}</p>
      <form action="/feeds/{{ feed.id }}/comments/{{ c.id }}/" method="POST">
        {% csrf_token %}
        <button>댓글 삭제</button>
      </form>
    {% endfor %}
    <form action="/feeds/{{ feed.id }}/comments/" method="POST">
      {% csrf_token %}
      <input type="text" name="content" />
      <button type="submit">댓글 달기</button>
    </form>
    <!-- 새 코드 끝 -->
  </div>
{% endfor %}

```

여기서 feed라는 이름으로 가져온 특정 Feed의 FeedComment들을 c라고 해서 포문을 돌리는 것을 볼 수 있는데요!<br>
`feed.feedcomment`라고 하지않고 `feed.feedcomment_set`이라고 하는 것을 알 수 있습니다. 왜그럴까요?<br>
1:N관계를 맺어주는 경우, 한 개의 Feed에는 여러개의 FeedComment가 생성될 수 있지만 한 개의 FeedComment는 한 개의 Feed만을 가집니다. 그것이 1:N이죠! <br>
따라서 1의 입장에서는 `자신.모델이름소문자_set`이라는 용어로 자신의 n관계 셋을 불러오고, n의 입장에서는 `자신.모델이름소문자`의 형태로 관계맺어진 1을 불러옵니다.<br>

* Feed "어떤피드"가 1:n 관계맺은 FeedComment를 모두 불러올 때 =  어떤피드.feedcomment_set
* FeedComment "어떤피드코멘트"가 1:n 관계맺은 Feed를 불러올 때 = 어떤피드코멘트.feed

이제 새로 만든 `댓글 달기`와 `댓글 삭제` 버튼이 실제로 작동하게 해 봅시다!

### Routing

`FeedComment`의 생성과 삭제를 담당하는 url을 추가합니다. 바로 앞에서 추가한 form들의 action으로 이미 들어가 있는 경로들입니다. 

```py
# ./feedpage/urls.py
...
urlpatterns = [
    ...
    path('<int:id>/comments/', views.create_comment, name='create_comment'),
    path('<int:id>/comments/<int:cid>/', views.delete_comment, name='delete_comment'),
]

```

인자들이 <int: > 안에 넣어준 이름(id,cid)을 통해 view로 전달될 때`feed`의 아이디인지 `feedcomment`의 id인지 분간할 수 있겠죠?

### View

```py
# ./feedpage/views.py
from django.shortcuts import render
from .models import Feed, FeedComment # FeedComment 추가
from django.shortcuts import redirect
...
def create_comment(request, id):
    content = request.POST['content']
    FeedComment.objects.create(feed_id=id, content=content )
    return redirect('/feeds')

def delete_comment(request, id, cid):
    c = FeedComment.objects.get(id=cid)
    c.delete()
    return redirect('/feeds')

```

생성하는 경우 `feed`의 `id`를 가지고 생성되고, 지울때는 `feedcomment` 의 아이디로 지우는 것을 볼 수 가 있습니다!

서버를 켜서 잘 작동하는지 확인해 봅시다!

## 회원가입, 로그인과의 연계

![웹 1920 – 2](https://user-images.githubusercontent.com/31411284/56836841-5d952180-68b3-11e9-9325-b24e18cb4c63.png)

자 이제 저번 시간에 배웠던 것을 활용해볼게요!
우리는 지금 로그인, `feed` 작성, 삭제, `feedcomment` 작성, 삭제를 할 수 있지만,

로그인하지 않고도 누구나 글과 댓글을 작성하고, 누구나 모든 글과 댓글을 삭제할 수 있습니다.
간단하게 코드를 추가하여 로그인한 사람만 글을 쓸 수 있고, 그리고 글쓴이와 댓글쓴이만 글을 삭제할 수 있도록 합시다. 

그러기 전에 우선 할 일이 있습니다.
바로 `Feed` 모델에도 `User`와의 1:n관계를 맺게 하는 것 입니다!


그래야 누가 쓴 `feed`인지 알수 있고 글쓴이에게만 삭제할 권한을 줄 수 있겠죠?

```py
# ./feedpage/models.py
from django.db import models
from django.utils import timezone
from faker import Faker
from django.contrib.auth.models import User   ##<--추가
...
class Feed(models.Model):
   ...
   author = models.ForeignKey(User, null=True, on_delete= models.CASCADE)    

...
class FeedComment(models.Model):
   ...
   author = models.ForeignKey(User, null=True, on_delete=models.CASCADE)
...

```

우선 모델에 필드를 추가해줍니다. 현재 User 모델이 /feedpage/models.py 에 없기 때문에 우선 User 모델을 import 해줍니다.

그리고 `FeedComment` 를 만들때 `Feed`와 1대N 관계를 맺어준 것 처럼 `Feed`,`FeedComment`에도 `author` 필드를 만들고 `ForeignKey` 로 `User`를 참조하게 해줍니다.

모델의 필드가 변했으니 db.sqlite3 파일을 지워주고 다시 migration을 해주세요!
```bash
 $ python manage.py makemigrations
 $ python manage.py migrate
```




```py
# ./feedpage/views.py
...
from django.contrib.auth.models import User       ##<--추가
...
def index(request):
    if request.method == 'GET':
        feeds = Feed.objects.all()
        return render(request, 'feedpage/index.html',{'feeds' : feeds})
    elif request.method == 'POST':
        title = request.POST['title']
        content = request.POST['content']
        Feed.objects.create(title = title, content = content, author = request.user)  ##<--수정
        return redirect('/feeds')

    feeds = Feed.objects.all()
    return render(request, 'feedpage/index.html', {'feeds':feeds})
...
def create_comment(request, id):
    content = request.POST['content']
    FeedComment.objects.create(feed_id=id, content=content, author = request.user) ##<-수정
    return redirect('/feeds')
...
```

그 다음은 `views.py` 에서 피드를 생성할 때 생성하는 유저를 참조하게 해줍니다!
우선 User를 import 해줍니다. 그리고 각각 피드와 댓글 생성시 author를 배정해줍니다!
이제 글과 댓글에 권한을 줄 준비를 마쳤습니다.

### 글, 댓글 작성 권한

```py
# ./feedpage/templates/feedpage/index.html
...
<h1>feed page</h1>
{% if user.is_authenticated %}        ##<--추가
        <a href = "/feeds/new"> new feed </a>
{% endif %}                           ##<--추가
...

```

이제 `user` 가 로그인 했는지 확인하고, 로그인 된 경우만 글을 쓸 수 있습니다.


<details><summary>댓글 작성에 대한 권한은 직접해보세요 !! </summary>
<p>

```python
#/feedpage/templates/feedpage/index.html
...
      {% if user.is_authenticated %}    ##<--추가
        <form action="/feeds/{{ feed.id }}/comments/" method="POST">
          {% csrf_token %}
          <input type="text" name="content" />
          <button type="submit">댓글 달기</button>
        </form>
      {% endif %}                       ##<--추가
...
```

</p>
</details>

### 글, 댓글 삭제 권한

```py
# ./feedpage/templates/feedpage/index.html
...
{% if request.user == feed.author %}                                      ##<--추가
  <a href = "/feeds/{{feed.id}}/delete" onclick="return confirm('정말 삭제하시겠습니까?')">삭제</a>
{% endif %}                                                               ##<--추가
...

```

글을 삭제하도록 요청하는 유저가 글쓴이와 같은 유저인 경우만 삭제버튼이 보이도록 했습니다.

<details><summary>댓글 삭제에 대한 권한은 직접해보세요 !! </summary>
<p>

```python
#/feedpage/templates/feedpage/index.html
...
      {% for c in feed.feedcomment_set.all %}
        <p>{{ c.content }}</p>
        {% if request.user == c.author %}     ##<--추가
          <form action="/feeds/{{ feed.id }}/comments/{{ c.id }}/" method="POST">
              {% csrf_token %}
              <button>댓글 삭제</button>
          </form>
        {% endif %}                           ##<--추가
      {% endfor %}
...
```

</p>
</details>

서버를 켜서, 두 개의 아이디를 새로 만들고 (오늘 데이터 파일을 지워줬기 때문에 이전에 만들어주었던 아이디는 없어졌습니다) <br>
본인이 쓴 댓글만 지울 수 있는지 확인해보세요 !!

# 핸즈온 2. ManyToMany

다음 두 핸즈온에서는 좋아요와 팔로우 기능을 통해서 M:N을 구현해 볼 것입니다.

## Like

![웹 1920 – 3](https://user-images.githubusercontent.com/31411284/56836842-5d952180-68b3-11e9-9ae7-23689f917cbe.png)

![웹 1920 – 4](https://user-images.githubusercontent.com/31411284/56836844-5d952180-68b3-11e9-9d0b-8c8a2605da05.png)

우선 좋아요 기능부터 만들어 보겠습니다. 좋아요 기능을 구현하기 위해서는 어떤 요소들을 고려해보아야 할까요?
우선 좋아요를 누를 **유저** 가 있고, 좋아요 버튼이 있을 **글(피드)** 가 있을 것 입니다. 
중간테이블로써의 역할은 무엇이 있을까요? 우리는 좋아요를 누르고 다시 누르면 그것이 취소가 되기를 바랍니다.
따라서 어떤 `User`와 어떤 `Feed`의 중간테이블인 어떤 `Like`가 존재하는지 안 하는지에 대한 정보가 필요합니다.

'좋아요' 기능을 구현하며 Feed : User의 관계를 관리하는 'Like' 모델을 수동으로 만들어보겠습니다.

### Model

User는 여러 개의 Feed에 좋아요를 누를 수 있고, 각 Feed는 여러 유저로부터 좋아요를 받을 수 있습니다.

```python
# feedpage/models.py

class Feed(models.Model):
    ...
    like_users = models.ManyToManyField(User, blank=True, related_name='like_feeds', through='Like')     # 추가

...

class Like(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    feed = models.ForeignKey(Feed, on_delete=models.CASCADE)
    created_at = models.DateTimeField(auto_now_add=True)

...

```

`Feed` 모델에 `ManyToManyField` 를 선언하였습니다.

- `blank=True`는 이 field가 비어있어도 괜찮다는 뜻입니다. 따로 이 옵션을 명시하지 않으면 기본값은 `False`로 적용됩니다.

  > `null=True`와 `blank=True`는 다릅니다! 다음 글을 참고하세요.
  >
  > [(번역) Django Tips #8 Blank or Null?](https://wayhome25.github.io/django/2017/09/23/django-blank-null/)

- `related_name`: User에서 접근할 때 related_name으로 feed에 접근할 수 있습니다.
  > 즉 feed에 like_users라는 테이블을 만들어준 것처럼, user에도 (related_name으로 지정한) like_feeds라는 테이블이 생기게 됩니다. feed.like_users는 해당 feed에 좋아요를 누른 유저들일테고, user.like_feeds는 해당 user가 좋아하는 feeds겠지요.
  > <br>
  > <br> 
  > 📌 Q. 그렇다면 `user.feed_set`은 뭘까요? hint! feed.author을 유심히 관찰해보세요!<br>
  > <br>
  > 바로, 해당 user가 작성한 feed를 모두 가지는 set입니다.<br>
  > 궁금한 분들은 서버를 켜서 첫번째로 생성한 유저로 로그인하여 두 개의 피드를 작성한 뒤, <br>
  > 쉘을 켜고 다음 코드를 실행해보세요 <br>
```bash
>>> from feedpage.models import Feed, FeedComment
>>> from django.contrib.auth.models import User 
>>> user1=User.objects.get(id=1)
>>> user1.feed_set
>>> user1.feed_set.get(id=1)
>>> user1.feed_set.get(id=2)
```


- `through` 옵션은 중간 테이블을 나타내는 모델을 지정하는데 사용합니다. 이 경우 `Like` 모델을 중간 테이블로 사용하겠다는 것입니다.

중간 모델인 `Like`를 만들었습니다. 

- 이 모델이 `User`와 `Feed`를 참조하고 있음을 명시해줍니다.
- 우리가 '추가 정보'로 저장하고자 했던 것(`created_at`)도 테이블을 만들어 줍니다.

### Routing: Url pattern 추가

```python
# feedpage/urls.py

urlpatterns = [
	...
	path('<int:pk>/like/', views.feed_like, name='like'),
]

```

'좋아요' 버튼을 누르면 연결될 링크는 `/feeds/{{ feed.id }}/like`가 될 것입니다.

- 왜 여기서 `<int:>` 안에 평소처럼 `id`가 아니라 `pk`라고 써져 있을까요?
이 안에 들어가는 이름은 변수이므로 정해진 이름이 있는게 아니고,
전달해주는 내용이 `Like` 모델이 `ForeignKey`로 받아올 `Feed` 모델의 `Primarykey` 라는 뜻 입니다. 즉 간단히 말하면 특정 피드의 아이디를 가져와서 `Like` 모델의 `Feed` 필드의 값으로 저장하겠다는 것을 쉽게 알수 있게 해줍니다.

### View: `feed_like` 메소드 추가

이제 `feed_like` 메소드를 추가해 `Like`모델을 생성할 수 있도록 하겠습니다.

```python
# views.py
from .models import Feed, FeedComment, Like              # Like 추가
...
from django.contrib.auth.models import User

...
def feed_like(request, pk):
    feed = Feed.objects.get(id = pk)
    like_list = feed.like_set.filter(user_id = request.user.id)
    if like_list.count() > 0:
        feed.like_set.get(user_id = request.user.id).delete()
    else:
        Like.objects.create(user_id = request.user.id, feed_id = feed.id)
    return redirect ('/feeds')

```

`feed_like` 메소드를 살펴보면,

- `url`의 `pk`를 갖고 해당 `feed`를 찾고,
- 로그인한 유저의 아이디(`request.user.id`)로 해당 `feed`의 좋아요를 필터링한 후, 결과 리스트를 받습니다.
- 즉 1. 해당 아이디(`pk`)의 피드가  2.현재 이 요청을 한 유저의 아이디를 가진 3. `like` 모델이 몇개 있느냐를 물어보는 것 입니다.
- 간단히 말하면 `pk`아이디와 요청한 유저의 아이디를 동시에 가진 라이크 모델의 목록입니다.
- 먼저 `if/else`문의 `else`를 보자면, 아직 아무 `Like`모델도 없을때는 이 리스트의 크기가 0일 것이고, 이 메소드를 실행시키는 경우 `pk`아이디의 피드와 요청 유저 아이디의 유저를 가진 `Like`모델을 생성해내게 될 것입니다.
- 그 후 다시 이 메소드를 실행시키는 경우 당연히 그 리스트의 크기는 0보다 클 것이므로(1개니까요!) `Like` 모델을 없애줍니다. 이로써 좋아요가 없는 경우 좋아요를 누를수 있고, 좋아요를 이미 누른 경우 취소할 수 있게 됩니다! 
- 작업을 완료하면 '/feeds'로 redirect합니다. 사실상 새로고침입니다.

> model.objects.filter()은 조건에 맞는 여러 행의 querySet을 반환합니다.
> cf. .get()은 단일 행을 반환하기에 chaining(다른 메소드를 뒤에 이어 걸어 사용하는 것)이 불가능하지만, .filter()는 가능합니다.
> 지난 세미나를 참고해보세요!!

### Template: 좋아요 버튼 추가

이제 우리가 해준 routing 과 작성한 메소드를 요청할 templates 를 만져줍시다.

```python
# feedpage/templates/feedpage/index.html
...
      <a href="/feeds/{{ feed.id }}/like">{{ feed.like_users.count }} Likes</a> ##<---추가
      <a href="/feeds/{{ feed.id }}">더보기</a>
...

```

의미상 버튼이라고 했지만 기능적으로는 anchor로 구현했습니다. <br>
<br>
이 버튼을 누르게 되면 특정 피드의 id에 대한 feed_like함수를 실행할 것이고 Like가 없으면 좋아요를 누를수 있도록,
Like가 있으면 취소를 할 수 있도록 해줄 것 입니다! 오른쪽에는 현재 좋아요 수가 보여지고 있습니다.
이는 해당 피드에 대한 좋아요의 갯수, 정확하게 말하면 해당 피드에 좋아요를
누른 유저 수를 말해줍니다.(like_users를 사용하는 것을 주목하세요!)

base.html을 수정하여 상단 부분에 자신이 좋아한 글이 몇개인지 간단히 보여주도록 하겠습니다.

```python
# base.html
            ...
      {% if user.is_authenticated %}
        {{ user.username }}님, 안녕하세요
        <br>
        학교: {{ user.profile.college }}
        <br>
        전공: {{ user.profile.major }}
        <br>
        <div style="text-align: right">                 ##<--추가
          내가 좋아한 글 : {{ user.like_feeds.count }}개    ##<--추가
        </div>                                          ##<--추가
        <a href="{% url 'mypage'%}">마이페이지</a>
        <a href="{% url 'logout'%}?next={{request.path}}">로그아웃</a>
      {% else %}
        <a href="{% url 'signup' %}">회원가입</a>
        <a href="{% url 'login'%}?next={{request.path}}">로그인</a>
      {% endif %}
```

숙제를 해온 것에 따라 각자 base.html 코드가 조금씩 다를 수 있습니다. 좋아하는 글 개수를 보여주면 좋겠는 곳에 적절하게 세 줄로 된 div 태그 코드를 넣어주세요 :)

여기서는 해당 유저가 좋아요를 누른 갯수를 보여줍니다.
여기서는 feeds_liked를 사용하는 것을 볼 수 있습니다!

모델의 필드가 변했으니 db.sqlite3 파일을 지워주고 다시 migration을 해주세요!

접속해서 잘 작동하는지 확인해봅시다.

## Follow

![웹 1920 – 5](https://user-images.githubusercontent.com/31411284/56836846-5e2db800-68b3-11e9-8888-5656abf2a4d1.png)
![웹 1920 – 6](https://user-images.githubusercontent.com/31411284/56836848-5e2db800-68b3-11e9-99e3-cae1bcd8e6fa.png)

이번에는 '팔로우' 기능 구현을 해보겠습니다!
팔로우를 구현하려면 무엇을 고려해야할까요? 좋아요와 다르게 팔로우는 유저 모델들간에 일어나는 일입니다.
User : User의 관계를 정립하는 'Follow' 모델을 만들어봅시다!

### Model

#### 중간모델 `Follow` 생성

이번에도 중간모델을 생성해줍니다. 팔로우하는 사람, 팔로우받는 사람의 필드가 있고 각각 유저에 대하여 1:N관계를 맺습니다.
즉 한 사람이 여러 사람을 팔로우하고, 여러사람들에게서 팔로우를 받을 수 있는 것이죠. (영어문법이 거슬리긴 하지만 일단 이렇게 써봅시다!)

```python
#accounts/models.py

...
class Follow(models.Model): 
    follow_to = models.ForeignKey(User, related_name = 'follow_to', on_delete=models.CASCADE)
    follow_from = models.ForeignKey(User, related_name = 'follow_from', on_delete=models.CASCADE)

    def __str__(self):
        return '{} follows {}'.format(self.follow_from, self.follow_to)

...

```

- user to user 관계를 정립해줄 중간모델 Follow를 먼저 정의해줬습니다!
- Follow 클래스를 print했을때 누가 누구를 팔로우하는지 그 관계를 곧바로 알 수 있도록 `__str__` 메소드를 정의했습니다!! 파이썬의
- format 메소드를 사용해보았습니다.

#### User모델에 `follow` 필드추가

위에서 Follow라는 중간모델을 만들어줬으니, 이 중간모델을 User와 연결시켜줘야겠죠?
그런데 User모델은 우리가 만든 것이 아니라 이미 장고에서 제공하고 있는 모델을 사용하기 때문에 조심해야 한다고 했습니다.
그래서 Profile 모델을 만들어서 user 모델을 관리했었죠.

User 모델을 확장하는 방법은 <a href = "https://wikidocs.net/6651" >여러가지 </a>가 있습니다. 
하지만 각 방법에 따라서 위험성이 따릅니다! 직접 이런식으로 유저 모델에 필드를 추가할 수 있지만,

```python
# models.py

...

User.add_to_class('follows', models.ManyToManyField('self', through = Follow, related_name = 'followed', symmetrical=False)) 
...

```

이렇게 직접 User모델에 필드를 추가하는 "트릭"은 나중에 <a href="https://groups.google.com/forum/#!topic/django-users/o12Uzhp4k7A">여러가지 문제</a>가 발생할 수 있답니다. 안정적이지 않다는 군요!

따라서 저번시간에 만들었던 Profile모델을 이용하여 유저를 안전하게 확장해보겠습니다. 
다시 팔로우 모델을 수정해 봅시다.

```python
#accounts/models.py

...
class Follow(models.Model): 
    follow_to = models.ForeignKey(Profile, related_name = 'follow_to', on_delete=models.CASCADE)
    follow_from = models.ForeignKey(Profile, related_name = 'follow_from', on_delete=models.CASCADE)

    def __str__(self):
        return '{} follows {}'.format(self.follow_from, self.follow_to)

...

```

이렇게 유저와 유저간이 아닌, 각 유저들이 1:1관계로 갖고 있는 프로파일에 접근하여 팔로우를 규정해주겠습니다.
이제 프로파일모델에 팔로우를 추가해주겠습니다!


```python
#accounts/models.py

...

class Profile(models.Model):
...
    
    follows = models.ManyToManyField('self', through = 'Follow', blank=True, related_name = 'followed', symmetrical=False)

...

```



- `models.ManyToManyField('self')`를 이용하면 ManyToMany에서 자기 자신을 언급할 수 있습니다.즉 자기 자신이 속한 클래스간의 M:N관계를 맺는 것 입니다. (프로필 사이의 M:N 팔로우!)
- 각 `Profile` 들을 매개할 중간 테이블 'Follow'를 through 옵션의 값으로 지정해줍니다.
- 따로 parameter를 전달해주지 않을때, `symmetrical=True`가 디폴트값으로 작용합니다. 따라서 `symmetrical=False`라고 반드시 명시해주어야 합니다.
  - symmetrical이라는 말은 대칭을 의미합니다! 즉 한방향에서 팔로우하면 즉시 다른 방향도 팔로우 해주게 되는 것이죠! 팔로우가 아닌 다른 상황에서는 True를 사용해야 할 지도 모릅니다!
  - False라고 따로 명시해주지 않으면 -> profile1이 profile2를 팔로우했을때, profile2가 자동으로 profile1을 팔로우하게 되는 <- 이런 강제 맞팔 상황이 벌어지게 됩니다. Facebook의 친구추가, 싸이월드의 일촌맺기 등의 경우엔 맞팔(?)이 기본값이므로 symmetrical=True라고 설정해주는게 맞겠죠! 하지만 우리는 지금 인스타그램, 트위터처럼 follow하는 사람과 follow당하는 사람이 불일치되는 상황을 허용하기 때문에, 위와 같이 symmetrical=False로 설정해주시면 됩니다~!

### Routing

팔로우 버튼을 누르면 이동할 url부터 작성해봅시다. seminar/feedpage가 아닌, seminar/seminar 폴더에서 다음의 url 패턴을 추가해줍시다.

```python
#seminar/urls.py

urlpatterns = [
    path('admin/', admin.site.urls),
    path('',feedpage.views.index, name='index'),
    path('feeds/',include('feedpage.urls')),
    path('accounts/', include('django.contrib.auth.urls')),
    path('accounts/signup/', accounts.views.signup, name='signup'),
    path('accounts/mypage/', accounts.views.mypage, name='mypage'),
    path('accounts/<int:pk>/follow/', accounts.views.follow_manager, name='follow'),  ##<-추가
]
```

'팔로우하기' / 혹은 '언팔로우하기' 링크를 클릭했을때 연결될 url 주소는 

`/feedpage/{{ feed.author.id }}/follow`입니다.
실행할 메소드의 이름은 follow_manager 입니다.

#### View: `follow_manager` 메소드 추가

이제 실제로 팔로우를 실행하는 메소드를 추가해줍시다.

(맨처음엔 메소드 이름을 Follow라고 만들어줬었는데, 그랬더니 model 파일에서 만들어준 Follow모델하고 이름이 중복되어 충돌이 생겼습니다! 충돌을 피하기 위해 follow_manager라고 새로운 이름을 지어줬습니다! 이렇게 정해져있는 명칭들에 대해서 주의해야 합니다.)

```python
# accounts/views.py
...
from django.shortcuts import render
from django.contrib.auth.models import User
from .models import Profile, Follow    ##<---Follow 추가
from django.contrib import auth
from django.shortcuts import redirect
...

def follow_manager(request, pk):
    follow_from = Profile.objects.get(user_id = request.user.id)
    follow_to = Profile.objects.get(user_id = pk)

    try:
        following_already = Follow.objects.get(follow_from=follow_from, follow_to=follow_to)
    except Follow.DoesNotExist:
        following_already = None

    if following_already:
        following_already.delete()
    else:
        # Follow.objects.create(follow_from=follow_from, follow_to=follow_to)
        f = Follow()
        f.follow_from, f.follow_to = follow_from, follow_to
        f.save()

    return redirect('/feeds')

```

`follow_manager` 메소드를 한번 자세히 살펴봅시다!

- 현재 로그인한 유저의 계정 정보를 토대로 팔로우를 실행 하는 Profile을 찾아 follow_from 변수에 할당합니다.
- url의 pk를 통해 follow_to의 대상이 될 유저 정보를 토대로 팔로우를 할 대상 Profile을 찾습니다. 그리고 follow_to 변수에 할당합니다.
- follow_from 프로파일과 follow_to 프로파일의 팔로잉 관계과 기존에 이미 형성되어있는지 아닌지를 following_already로 확인할겁니다!
- Like에서 했던 것과 유사합니다. 해당 관계가 기존에 존재하지 않는데 .get을 쓰면 에러가 발생하므로, 예외처리를 해줍니다! 기존에 관계가 결성되어 있지 않을 시, following_already 변수엔 None값을 할당합니다!(이를 위해 사용하는 파이썬 구문이 바로 try except 입니다. try 부분에서 에러, 즉 Follow.object가 존재하지 않는 경우 에러를 일으키고, except 구문을 실행시킵니다.)
- if/else문을 이용해 팔로우/언팔로우 기능을 나눕니다.
- following_already가 None값이 아니라면, 즉, 요청된 팔로잉 관계가 이미 정립되어 있는 상태라면, 그 내역을 delete해 언팔하게 합니다.
- 반대로, 요청된 팔로잉 관계가 기존 Follow 모델에 존재하지 않아 following_already가 None이라면, 새로운 Follow 모델을 생성해 팔로우 관계를 정립해줍니다.
- 위의 모든 작업을 완료한 뒤엔 '/feeds'로 redirect해줍니다.

### Template: '팔로우하기' or '언팔로우하기' 링크 추가해주기!

```html
# index.html

...
	
      <p>{{ feed.title }}</p>
      <p>{{ feed.content }}</p>
      <!--수정!-->
      <p>작성자:<strong>{{feed.author.username}}</strong>
        (following: {{ feed.author.profile.follow_to.all.count }} / follower: {{ feed.author.profile.follow_from.all.count }})
        {% if user.is_authenticated %}
          {% if request.user != feed.author %}
            <a href="/feeds/{{ feed.author.id }}/follow">
              {% if request.user.profile not in feed.author.profile.follows.all %}
                  팔로우
              {% else %}
                  팔로우 취소
              {% endif %}
            </a>
          {% endif %}
        {% endif %}
      </p>
...


```

- 피드 작성자 유저네임 옆에  feed.author.profile.follow_from.all.count로 해당 사람을 follow하고 있는 사람(follower:)과, feed.author.profile.follow_to.all.count로 해당 사람이 follow하고 있는 사람(following:)의 명수를 조회할 수 있게 했습니다!

- feed의 author(즉, 유저!) profile을 찾은뒤, 그 프로파일이 갖고있는 follow_to와 follow_from의 갯수를 카운트해준 것 입니다!


- 먼저 if문을 통해, 사용자가 로그인이 되어있는지 확인한 후 자기자신이 아닌 사람들의 계정 옆에만 팔로우/언팔로우 버튼이 뜨게 했습니다!
- 또, 그 하단에 if / else 문을 사용해 현재 로그인되어 있는 유저의 프로파일이 글 작성자의 follows목록에 없을시 '팔로우'가, follows목록에 있을 시 '팔로우 취소'가 나타나도록 설정해줬습니다!!


###  db 삭제 후 다시 생성하기

모델의 필드가 변했으니 db.sqlite3 파일을 지워주고 다시 migration을 해주세요!
서버를 켜서 확인해봅시다!

# 마무리

-댓글, 좋아요, 팔로우 구현을 완성했습니다!
-이런 것들을 ORM이라고 부릅니다.
-유저 모델은 안전하게 확장해줍시다!

깃허브에 푸시해 줍시다!

```bash
git add .
git commit -m "4-1:N,M:N"
git push
```

## 생각해 볼 점

- user 모델을 어떻게 확장하는 것이 좋을까요?
- Symmetrical을 True 로 쓴다면 언제 쓸까요?
- feed.author.profile.follow_from.all.count 와 같은 방식으로 쓰는 것 보다 좋은 방법은?

## 과제

### 기본과제


### 심화과제



# 참고자료

https://docs.djangoproject.com/en/1.10/topics/db/examples/many_to_many (영문)

https://code-examples.net/ko/docs/django~2.0/topics/db/examples/many_to_many (국문)

https://docs.djangoproject.com/en/2.1/ref/models/fields/#manytomanyfield

https://brunch.co.kr/@ddangdol/6

https://hashcode.co.kr/questions/2845/django-manytomany-필드-질문-입니다

https://www.youtube.com/watch?v=Oct9ydL7Wh0

https://gist.github.com/mike360/9607834

http://charlesleifer.com/blog/self-referencing-many-many-through/

https://docs.djangoproject.com/en/dev/topics/db/models/#extra-fie