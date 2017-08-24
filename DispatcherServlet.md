
## DispatcherServlet
* 모든 요청을 최초로 받아들이는 역할 -> Front Controller
* Front Controller
* * 모든 요청(Request)를 하나의 컨트롤러(Controller)를 통해 작업을 한 곳에서 수행할 수 있다.
* * 추적(Tracking)이나 보안(Security)를 적용할 때 하나의 컨트롤러(Controller)에 하기 때문에 편하다.
* * 파일 구조가 바뀌어도 URL을 유지할 수 있다.
* * 스프링MVC는 1개이상의 DispatcherServlet 설정 가능하다.
* * /WEB-INF/ 디렉터리에 위치한 서블릿이름-servlet.xml파일로부터 스프링 설정정보를 읽어온다.

## DispatcherServlet의 요청 흐름
1. DispatcherServlet의 HTTP 요청 접수
2. DispatcherServlet에서 Controller로 HTTP 요청 위임
* URL이나 파라미터정보, HTTP 명령 등을 참고로해서 어떤 컨트롤러에게 위임할지를 결정 => 핸들러 매핑 전략을 이용
* DispatcherServlet는 어떤 종류의 오브젝트라도 컨트롤러로 사용가능
* Controller Object의 메소드를 호출하는 방법은 ?
=> 핸들러어댑터전략(DispatcherServlet가 어떤 어댑터를 사용할지를 결정)
각각의 어댑터는 자신이 담당하는 컨트롤러에 맞는 호출방법을 이용해서 컨트롤러에게 작업 요청을 보내고 결과를 돌려받아서 DispatcherServlet에게 다시 돌려준다.

3. 컨트롤러의 모델 생성과 정보등록
* 컨트롤러는 사용자 요청을 해석+ 비즈니스 로직을 수행할 수있도록 서비스 계층 오브젝트에게 작업을 위임 + 결과를 받아서 모델을 생성 +  뷰를 결정
* 컨트롤러는 DispatcherServlet에게 Model과 View의 정보를 전달해줘야한다.

4. 컨트롤러의 결과 리턴 : 모델과 뷰
* 뷰의 논리적인 이름을 리턴하면 DispatcherServlet의 전략 ‘뷰리졸버’가 이를 이용해 뷰 오브젝트를 생성한다.
* ModelAndView는 어댑터를 컨트롤러로부터 돌려받는 오브젝트이다.

5. DispatcherServlet의 뷰 호출
6. 모델 참조
* DispatcherServlet는 모델과뷰를 받은 뒤에는 뷰 오브젝트에게 모델을 전달해주고 클라이언트에게 돌려줄 최종 결과물을 생성해달라고 요청
* View의 작업
`<div> 이름 : ${name} </div>`
-> `<div> 이름 : 홍길동 </div>`
* View작업 후 변환된 결과는 HttpSErvletResponse 오브젝트에 담긴다.

7. HTTP 응답돌려주기
* DispatcherServlet는 등록된 후처리기가 있는지 확인하고 후처리기 작업까지 완료한 후에 HttpServletResponse에 담긴 최종 결과를 서블릿 컨테이너에게 전달
* 서블릿 컨테이너는 HttpServletResponse에 담긴 정보를 HTTP 응답으로 만들어 브라우저에 전송하고 작업 종료