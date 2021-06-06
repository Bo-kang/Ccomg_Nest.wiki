* @Get(:id) 
    * 앞쪽에 선언될 경우 Route가 제대로 되지 않을 수 있음 ( 씹힘 )
    * 가능한 뒤에 선언하여 씹히지 않도록.

* 기본적으로 Nest는 객체지향과 SOLID원칙을 지향한다.
* Nest는 Dependency Injection (Known as DI Pattern)사용을 지향한다.
   * Dependency Injection : Class 내부에서 Dependency를 명시하는 것이 아닌, 외부에서 Class를 사용하는 단계에서 Dependency를 부여하는 방식
   * @Injectable()을 사용하여 삽입될 Class에 대한 명시를 하고, 사용하는 Class에서 생성자를 통해 인수로 넘겨진다.