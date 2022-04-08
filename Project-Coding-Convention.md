
1. 사용자 정의 예외 사용하기 (향후 정리 예정)
1. Service Layer 인터페이스 정의해서 사용하기
1. 컨트롤러, DTO 클래스 명명법
    - 패키지: controller/product/api
        - `ProductController.java`
    - 패키지: controller/product/dto
        - `ProductRequest.java`
            - CreateRequest
            - UpdateRequest
            - DetailRequest
        - `ProductResponse.java`
            - CreateResponse
            - UpdateResponse
            - DetailResponse
1. CRUD 메소드 원칙(`서비스 클래스` 기준)
    - 생성: `create`
    - 조회: `get`, `find`
        - 의미적으로 get과 find는 동일
        - `get`을 사용하는 경우: 클라이언트(외부 레이어)에서 사용할 수 있도록 인터페이스를 제공하는 경우(ex.`DTO` 리턴)
        - `find`를 사용하는 경우: 다른 서비스에서 사용할 수 있도록 인터페이스를 제공하는 경우 (ex.`엔티티` 리턴)
        - 복수 건 조회 시 `getXXXlist`, `findXXXlist` 사용
    - 수정: `update`
    - 삭제: `delete`
1. 컨트롤러 레이어의 역할
    - 컨트롤러 역할은 사용자의 요청을 받아서 필요한 서비스 로직을 호출 후 결과를 리턴하는 역할
    - 엔티티 파싱 등의 역할은 서비스에게 위임
1. 서비스 레이어의 역할
    - 도메인 비즈니스 로직 처리, 엔티티 파싱 등의 역할
    - return value
        - `Entity`, `DTO`
        - Entity를 기본으로 리턴하되, Controller에서 사용하기 위한 DTO 리턴 함수도 인터페이스 만들기 
    - parameter
1. Repository 레이어 역할
    - return value
        - `Optional<Entity>`, `List<Entity>`, `Optional<DomainQueryDto>`, `List<DomainQueryDto>`
        - SQL 결과가 Entity가 아닌 경우 `Object 사용 지양`하고 `DomainQueryDto` 정의해서 결과 사용하기
    - 메소드 네이밍(메소드 추가 정의 시)
        - 단 건 조회: `find`로 시작
        - 복수 건 조회: `findAll`로 시작
        - Query Parameter 최대 2개까지 메소드명에 기입하기, 3개부터는 메소드명에 QueryParamater 생략   
            - e.g. `findAllByIdAndName(Long id, String name)`, `findAll(Long id, String name, String location)`
1. 의존성 주입 방식 통일
    - 자기 도메인끼리만 Repository 주입받기 
        - e.g UserService만 UserRepository 주입받기, ProductService만 ProductRepository 주입받기
    - 다른 도메인을 주입받아야 하는 경우 Service로 주입받기 
        - e.g ProductService에서 User Entity가 필요한 경우 UserService를 주입받기 (UserRepository X)
    - 최대한 단뱡향 의존 관계를 지키되, Service Layer에서 필요하다면 Controller Layer 참조하기
1. Querydsl과 Spring Data Jpa 사용 방식
    - 기본적으로 Spring Data JPA를 사용하되 동적쿼리 등 코드가 복잡해지는 경우 Querydsl을 적용하는 방향
1. 유효성 검사 로직 위치 / 처리 방식
    - `DTO`와 `Servcie Layer`에 유효성 검사 로직 넣기
1. 브랜치 네이밍 방식(브랜치 전략)
    - 'feature' + '이슈번호' + '작업명' 언더바로 연결
    - e.g. `feature_#1_nosql-setting`