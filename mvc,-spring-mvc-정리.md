## 1. MVC란 

### 1) model 1 구조
 : 모든 웹 브라우저 요청을 jsp가 받아서 처리하는 구조

![model 1](http://cfile2.uf.tistory.com/image/01304D3D50EC59230B8F81)

- 장점 : 단순한 페이지 작성으로 쉽게 구현이 가능하다.
- 단점 : 재사용이 힘들고, 읽기도 힘들어 가독성이 떨어진다.


### 2) model 2 구조
 : 모든 웹 브라우저 요청을 하나의 서블릿이 받아서 처리하는 구조.\
   클라이언트의 요청처리와 응답처리, 비즈니스 로직 처리하는 부분을 모듈화시킨 구조이다.


![model 2](http://cfile10.uf.tistory.com/image/1120884150EC5AC501EC73)

-  장점 : 처리작업의 분리로 인해 유지보수와 확장이 용이하다.
-  단점 : 구조 설계를 위한 시간이 많이 소요되므로 개발 기간이 증가한다.


### 3) mvc
 : 사용자 인터페이스와 비지니스 로직을 분리해서 개발하는 구조.

![mvc](http://cfile22.uf.tistory.com/image/2728004A57689EB30C161B)

> **Model** : data 처리하는 부분.\
> DB연결, data 추출/저장/삭제/업데이트 등의 작업 수행

> **View** : 화면에 표시되는 부분.\
>        data를 표시하거나 사용자와의 상호작용을 위한 인터페이스 표시 영역.\
>        model로 부터 정보 얻어와서 사용자에게 보여준다.

> **Controller** : 사용자 명령받아서 처리하는 부분.\
>              model, view에 명령 보냄.
 
- 장점 : 사용자 인터페이스와 비지니스 로직을 독립적으로 변경가능하다. 즉, 서로 미치는 영향 없이 응용 프로그램의 변경이 가능하다.
- 단점 : 초기 설계에 시간이 많이 소요

## 2. Spring MVC ##
: MVC패턴 기반의 웹 프레임워크

![spring mvc](http://java2learn.com/wp-content/uploads/2014/08/Spring-MVC.png)

> **Dispatcher Servlet** : 클라이언트의 요청을 전달받아 요청에 맞는 컨트롤러가 리턴한 결과값을 View에 전달하여 알맞은 응답 생성

> **Controller** : 클라이언트의 요청을 처리한 뒤, 결과(ModelAndView)를 DispatcherServlet에 리턴

> **Handler Mapping** : 클라이언트의 요청 URL에 맞는 컨트롤러 맵핑

> **View resolver** : 컨트롤러의 처리결과를 생성할 뷰 결정

> **View** : 컨트롤러의 처리결과 화면 생성


1. 모든 요청을 Dispatcher Servlet에서 받음
2. 요청 URL에 맞는 Controller를 Handler Mapping에서 선택해서 return
3. 해당 Controller - Service - Dao에서 로직을 수행하고 결과를 ModelAndView에 반영하여 return
4. View resolver에서 View name을 받아 해당 View 객체 return
5. View에 Model 적용하여 View 객체에 전달하면 Reponse(JSP)를 생성해 Client에게 return 

### 프로젝트 적용 예시
- dunkirk.reservation.api
- dunkirk.reservation.config
- dunkirk.reservation.controller 
- dunkirk.reservation.dao 
- dunkirk.reservation.dao.impl
- dunkirk.reservation.domain
- dunkirk.reservation.dto
- dunkirk.reservation.interceptor
- dunkirk.reservation.service
- dunkirk.reservation.service.impl
- dunkirk.reservation.sql
- dunkirk.reservation.util

![web application mvc layer](https://i.stack.imgur.com/ca3in.png)

> **Domain layer** \
> : 해결하고자 하는 비즈니스 문제를 코드로 나타내며, 도메인의 비즈니스 규칙도 포함한다. \
> -> dunkirk.reservation.domain, dunkirk.resrvation.dto
>
> **User interface layer** 
> : application을 사용자에게 보여주는 역할 \
> -> /WEB-INF/view/*.jsp 
>
> **Web layer** \
> : 사용자를 웹 어플리케이션으로 안내하는 역할, 서비스 레이어와 HTTP를 연결해주는 통합 레이어 역할 \
> -> dunkirk.reservation.controller 
>
> **Service layer** \
> : application의 핵심이라 할 수 있으며, 대단위 인터페이스를 제공한다. \
> -> dunkirk.reservation.service, dunkirk.reservation.service.impl 
>
> **Data access layer** \
> : 시스템의 persistance와 데이터를 주고받는 역할 \
> -> dunkirk.reservation.dao, dunkirk.reservation.dao.impl

