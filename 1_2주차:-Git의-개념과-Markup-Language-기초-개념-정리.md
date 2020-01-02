준비물: VS code, GitHub 회원가입

## 웹의 기초
[웹의 기초 슬라이드](https://drive.google.com/file/d/1xOhR5nZditZxLQO9BOODmcl2S1E30noN/view?usp=sharing)

## Git, GitHub의 기본 개념
[참고 영상](https://www.youtube.com/watch?v=YFNQwo7iTNc)

<img src ="https://user-images.githubusercontent.com/48682172/71671060-451bc600-2db5-11ea-8962-2ebca7ad3590.png" width="600">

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
## div의 부모, 자식 개념

(((설명))))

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
