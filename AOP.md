## AOP (Aspect Oriented Programming)

### 스프링의 관점 지향 프로그래밍

#### 1. 소개

관점지향 프로그래밍은 프로그램 구조를 다른 방식으로 생각하게 함으로써 객체지향 프로그래밍을 보완한다.<br />
OOP에서 모듈화의 핵심단위는 클래스이지만 AOP에서 모듈화의 핵심단위는 관점(Aspect)이다.<br />
관점은 다양한 타입과 객체에 걸친 트랜잭션 관리같은 관심을 모듈화할 수 있게 한다.<br />

스프링의 핵심 컴포넌트중 하나는 AOP 프레임워크이다. 스프링 Ioc컨테이너가 AOP에 의존하지 않기 때문에(즉 필요하지 않으면 AOP를 사용하지 않아도 된다.)<br />
AOP는 아주 기능이 많은 미들웨어 솔루션을 제공해서 스프링 Ioc를 보완한다.<br />

##### 1.1 AOP 개념

핵심 AOP의 개념과 용어를 정리

 - 관점(Aspect) : 여러 클래스에 걸친 관심사이 모듈화이다. 엔터프라이즈 자바 어플리케이션에서 트랙잭션 관리는 관심사를 보여주는 좋은 예제이다.스프링 AOP는 정규클래스나 @Aspect 어노테이션이 불은 정규 클래스를 사용해서 관점을 구현한다.
 - 조인 포인트(Join point) : 메서등의 실행이나 예외 처리같은 프로그램이 실행되는 중의 어떤 지점이다. 스프링 AOP에서 조인포인트는 항상 메서드실행한다.
 - 어드바이스(Advice) : 특정 조인포인트에서 관점이 취하는 행동 around, before, after 어드바이스같은 여러 가지 타입의 어드바이스가 있다. 스프링을 포함한 많은 AOP 프레임워크는 조인포인트 주위에 인터셉터 체인을 유지한다.
 - 포인트컷(Pointcut) : 조인포인트를 매칭하는 것이다. 어드바이스는 포인트컷 표현식과 연결되고 포인트컷이 매치한 조인포인트에서 실행된다.(예를 들어 특정 이름의 메서드 실행처럼) 포인트컷 표현식과 일치하는 조인포인트의 개념은 AOP의 핵심이고 스프링은 기본적으로 AspectJ 포인트컷 표현식 언어를 사용한다.
 - 인트로덕션 (Introduction) : 타입을 대신해서 메서드나 필드를 추가적으로 선언한다. 스프링 AOP로 어떤 어드바이스 객체에도 새로운 인터페이스를 추가할 수 있다. 예를 들어 간단하게 캐싱할 수 있도록 isModified 인터페이스를 구현하는 빈을 만들 때 인트로덕션을 사용할 수 있다.
 - 대상객체 (Target object) : 하나 이상의 관점으로 어드바이스된 객체다. 어드바이스된 객체라고 부르기도 한다. 스프링 AOP가 런타임 프록시를 사용해서 구현되었기 때문에 이 대상 객체는 언제나 프록시된 객체가 될 것이다.
 - AOP 프록시 : 관점 계약(aspect contract, 어드바이스 메서드 실행등등)이 생성한 객체. 스프링 프레임워크의 AOP 프록시는 JDK 다이나믹 프록시나 CGLIB 프록시가 될 것이다.
 - 위빙(Weaving) : 다른 어플리케이션 타입이나 어드바이스 된 객체를 생성하는 객체화 관점을 연결한다. 위빙은 컴파일시점, 로딩시점,런타임 시점에서 수행될 수 있다. 다른 순수한 자바 AOP 프레임워크와 같이 스프링 AOP도 런타임시에 위빙을 수행한다.

