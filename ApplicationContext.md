## ApplicationContext

#### 톰켓 버튼을 실행했을때 일어나는 동작

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile29.uf.tistory.com%2Fimage%2F999569505AB605BD1C991D)

##### 1. 톰켓을 실행하기 전에 개발자는 톰켓의 설정파일인 web.xml 파일에 <context-param>으로 전역 파라미터를 설정합니다. 
파라미터의 이름은 contextConfigLocation이고 어떤 객체들을 미리 만들어 놓을지가 작성된 설정파일의 경로를 값으로 할당해 놓습니다. <br />
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile23.uf.tistory.com%2Fimage%2F99329C445AB607F015FF83)

##### 2. 이어서 톰켓이 실행되면 수행할 클래스 (리스너)의 이름을 같은 파일인 web.xml에 작성합니다.  <br />
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile23.uf.tistory.com%2Fimage%2F99329C445AB607F015FF83)
<br />
톰켓을 실행하면 <listener>가 등록되어 있는 ContextLoaderListner 객체를 호출하는데, 이 객체는 내부적으로 부모 객체를 실행합니다.
부모 객체는 ContextLoader이며 이 객체에서 Root Application Context를 생성하는데, 이 컨테이너에는 웹과 관련이 없는 객체들을 저장합니다. 
예를 들면 DAO 객체들은 웹과 직접적인 관련이 없는 객체입니다. <br />
##### 3. Root Application Context 컨테이너에 객체들을 생성하기 위해서, 1단계 작성한 전역 파라미터 이름인 contextConfigLocation의 값으로 설정된 /WEB-INF/applicationContext.xml을 읽어 들입니다.
![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile10.uf.tistory.com%2Fimage%2F9933B0455AEE9D7F1BB6C9)