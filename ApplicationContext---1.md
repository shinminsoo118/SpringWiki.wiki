## ApplicationContext

### 1. 톰켓 버튼을 실행했을때 일어나는 동작

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile29.uf.tistory.com%2Fimage%2F999569505AB605BD1C991D)

#### 1) 톰켓을 실행하기 전에 개발자는 톰켓의 설정파일인 web.xml 파일에 '<context-param>' 으로 전역 파라미터를 설정합니다. 
파라미터의 이름은 contextConfigLocation이고 어떤 객체들을 미리 만들어 놓을지가 작성된 설정파일의 경로를 값으로 할당해 놓습니다. <br />
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile23.uf.tistory.com%2Fimage%2F99329C445AB607F015FF83)

#### 2) 이어서 톰켓이 실행되면 수행할 클래스 (리스너)의 이름을 같은 파일인 web.xml에 작성합니다.  <br />
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile23.uf.tistory.com%2Fimage%2F99329C445AB607F015FF83)
<br />
톰켓을 실행하면 <listener>가 등록되어 있는 ContextLoaderListner 객체를 호출하는데, 이 객체는 내부적으로 부모 객체를 실행합니다.
부모 객체는 ContextLoader이며 이 객체에서 Root Application Context를 생성하는데, 이 컨테이너에는 웹과 관련이 없는 객체들을 저장합니다. 
예를 들면 DAO 객체들은 웹과 직접적인 관련이 없는 객체입니다. <br />
#### 3) Root Application Context 컨테이너에 객체들을 생성하기 위해서, 1단계 작성한 전역 파라미터 이름인 contextConfigLocation의 값으로 설정된 /WEB-INF/applicationContext.xml을 읽어 들입니다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile10.uf.tistory.com%2Fimage%2F9933B0455AEE9D7F1BB6C9) <br />

ContextLoader 클래스에는 CONFIG_LOCATION_PARAM라는 상수가 정의되어 있는데, 기본 값으로 문자열 contextConfigLocation이 할당되어 있습니다. 그래서 1단계에서 전역 파라미터 이름을 contextConfigLocation으로 작성한 것입니다. 그리고 contextConfigLocation는 사실, 설정 파일 경로 (WEB-INF/applicationContext.xml)를 의미.<br />
WEB-INF/applicationContext.xml은 어떤 객체들을 미리 생성해 놓을지를 정의한 설정 파일이라고 했었습니다. 즉 Context Loader Listner를 통해 applicationContext.xml를 읽어들이고, Root Application Context 컨테이너에 웹과 관련이 없는 객체들이 생성됩니다. <br />
#### 4) applicationContext.xml은 3 layer 구성된 component를 정의하고 있습니다. <br />
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile25.uf.tistory.com%2Fimage%2F9993433C5AB60B330700A0) <br />
이 코드는 .xml 파일에 설정을 하는 대신에 어노테이션으로 설정을 하겠다는 의미이며, 어노테이션을 스캔 할 범위인 base-package를 정의하고 있습니다.즉 base-package 범위 내에서 @Repository, @Service, @Component 어노테이션을 스캔하겠다는 의미입니다. <br />
예를 들어 GuestbookDAO를 컨테이너에 추가하고 싶다면 base-package안에 GuestbookDAO 클래스를 생성한 후 3-layer 계층에 맞는 어노테이션을 추가하면 됩니다. <br />
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile21.uf.tistory.com%2Fimage%2F99109B405AB60BB81AA0F9) <br />
Repository는 DAO에 대응되는 개념이라고 생각하시면 됩니다. 이렇게 @Repository를 등록하면 Root Application Context, 즉 bean Factory에 해당 객체가 싱글톤 형태로 저장이 됩니다. <br />
여기까지가 톰켓 start 버튼을 눌렀을 때의 수행되는 과정입니다. <br />

<br /><br /><br /><br /><br />
### 2. 요청이 왔을때 실행동작

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile2.uf.tistory.com%2Fimage%2F99DEEA475AB60D242C7E70) <br />

#### 1) 이 코드는 모든 요청이 왔을때 DispactherServlet의 init() 메서드가 실행되도록 해라.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile25.uf.tistory.com%2Fimage%2F997113485AB60D6D2EED17) <br />

#### 2) 이 코드는 어떤 요청이 오면 DispatcherServlet은 spring-servlet.xml 파일을 읽어서 base-package 범위내에서 스캐닝 한다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile7.uf.tistory.com%2Fimage%2F99D0D9425AB610430CBB07) <br />
#### 3) back-package에 속한 클래스의 선언부에 @Controller 어노테이션을 추가하면 스캐닝이 이루어지고, Web Application Context 컨테이너에 해당 객체를 저장할 것이다. 
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile10.uf.tistory.com%2Fimage%2F995B884C5AB61027024932) <br />
#### 4) 그러면 톰켓을 실행 했을때 생성했던 컨테이너 (Root Application Context)에 있는 DAO 객체를 불러올 수 있습니다. 아래 그림과 같이 @Autowired 어노테이션을 통해 미리 생성된 객체인 DAO를 사용할 수 있으며, 여기서 의존성 주입(DI)가 일어납니다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile27.uf.tistory.com%2Fimage%2F998CF1485AB611E12EDF56) <br />

#### 5) 스캐닝 작업을 계속하여 @RequestMapping 어노테이션에 대하여 Handler Mapping을 수행합니다. 즉 어떤 URL이 올때 어떤 메서드를 실행하겠다는 매핑 테이블을 만드는 것입니다. DispatcherServlet의 init() 메서드는 이와 같이 어떤 URL이 왔을때 어떤 메서드를 실행할 것인지에 대한 Mapping을 만들어 놓습니다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile25.uf.tistory.com%2Fimage%2F99E788435AB6131D0756D0) <br />

### Thread safe
Thread safe란 스레드 안전은 멀티스레드 프로그래밍에서 일반적으로 어떤 함수나 변수 혹은 객체가 여러 스레드로부터 동시에 접근이 이루어져도 프로그램의 실행에 문제가 없음을 뜻한다. 보다 엄밀하게는 하나의 함수가 한 스레드로부터 호출되어 실행 중일때, 다른 스레드가 그 함수를 호출하여 동시에 함께 실행되더라도 각 스레드에서의 함수의 수행 결과가 올바로 나오는 것으로 정의한다. <br /><br />

Root Application Context, Application Context안에 들어있는 객체는 Thread safe입니다. 예를들어 VO가 Root Application Context에 있을 경우, 다른 여러 요청이 같은 VO에 접근하면 이전 요청과 간섭이 발생하여 올바른 데이터를 얻지 못할 것입니다.<br />
즉 각 컨테이너의 객체는 싱글톤이며, Thread safe해야 합니다.


