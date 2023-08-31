## OAS artifact중 json 형식 에러

```kotlin
val initialDocsFile = File("${project.file("src/test/resources")}/docs/initial-overview.md")

configure<OpenApi3Extension> {
    setServer("http://localhost:9000")
    title = "MGC Employee Manage OAS"
    version = "1.0.0"
    description = initialDocsFile.readText()
    format = "yaml"
    outputFileNamePrefix = "incomplete_openapi3"
}
```

```bash
./gradlew openapi3
```

openapi3 task를 실행하면 check → test → openapi3 순서로 task가 실행되며 configure에서 설정한 outputFileNamePrefix 값에 맞춰서 `incomplete_openapi3.yaml` 파일이 생성됩니다.

생성된 yaml파일을 가지구 preview 또는 web에서 랜더링할 경우 아래와 같이 json format이 깨지는 현상을 발견하였습니다.

![Screenshot from 2023-08-31 10-19-22](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/5217695a-c57a-4366-8394-b70aa897bbd3)

```kotlin
object ObjectMapperUtils {
    private val OBJECT_MAPPER: ObjectMapper = jacksonObjectMapper().apply {
        configure(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, false)
        disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES)
    }

    fun toPrettyJson(source: Any?): String {
        val sourceForSerialization = source ?: return Constant.NULL_STR

        try {
            return OBJECT_MAPPER.writerWithDefaultPrettyPrinter().writeValueAsString(sourceForSerialization)
        } catch (ioe: IOException) {
            throw JsonWriteException(ioe)
        }
    }
}
```

```kotlin
val jsonCreateUserRequest = ObjectMapperUtils.toPrettyJson(createUserRequest)
```

위와 같이 ObjectMapper의 toPrettyJson 함수 내에서 구현한 writerWithDefaultPrettyPrinter에 의해 Json format 그대로 문자열 형태로 저장되도록 설정하였고, Yaml 파일로 변환하는 과정에서 문자열로 인식하여 문자열 기호인 `|-` (Literal Block Scalar) 로 변환됩니다.

저는 ObjectMapper.writerWithDefaultPrettyPrinter 설정을 통해 Json format을 유지한 문자열을 출력시키도록 하면서 최종 산출물인 `incomplete_openapi3.yaml` 에서도 json format이 유지되길 원했습니다.

이를 해결하기 위해 여러 테스트를 해보는 도중 발견한 것은 Literal Block Scalar(`|-`)를 없애고 Json Object 구조 자체를 yaml value로 표현하면 json format이 유지된다는 점을 확인하였습니다.

![Screenshot from 2023-08-31 10-57-54](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/bdb3264f-c5a6-4967-b1bc-9e4770e38ebf)

따라서, `incomplete_openapi3.yaml` 파일에서 json format을 표현하는 구간의 Literal Block Scalar(`|-`)를 없애기 위해 아래와 같이 custom task를 만들어서 해결하였습니다.

```kotlin
tasks.withType(OpenApi3Task::class) {
	  finalizedBy("removeBlockScalarsFromYaml")
}

tasks.register("removeBlockScalarsFromYaml") {
    dependsOn("openapi3")
    doLast {
        val inputFile = File("${project.buildDir}/api-spec/incomplete_openapi3.yaml")
	val outputFile = File("${project.buildDir}/api-spec/openapi3.yaml")
		
	val yamlData = inputFile.readText()
		
	val cleanedYamlData = yamlData.replace(Regex("value: \\|-"), "value:")
		
	outputFile.writeText(cleanedYamlData)
    }
}
```

산출된 `incomplete_openapi3.yaml` 파일을 읽어 regex를 통해 json format을 표현하는 구간의 Literal Block Scalar를 찾아 제거하고 openapi3.yaml파일로 새로 생성되도록 구현하였습니다.

그리고 이 custom Task는 openapi3 이후에 동작하도록 finalizedBy를 통해 등록함으로써 openapi3 task를 실행하면 자동으로 custom task인 removeBlockScalarsFromYaml 이 실행되도록 설정하였습니다.

## Redoc validate시 error 이슈

![Screenshot from 2023-08-28 02-00-36](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/0e9a4c2a-49b7-4db0-9ea7-67a26a1be6e9)
![Screenshot from 2023-08-28 02-00-52](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/5359803a-66f0-4c13-8a40-f93f307ab4c3)
![Screenshot from 2023-08-28 02-01-04](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/fa0a9972-bf0a-485b-b233-dedc8a93e935)

[이슈 내용 요약]
1. `summary` 필드가 없다는 에러
2. `operationId` 가 잘못된 형식이라는 에러
3. `operationId` 는 한글을 지원하지 않는다는 에러