어드바이스 타입

 - 어드바이스 이전(Before advice) : 조인포인트 이전에 실행되는 어드바이스이지만 조인포인트로 진행되는 흐름을 막을 수는 없다.(예외를 던지지 않는 한) 메소드가 호출되기 전에 수행한다.
 - 어드바이스 반환후(After returning advice) : 조인 포인트가 정상적으로 완료될 후에 실행되는 어드바이스, 예를 들어 메서드가 예외를 던지지 않고 반환하는 경우이다. 메소드가 성공적으로 처리된 다음 수행한다.
 - 어드바이스를 던진 후(After throwing advice) : 예외를 던진 메서드가 있는 경우 실행되는 어드바이스. 메소드가 실패하여 예외발생이후에 수행한다.
 - 어드바이스 이후(최종 After advice) : 어떤 조인포인트가 존재하는지와 상관없이 실행되는 어드바이스(정상적이든 예외를 던지든). 결과에 상관없이 메소드가 호출된 다음 수행된다.
 - 어드바이스 주변(Around advice) : 메서드 호출같은 조인포인트를 둘러싼 어드바이스. 이 어드바이스는 어드바이스중에서 가장 강력하다. Around advice는 메서드 실행 이전이나 이후에 임의의 동작을 수행할 수 있다. 반환값을 반환하거나 예외를 던짐으로써 실행되는 어드바이스 된 메서드에 대한 단축키나 어떤 조인포인트로 진행할 것인지 선택하는 책임을 지기도 한다. 메소드를 감싸서 호출 전후에 수행한다.
 - JoinPoint : 어드바이스를 적용할 수 있는 곳, 즉 어플리케이션 실행에 에스팩트를 끼워 넣을 수 있는 지점을 말한다.
 - Pointcut : Aspect가 어드바이스 할 조인포인트의 영역을 좁히는 일을 한다.

<br />
Around advice가 가장 일반적인 어드바이스다. AspectJ처럼 스프링 AOP가 어드바이스 타입을 모두 제공하기 때문에 필요한 동작을 구현할 수 있는 어드바이스 중에서 가장 덜 강력한 어드바이스를 사용하기를 권장한다. 예를 들어 메서드의 리턴값으로 캐시를 업데이트만 하려고 한다면 around advice로 같은 작업을 할 수 있다고 하더라도 around advice보다는 after returning를 구현하는 것이 더 낫다. 가장 구체적인 어드바이스를 사용함으로써 잠재적인 오류를 줄이고 프로그래밍 모델을 더 간단하게 할 수 있다. 예를 들어 around advice에 사용한 JoinPoint에서 proceed() 메서드를 호출할 필요가 없다면 proceed() 메서드 호출하지 않을 수 없다.

#### 2. 포인트컷 지정자

 - execution : 실행 메서드 조인포인트를 위한 것으로 스프링 AOP를 사용할 때 주요 포인트컷 지정자이다.
 - within : 매칭할 조인포인트를 특정 타입으로 제한한다.(스프링 AOP를 사용할 때 매칭한 타입내에서 선언된 메서드의 실행이다.)
 - this : 매칭할 조인포인트(스프링 AOP를 사용하는 경우 메서드의 실행)를 빈 스프링 AOP프록시가 전달한 타입의 인스턴스인 경우로 제한한다.
 - target : 매칭할 조인포인트(스프링 AOP를 사용하는 경우 메서드의 실행)를 대상 객체(어플리케이션 객체는 프록시된다.)가 전달한 타입의 인스턴스인 경우로 제한한다.
 - args : 매칭할 조인포인트(스프링 AOP를 사용하는 경우 메서드의 실행)를 아규먼트가 전달한 타입의 인스턴스인 경우로 제한한다.
 - @target : 매칭할 조인포인트(스프링 AOP를 사용하는 경우 메서드의 실행)를 실행하는 객체의 클래스가 전달한 타입의 어노테이션이 붙어있는 경우로 제한한다.
 - @args : 매칭할 조인포인트(스프링 AOP를 사용하는 경우 메서드의 실행)를 전달된 실제 아규먼트의 런타임 타입이 전달한 타입의 어노테이션이 붙어있는 경우로 제한한다.
 - @within : 매칭할 조인포인트를 전달한 어노테이션이 붙은 타입으로 제한한다.
 - @annotation : 매칭할 조인포인트를 조인포인트의 주체가 전달한 어노테이션이 붙어있는 경우로 제한한다.


