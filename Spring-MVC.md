## Spring MVC


#### **스프링버전**
     스프링 2.5버전 이하 => request
     스프링 2.5버전 이상 => request 사용하지 않는다 권장. (보안 = request에는 접속자의 IP를 확인이 가능)
           -> 데이터 처리 -> JSP에게 전송 -> return "";

     return 2가지 방법
           -> return "" => forward
           -> return "폴더명/JSP명"
                     "main/main" => .JSP를 생략한다.
           
           -> return "" => sendRedirect 
                        => "redirect:main.do"


#### Application-context.xml
     <context:component-scan base-package="con.sist.*"/>	
     <bean id="viewResolver" class="org.springframework.web.servlet.view.InternalResourceViewResolver"
     p:prefix="/"    <=경로명은 마음대로줄수 있다. 폴더가 여러개일경우 폴더명의 이름을 주는건 문제가 될 수 있음
     p:suffix=".jsp" <= .jsp 를 주게되면  main/main.jsp에서 .jsp를 생략할 수 잇다.
     />

#### 구조 
     Method[] m = clsName.getDeclareMethods();
     m.invoke(); 사용자 요청을 RequestMapping으로 찾아서 메소드를 m.invoke를 사용해서 호출한다!
     -단점
         전체를 돌려야 하므로 RequestMapping이 다돌아가서 시간이 오래걸릴 수 있다.
     -해결 
         POST,GET Mapping 을 나눠서 따로 검색하게 (속도의 차이)


     <a> : GET 방식
     <form> : POST 방식

