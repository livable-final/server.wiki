### 1. 원시값을 포장하자.

<br>

### 2. early return, early break를 사용한다.  (메서드의 핵심 기능은 if 문 밖에 존재하기 때문에 가시성이 좋음)

<br>

### 3. depth가 너무 많으면 메서드 분리를 생각하자. 되도록 1 depth만 허용하자

<br>

### 4. 의도를 파악하기 힘든 코드는 메서드 혹은 변수화 하자.

- `menu.chooseMenu() - 1` 보다는 더 의미있는 메서드나 의미있는 변수로 분리해서 사용해보자.

<br>

### 5. 보편적인 단어는 피하자. (input, output, execute, parse, value, service, serve, params)

<br>

### 6. 함수의 인자는 3개를 넘기지 말자

<br>

### 7. Static은 테스트하기 어렵다, 유틸 클래스의 사용을 최소화하자.

<br>

### 8. null 반환은 하지 말자 (null을 반환하는 메서드는 사용 시 항상 null 체크를 해야 한다.)

<br>

### 9. 클래스가 다루는 데이터 처리는 클래스 안에서 처리하자 (getter 지양)

<br>

### 10. 가급적 선언부와 사용부를 가깝게 하자

- 처음 사용부 밑에 선언하자

<br>

### 11. 의미 있는 Setter를 사용하자

```java
/* setter 사용 예시 */
Member member = memberRepository.findById(1L);
member.setLevel(member.getLevel + 1);

/* 의미 있는 setter 사용 */
Member member = memberRepository.findById(1L);
member.upgradeLevel();
```

<br>

### 12. **공백과 줄바꿈도 컨벤션이다.**

- **12-1. 체이닝을 지양 하자. (친구하고만 대화하라)**
    
    ```java
    // 최대한 체이닝을 지양하되 
    // 메서드명으로 충분한 의미 표현이 되는 기능 한정으로 메서드화 하자.
    String originJWT = jwt.getJwt().replace(JwtProvider.HEADER, "")          (X)
    
    String getOriginalJWT() { return jwt.replace(JwtProvider.HEADER, ""); }  (O)
    ```
    
    ```java
    Optioanl<Member> memberOptional = memberRepository.findById(1L);    (O)
    Member member = memberOptional.orElseThrow(RuntimeException::new);  (O)
    ```
    
    - **수많은 예시들**
        
        ```java
        /* 아래는 모두 같은 기능을 하는 코드입니다. (거쳐간 모든 사람들의 코드를 가져와봤습니다.) */
        Member member = memberRepository
                .findById(1L).orElseThrow(() -> new RuntimeException("존재하지 않는 유저 정보입니다."));
        
        Member member = memberRepository.findById(1L)
                .orElseThrow(() -> new RuntimeException("존재하지 않는 유저 정보입니다."));
        
        Member member = 
                memberRepository.findById(1L).orElseThrow(() -> new RuntimeException("존재하지 않는 유저 정보입니다."));
        
        Member member 
                = memberRepository.findById(1L).orElseThrow(() -> new RuntimeException("존재하지 않는 유저 정보입니다."));
        
        Member member = memberRepository.findById(1L).
                        orElseThrow(() -> new RuntimeException("존재하지 않는 유저 정보입니다."));
        ```
        
- **12-2. 람다식 (Lambda)**
    - 람다도 체이닝이지만… 람다는 내 친구…람다 없이 못살아
- **12-3 빌더 (builder)**
    - 빌더도 체이닝이지만… 빌더도 내 친구 우린…깐부자나
        
        ```java
        Member member = Member.builder()
                .name()
                .nickname()
                .build();
        ```
        
<br>

### 13. 의미 있는 어노테이션을 사용하자

```java
@Data
@Builder
public class Member {}

@Getter
@NoArgsConstructor
@AllArgsConstructor
@Builder
public class Member {}
```

- 둘은 같은 동작을 하지만, @Data는 편리함 대신에 추후 생길 수 있는 잠재적 버그를 반드시 대비해야 합니다.
- @Data 안에 있는 @ToString과 같은 부분들에서 무한 참조가 발생할 수 있는 문제점이 있습니다.
- 그래서 꼭 필요한 애노테이션을 판단 후에 사용하는 것이 옳다고 생각합니다.

<br>

### 14. **변수명, 메서드명은 의미있게 만들자 (별다줄 금지)**

```java
/* 정말 좋은 예시 */
public void checkValidation() {
    ...
}

/* 정말 좋지 않은 예시 */
public void cv() {
    ...
}
```

- 완벽한 네이밍은 별다른 주석이 필요없다.

<br>

### 15. **하나의 메서드는 하나의 기능을 하도록 하는 것이 깔끔하다..**

```java
/* 하나의 메서드가 자기의 일을 하고 있다. */
private void checkValidation() {}

private void createUser() {}

private void saveUser() {}

/* 하나의 메서드가 3개의 일을 한다. */
public void checkValidationAndCreateUserAndSaveUser() {}
```

<br>

### 16. **for문, if문에서 실행문이 1줄이어도 {}를 쓰는 것이 깔끔하다.**

```java
/* 기능은 돌아간다. */
if (조건문)
    play();             (X)

if (조건문) { return 1; } (X)

/* 일관성을 지키기 위해 실행문이 1줄이어도 중괄호를 사용하자 */
if (조건문) {
    play();             (O)
}
```

<br>

### 17. **Entity에는 목적에 맞는 자료형을 사용 (int, Integer)**

```java
@Entity
public class Member {
    @Id
    @GenerationValue(strategy = GenerationType.IDENTITY)
    private Long id;

    /* int vs Integer */
    private int age;
    private Integer age;
}
```