#### 3. 예제
```java

@RequestMapping(value="/select", method=RequestMethod.POST)
@ResponseBody    
public ResultJSON selectHellUser(HttpServletRequest request, @ModelAttribute HelloUser helloUser) {        
    ResultJSON resultJSON = new ResultJSON();
    try {
        int total = helloUserService.selectTotalCountHelloUser(helloUser);
        List<HelloUser> helloUserList = helloUserService.selectHelloUser(helloUser);
        resultJSON.setTotal(total);
        resultJSON.setItems(helloUserList);        
        resultJSON.setSuccess(true);    
    } catch (Exception e) {
        resultJSON.setSuccess(false);
        resultJSON.setMsg(e.toString());
        logger.error(e);
    }    
    return resultJSON;        
}
```
selectHellUser 메소드를 보면 로직 처리시에 try~catch 구문으로 오류를 처리하고 로깅처리를 하는 부분이 있다, 문제는 이런 메소드가 많을수록 try~catch 구문도 많아지는 것이다. 여기에 만약 세션처리부분도 있다면 덩달아 코드가 길어지게 된다.

```java
 /**
 * yboard리스트: 파라미터를 json형태로 받고 결과를 json형태로 출력
 *
 * @param yboard
 * @return
 */
@RequestMapping(value = "/select", method = RequestMethod.POST)
@ResponseBody
public ResultJSON selectYboard(@RequestBody YboardSearch yboardSearch) {
    ResultJSON resultJSON = new ResultJSON();
    int totalCount = yboardService.selectTotalCountYboard(yboardSearch);
    List<Yboard> yboardList = yboardService.selectYboard(yboardSearch);
    resultJSON.setTotal(totalCount);
    resultJSON.setItems(yboardList);
    resultJSON.setSuccess(true);
    return resultJSON;
}
```
selectYboard 메소드에서 try~catch 구문을 빼고 AOP를 적용해보자.

어드바이스는 Aspect 무엇을 언제 할지를 정한다. 즉 메소드를 호출 이전인지, 이후인지, 모두인지등을 정한다.

```java
@Component
@Aspect
public class YboardAOP extends YboardLogger {

    /**
     * Control에 있는 메소드를 AOP한다.
     *
     * @param joinPoint
     * @return
     */     
    // * 만약 com.yk안에 여러개의 패키지가 있을 경우 || 으로 처리한다. (com.yk.*.*.*.*)
    // @Around("execution(public * com.yk.*.*.*Controller.*(..)) || execution(public * com.yk.*.*.*.*Controller.*(..))")
    @Around("execution(public ResultJSON com.yk.yboard.control.*Controller.*(..))")
    public ResultJSON coverAround(ProceedingJoinPoint joinPoint) {
        ResultJSON resultJSON = new ResultJSON();
        try {
            // 해당 메소드 호출
            resultJSON = (ResultJSON) joinPoint.proceed();
        } catch (Throwable e) {
            resultJSON.setSuccess(false);
            resultJSON.setMsg(e.toString());
            logger.error("[" + joinPoint.toString() + "]*" + e);
        }
        return resultJSON;
    }
}

@Around(“execution(public ResultJSON com.yk.yboard.control.Controller.(..)
```
즉, 위에 내용은 public 메소드이면서 리턴값이 ResultJSON이고, 경로는 com.yk.yboard.control안에 클래스명이 Controller로 끝나는 클래스의 모든 메소드에 around형의 aop를 적용하다는 뜻이다. 따라서 selectYboard는 바로 이 coverAround안에서 실행되는 셈이다. <br />
jointPoint.proceed();  -> 바로 이 부분에서 호출이 되어진다.
이렇게 처리하면 모든 메소드에서 try~catch구문의 소스가 사라지고, 로깅 혹은 세션등이 한 군데서 관리되어지므로 소스는 간결해지고, 관리는 수월해지게 된다.

```java
Object[] signatureArgs = joinPoint.getArgs(); //요청 메소드 파라미터 타입 추출
for(Object o : signatureArgs) // 루프 돌려 미리 파라미터값을 세팅하거나 검증할 수 있다.
((MethodSignature) joinPoint.getSignature()).getMethod().getAnnotation("요청메소드의 어노테이션있는지.".class);
```