위 에러로 인해 redoc validate시 실패하는 이슈를 겪었으며, 아래와 같이 코드 수정을 통해 해결하였습니다.

```kotlin
mockMvc
 	  .perform(
	      RestDocumentationRequestBuilders.post("/api/v1/educations/{id}/places/participant/{userId}/register", 1, 1)
	          .contentType(MediaType.APPLICATION_JSON_VALUE)
	          .content(jsonRegisterParticipantRequest)
	  )
	  .andDo(MockMvcResultHandlers.print())
	  .andExpect(MockMvcResultMatchers.status().isAccepted)
	  .andDo(
	      MockMvcRestDocumentationWrapper.document(
	          "post-educations-places-participant-register", // operationId 변경
	          RestDocumentUtils.getDocumentRequest(),
	          RestDocumentUtils.getDocumentResponse(),
	          ResourceDocumentation.resource(
	              ResourceSnippetParameters.builder()
	                  .summary("교육 장소 참여자 등록 API") // summary 추가
	                  .tag("education")
	                  .requestFields(requestFields)
	                  .build()
	          ),
	          RequestDocumentation.pathParameters(
	              RequestDocumentation.parameterWithName("id").description("교육 PK"),
	              RequestDocumentation.parameterWithName("userId").description("유저 PK"),
	          ),
	      )
	  )
```

## Security Definition 에러 이슈
![Screenshot from 2023-08-28 04-47-24](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/b1871ba2-df90-469b-a013-b6c5359a94c3)

API 표준을 바탕으로 API Spec을 정의하는데 있어서 보안 사항을 정의하는데 그것이 Redoc의 [security-defined](https://redocly.com/docs/cli/rules/security-defined/) 라고 합니다.

### 1번째 시도
[링크](https://github.com/Redocly/redoc#security-definition-location)에서 명시된 security definition을 해결하기 위해 description 하단에 `<SecurityDefinitions />` 을 추가해보았습니다.

```yaml
openapi: 3.0.1
info:
  title: MGC Employee Manage OAS
  description: |
    이 문서는 메가 커피 교육 직원들의 프로그램 관리에 필요한 Rest API Spec을 기술한 문서입니다.

    아래 정보들을 필수로 확인 및 참고해주시길 바랍니다.

    # Http Method

    ...

    <SecurityDefinitions />
```

하지만 동일한 에러가 발생하여 다른 방법을 찾아보았습니다.

### 2번째 시도

공식 문서를 서칭하는 도중 security-defined 옵션을 redocly로 `off` 시킬 수 있는 config 옵션 설정을 발견하였습니다.

redocly는 API Artifact(ex> openapi3.yaml)를 redocly 형식이 맞는지 Github Action의 validate로 체크하는데
![Screenshot from 2023-08-28 05-01-04](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/376ad50c-b94e-41e4-ad41-98bf6c77cae2)

이때 내부적으로는 아래와 같이 redocly lint cli 를 통해 형식을 체크합니다.
![Screenshot from 2023-08-28 05-00-16](https://github.com/meloning/mega-coffee-employee-manage-project/assets/50299857/e392bdd4-d9a7-448a-bc67-c2a6682a2b9d)

[공식문서](https://redocly.com/docs/cli/configuration/#example-of-apis-configuration)에 설명하는 security-defined를 꺼버리는 옵션은 redocly cli를 이용하면서 config 설정을 어떻게 적용시키고 어떤 config 설정을 제공하는지 예시와 함께 설명하고 있습니다.

redocly lint를 하는 과정에서 설정한 config를 통해 security-defined 옵션을 꺼버릴 수 있습니다.

redocly config는 기존 [Redocly/openapi-starter](https://github.com/Redocly/openapi-starter) 템플릿으로 만든 Repository 내 `redocly.yaml` 파일 내 설정할 수 있습니다.

```yaml
# See https://redocly.com/docs/cli/configuration/ for more information.
apis:
  sample@v1: 
    root: openapi/openapi.yaml
extends:
  - recommended
rules:
  no-unused-components: error
  security-defined: off         # 적용한 부분
  operation-4xx-response: off
theme:
  openapi:
    htmlTemplate: ./docs/index.html
    theme:
      colors:
        primary:
          main: "#32329f"
    generateCodeSamples:
      languages:  # Array of language config objects; indicates in which languages to generate code samples.
        - lang: curl
        - lang: Node.js
        - lang: JavaScript
        - lang: PHP
        - lang: Python
```

위와 같이 명시하여 commit + push한 후 github action의 validate step이 성공적으로 통과되었습니다.