- int를 쓰면 자동으로 not null이 적용
    - 값을 초기화 해주지 않으면 0으로 초기화되어버림. 의도치 않은 결과가 나올 수 있음
- Integer를 쓰면 nullable이 적용
    - 값을 초기화 해주지 않으면 null로 초기화됨. 이 부분도 의도치 않은 결과가 나올 수 있음
- 사용하는 목적에 맞게 알고 사용하자.

<br>

### 18. DTO는 Inner Class로 설계하자

- 집계함수 쿼리, 통계 쿼리 등으로 특정 도메인에 완전히 종속적으로 매핑되는 것이 아닌 불확실한 형태를 띄는 DTO 등에 대해서는 추후 논의를 해보자 !
- **Dto ↔ Entity**
    
    [[OOP] DTO, Entity와 객체지향적 사고](https://seungtaek-overflow.tistory.com/14)
    
- **장단점**
    
    **DTO를 스태틱 이너 클래스로 사용하는 방식:**
    
    *장점:*
    
    1. **캡슐화:** 스태틱 이너 클래스를 사용하면 외부 클래스와 독립적으로 DTO를 캡슐화할 수 있습니다. 이로써 코드 구조를 깔끔하게 유지하면서 DTO 관련 정보를 쉽게 찾을 수 있습니다.
    2. **네임스페이스 관리:** 스태틱 이너 클래스를 사용하면 DTO 관련 클래스들이 외부 클래스와 함께 같은 네임스페이스에 속하게 됩니다. 이로 인해 네임스페이스 충돌을 피할 수 있습니다.
    3. **직관성:** 외부 클래스 내에서 DTO 클래스를 바로 참조할 수 있어 코드를 읽고 유지보수하기가 더 직관적일 수 있습니다.
    
    *단점:*
    
    1. **유연성 제한:** 스태틱 이너 클래스로 DTO를 정의하면 해당 외부 클래스 내에서만 사용 가능합니다. 만약 다른 클래스에서도 해당 DTO를 사용해야 할 경우 별도의 객체 생성이 필요하며, 이는 유연성을 제한할 수 있습니다.
    
    **DTO를 각각의 클래스로 관리하는 방식:**
    
    *장점:*
    
    1. **독립적인 관리:** 각 DTO 클래스를 별도의 파일로 유지하면 각 DTO가 독립적으로 관리됩니다. 이로써 코드 베이스가 커져도 관련 클래스를 찾기 쉽고 유지보수가 용이합니다.
    2. **재사용성:** 각각의 DTO 클래스는 필요한 곳에서 직접 재사용할 수 있습니다. 다른 클래스나 모듈에서 해당 DTO 클래스를 활용할 수 있어 코드 중복을 피하고 재사용성을 높일 수 있습니다.
    
    *단점:*
    
    1. **네임스페이스 관리:** 많은 DTO 클래스가 있을 경우 네임스페이스 관리가 복잡해질 수 있습니다. 충돌을 피하기 위해 네이밍 규칙을 정하거나 추가적인 조치가 필요할 수 있습니다.
    2. **코드 양 증가:** 각각의 DTO 클래스 파일이 추가되면서 파일 수가 증가할 수 있습니다. 이는 프로젝트 구조를 복잡하게 만들 수 있습니다.
    

```java
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public class MemberResponse {
	
		@Getter ...
		public static class DetailDTO {

					private Long id;
	        private String username;
					private String email;
					
					public static DetailDTO **from**(Member member) {
	            return DetailDTO.builder()
                    .id(member.getId())
										.username(member.getusername())
										.email(member.getemail())
                    .build();
        }
		}
}

@NoArgsConstructor(access = AccessLevel.PRIVATE)
public class BoardRequest {

		@...
    public static class SaveDTO {

        private String title;
        private String content;

        public Board **toEntityWith**(User user) {
            return Board.builder()
                    .title(title)
                    .content(content)
                    .user(user)
                    .build();
        }
    }
}
```

- static import 없이 메인 클래스 명을 사용해서 명확한 의미 사용하자 !
- DTO 명명규칙
    - 클래스명 엔티티+Response, 엔티티+Request
        
        [정적팩토리 메서드 명명 규칙](https://ocblog.tistory.com/52)
        
    - Response에서는 static이지만, Request에서는 static이 아님 (메서드 네이밍 규칙)
        - `Response` 
        → public static DTO **from(Entity entity)**
        - `Request`
            
            → public Entity **toEntity()**
            → public Entity **toEntityWith(OtherEntity)**
            
    - Request (애매할 땐 Spring JPA Repository 메서드 참고하기) + 컨트롤러 + 서비스
        - 생성 (**`create`**)
        - 저장 (**`save`)**
        - 수정 (**`update`**)
        - 검색 (**`find`**)
        - 삭제 (**`delete`**)

<br>

### 19. 어노테이션 순서

```java
@Slf4j
@Getter
@Setter - 지양
@Builder
@ToString
@EqualsAndHashCode
@NoArgsConstructor
@AllArgsConstructor
@RequiredArgsConstructor
/* --------^--^----------- */
@Table
@Entity
@RestController
@Service
@Repository

// @Component + JPA 관련 어노테이션은 클래스에 가깝게 
// @Slf4j는 가장 위에
// 커스텀 어노테이션 - 추후 사용하게 된다면 협의

@lombok
@Component+JPA
```

- **예외**: 클래스에 중요한 애노테이션은 클래스와 가장 가깝게 위치
- **나머지**: 길이순 → 같으면 사전순
- 단, **Slf4j**는 그냥 제일 위에 두기