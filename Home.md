# Spring

## Spring은 Container이다!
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


## **스프링 Annotation**
### **@Bean("sa")** : 
      <bean id="sa" class="Sawon">
	Sawon sa = new Sawon();
	sa.setName("홍길동");
	sa.setAddr("서울");
	sa.setTel("010-1111-1111");
		
### **@Bean("sa")** : 
      <bean id="sa" class="Sawon">
	Sawon sa = new Sawon();
	sa.setName("홍길동");
	sa.setAddr("서울");
	sa.setTel("010-1111-1111");

### **@Scope** : 
      Scope를 주지않으면 prototype, 여러개의 다른 주소를 가진 객체를 생성 