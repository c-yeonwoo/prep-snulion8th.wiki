준비물: VS code, GitHub 회원가입

## 웹의 기초
[웹의 기초 슬라이드](https://drive.google.com/file/d/1xOhR5nZditZxLQO9BOODmcl2S1E30noN/view?usp=sharing)

## Git, GitHub의 기본 개념
[참고 영상](https://www.youtube.com/watch?v=YFNQwo7iTNc)

<img src ="https://user-images.githubusercontent.com/48682172/71671060-451bc600-2db5-11ea-8962-2ebca7ad3590.png" width="400">

***
협업한 뒤 각자의 코드를 합치려면 어느 부분을 수정했고 어느 부분을 업뎃해야할지 알고 있어야겠죠?

이를 효율적으로 도와주는 것이 git 입니다. git은 모든 파일의 변화를 추적해 같은 파일의 각기 다른 버전을 보관하여 개발의 타임라인을 저장합니다. 따라서 같은 파일을 가지고 여러명이 개발을 해도 충돌없이 각자 무엇을 변경했는지 쉽게 파악할 수 있습니다. 

그렇다면 github는 무엇일까요? 깃허브는 클라우드에 있는 깃 제공자입니다. 내 컴퓨터에 있는 깃 히스토리를 가져와서 (클라우드에 있는) 깃허브 웹사이트에 푸쉬하는 것입니다. 그 다음 개발자는 이를 다운받을 수 있기때문에 다른 개발자의 변경사항을 모두 참조할 수 있습니다.


***


# GitHub 들어가기
[suuuum36/snulion-html-css-seminar](https://github.com/suuuum36/snulion-html-css-seminar)
링크를 타고 들어가면 아래 그림과 같은 화면이 나타나게 됩니다.

![첫 화면](https://user-images.githubusercontent.com/48688233/71670695-105b3f00-2db4-11ea-8f4c-088fde10606b.png)

그림에 네모 쳐져 있는 버튼을 클릭해서 fork를 합니다. 이제 여러분의 github 계정에도 practice 레포지토리가 생겼을 거예요!

바탕화면으로 잠시 돌아가서, 앞으로 우리가 개발을 진행하게 될 폴더를 하나 생성합니다
코드 에디터인 VS code를 켜준 다음 방금 전에 생성한 폴더를 열어줍니다

이제 fork한 리포지토리를 clone받습니다.
```cmd
(django) > git clone https://github.com/[각자의 깃헙 아이디]/snulion-html-css-seminar.git
```

***
# Html 작성해보기

숙제로 들어온 Codecademy 강의 내용을 떠올리며 적고 싶은 말을 파일에 적어봅시다!

```html
# index.html

<h1>Welcome Lions!</h1>

```

이제 각자의 파일을 브라우저에서 확인해봅시다!

이제 본격적으로 html, css를 이용한 페이지를 작성해봅시다.

오늘 우리가 최종적으로 만들어볼 페이지는 바로 간단한 버전의 instagram 입니다!(아래 그림 참고)

<img width="auto" height="600" alt="스크린샷 2020-01-02 오후 11 36 09" src="https://user-images.githubusercontent.com/48682172/71672351-012ac000-2db9-11ea-80f3-35f51b15d580.png">

***
## Html의 구조

```html
# index.html

<!DOCTYPE html>
<html>
  <head>
    <title>Page Title</title>
  </head>
  <body>
    <div>Welcome Lions!</div>
  </body>
</html>
```

* !DOCTYPE html은 이 문서가 HTML 5 버전으로 작성되어져 있음을 선언해주는 부분입니다
* html은 HTML 페이지에 기본적으로 필요한 태그입니다
* head는 문서에 직접적으로 보여지진 않지만, 필요한 정보들인 meta information 을 적어두는 태그입니다
* title은 문서의 제목을 적어두는 태그입니다.
* body는 눈에 보이는 요소들을 적는 태그입니다.
* div는 영역을 구분해주는 태그로 가장 자주 사용하게 될 태그입니다.

## div의 부모, 자식 개념
```html
<div>1반</div>
<div>김민기</div>
<div>이수민</div>
```
이와 같은 방법으로 3개의 독립적인 영역을 만들어 줄 수 도 있지만, 
```html
<div>
  1반
  <div>김민기</div>
  <div>이수민</div>
</div>
```
이와 같이 하나의 영역 안에 또 다른 영역을 형성해서, 영역 간에 부모 자식 관계를 형성해줄 수도 있습니다.

## 태그의 속성
또한 태그들은 속성을 가질 수도 있는데, 태그의 종류에 따라서 달라지지만 가장 기본적인 속성으로는 class 라는 속성이 있습니다.
class라는 속성을 이용해서 각 태그의 이름을 정해줄 수 있고, 이는 추후에 css나 javascript를 적용시킬 때, 원하는 태그들을 지칭하기 용이하게 해줍니다.
위의 예시에 class를 지정해준 예시는 다음과 같습니다.
```html
<div class="class-number">
  1반
  <div class="student">김민기</div>
  <div class="student">이수민</div>
</div>
```

태그와 클래스를 이용해서 우리가 작성할 웹의 레이아웃을 작성하게 됩니다.

## 웹의 레이아웃
<img width="700" alt="div설명" src="https://user-images.githubusercontent.com/48682172/71673799-0e49ae00-2dbd-11ea-80f2-fa42c4921868.jpg">

우리가 사용하는 웹은 다양한 레이아웃으로 구성됩니다. HTML5는 Header, Nav, Section, Article 등 여러가지 요소가 있으며, 이를 어떻게 부모 자식 관계로 구성하냐에 따라 웹의 레이아웃이 달라집니다. 

효율적인 프론트 개발을 위해서는 자기가 만들 웹의 레이아웃을 먼저 그리고 div를 어떻게 구성할지 생각해보는 것이 중요합니다.

우리가 실습해 볼 인스타그램 레이아웃을 div로 나누면 아래와 같습니다.


***

<img width="800" alt="div설명" src="https://user-images.githubusercontent.com/48682172/71673236-975fe580-2dbb-11ea-8867-ef5c03700c97.png">

그럼 이제 html을 작성해볼까요?
가장 먼저 head의 title을 달아줍니다.

```html
# index.html

<head> 
    <title>Liongram</title>
</head>
```
head 태그 밑에 body태그를 만들어 주고 가장 큰 부모 div인 header와 feed div를 만들어줍니다.

```html
# index.html

<head> 
    <title>Liongram</title>
</head>

<body>
    <div class = "header"></div>
    <div class = "feed"></div>
</body>
```

먼저 header div 내의 자식 div들을 구성해보겠습니다. header div내에 로고, 검색바, 버튼 부분을 감싸는 header_inner라는 div를 만들고 그 안에 각 logo, search, button div를 넣습니다.

```html
# index.html

<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo"></div>
            <div class = "search"></div>
            <div class = "button"></div>
        </div>
    </div>
    <div class = "feed"></div>
</body>
```

button div에는 (알람, 좋아요, 프로필) 3가지의 버튼으로 구성되어 있으니 3개의 div를 만들어주면 되겠죠?

3개의 버튼은 속성이 같기 때문에 똑같은 class이름을 지정해주면 css를 적용할때 효율적입니다.

```html
# index.html

<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo"></div>
            <div class = "search"></div>
            <div class = "button">
                <div class = "icon"></div>
                <div class = "icon"></div>
                <div class = "icon"></div>
            </div>
        </div>
    </div>
    <div class = "feed"></div>
</body>
```

이제 밑의 feed div 부분을 만들어 보겠습니다. 먼저 피드 내의 전체 게시물을 담는 article div를 만들어 줍니다. 그 안에 글쓴이가 적히는 div, 사진이 들어가는 div, 좋아요 버튼 div, 댓글을 달 수 있는 div 를 생성합니다.

```html
# index.html

...
    <div class = "feed">
        <div class = "article">
            <div class = "article_header"></div>
            <div class = "article_photo"></div>
            <div class = "article_button"></div>
            <div class = "article_comment"></div>
        </div>
    </div>
</body>
```

이제 기본 div를 모두 구성했네요!

```html
<head> 
    <title>Liongram</title>
</head>

<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo"></div>
            <div class = "search"></div>
            <div class = "button">
                <div class = "icon"></div>
                <div class = "icon"></div>
                <div class = "icon"></div>
            </div>
        </div>
    </div>

    <div class = "feed">
        <div class = "article">
            <div class = "article_header"></div>
            <div class = "article_photo"></div>
            <div class = "article_button"></div>
            <div class = "article_comment"></div>
        </div>
    </div>
</body>
```

## 태그의 종류

이렇게 웹의 레이아웃을 어느정도 짜고 나면, 안에 들어갈 내용들을 채워넣어야 합니다.

이 때 알아두어야 할 내용이 바로, 태그의 종류입니다. 앞서 설명한 <div> 태그 이 외에도 HTML에는 무수희 많은 종류의 태그들이 있지만, 우선은 이번 실습때 사용하게 될 기본적인 태그들에 대해서만 알아봅시다.

* div 태그 : 영역을 구분해주는 태그입니다
* a 태그 : 링크를 설정해주는 태그입니다
* img 태그 : 이미지를 달아주는 태그입니다
* input 태그 : 유저가 입력하는 값을 적을 수 있는 태그(짧은 내용)
* textarea 태그 : 유저가 입력하는 값을 적을 수 있는 태그(짧은 내용)
* button 태그 : 버튼으로 사용될 수 있는 태그
 
cf: html에서 사용하는 태그들은 예외적인 태그(ex: input)들을 제외하고 나서는 </div>와 같은 태그로 꼭 마무리를 해주셔야합니다!

이제 위에서 배운 태그들을 이용해 레이아웃 내부에 컨텐츠들을 채워봅시다.

***

## 태그 실습해보기

먼저 header div 내의 로고, 검색바, 버튼에 사용하는 태그 종류는 아래와 같습니다.


<img width="900" alt="스크린샷 2020-01-03 오전 1 45 44" src="https://user-images.githubusercontent.com/48682172/71679484-085ac980-2dcb-11ea-9480-1ddcb2feb051.png">


### 홈 로고 넣기

로고부분을 클릭하면 홈 화면으로 이동하게 하기 위해 a tag에 홈 링크를 걸고 img를 안에 넣어줍니다.


```html
<a href = "링크">
```

```html
<img class="이름" src="이미지 경로">
```

```html
<body>
    <div class = "header">
        <div class = "header_inner">
            <div class = "logo">
                <a href = "https://www.instagram.com/">
                    <img class="logo_img" src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/logo_img.png">
                </a>
            </div>
```

* 이미지 경로 찾는 방법

<img width="372" alt="스크린샷 2020-01-03 오전 1 24 39" src="https://user-images.githubusercontent.com/48682172/71678154-d7c56080-2dc7-11ea-80a3-7ba1f4cffcb0.png">

### 검색바 만들기

input type "text"를 이용해 검색어를 입력할 수 있는 검색창을 만들어봅시다.

input text의 placeholder은 검색창에 기본으로 띄우는 단어입니다. (클릭시 사라집니다.)

```html
...
<div class = "search">
   <input class="search_box" type="text" placeholder="검색">
</div>
```

### 버튼 만들기

알람, 좋아요, 프로필 버튼은 위의 홈로고 버튼과 똑같이 a tag와 img를 통해 만들 수 있습니다.

```html
            <div class = "button">
                <div class = "icon">
                    <a href = "https://www.instagram.com/">
                        <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/bell-regular.svg"/>
                    </a>
                </div>
                <div class = "icon">
                    <a href = "https://www.instagram.com/">
                        <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/heart-regular.svg"/>
                    </a>
                </div>
                <div class = "icon">
                    <a href = "https://www.instagram.com/">
                        <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/user-solid.svg"/>
                    </a>
                </div>
            </div>
```

* 아이콘 쉽게 찾는 방법

매번 필요한 아이콘을 만들기 어렵다면 위 링크의 무료 아이콘을 사용해보세요!

`https://fontawesome.com/icons`

img 태그 대신에 위의 i 태그를 복사해서 붙여넣기 해도 됩니다!

<img width="400" alt="스크린샷 2020-01-03 오전 1 42 00" src="https://user-images.githubusercontent.com/48682172/71679294-9a160700-2dca-11ea-8dd0-abbe07a90060.png">

### 피드 div 완성하기

같은 방법으로 피드 div를 완성한 코드는 다음과 같습니다.

```html
    <div class = "feed">
        <div class = "article">
            <div class = "article_header">
                <div class = "username">stillyoung_sumin</div>
            </div>
            <div class = "article_photo">
                <img class = "photo" src = "/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/article_img.jpg">
            </div>
            <div class = "article_button">
                <button class = "like">
                    <img src="/Users/sumin/Desktop/seminar1/snulion-html-css-seminar/images/heart-regular.svg"/>
                </button>
            </div>
            <div class = "article_comment">
                <textarea class="commentbox" placeholder="댓글 달기..." style="height: 18px;"></textarea>
                <input class="submit" type ="submit" value ="게시">
            </div>
        </div>
    </div>
```

이렇게 instagram 페이지의 html 작업이 완성되었습니다!

마지막으로 지금까지 한 내용을 git에 commit, push하고 끝내겠습니다.

```bash
git add .
git commit -m "2-CRUD-homework"
git push
```