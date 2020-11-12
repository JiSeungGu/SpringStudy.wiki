--DELETE
CREATE OR REPLACE PROCEDURE stduentDelete(
    pNo pl_student.hakbun%TYPE
)
IS 
BEGIN
    DELETE FROM pl_student
    WHERE hakbun=pNo;
    COMMIT;
END;
/
-- update
CREATE OR REPLACE PROCEDURE studentUpdate(
    pNo NUMBER,
    pName VARCHAR2,
    pKor NUMBER,
    pEng NUMBER,
    pMath NUMBER
)
IS
    -- 변수
BEGIN
    UPDATE pl_student SET
    name=pName,kor=pKor,eng=pEng,math=pMath
    WHERE hakbun=pno;
    commit;
END;
/

-- TOtal
CREATE OR REPLACE PROCEDURE studentListData(
    pResult OUT SYS_REFCURSOR
)
IS
BEGIN
    OPEN pResult FOR
        SELECT hakbun,name,kor,eng,math,studentAvg(hakbun),studentTotal(hakbun) FROM pl_student;
END;
/

CREATE OR REPLACE FUNCTION studentAvg (
    pNo pl_student.hakbun%TYPE
)RETURN NUMBER
IS
    --변수
    pAvg NUMBER;
BEGIN
    SELECT (kor+eng+math)/3 INTO pAvg
    FROM pl_student
    WHERE hakbun=pNo;
    
    RETURN pAvg;
END;
/ 
  
CREATE OR REPLACE FUNCTION studentTotal (
    pNo pl_student.hakbun%TYPE
)RETURN NUMBER
IS
    --변수
    pTotal NUMBER;
BEGIN
    SELECT kor+eng+math INTO pTotal
    FROM pl_student
    WHERE hakbun=pNo;
    
    RETURN pTotal;
END;
/ 
SELECT hakbun,name,kor,eng,math,studentAvg(hakbun),studentTotal(hakbun)
FROM pl_student;
  
select * from pl_student;
  
/*
    Function : 리턴값이 있는 함수
    형식)
    CREATE OR REPLACE FUNCTION func_name(//수정과 생성을 동시에
        매개변수
        ...
        ...
        ...
    ) RETURN 데이터형 
    IS
        지역변수
    BEGIN
        처리가 되는 부분
        결과값을 보내준다
        RETURN 값
    END;
*/
SELECT ename,job,dname,loc
FROM emp,dept
WHERE emp.deptno=dept.deptno;
  
SELECT ename,job,(SELECT dname FROM dept d WHERE d.deptno=e.deptno) as dname,
(SELECT loc FROM dept d where d.deptno=e.deptno) as loc
FROM emp e;

CREATE OR REPLACE FUNCTION getDname(
    pDeptno emp.deptno%TYPE
)RETURN VARCHAR
IS
    vdname dept.dname%TYPE; 
BEGIN
    SELECT dname INTO vdname
    FROM dept
    WHERE deptno=pDeptno;
    RETURN vdname;
END;
/


CREATE OR REPLACE FUNCTION getLoc(
    pDeptno emp.deptno%TYPE
)RETURN VARCHAR
IS
    vdname dept.dname%TYPE; 
BEGIN
    SELECT loc INTO vdname
    FROM dept
    WHERE deptno=pDeptno;
    RETURN vdname;
END;
/
/*
    PL/SQL
    1.변수
        = 스칼라 변수 NO NUMBER, NAME VARCHAR2
        = %TYPE => 실제 테이블에 존재하는 데이터형을 읽어 온다
            emp
                empno NUMBER(4)
                vempno NUMBER(4)
                emp.empno%TYPE 
        = CURSOR => 여러개의 레코드를 모아서 가지고 올때 (ResultSet)
    2. 제어문 . 연산자
        = 연산자
            1) 산술 연산자 + , - , * , / => MOD(숫자,나머지) => MOD(10/2) = 0
                '%'은 이미 사용중에 있어서 나누기를 할때 %로 하면 안된다.
            2) 비교 연산자 =, !=(<>,"=), <, >, <=, >=
            3) 논리 연산자 AND, OR, NOT
                NOT BETWEEN 1 AND 10, NOT LIKE, NOT IN
            4) BETWEEN AND (기간,범위)
            5) IN
            6) LIKE
            = 제어문
                조건문
                    IF
                    IF ~ ELSE
                    IF ~ ELSIF ~ ELSIF ~ ELSE
                    CASE 
                        WHEN 조건 THEN 결과 
                        WHEN 조건 THEN 결과 
                        WHEN 조건 THEN 결과 
                    ELSE
                반복문
                    LOOP
                     반복 처리
                    END LOOP;
                    
                    WHILE (조건) LOOP
                        처리
                        증가식 ++(X) a=a+1
                    END LOOP;
                    
                    FOR 변수 IN lo..hi LOOP
                     처리
                    END LOOP;
                    
                    ===============
                    DECLARE => CREATE PROCEDURE, CREATE FUNCTION, CREATE TRIGGER => PL
                    BEGIN
                     처리
                    END;
                    /
                    ================
                    
                    1.PROCEDURE : 리턴형이 없는 함수 => DML,페이징,보안, 캐시메모리 저장 속도가 빠르다
                                                    트랜잭션 제어
                                                    
                            형식) 
                                    CREATE (OR REPLACE) PROCEDURE por_name)
                                        매개변수
                                        => IN => SQL 문장 실행시 필요한 데이터 = WHERE,INSERT,UPDATE,DELETE
                                        => OUT => SQL 문장 실행 결과값을 가지고 올때 = SELECT
                                        )
                                        IS|AS
                                        변수 선언
                                        BEGIN
                                         SQL 구현
                                        END;
                    2.FUNCTION  : 리턴형이 있는 함수 => JOIN,SUBQUERY; 대신 처리 
                                    CREATE OR REPLACE FUNCTION fonc_name(
                                        *중요* PROCEDURE에는 매개변수에 값을 채워오며 리턴이없기때문에 OUT이라는 변수를 사용한다
                                        *중요* FUNCTION 은 RETURN 이 있으므로 모든 변수는 IN변수이다.
                                        
                                    ) RETURN 데이터형
                                    IS|AS
                                     변수 선언
                                    BEGIN 
                                     구현
                                     RETURN 결과값
                                    END;
                                    /
                                    
                                    C언어 
                                                                      
*/ 

SELECT ename,job,getDname(deptno),getLoc(deptno) FROM emp;