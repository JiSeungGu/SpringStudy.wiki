-- cursor : 어러개 Row(Record)를 지정할 수 있는 공간 ==> ResultSet
-- 처리 => CURSOR => 자바 (ResultSet)
/*
    커서 사용하는 방법
    1. 커서 등록
        Cursor cur_name IS
                SELECT * FROM emp
    2. Open
    3. fetch
    4. close
*/
SET serveroutput on;

DECLARE
  vemp emp%ROWTYPE;
    CURSOR cur IS
        SELECT * FROM emp;
BEGIN
    OPEN cur;
    DBMS_OUTPUT.PUT_LINE('==== 결과 ====');
    LOOP
        FETCH cur INTO vemp;
        EXIT WHEN cur%NOTFOUND;
        DBMS_OUTPUT.PUT_LINE('사번:'||vemp.empno);
        DBMS_OUTPUT.PUT_LINE('이름:'||vemp.ename);
        DBMS_OUTPUT.PUT_LINE('직위:'||vemp.job);
        DBMS_OUTPUT.PUT_LINE('입사일:'||vemp.hiredate);
        DBMS_OUTPUT.PUT_LINE('급여:'||vemp.sal);
    END LOOP;
    CLOSE cur;
END;
/

DECLARE
        vdept dept%ROWTYPE;
        /*
            dept
                deptno
                dname
                loc
        */
        CURSOR cur IS
            SELECT * FROM dept;
BEGIN
    FOR vdept IN cur LOOP
        DBMS_OUTPUT.PUT_LINE(vdept.deptno||' '||vdept.dname||' '||vdept.loc);
    END LOOP;
END;
/
--PROCEDURE
/*
    생성 => ALTER가 없다
    CREATE [OR REPLACE] PROCEDURE pro_name(
        매개변수,
        매개변수..
        1) 스칼라 변수, 2) %TYPE
    (
    IS (AS)
        지역변수 설정
    BEGIN
        제어 => 제어문, 연산자, SQL
    END;
    /
    삭제
        DROP PROCEDURE pro_name;
    호출
        SELECT => EXECUTE
        INSERT,UPDATE,DELETE => CALL 
    매개변수
    IN,OUT 변수의 차이를 알고 있어야한다.
        IN (디폴트)  : 내부에서만 사용하는 변수
        OUT         :Call By Reference => 결과값을 받는 변수 | 메모리 주소 (주소에 값을 채운다)
        INOUT       :내부 사용,값을 받는 변수
        
        예)
             CREATE PROCEDURE empInsert(
                name IN VARCHAR2(20),
                add IN varchar2(100),
                tel IN VARCHAR2(20),    <- insert 같이 넣어 줄 때 IN변수를 사용한다.
                result OUT VARCHAR2(100) <- SELECT 같은 리턴값이 필요한경우 OUT변수에 사용한다.
             )
             int* p;
             void disp(int* p)
             {  
                *p =100;
             }
             disp(p) ==> p=100
*/

CREATE TABLE pl_student(
    hakbun NUMBER PRIMARY KEY,
    name VARCHAR2(34) NOT NULL,
    kor NUMBER,eng NUMBER,math NUMBER
);

INSERT INTO pl_student VALUES(1,'홍길동',90,90,100);
INSERT INTO pl_student VALUES(2,'박문수',85,80,75);
COMMIT;

select * from pl_student;
--추가
CREATE OR REPLACE PROCEDURE studentInsert(
    pName pl_student.name%TYPE,
    pKor pl_student.kor%TYPE,
    pEng pl_student.eng%TYPE,
    pMath pl_student.math%TYPE
)
IS
BEGIN
    INSERT INTO pl_student VALUES (
        (SELECT NVL(MAX(hakbun)+1,1) FROM pl_student),
        pname,pKor,pEng,pMath
    );
    commit;
END;
/
CALL studentInsert('심청이',80,90,76);
--수정
--삭제
--데이터 전체 읽기
--데이터 상세
CREATE OR REPLACE PROCEDURE studentDetailData(
    pNo NUMBER,
    pName OUT VARCHAR2,
    pKor OUT NUMBER,
    pEng OUT NUMBER,
    pMath OUT NUMBER
)
IS
BEGIN
    SELECT name,kor,eng,math INTO pName,pKor,pEng,pMath
    FROM pl_student
    WHERE hakbun=pNo;
END;
/
VARIABLE pName VARCHAR2;
VARIABLE pKor NUMBER;
VARIABLE pEng NUMBER;
VARIABLE pMath NUMBER;
EXECUTE studentdetaildata(1,:pName,:pKor,:pEng,:pMath);
EXECUTE studentdetaildata(2,:pName,:pKor,:pEng,:pMath);
PRINT pName;
PRINT pKor;
PRINT pEng;
PRINT pMath;