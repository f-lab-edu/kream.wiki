### @ExceptionHandler

- **역할**
    - @Controller, @RestController가 적용되어있는 Bean에서 발생하는 에외를 잡아 하나의 메서드에서 처리해주는 기능이다. @Service나 @Repository에서는 사용할 수 없다.
    - @ExceptionHandler에 value를 설정하면 어떤 종류의 예외를 잡을지 설정할 수 있고, 설정한 예외가 발생하면 handler가 실행된다.
- **문제**
    - 단순히 @ExceptionHandler만 사용하는 경우 등록된 특정 Controller에서만 예외처리하는것이 가능하다. 동시에 여러개의 Controller에서 같은 예외처리를 하고 싶은 경우 @ExceptionHandler를 반복하여 작성해줘야하는 불편함과 중복코드가 발생한다. 이런경우 @ControllerAdvice를 사용하여 처리해준다

### @ControllerAdvice

- **역할**
    - @Controller가 적용되어있는 모든 Class에서 예외처리를 할 수 있도록 도와준다. 속성 설정을 통해 원하는 컨트롤러나 원하는 패키지만 선택하여 예외처리하는것도 가능하다. 별도로 지정하지 않는다면 모든 패키지에 있는 컨트롤러의 예외처리를 진행한다.
    - 별도 클래스 파일을 만들어 사용한다. @ControllerAdvice가 적용된 Class에서 작성된 @ExceptionHandler는 모든 컨트롤러에서 발생하는 예외처리를 한다.

### @RestControllerAdvice

- **역할**
    - @ControllerAdvice와 동일한 역할을 하지만 객체를 반환할 수 있다. 예외처리시 응답의 body에 객체를 넣어 반환하는것이 가능하다.