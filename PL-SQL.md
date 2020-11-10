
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


