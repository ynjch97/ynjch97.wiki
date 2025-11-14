# 1. Swagger

- 공식 사이트 [https://swagger.io/](https://swagger.io/)
- 참고 [https://real-dongsoo7.tistory.com/58](https://real-dongsoo7.tistory.com/58)
- Open Api Specification(OAS)를 위한 프레임워크 
- API들이 가지고 있는 스펙(spec)을 명세, 관리할 수 있는 프로젝트
- API 문서화를 쉽게 할 수 있도록 도와줌
- 파라미터를 넣어서 실제로 어떤 응답이 오는지 테스트 가능
- Swagger만 전달해주면 API Path와 Request, Response 값 및 제약 등을 한번에 알려줄 수 있음

## 1-1. Swagger Tools

- API 디자인 : Swagger-editor를 통해 api를 문서화하고 빠르게 명세할 수 있음 
   - Swagger Editor : Swagger 표준에 따른 API 설계서/명세서를 작성하기 위한 에디터
- API Development : Swagger-codegen을 통해 작성된 문서를 통해 SDK를 생성하여 빌드 프로세스를 간소화 할 수 있도록 도와줌 / 문서를 통해 실행하면 프로토 타입 코드를 생성 
   - Swagger Codegen : Swagger로 정의된대로 클라이언트/서버 코드를 생성하는 CLI 툴
- API Documentation : Swagger-UI를 통해 작성된 API를 시각화
   - Swagger UI : Swagger UI는 Swagger API 명세서를 HTML 형식으로 확인할 수 있는 툴
- API Testing : Swagger-Inspector를 통해 API를 시각화 하고 빠른 테스팅을 진행
- Standardize : Swagger-hub를 통해 개인, 팀원들이 API 정보를 공유하는 Hub

## 1-2. Open API와의 관계

- 참고 [https://swagger.io/blog/api-strategy/difference-between-swagger-and-openapi/](https://swagger.io/blog/api-strategy/difference-between-swagger-and-openapi/)
- OpenAPI는 RESTful API 설계를 위한 업계 표준 사양을 나타내고 Swagger는 SmartBear 도구 세트를 나타냄
- Swagger : OpenAPI 사양을 구현하기 위한 도구 세트(Swagger Editor, Swagger UI, SwaggerHub)

# 2. API 디자인

- 공식 사이트 > Docs 탭 - 문서 작성하는 기초적인 문법을 확인할 수 있음
- 도큐먼트 옵션을 선택 후 이동 (기본은 OpenAPI V3.0)

## 2-1. Swagger-Editor 

- 사용 방법 : 공식 사이트의 Live Demo를 이용 / 에디터 소스를 다운 받아서 사용 

### 2-1-1. docker 이용

- docker를 이용하여 Swagger-Editor를 설치하려면 아래 명령어 입력
``` linux
docker pull swaggerapi/swagger-editor
docker run -d -p 80:8080 swaggerapi/swagger-editor
```
![Swagger-editor](https://t1.daumcdn.net/cfile/tistory/99262F415B0A836706)
- 로컬 80 포트를 통해 Swagger-editor가 실행되고 있음을 확인
- 브라우저를 통해 localhost:80 포트로 접근을 하면 Swagger-editor 화면 확인 가능
- yaml, JSON 형식으로 작성 가능
- 아래 내용은 Swagger를 이용하기 위한 기본 옵션
``` yml
# 몇 버전의 신텍스를 사용할지 설정해 줍니다.
swagger: "2.0"
info:
  version: "0.0.1"
  title: tistory test

# swagger가 실행되고 있는  host를 설정해 줍니다.
host: localhost:4000

# url에서 사용할 basePath를 설정해 줍니다.
basePath: /api/v1.0

schemes:
  # 프로토콜을 설정해 주는 곳인데, Production으로 사용시 http를 제거하는 것을 권장합니다.
  - http
  - https

# 서버로 보낼 데이터의 Content-type을 설정해 줍니다.
consumes:
  - application/json

# 클라이언트에게 전송할 데이터의 타입을 설정해 줍니다.
produces:
  - application/json
```
- API 작성
<details>
<summary>API 작성 펼쳐보기</summary>

``` yml
paths:
  /user/{user_name}:
    post:
      tags:
      - "tag-for-user"
      summary: "api-summary"
      description: "swagger-example"
      consumes:
      - "application/x-www-form-urlencoded"

# parameters에 대한 내용을 명세한 부분 입니다. 
# 이 부분에서 작성하는 순서는 큰 의미가 없는것 같습니다.
# in: path, header, body, query 저는 보통 네가지 형태를 주로 사용합니다.
# name : 변수명이라고 생각하시면 됩니다. 위의 네가지 방식을 통해서 넘어오는 변수의 이름입니다.
# type : 데이터 타입을 명시해 줍니다. string, boolean, integer, number, array ... 등 여러가지 데이터 타입이 있습니다.
# scheme $ref: 밑의 부분의 model 작성을 통해 참조하여 사용 가능합니다.

      parameters:
      - name: "user_name"
        in: "path"
        description: "spec for user_name"
        required: true
        type: "string"

      - name: "queryString-exam"
        in: "query"
        description: "offset for pagination"
        required: false
        type: "integer"

      - name: "header-exam"
        in: "header"
        required: true
        type: "string"

     - in: "body"
        name: "user"
        required: false
        schema:
          $ref: "#/definitions/user"

# 요청이 들어왔을때 응답에 대한 명세를 표현합니다.
# 각 응답 코드별 응답 메시지와 포멧을 설정해 줄 수 잇습니다.
      responses:
        200:
          description: "status code 200"
          schema:
            $ref: "#/definitions/user"
        401:
          description: "Authentication Error"
          schema:
            $ref: "#/definitions/SuccessResponse"
        500:
          description: "status code 500"
          schema:
            $ref: "#/definitions/ErrorResponse" 


# Response와 Request에 사용할 Model을 정의해주는 부분 입니다.
# Example 데이터도 삽입이 가능하며 Swagger-Inspecter를 통한 테스트 데이터로 사용됩니다.
definitions:
  user:
    type: "object"
    required:
    - "username"
    properties:
      id:
        type: "integer"
        description: "The user ID."
      username:
        type: "string"
        description: "The user name."
    example:
      id: 0
      username: "username"

SuccessResponse:
      properties:
        code:
          type: integer
        status:
          type: string
        message:
          type: string

 ErrorResponse:
    properties:
      code:
        type: integer
      status:
        type: string
      message:
        type: string
```
</details>

# 3. API Development

## 3-1. Swagger-codegen

- Swagger를 통해 API Server-stub을 제작할 수 있고 Client SDK를 생성하여 생산속도를 늘릴 수 있음
- 참고 [https://real-dongsoo7.tistory.com/59?category=716261](https://real-dongsoo7.tistory.com/59?category=716261)
- Swagger-Editor를 통해 API 디자인 열기 
- Swagger-editor 상단 File -> Save as YAML -> .yaml 파일 생성하기
- 설치 관련 참고 [https://github.com/swagger-api/swagger-codegen](https://github.com/swagger-api/swagger-codegen)
- 깔끔하게 보기 위해 해당 경로에서 명령어 실행
``` linux
swagger-codegen generate -i {파일 이름} -l {언어}
```
![Swagger-codegen](https://t1.daumcdn.net/cfile/tistory/995E84375B0AA6A517)
- swagger-codegen 명령어를 통해 server stub을 생성할 수 있음
- 기본적으로 MVC 패턴에 맞춰서 프로토타입이 생성됨
``` linux
tree
```
![Swagger-codegen](https://t1.daumcdn.net/cfile/tistory/99733E375B0AABA739)
- npm install을 통해 Dependency를 모두 맞춰주고 파일을 실행
- 기본적으로 Swagger-codegen을 실행하는 과정을 통해 Swagger-UI도 같이 설치되는것을 확인
- 기존의 프로젝트에 Swgger-Editor 혹은 Swagger-UI를 설치하는 경우 npm에 있는 패키지를 사용하여 설치할 수 있음
``` linux
nodemon index.js
```
![Swagger-codegen](https://t1.daumcdn.net/cfile/tistory/99A7184E5B0AAC9B1B)
- 명시되어 있는것 처럼 해당주소(localhost:3000/docs)로 접근을 하게되면 Swagger-ui 페이지로 이동할 수 있음

# 4. API Documentation

## 4-1. Swagger-UI

- 독립적인 UI를 가진 페이지를 실행시킬 수 있음
- Spec에 대해 확인이 가능하고 제작한 API에 대해 TEST도 진행할 수 있음

# 5. 적용

- 최신 버전인 Swagger 3.x 버전을 적용

## 5-1. 의존성 추가

- Swagger 2.x 버전과 다르게 springfox-boot-starter 하나만 추가하면 하위에 필요한 모든 라이브러리가 포함되어 있음
- 버전 정보 확인 [https://mvnrepository.com/artifact/io.springfox/springfox-boot-starter](https://mvnrepository.com/artifact/io.springfox/springfox-boot-starter)
``` java
dependencies {
    implementation 'io.springfox:springfox-boot-starter:3.0.0'
}
```

## 5-2. Config 추가

``` java
@Configuration
public class SwaggerConfig {

    @Bean
    public Docket api() {
        return new Docket(DocumentationType.OAS_30)
                .useDefaultResponseMessages(false)
                .select()
                .apis(RequestHandlerSelectors.basePackage("com.example.springswagger.controller"))
                .paths(PathSelectors.any())
                .build()
                .apiInfo(apiInfo());
    }

    private ApiInfo apiInfo() {
        return new ApiInfoBuilder()
                .title("Practice Swagger")
                .description("practice swagger config")
                .version("1.0")
                .build();
    }
}
```
- Docket: Swagger 설정의 핵심이 되는 Bean
- useDefaultResponseMessages: Swagger 에서 제공해주는 기본 응답 코드 (200, 401, 403, 404). false 로 설정하면 기본 응답 코드를 노출하지 않음
- apis: api 스펙이 작성되어 있는 패키지 (Controller) 를 지정
- paths: apis 에 있는 API 중 특정 path 를 선택
- apiInfo:Swagger UI 로 노출할 정보

## 5-3. Controller 에 적용
 
``` java
@RestController
public class HelloController {

    @Operation(summary = "test hello", description = "hello api example")
    @ApiResponses({
            @ApiResponse(responseCode = "200", description = "OK !!"),
            @ApiResponse(responseCode = "400", description = "BAD REQUEST !!"),
            @ApiResponse(responseCode = "404", description = "NOT FOUND !!"),
            @ApiResponse(responseCode = "500", description = "INTERNAL SERVER ERROR !!")
    })
    @GetMapping("/hello")
    public ResponseEntity<String> hello(@Parameter(description = "이름", required = true, example = "Park") @RequestParam String name) {
        return ResponseEntity.ok("hello " + name);
    }
}
```

## 5-4. 실행 후 접속

- 로컬 Spring Boot를 실행한 후, URL 접속 (http://localhost:8080/<**루트 컨텍스트>/swagger-ui.html로 접속)
- swagger UI가 적용된 것을 확인
- API의 정보를 확인하거나, Try it out 버튼을 사용해 API를 테스트할 수 있음
- Swagger2 : [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)
- Swagger3 : [http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)
- 

# 6. 적용된 설정 확인 

- SwaggerConfig 에서 설정한 정보들은 Swagger 상단에 나옴
![설정 확인](https://github.com/ParkJiwoon/PrivateStudy/blob/master/spring/images/swagger-02.png?raw=true)
- Controller 에서 세팅한 설정
![설정 확인](https://github.com/ParkJiwoon/PrivateStudy/blob/master/spring/images/swagger-03.png?raw=true)

## 6-1. SpringDoc 

- Swagger 는 SpringFox 외에 SpringDoc 으로도 설정할 수 있음
- 현재 Spring Boot 2.6 버전에서 SpringFox Swagger 3.0 의 사용하지 못하는 이슈가 존재 > SpringDoc 공식 문서 참고, Spring Boot를 2.5 버전대로 내리지 않아도 Swagger를 적용할 수 있음