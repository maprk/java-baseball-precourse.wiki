## Github

### Branch

여러 개발자들이 동시에 다양한 작업을 할 수 있게 만들어 주는 기능이다. 각자 독립적인 작업 영역(저장소) 안에서 마음대로 소스코드를 변경할 수 있다. 이렇게 **분리된 작업 영역에서 변경된 내용은 나중에 원래의 버전과 비교해서 하나의 새로운 버전으로 만들어 낼 수 있다.**

<p align = "center">
<img src = "https://backlog.com/git-tutorial/kr/img/post/stepup/capture_stepup1_1_1.png" alt = "text"/>
</p>

<p align = "center">
사진 출처 : https://backlog.com/git-tutorial/kr/stepup/stepup1_1.html</p>

### Commit Conventions

- 더 좋은 커밋 로그 가독성
- 더 나은 협업과 리뷰 프로세스
- 더 쉬운 코드 유지보수

#### Format of the commit message

```
<type> : <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```

- subject : 최대 50글자가 넘지 않도록 하고 마침표는 찍지 않는다. 영문으로 표기하는 경우 동사(원형)를 가장 앞에 두고 첫 글자는 대문자로 표기한다.
- body : 긴 설명이 필요한 경우에 작성한다. **어떻게** 했는지가 아니라, **무엇을 왜** 했는지를 작성한다. 최대 75자를 넘기지 않도록 주의한다.
- footer : issue tracker ID를 명시하고 싶은 경우에 작성한다.
- type : 어떤 의도로 커밋했는지를 type에 명시한다.
    - feat: 새로운 기능을 추가할 경우
    - fix: 버그를 고친 경우
    - style: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
    - refactor: 프로덕션 코드 리팩토링
    - comment: 필요한 주석 추가 및 변경
    - docs: 문서를 수정한 경우
    - test: 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경x)
    - rename: 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
    - remove: 파일을 삭제하는 작업만 수행한 경우

## Java Conventions

### 파일 공통 요건
- 파일 인코딩은 UTF-8
- 새줄 문자는 LF
- 파일의 마지막에는 새줄

### 이름

- 식별자에는 영문/숫자/언더스코어만 허용
- 패키지 이름은 소문자로 구성
- 클래스/인터페이스 이름에 대문자 카멜케이스 적용
- 클래스 이름에 명사 사용
- 인터페이스 이름에 명사/형용사 사용
- 테스트 클래스는 'Test'로 끝남
- 메서드 이름에 소문자 카멜케이스 적용
    - 테스트 클래스의 메서드 이름에서는 언더스코어 허용
- 메서드 이름은 동사/전치사로 시작
- 변수에 소문자 카멜케이스 적용

### 선언

- 소스파일당 1개의 탑레벨 클래스를 담기
    - 굳이 한 파일안에 두 개의 클래스를 선언해야 한다면, 내부 클래스로 선언
- static import에만 와일드 카드('*') 허용
- 제한자 선언의 순서
    - public protected private abstract static final transient volatile synchronized native strictfp
- 어노테이션 선언 후 새줄 사용
- 한 줄에 한 문장
- 하나의 선언문에는 하나의 변수만
- 배열에서 대괄호는 타입 뒤에 선언
- long 타입 값에 마지막에 L 붙이기

### 중괄호

- K&R 스타일로 중괄호 선언
    - 줄의 마지막에서 시작 중괄호를 쓰고 열고 새줄을 삽입한다. 블럭을 마친후에는 새줄 삽입 후 중괄호를 닫는다.
- 닫는 중괄화와 같은 줄에 `else`, `catch`, `finally`, `while` 선언
- 빈 블럭에 새줄 없이 중괄호 닫기 허용
- 조건/반복문에 중괄호 필수 사용

### 줄바꿈

- 최대 줄 너비는 120
- `package`, `import` 선언문은 한 줄로
- 줄바꿈 후 추가 들여쓰기
- 줄바꿈 허용 위치
    - `extends` 선언 후
    - `implements` 선언 후
    - `throws` 선언 후
    - 시작 소괄호 선언 후
    - 콤마 후
    - 마침표 전
    - 연산자 전

### 빈줄

- import 선언의 순서와 빈 줄 삽입
    - static imports
    - java.
    - javax.
    - org.
    - net.
    - 8~10을 제외한 com.*
    - 1~6, 8~10을 제외한 패키지에 있는 클래스
    - com.nhncorp.
    - com.navercorp.
    - com.naver.
- package 선언 후 빈 줄 삽입
- 메소드 사이에 빈 줄 삽입

## Design Pattern

### 추상 팩토리 패턴

추상 팩토리 패턴에서는 인터페이스를 이용하여 서로 연관된, 또는 의존하는 객체를 구상 클래스를 지정하지 않고도 생성할 수 있다.
- input 적용
- Baseball Number 생성에 적용


