
/*
    종류 
       1) 단일행 서브쿼리 : 서브쿼리의 결과값이 1개
       2) 다중행 서브쿼리 : 서브쿼리의 결과가 여러개
       3) 인라인 뷰 : FROM(SELECT~)
       4) 스칼라 서브쿼리 : 컬럼 대신 사용
            SELECT empno,ename,(SELECT ~) as dname
*/
--단일행
SELECT * FROM emp;

/*
    1.형식
    SELECT * FROM emp ===> 메인쿼리
    WHERE deptno=(SELECT ~) => 서브쿼리
    서브쿼리에서 실행된 결과를 메인 쿼리가 받아서 처리
    
    예 )emp테이블 => 평균급여 => 평균보다 적은 사원정보 출력
    SELECT * FROM emp
    WHERE sal<AVG(sal);
*/

SELECT AVG(sal) FROM emp;
SELECT * FROM emp
WHERE sal<2073;

-- =====>변경
SELECT * FROM emp
WHERE sal<(SELECT AVG(sal) FROM emp);

-- 서브쿼리는 ()
-- SCOTT ==> scott이 근무하는 부서에 같이 근무하는 사원의 모든 정보 출력

 SELECT deptno FROM emp
 WHERE ename='SCOTT';
 
 SELECT * FROM emp
 WHERE deptno=20;
 
 SELECT * FROM emp
 WHERE deptno=(SELECT deptno FROM emp WHERE ename='SCOTT');


-- GROUP BY
-- 사원의 평균 급여 보다 높은 부서의 부서번호,인원수를 출력
SELECT deptno,COUNT(*)
FROM emp
GROUP BY deptno;
HAVING AVG(sal)<(SELECT AVG(sal) FROM emp);

-- 스칼라 서브쿼리 ==> 결과값이 한개(컬럼을 대신)
--SELECT empno,(SELECT~),(SELECT~) FROM emp

SELECT * FROM emp

SELECT DISTINCT deptno FROM emp;
/*
    GROUP BY
    사원의 평균 급여보다 높은 부서의 부서번호,인원수를 출력
*/
SELECT deptno,count(*) FROM emp GROUP BY deptno
Having avg(sal)<(select avg(sal) from emp);

-- 스칼라 서브 쿼리  = 결과값이 한개만 나와야함(컬럼을 대신하는것)
-- SELECT empno,(SELECT~),(SELECT~) FROM emp;

SELECT empno,ename,job,dname,loc FROM emp,dept where emp.deptno=dept.deptno;

-- 서브 쿼리
SELECT empno,ename,job,(SELECT dname FROM dept d Where d.deptno=e.deptno) as dname,
    (SELECT loc FROM dept d where d.deptno=e.deptno) as loc 
from emp e;

-- 스칼라 서브 쿼리
SELECT empno,ename,job,grade
FROM emp,salgrade
where sal BETWEEN losal and hisal;

SELECT empno,ename,job,(SELECT grade from salgrade where sal between losal and hisal) as sal
FROM emp;

-- 사원 정보 : 사번,이름,직위,입사일,부서명,근무지,급여등급 ==> KING사원과 같은 부서사람

select * from emp;
SELECT * FROM emp where deptno=(select grade from emp where name='king');

SELECT empno,ename,job,hiredate,(SELECT DISTINCT dname from dept d WHERE d.deptno=a.deptno) as dname,
(SELECT DISTINCT loc from dept d WHERE d.deptno=a.deptno) as loc,
(select DISTINCT grade from salgrade where sal between losal and hisal) as salgrade
FROM emp a
where deptno=(SELECT deptno from emp where ename='KING');

-- 다중행 서브쿼리
SELECT deptno from dept;
/*
    데이터가 여러개인 경우
        - 데이터 전체를 처리 ==> IN
        - 최대값           ==> ALL, NAX()
        - 최소값           ==> ANY, MIN(), SOME()
        
        => ANY() => 수행된 결과중에 최소값 > ANY(SELECT deptno FROM dept) ANY(10,20,30,40,50) => 10
        => <ANY() => 수행된 결과중에 최대값 > ANY(SELECT deptno FROM dept) ALL(10,20,30,40,50) => 50
        => >ALL() => 수행된 결과중에 최대값 > ANY(SELECT deptno FROM dept) ALL(10,20,30,40,50) => 50
        => <ALL() => 수행된 결과중에 최소값 > ANY(SELECT deptno FROM dept) ANY(10,20,30,40,50) => 10
*/
-- IN (10,20,30,40)
SELECT empno,ename,job,deptno
FROM emp
where deptno IN(SELECT DISTINCT deptno FROM emp);


-- IN (10,20,30,40)
SELECT empno,ename,job,deptno
FROM emp
where deptno >ANY(SELECT DISTINCT deptno FROM emp); --최소값

