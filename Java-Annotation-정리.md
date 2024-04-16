# Common Java Annotation
| Annotation | Summary | Description (필요한 경우에만)
|--|--|--|  
|`@Component`|해당 클래스를 Bean으로 등록합니다.|`@ComponentScan`에 의해 해당 어노테이션이 붙어있는 클래스를 자동으로 찾아 Spring IoC 컨테이너에 Bean 인스턴스를 생성해서 해당 인스턴스를 의존가능하도록 만드는 녀석입니다.|
|`@Configuration`|해당 클래스가 Bean 구성 Class임을 알려줍니다.|`@Bean` 어노테이션과 함께 사용합니다.|
|`@Bean`|직접 제어할 수 없는 외부 라이브러리 등을 Bean으로 만들고자 할 때 사용합니다.|메서드 레벨에서 사용합니다. 이때 메서드는 객체 자체를 반환하는 기능을 하게 되며, `@Configuration`으로 선언된 클래스 내부에서 사용합니다.|
|`@Autowired`|Bean을 주입하는 역할입니다.|필드, setter, 생성자 등에 의존성을 주입할 때 사용합니다.|

# Lombok Annotation
| Annotation | Summary | Description (필요한 경우에만)
|--|--|--|  
|`@NoArgsConstructor`| 기본 생성자를 자동으로 생성합니다. | `(access=)` 파라미터로 기본 생성자의 접근 권한을 설정할 수도 있습니다.|
|`@AllArgsConstructor`|모든 필드 값을 받는 생성자를 자동으로 생성합니다.|
|`@RequiredArgsConstructor`|final이나 @NonNull 필드 값만 파라미터로 받는 생성자를 자동으로 생성합니다.|
|`@Getter`|모든 필드의 Getter 메서드를 자동으로 생성합니다.|
|`@Setter`|모든 필드의 Setter 메서드를 자동으로 생성합니다.|
|`@ToString`|모든 필드의 toString 메서드를 자동으로 생성합니다.|

# JPA Annotation
> JPA란 자바 어플리케이션에서 관계형 데이터베이스를 사용하는 방식을 정의한 인터페이스를 의미

| Annotation | Summary | Description (필요한 경우에만)
|--|--|--|  
|`@Entity`|클래스를 JPA Entity로 선언합니다.|해당 클래스는 이제 JPA가 관리하게 되며, 데이터베이스 테이블과 해당 객체는 매핑됩니다.|
|`@Id`|엔티티의 기본 키(primary key)를 지정합니다.|
|`@GeneratedValue`|기본 키의 생성 규칙을 작성합니다.|
|`@Enumerated`|Enum 타입을 매핑할 때 사용합니다.|Enum의 순서(ORDINAL) 또는 이름(STRING)을 데이터베이스에 저장할 형식을 지정할 수 있습니다.|

# Controller File Java Annotation
| Annotation | Summary | Description (필요한 경우에만)
|--|--|--|   
|`@Controller`|
|`@RestController`| 
|`@RequestMapping`|
|`@RequestBody`|
|`@PathVariable`|

# Service File Java Annotation
| Annotation | Summary | Description (필요한 경우에만)
|--|--|--|  
|`@Service`|
|`@Builder`|
|`@Transactional`|

