## IOC (Inversion of Control) 와 DI (Dependency Injection)

#### IOC (제어의 역전)

- DI(의존성 주입)을 이해하기 위해서는 Ioc(제어의 역전)의 개념을 알고 넘어가야 할 필요가 있다. 스프링을 쓰기 전에는 개발자가 프로그램의 흐름을 제어하는 주체였었다. 스프링에서는 프로그램의 흐름을 프레임워크가 주도하게 된다. (@Autowired 등으로 Bean을 자동 주입)<br />
객체의 생성~ 생명주기 관리를 컨테이너가 도맡아서 하게 된 것이다. 즉, 제어권이 컨테이너로 넘어가게 되고, 이것을 제어권의 흐름이 바뀌었다고 하여 Ioc(Inversion of Control: 제어의 역전)이라고 하게 된다. 제어권이 컨테이너로 넘어옴으로써 DI(의존성 주입), AOP(관점 지향 프로그래밍)등이 가능하게 된다. <br />
반대로 말하면 스프링에게 애플리케이션의 흐름을 제어하는 권한이 없다면, Autowired를 통한 의존성 주입을 할 수 없을 것이다. <br />

#### DI (의존성 주입)
- 객체간의 의존성을 자신이 아닌 외부에서 주입하는 개념이다. 스프링에서 이런 개념을 사용하는데에는 이유가 있을 것이다.<br />

#### Example Code

#### A

```java
public class HelloApp {
    public static void main(String[] args){
        MessageBeanEn bean = new MessageBeanEn();
        bean.sayHello("Spring");
    }    
}

public class MessageBeanEn {
    public void sayHello(String name){
        System.out.printlb("Hello," + name + "!");
    }
}
```
A 코드는 소프트웨어 기능 변경은 곧 코드의 변화와 연결된다. 기능이 추가될 때마다 매번 코드를 변경하고, 다시 컴파일하는 것은 비용이 많이 들게 되므로, 가급적이면 코드의 변화가 적어지도록 프로그램을 작성하는게 유지보수 측면에서 유용할 것이다.

#### B

```java
public class HelloApp {
    public static void main(String[] args){
        MessageBeanKr bean = new MessageBeanKr();
        bean.sayHello("Spring");
    }    
}

public class MessageBeanKr {
    public void sayHello(String name){
        System.out.printlb("안녕," + name + "!");
    }
}
```
B코드 변경점이 메인의 MessageBeanEn을 MessageBeanKr로 바꿔줘야 한다.이런 경우에 HelloApp이 MessageBeanKr/En에 의존성을 가지고 있다고 한다. HelloApp의 기능을 바꾸고자 할때 MessageBean도 함께 바꿔줘야 하기 때문이다. <br />
이러한 의존성을 해결해주기 위해서는 객체의 인스턴스를 외부에서 생성받을 필요가 있다. 마틴 파울러가 저술한 Inversion of Control Containers and the Dependency Injetion pattern에서는 의존성 주입이 3가지로 분류한다.<br />
- 생성자를 이용한 의존성 주입
- setter메소드를 이용한 의존성 주입
- 초기화 인터페이스를 이용한 의존성 주입

#### C

```java
public interface MessageBean {
    public void sayHello(String name);
}


....

public class MessageBeanKr implements MessageBean {
    public void sayHello(String name){
        System.out.println("안녕하세요." + name + "씨");
    }
}


public class MessageBeanEn implements MessageBean {
    public void sayHello(String name){
        System.out.println("Hello." + name + "!");
    }
}

.... 구현

public class HelloApp {
    public static void main(String[] args) {
        MessageBean bean = new MessageBeanKr(); // MessageBeanKr을 MessageBeanEn으로 바꾸면 영문이 출력된다. 
        bean.sayHello("Spring");
    }
}

```
C코드 역시 소스코드의 변경이 약간은 일어나게 된다.
아래와 같이 설정 파일이 추가되었다. 이 파일은 외부에서 MessageBean에 주입할 객체에 대한 설정 정보가 담겨있다.
```xml
xml 파일
<bean id="messageBean" class="sample.MessageBeanKr">
```

#### D

```java

public class HelloApp {
    public static void main (String[] args) {
        BeanFactory factory = new XmlBeanFactory(new FileSystemResource("resources/beans.xml")); // 데코레이션 패턴
    
        //bean이 사용하는 클래스 이름(MessageBeanEn 혹은 MessageBeanKr을 코드에 직접 기술하지 않는다. 즉 의존성이 없다.)
        MessageBean bean = factory.getBean("messageBean", MessageBean.class);
        bean.sayHello("Spring");
    }
}

```
만약 출력되는 코드를 영문으로 변경하고 싶다면 bean.xml에서 messageBean id에 class MessageBeanEn 아래와 같이 변경하면 된다.

```xml
xml 파일
<bean id="messageBean" class="sample.MessageBeanKr">  
<bean id="messageBean" class="sample.MessageBeanEn">
```