SELECT empno,ename,job,deptno
FROM emp
where deptno >(SELECT MIN(deptno) FROM emp); --최소값

SELECT empno,ename,job,deptno
FROM emp
WHERE deptno<ALL(SELECT DISTINCT deptno FROM emp); --최대값 (10,20,30) =>  <ALL 30 은 30보다 큰것이 있는지 검색

 -- 인라인뷰, TOP-N(rownum), 중간에 데이터를 자를 수 없다.
 -- 인기순위,베스트 댓글
 
SELECT ename,job,sal,rownum from emp;
select ename,job,sal,rownum from emp where rownum<=5;
select ename,job,sal,rownum from emp where rownum BETWEEN 5 AND 10;

-- 5개 ==> 급여가 많은 사람 
SELECT ename,job,sal,rownum FROM emp
WHERE rownum<=5
ORDER BY sal desc; 
-- 이렇게하면  rownum 으로 짜룬후에 orderby sal을 해준다.

SELECT ename,job,sal,rownum FROM (SELECT ename,job,sal FROM emp ORDER BY sal DESC) WHERE rownum<=5; --이렇게 하면 ORDER BY순으로 rownum이 짤린다

SELECT ename,job,sal,num 
FROM (SELECT ename,job,sal,ROWNUM AS NUM 
FROM (SELECT ename,job,sal FROM emp ORDER BY sal DESC))
WHERE num BETWEEN 5 AND 10;




--2020--11-10 /PL/SQL
/*
    PROCEDURE,FUNCTION, PACKAGE, TRIGGER 를 제작할때 사용하는 언어
    함수 ㅣ 사용자 정의로 사용 => 목적 재사용
    procedure : 리턴형이 없는 => 자바스크립트 function func_name(){}
    FUNCTION : 리턴형이 있는 함수
        = 함수    -클래스 독립
        = 메소드  -클래스 종속
        PACKAGE : 관련된 procedure,function을 모아서 둔 곳
        TRIGGER : 이미 지정된 이벤트 발생시에 자동 처리
                            =======
                        (INSERT,UPDATE,DELETE)
                        
        형식)
            선언부
                변수 선언
            구현부
                SQL 문장
            예외처리부 (생략이 가능)
            
        1.변수 선언
        2.제어문
        3.SQL구현 방식
        4.예외처리 
*/
-- 변수 선언 
/*
    변수 ==> 지역변수, 매개변수 substr('',1,2) MAX(컬러명)
    1) 스칼라변수   : 일반변수 => NUMBER,VARCHAR2 CLOB,DATE (오라클에서 사용하는 일반 데이터형)
    2) %TYPE    : 원형 (다른 테이블의 원형)
        emp.ename%TYPE => ename이 가지고 있는 데이터형을 가지고 온다.
    3) %ROWTYPE : 
        emp%ROWTYPE ==> emp테이블이 가지고 있는 모든 컬럼의 데이터형을 읽어 온다.
    4) PECORD   : JOIN, SUBQUERY (여러개의 테이블의 컬럼을 받아서 처리);
    =============================================================== 1개 ROW만 처리
    5) CURSOR   :  ArrayList 여러개의 ROW처리가 가능하다
    
    DBMS_OUTPUT.PUT_LINE(n1); System.out.println();
    DBMS_OUTPUT.PUT(n1); System.out.print();
*/

-- %TYPE

SET serveroutput on;

DECLARE
    vempno emp.empno%TYPE;
    vename emp.ename%TYPE;
    vjob emp.job%TYPE;
    vhiredate emp.hiredate%TYPE;
    vsal emp.sal%TYPE;
BEGIN
    SELECT empno,ename,job,hiredate,sal INTO vempno,vename,vjob,vhiredate,vsal
    FROM emp
    WHERE empno=7788;
    -- 출력
    DBMS_OUTPUT.PUT_LINE('==== 결과 =====');
    DBMS_OUTPUT.PUT_LINE('사번:'||vempno);
    DBMS_OUTPUT.PUT_LINE('이름:'||vename);
    DBMS_OUTPUT.PUT_LINE('직위:'||vjob);
    DBMS_OUTPUT.PUT_LINE('입사일:'||vhiredate);
    DBMS_OUTPUT.PUT_LINE('급여:'||vsal);
END;

    
    
    
-- %ROWTYPE
SET serveroutput on;
    
DECLARE
    vemp emp%ROWTYPE;
BEGIN
    SELECT * INTO vemp
    FROM emp
    WHERE empno=7788;
    -- 출력
    DBMS_OUTPUT.PUT_LINE('==== 결과 =====');
    DBMS_OUTPUT.PUT_LINE('사번:'||vemp.empno);
    DBMS_OUTPUT.PUT_LINE('이름:'||vemp.ename);
    DBMS_OUTPUT.PUT_LINE('직위:'||vemp.job);
    DBMS_OUTPUT.PUT_LINE('입사일:'||vemp.hiredate);
    DBMS_OUTPUT.PUT_LINE('급여:'||vemp.sal);
