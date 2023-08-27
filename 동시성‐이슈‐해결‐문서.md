# 개요

Related: [#5](https://github.com/meloning/mega-coffee-employee-manage-project/issues/5)

유저가 장소별 제한된 인원 내에서 교육장소를 등록하는 API를 동시에 요청할 경우 Race Condition문제가 발생하여 같은 유저가 같은 장소에 2번 등록되는 이슈입니다.

유저와 교육장소는 N : M 관계입니다.

- 하나의 유저는 여러 교육장소들을 선택하여 등록할 수 있고, 하나의 교육장소는 여러 유저들을 받아들일 수 있습니다.
- 교육장소는 장소의 최대 수용인원만큼 어떤 유저들이 등록했는지 유저 정보를 알 수 있어야 합니다.
- 유저는 본인이 등록한 교육장소들을 알 수 있어야 합니다.

위 이슈를 해결하기 위해 아래와 같은 해결법들을 생각해보았습니다.

- EntityManager.lock()
- 낙관적/비관적 락
- 분산락

## 실험

<aside>
💡 아래 실험들을 검증하기 위한 동시성 테스트 코드를 구성한 모습입니다.

</aside>

```kotlin
class UserConcurrencyTest : ApiTest() {

    private lateinit var executorService: ExecutorService
    private lateinit var latch: CountDownLatch

    @Autowired
    private lateinit var storeRepository: IStoreRepository

    @Autowired
    private lateinit var userRepository: IUserRepository

    @Autowired
    private lateinit var educationRepository: IEducationRepository

    @BeforeEach
    fun init() {
        executorService = Executors.newFixedThreadPool(THREAD_SIZE)
        latch = CountDownLatch(THREAD_SIZE)

        // init data setting ...
    }

    @Test
    @DisplayName("교육 신청 동시성 테스트")
    fun test() {
        val userId = 1L
        val request = UserSteps.교육장소_등록()
        var resultCode = ""
        var resultMessage = ""

        for (i in 0..THREAD_SIZE) {
            executorService.execute {
                val response = UserSteps.교육장소_등록_요청(userId, request)
                println("${response.header(RESPONSE_TRACE_NAME)} -> ${response.statusCode()}")
                if (response.statusCode() == 400) {
                    resultCode = response.jsonPath().getString("code")
                    resultMessage = response.jsonPath().getString("message")
                }
                latch.countDown()
            }
        }
        latch.await()

        val detailResponse = UserSteps.상세_요청(userId)
        SoftAssertions.assertSoftly {
            it.run {
                assertThat(detailResponse.jsonPath().getList<Any>("educations").size).isEqualTo(1)
            }
        }
    }

    companion object {
        const val THREAD_SIZE = 2
    }
}
```

### EntityManager.lock()

EntityManager.lock() 기능은 엔티티 자체에 lock을 함으로써 동시성 요청에 대한 접근을 순서대로 처리될 수 있도록 해줍니다.

하지만, 단점으로는 하나의 인스턴스에 대해서 동시 요청만 해결할 수 있고 멀티 인스턴스 환경에서는 해결할 수 없습니다.

왜냐하면, EntityManager는 JPA 영속화관리를 위해 애플리케이션 메모리안에서 더티체킹을 제공하는데 핵심은 **애플리케이션 메모리**에서 활동한다는 점때문에 멀티 인스턴스 환경에서는 동시성문제를 해결할 수 없습니다.

### 낙관적 락

낙관적 락은 `@Version` 기능을 통해 동시 요청온 두 트랜잭션의 충돌 감지 및 처리를 트랜잭션 commit 하는시점에 합니다.

교육장소 엔티티에 현재 등록된 참여자수 필드를 추가(=역정규화)하고 `version` 필드를 추가하여 낙관적락 발동으로 인해 StaleStateException이 발생할 것이라 예상합니다.

```kotlin
@Entity
@Table(name = "education_address")
@DynamicInsert
@DynamicUpdate
class EducationAddressEntity : BaseTimeEntity {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    var id: Long? = null

		// ...

		@Column(nullable = false)
    var maxParticipant: Int
        protected set

    @Column(nullable = false)
    var currentParticipant: Int = 0
        protected set

		@Version
    var version: Long = 0

		// ...
}
```

```kotlin
data class EducationAddress(
    val id: Long? = null,
    var education: Education,
    var address: Address,
    var maxParticipant: Int,
    var date: LocalDate,
    var timeRange: TimeRange,
    var createdAt: Instant? = null,
    var updatedAt: Instant? = null,
    var currentParticipant: Int = 0
) {
		// ...

		fun increaseCurrentParticipant() {
        this.currentParticipant++
    }

		// ...
}
```

위와 같이 기능과 필요한 필드들을 추가하고 테스트 코드를 돌리면 다음과 같습니다.

```
HTTP/1.1 202 
x-meloning-trace-id: 5eaacaa4ce0b4a4282e6542c67445b09
Content-Length: 0
Date: Tue, 15 Aug 2023 18:23:27 GMT
Keep-Alive: timeout=60
Connection: keep-alive

HTTP/1.1 500 
x-meloning-trace-id: 24b5961fcbc04e539a38d2300d8eb8a5
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 15 Aug 2023 18:23:27 GMT
Connection: close

{
    "timestamp": "2023-08-15T18:23:27.386+00:00",
    "status": 500,
    "error": "Internal Server Error",
    "path": "/api/v1/users/1/education-place/register"
}
```

```
03:23:27.368 [http-nio-auto-1-exec-2] ERROR org.apache.catalina.core.ContainerBase.[Tomcat].[localhost].[/].[dispatcherServlet] - Servlet.service() for servlet [dispatcherServlet] in context with path [] threw exception [Request processing failed; nested exception is org.springframework.orm.ObjectOptimisticLockingFailureException: Batch update returned unexpected row count from update [0]; actual row count: 0; expected: 1; statement executed: update education_address set updated_at=?, version=? where id=? and version=?; nested exception is org.hibernate.StaleStateException: Batch update returned unexpected row count from update [0]; actual row count: 0; expected: 1; statement executed: update education_address set updated_at=?, version=? where id=? and version=?] with root cause

org.hibernate.StaleStateException: Batch update returned unexpected row count from update [0]; actual row count: 0; expected: 1; statement executed: update education_address set updated_at=?, version=? where id=? and version=?
```

```
HTTP/1.1 200 
x-meloning-trace-id: 3bf8359b42494162be77fc7cc32c9bad
Content-Type: application/json
Transfer-Encoding: chunked
Date: Tue, 15 Aug 2023 18:23:27 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{
    "id": 1,
    "email": "",
    "name": "메로닝",
    "address": {
        "city": "도시",
        "street": "거리",
        "zipCode": "12345"
    },
    "employeeType": "PART_TIME",
    "phoneNumber": "010-1234-1234",
    "workTimeType": "WEEKEND",
    "store": {
        "id": 1,
        "name": "메가커피 서대문점",
        "type": "FRANCHISE",
        "address": {
            "city": "도시",
            "street": "거리",
            "zipCode": "12345"
        },
        "timeRange": {
            "startTime": "00:00",
            "endTime": "23:59:59"
        },
        "deleted": false
    },
    "educations": [
        {
            "id": 1,
            "name": "다양한 커피 음료 및 레시피에 대해 학습하는 교육 프로그램입니다.",
            "educationAddresses": [
                {
                    "id": 1,
                    "address": {
                        "city": "부산",
                        "street": "해운대구 해운대로 111번길",
                        "zipCode": "48100"
                    },
                    "maxParticipant": 1,
                    "date": "2023-12-31",
                    "timeRange": {
                        "startTime": "19:00",
                        "endTime": "20:00"
                    }
                }
            ]
        }
    ],
    "createdAt": "2023-08-15T18:23:26.287617Z",
    "updatedAt": "2023-08-15T18:23:27.355296Z"
}
```

위 결과를 볼때 클라이언트는 결과적으로 500 에러를 받게 된다.

클라이언트에서 재시도 매커니즘을 구현하게 할 수도 있지만 특정 케이스에 따른 클라이언트의 복잡성만 높아지게되고 트랜잭션 충돌에 의해 발생된 현상이기 때문에 서버측에서 재시도 로직을 구현하는게 맞다고 판단됩니다.

Q. 어떻게 재시도 매커니즘을 구현할 것인가?

⇒ Facade 패턴을 통해 비즈니스 로직을 감싸도록 하고 try catch 및 재시도 처리를 Facade 내 구현하여 트랜잭션 의존성을 분리시킬려고 합니다.

```kotlin
interface RegisterEducationAddressFacadeService {
    fun execute(id: Long, command: RegisterEducationAddressCommand)
}
```

```kotlin
@Configuration
@EnableRetry
class RetryConfig {

    @Bean
    fun retryTemplate(): RetryTemplate {
        return RetryTemplate.builder()
            .fixedBackoff(BACK_OFF_INTERVAL)
            .maxAttempts(MAX_ATTEMPTS)
            .build()
    }

    companion object {
        const val BACK_OFF_INTERVAL = 5000L // milliseconds
        const val MAX_ATTEMPTS = 3
    }
}
```

```kotlin
@Service
class RegisterEducationAddressFacadeServiceImpl(
    private val userService: UserService,
    private val retryTemplate: RetryTemplate
) : RegisterEducationAddressFacadeService {

    override fun execute(id: Long, command: RegisterEducationAddressCommand) {
        try {
            userService.registerEducationAddress(id, command)
        } catch (e: ObjectOptimisticLockingFailureException) {
            retryTemplate.execute(
                RetryCallback<Unit, Exception> {
                    userService.registerEducationAddress(id, command)
                },
                RecoveryCallback {
                    throw RetryFailedException("OptimisticLock 발생에 대한 Retry 처리를 실패하였습니다.", e)
                }
            )
        }
    }
}
```

⇒ ObjectOptimisticLockingFailureException 이 발생할 경우 catch 내 retryTemplate 로직으로 인해 설정한 MAX_ATTEMPTS 만큼 재시도하며 모두 실패시 RetryFailedException을 throw합니다.

### 비관적 락

비관적 락은 무조건 충돌한다고 보며 MySQL InnoDB 엔진기반으로 레코드를 잠금하는 락입니다.

딱 한번만 발생해야할때 적용하는게 좋으며 락을 거는 레코드에 동시요청이 많이 발생하는 환경인 경우 장기 점유에 따른 데드락을 고려해야합니다.

위 상황에서 비관적 락을 걸 수 있는 레코드는 유저 도메인이 해당될 것 같습니다.

```kotlin
@Transactional
fun registerEducationAddress(id: Long, command: RegisterEducationAddressCommand) {
    val user = userRepository.findDetailByIdOrThrow(id)

		// ...

		command.educationAddressIds.forEach {
        user.addEducationAddress(it)
    }

		userRepository.update(user)

		// 이벤트 발생 로직
}
```

```kotlin
interface UserJpaRepository : JpaRepository<UserEntity, Long>, CustomUserJpaRepository {
		@Lock(LockModeType.PESSIMISTIC_WRITE)
    fun findByIdAndDeletedIsFalse(id: Long): UserEntity?
}
```

이렇게 구성할 경우 PK기반으로 레코드를 조회하기 때문에 비관적 락의 레코드잠금 조건을 충족하게 되고 그로 인해 찾고자하는 id의 유저 레코드가 비관적 락으로 잠기게 됩니다.

위와 같이 구성한 후 테스트 코드를 실행하면 테스트는 다행히(?) 통과됩니다.

하지만 한가지 문제가 있습니다.

- 유저 상세 조회등 비관적 락이 잠긴 상황에서 유저를 조회해야하는 로직을 실행하게 될때 비관적 락으로 인해 대기하게 되는 문제점이 있습니다.

## 결과

위 실험들을 통해 동시성 문제를 해결하는데 가장 적합한 락은 당장에서는 **낙관적 락**으로 충분하다고 생각하였습니다.

비관적 락은 레코드기반으로 잠기는 것이기 때문에 동시에 해당 레코드를 조회하는 요청이 올 경우 대기해야하는 문제점이 있습니다. 처음에 분산락으로 해결해볼까? 생각했었는데 멀티 인스턴스 환경에서 스핀락, Redisson pub/sub 락 notify로 제어할 수 있는 큰 장점이 있지만 Redis 유지보수 비용 문제가 있고, 교육장소 등록 과정이 빈번하게 단위시간 대비 많은 요청이 오는 케이스가 아니기 때문에 낙관적 락을 선택하게 되었습니다.

만약 선착순 처리와 같이 단위시간 대비 많은 요청을 일관성있는 처리로 수행하고자 할 경우 Redisson기반의 Rock을 고민해볼 것 같습니다. (낙관적 락을 유지하게 되면 재시도 매커니즘으로 인해 latency 증가에 따른 성능문제가 발생될거 같아 Redis 도입을 고민하는게 좋다고 봅니다.)

그리고 DB 자체가 분산된 환경이라면 낙관적/비관적 락으로는 해결할 수 없기때문에 이때는 분산락 적용이 필요하다고 생각됩니다.