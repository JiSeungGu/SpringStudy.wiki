# Spring

## Spring은 IOC Container (경량 컨테이너) 이다!
객체지향의 객체는 메모리 공간이다.
Container : 관리 (조립)  => 클래스를 모아서 관리 해주는 영역<br>
Component : 클래스 한개

## **스프링에서 지원하는 기능**

### **1) BeanFactory** : DI

### **2) ApplicationContext** : DI , AOP
     등록된 클래스를 관리 = > 클래스가 필요할 때 마다 App을 토해서 객체 주소를 얻어온다.
     

### **3)WebApplicationContext** : DI , AOP , MVC

### **4)DI**
     = setter DI
     = method DI (init-method,destroy-method)
     = constructor DI 생성자 매개변수 값 주입
     = 자동 주입
     = 
### **5)IOC**
     
## **스프링 Annotation**
### **@Bean("sa")** : 
      <bean id="sa" class="Sawon">
	Sawon sa = new Sawon();
	sa.setName("홍길동");
	sa.setAddr("서울");
	sa.setTel("010-1111-1111");
		
### **@Scope** : 
      Scope를 주지않으면 prototype, 여러개의 다른 주소를 가진 객체를 생성 

## App.xml
      방법1) 생성자에 데이터 넣는 방법(클래스 생성자에매개변수가 있을경우에만 해당)
      	<bean id="mem" class="com.sist.di.Member">
		<constructor-arg value="홍길동" index="0"/>
		<constructor-arg value="서울" index="1"/>
		<constructor-arg>
			<value>010-1111-1111</value>
		</constructor-arg>
	</bean>

      방법2) 생성자에 데이터 넣는 방법(클래스 생성자에매개변수가 있을경우에만 해당)     
      	<bean id="mem2" class="com.sist.di.Member"
		c:name="심청이"
		c:addr="경기"
		c:tel="010-2222-2222"
      	/>

      방법3) 생성자에 데이터 넣는 방법(클래스 생성자에매개변수가 있을경우에만 해당)
      	<bean id="mem3" class="com.sist.di.Member"
		c:_0="박문수"
		c:_1="인천"
		c:_2="010-3333-3333"
      	/>
</beans>

### **context:component-scan** <br>
	Annotation 
		 @Component,     = 일반 클래스 
		 @Repository,    = DAO
		 @Service,       = DAO 여러개 연결(조건), Manager
		 @Controller,    = Model
		 @RestController,= Model (restful) => JSON
		 @ControllerAdvice, = AOP 
		 @Configuration stereotypes = 환경 설정(클래스 등록) 