END;
    
-- RECORD:사용자 정의
DECLARE
    TYPE empdept IS RECORD(
    empno emp.empno%TYPE,
    ename emp.ename%TYPE,
    dname dept.dname%TYPE,
    loc dept.loc%TYPE
);  
ed empdept;
BEGIN 
    SELECT empno,ename,dname,loc INTO ed
    FROM emp,dept
    WHERE emp.deptno=dept.deptno
    AND empno=7788;
    DBMS_OUTPUT.PUT_LINE('======== 결과 ========');
    DBMS_OUTPUT.PUT_LINE('사번:'||ed.empno);
    DBMS_OUTPUT.PUT_LINE('이름:'||ed.ename);
    DBMS_OUTPUT.PUT_LINE('부서명:'||ed.dname);
    DBMS_OUTPUT.PUT_LINE('근무지:'||ed.loc);   
END;

-- 제어문
/*  
    조건문
      = 단일 조건문
      IF(조건문) THEN => 비교연산자(=, !=(O), <, >, <=, >=),논리 연산자 
      = 선택 조건문
      = 다중 조건문
      IF(조건문) THEN
        처리
      ELSIF(조건문) THEN
        처리
      ELSE
         처리
      END IF;
      
    ==> 선택문
        CASE(조건)
            WHEN 조건 THEN 결과
            WHEN 조건 THEN 결과
            WHEN 조건 THEN 결과
        ELSE
            처리
        END;
    반복문
      = while
        WHILE 조건 LOOP
            처리
        
      = for : IN(REVERSE) 1..9
      = basic (일반 loop)
      = 
*/  
CREATE OR REPLACE PROCEDURE pro_name(
    vdeptno dept.deptno%TYPE,
    vdname dept.dname%TYPE,
    vloc dept.loc%TYPE
)
IS
BEGIN
    INSERT INTO dept VALUES(vdeptno,vdname,vloc);
    commit;
end;
    
CALL pro_name(60,'개발부','부산');
    
SELECT * FROM dept;

-- 단일 조건문
DECLARE
-- 선언부(변수선언)
    vename emp.ename%TYPE;
    vjob emp.job%TYPE;
    vdname dept.dname%TYPE;
    vdeptno emp.deptno%TYPE;
BEGIN
-- 구현부
-- 변수에 값 대입 => :=
    SELECT deptno INTO vdeptno
    FROM emp
    WHERE ename='KING';
    
    IF(vdeptno=10) THEN
    vdname:='개발부';
    END IF;
    
    IF(vdeptno=20) THEN
    vdname:='영업부';
    END IF;
    
    IF(vdeptno=30) THEN
    vdname:='';
    END IF;
    --결과 값 출력
    DBMS_OUTPUT.PUT_LINE('==== 결과값 =====');
    DBMS_OUTPUT.PUT_LINE('이름:'||vename);
    DBMS_OUTPUT.PUT_LINE('부서:'||vdeptno);
-- 예외처리
END;


-- 다중 조건문
DECLARE
-- 선언부(변수선언)
    vename emp.ename%TYPE;
    vjob emp.job%TYPE;
    vdname dept.dname%TYPE;
    vdeptno emp.deptno%TYPE;
BEGIN
-- 구현부
-- 변수에 값 대입 => :=
    SELECT deptno INTO vdeptno
    FROM emp
    WHERE ename='KING';
    
    IF(vdeptno=10) THEN
    vdname:='개발부';
    ELSIF(vdeptno=20) THEN
    vdname:='영업부';
    ELSIF(vdeptno=30) THEN
    vdname:='총무부';
    END IF;
    --결과 값 출력
    DBMS_OUTPUT.PUT_LINE('==== 결과값 =====');
    DBMS_OUTPUT.PUT_LINE('이름:'||vename);
    DBMS_OUTPUT.PUT_LINE('부서:'||vdeptno);
-- 예외처리
END;

select * from emp;

-- 선택 조건문 IF~ELSE 
DECLARE 
    vename emp.ename%TYPE;
    vcomm emp.comm%TYPE;
    vsal emp.sal%TYPE;
BEGIN
    SELECT ename,comm,sal INTO vename,vcomm,vsal
    FROM emp
    WHERE ename='MARTIN';
    -- 연산처리 => NULL값일 경우에는 결과값이 NULL이다
    IF(vcomm>0) THEN
        DBMS_OUTPUT.PUT_LINE(vename||'님의 성과급은 '||vcomm||' 입니다');
    ELSE
        DBMS_OUTPUT.PUT_LINE(vename||'님의 성과급은 없습니다');      
    END IF;
END;
