>### 스프린트 목표

- 기본 게시글(글, 이미지) CRUD
- Feed list(시간순)
- 댓글 CD
- Tag 검색

<br>

## 3.23 수요일

>### 작업 목록

- [기획서 작성](https://github.com/mtak0235/snsX/blob/master/%EA%B8%B0%ED%9A%8D%EC%84%9C.md)
- [Sequence Diagram 작성](https://github.com/mtak0235/snsX/issues/4)

<br>

## 3.24 목요일

>### 작업 목록

- [Sequence Diagram 작성](https://github.com/mtak0235/snsX/issues/4)

<br>

## 3.25 금요일

>### 멘토링

<br>

## 3.29 화요일

>### 작업 목록

- 환경 세팅
- ERD 작성
- Post CUD 구현
- View 구현

<br>

>### 작업 세부 사항

1. 환경 세팅
	- Spring Framework
	- Spring Boot
	- Spring Data JPA
	- Spring Web
	- Thymeleaf
	- MySQL
	- IntelliJ

2. ERD 작성

	![image](https://user-images.githubusercontent.com/48250370/160972467-cf73f6fd-8b86-4585-b612-a4b13569ce7c.png)

3. Post CUD 구현
	- Entity 구현
		- Post
		- Image
		- Comment
		- BaseTimeEntity

	- Repository 구현
		- PostRepository
		- ImageRepository
		- CommentRepository
		- FileStore

	- Service 구현
		- PostService
		- PostServiceImpl

	- DTO 구현
		- PostSaveDto
		- PostUpdateDto

	- Controller 구현
		- PostController

4. View 구현
	- Post_form
	- Post_update_form

<br>

>## 이슈 정리
#### 발생한 이슈
- Modified Date Error
	- 이미지 파일 업로드시 Image Table에서 modified_date 필드의 값이 NULL 상태에서 변하지 않는 현상 파악 (update 성공시에도 변환 없음)
	- Upload 테스트

		<img width="537" alt="image" src="https://user-images.githubusercontent.com/48250370/160970275-0e4ab59d-098c-4a59-bdfe-d4d569507ad1.png">

	- Update 테스트

		<img width="538" alt="image" src="https://user-images.githubusercontent.com/48250370/160970300-9a1c7515-ebb5-4556-827e-1715412cfbd2.png">


<br>

#### 해결한 이슈

<br>

## 3.30 수요일

>## 작업 목록

- Post CUD 예외 처리 추가
- ExceptionAdvisor 구현
- Exception 타입 추가
- Controller deletePost 추가
- View error page 추가
- Image 객체에 대한 validation 추가(개수 확인)
- 구현 코드 로직과 Sequence Diagram 흐름 비교
- DTO 구현

<br>

>### 작업 세부 사항

1. Post CUD 예외 처리 추가
	- Sequence Diagram에 따른 예외 처리 추가

2. ExceptionAdvisor 구현
	- CustomizedHandler : 모든 error 검출
	- SavePostEx : 파일 저장 실패시 error 검출
	- InvalidPathEx : postId 입력 인자 타입 error 검출

3. Exception 타입 추가
	- FailImgSaveException
	- ImageOverUploadedException

4. Controller deletePost 추가

5. View error page 추가
	- 4xx.html (template)
	- error.html (template)

6. Image 객체에 대한 validation 추가(개수 확인)
	- Post에 등록하는 Image 개수에 대한 유효성 확인(uploadPost 확인)

7. 구현 코드 로직과 Sequence Diagram 흐름 비교

8. DTO 구현
	- PostResponseDto 구현

<br>

>## 이슈 정리
#### 발생한 이슈
- Image Data Remove Error
	- UpdatePost 기능 수행 후에도 Image Table에 데이터가 삭제되지 않고 남아있는 현상 파악
- Image 파일 크기 handling 필요

<br>

#### 해결한 이슈
- Modified Date Error
	- 원인 : 사용한 annotation의 오타 확인

		<img width="620" alt="image" src="https://user-images.githubusercontent.com/48250370/160970110-3fda130c-7e02-4fd2-9bfd-446195372b61.png">

	- 해결 : @LastModifiedBy를 @LastModifiedDate로 수정 후 정상 작동 확인
	
	- Upload 테스트

		<img width="624" alt="image" src="https://user-images.githubusercontent.com/48250370/160969671-4e38b2af-8a34-4c7c-8c63-a72782ecbe49.png">

	- Update 테스트

		<img width="624" alt="image" src="https://user-images.githubusercontent.com/48250370/160969800-1fd46ef7-fee3-4033-919c-f2f6f2bcd04f.png">


<br>

## 3.31 목요일

>## 작업 목록

- Tag 기능 구현
- Post Entity 내용 추가
- Post R(Read) 기능 추가
- Comment 기능 구현
- FileStore 수정
- 단일페이지 조회 구현
- ERD

<br>

>### 작업 세부 사항

1. Tag 기능 구현
	- Entity 구현
		- HashTag
		- PostHashTag
	- Repository 구현
		- HashTagRepository
		- PostHashTagRepository
	- Service 구현
		- HashTagService
		- HashTagServiceImpl
		- PostHashTagService
		- PostHashTagServiceImpl

2. Post Entity 내용 추가
	- PostHashTag Entity와의 관계성 추가

3. Comment 기능 구현
	- Repository 구현
		- CommentRepository
		- CommentRepositoryImpl
	- DTO 구현
		- CommentRequestDto
		- CommentResponseDto

4. FileStore 수정
	- 기존 file 폴더에 별도로 존재하던 기능을 인터페이스화 시켜 Repository 폴더로 이동

5. 단일페이지 조회 구현

6. ERD
![](https://user-images.githubusercontent.com/64305493/161488440-d9af698d-3363-46a5-8270-37267bd42ead.png)

<br>

>## 이슈 정리
#### 발생한 이슈
- Image 파일 크기 handling 필요
- Dto 사용 방식에 대한 변경 가능성 고려(Post upload시 글, 작성자 정보와 이미지 등록 view 페이지가 다른 경우 입력 정보에 따라서 사용할 Dto를 분리)
- FileStore의 인터페이스 추가

<br>

#### 해결한 이슈

- Image Data Remove Error
	- Post 제거시에만 이미지가 제거되도록 변경
- Dto 사용 방식에 대한 변경 가능성 논의
	- 추후 구현 방식에 따라 변경 예정
- FileStore의 인터페이스 추가
	- 구조 통일

<br>

## 4.01 금요일

>## 작업 목록

- Tag 기능 수정 및 추가
- View page 추가 및 수정

<br>

>### 작업 세부 사항

1. Tag 기능 수정 및 추가
	- PostResponseDto에 numOfPostHashTag 필드 추가(PostHashTag 갱신에 사용)
	- Post와 HashTag Entity에 PostHashTag List 추가(N:M 관계를 1:N, 1:N으로 분할)
	- PostHashTagServiceImpl의 기능을 HashTagServiceImpl에 통합(storePostHashTags())
	- View page(post_update_form.html) 내에 numOfPostHashTag를 hidden으로 추가

2. View page 추가 및 수정
	- post_result.html 추가
	- post_update_form.html 내에 image 출력 추가

3. Comment 기능 추가
	- PostServiceImpl 내에 comment delete 기능 추가

<br>

>## 이슈 정리
#### 발생한 이슈
- Image 파일 크기 handling 필요
- View page 내 image 출력 error 확인
- PostHashTag Query Error
	- PostHashTagRepository에서 정의한 JPQL 쿼리문 작동시 error 확인

<br>

#### 해결한 이슈
- View page 내 image 출력 error 확인

	- 원인 : src property에 local image path를 넣어 서버에 대해 재요청이 안됨

		<img width="200" alt="image" src="https://user-images.githubusercontent.com/48946398/161490496-cc57bae8-bd55-4ab8-9bdc-cdc1cd46564a.png">
	
	- 해결 : 서버 재요청을 위한 controller 생성

		<img width="200" alt="image" src="https://user-images.githubusercontent.com/48946398/161490320-961972c8-ae29-441d-b84b-80945a3e5653.png">

- PostHashTag Query Error

	- 원인 : @Query 방식은 DB에 대해 단일 쿼리가 실행되어 DB의 내용이 변화, 기존의 영속성 컨텍스트의 정보와 차이가 발생
	
		<img width="546" alt="image" src="https://user-images.githubusercontent.com/48250370/161562774-5db088e2-fc77-477a-a07c-ddb73639433f.png">

	- 해결 : @Modifying 을 이용해 영속성 컨텍스트를 flush()

<br>

## 4.03 일요일

>## 작업 목록

- Sequence Diagram 내용 수정 및 추가
- Tag search
- Feed list 조회
- 전체 controller 내부 함수명 변경
- PostHashTag 관련 내용 수정

<br>

>### 작업 세부 사항

1. Sequence Diagram
	- search by tag 수정
	- showPosts, getPost, updatePost

2. Tag search
	- 태그 기반 검색 Query 작성
	- 태그 검색 logic
	- 태그 feed list view

3. Feed list 조회
	- 스크롤 방식의 feed list view
	- feed list logic

4. 전체 controller 내부 함수명 변경

5. PostHashTag 관련 내용 수정
	- numOfPostHashTag를 이용하는 방식 -> HashTagServiceImpl 내에서 size()를 이용해 체크
	- PostResponseDto 내에 numOfPostHashTag 제거
	- Post_update_form.html numOfPostHashTag 제거
	- storePostHashTags(Post post, Long numOfPostHashTag) -> storePostHashTags(Post post)

<br>

>## 이슈 정리
#### 발생한 이슈
- Image 파일 크기 handling 필요

<br>

#### 해결한 이슈

- Image 파일 크기 handling 필요
	- application.properties 내에 내용 추가
		- spring.servlet.multipart.max-file-size=3MB (이미지 개별 크기)
		- spring.servlet.multipart.max-request-size=10MB (총 요청 크기, default 10MB)

<br>

## 4.04 월요일

>## 작업 목록

- Tag search 기능 보완
- Feed list 조회 보완
- Tag, Feed list 병합 및 동작 테스트

<br>

>### 작업 세부 사항

1. Tag search
	- 태그 기반 검색 Query 작성
	- 태그 feed list view

2. Feed list 조회
	- 스크롤 방식의 feed list view

3. Tag, Feed list 병합 및 동작 테스트

<br>

>## 이슈 정리
#### 발생한 이슈
- JPQL 작동 error
	- @Query로 받아온 결과를 TagFeedResponseDto로 변환 불가

- Feed list View page error
	- 무한 스크롤 현상 확인

<br>

#### 해결한 이슈
- JPQL 작동 error
	- 원인 : 쿼리의 결과의 객체 변환은 상속받은 JpaRepository에 입력받은 지네릭스에 해당하는 타입만이 가능

	- 해결 : 모든 타입이 기본으로 상속받는 Object를 이용하여 반환 후, PostService에서 반환할 객체로 변환

<br>

## 4.05 화요일

>## 작업 목록

- 스프린트 1 정리
- 멘토링 진행

<br>

>### 작업 세부 사항

1. 스프린트 1 정리
	- 

2. 멘토링 진행
	- 

<br>

>## 이슈 정리
#### 발생한 이슈
- Feed list View page error
	- 무한 스크롤 현상 확인

<br>

#### 해결한 이슈

<br>

#### 회고
1. 커밋 메시지로 코드의 변경점과 이슈를 잘 매핑한다.
2. 보고서 양식을 간소화하여 매일 보고서를 쓸 수 있게 한다.(스프린트 종료시 보고서 정리에 들어가는 시간을 줄인다.)
->
3. 시퀀스 다이어그램의 버전을 관리하여 변경점 서칭을 용이하게 한다. -> 코드 베이스로 관리