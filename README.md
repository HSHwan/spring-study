# spring-study

Spring 생태계의 설계 구조와 내부 동작을 공식 소스 코드와 재현 가능한 테스트로 학습하는 저장소입니다.

## 저장소 구조

- `sources/`에는 공식 저장소의 릴리스 커밋을 Git 서브모듈로 고정합니다.
- `experiments/`는 동작을 재현하고 디버깅할 수 있는 Gradle 테스트 프로젝트입니다.
- [AGENTS.md](AGENTS.md)에 분석, 검증, 기록 원칙을 정리했습니다.

2026-12-31 기준 최신 정식 릴리스인 Spring Boot 4.2.1과 [Spring Boot 4.2의 관리 의존성](https://docs.spring.io/spring-boot/4.2/appendix/dependency-versions/coordinates.html)을 기준으로 버전을 맞췄습니다.

| `sources/` 아래 경로 | 공식 릴리스 |
| --- | --- |
| `spring-framework` | [v7.1.1](https://github.com/spring-projects/spring-framework/releases/tag/v7.1.1) |
| `spring-boot` | [v4.2.1](https://github.com/spring-projects/spring-boot/releases/tag/v4.2.1) |
| `spring-data-commons` | [4.2.1](https://github.com/spring-projects/spring-data-commons/releases/tag/4.2.1) |
| `spring-data-jpa` | [4.2.1](https://github.com/spring-projects/spring-data-jpa/releases/tag/4.2.1) |
| `spring-security` | [7.2.1](https://github.com/spring-projects/spring-security/releases/tag/7.2.1) |

## 사용 방법

새로 복제할 때는 서브모듈을 함께 가져옵니다.

```sh
git clone --recurse-submodules https://github.com/HSHwan/spring-study.git
cd spring-study
```

이미 복제한 저장소에서는 루트에서 다음 명령을 실행합니다.

```sh
git submodule update --init --recursive
git submodule status
```

Git for Windows에서 긴 파일 경로로 체크아웃이 실패하면 `git -c core.longpaths=true submodule update --init --recursive`를 실행합니다. 새로 복제할 때도 `git -c core.longpaths=true clone --recurse-submodules …`처럼 같은 옵션을 사용할 수 있습니다.

실험에는 JDK 17 이상이 필요합니다. `experiments/src/test/java/`에 JUnit 테스트를 작성하고 `experiments/`에서 Gradle Wrapper를 실행합니다.

```sh
cd experiments
./gradlew test
```

Windows PowerShell에서는 `experiments/`에서 `./gradlew.bat test`를 실행합니다.

실험은 Spring Boot BOM으로 버전을 관리하고 Maven Central에서 정식 배포 의존성을 내려받습니다. IDE에서 의존성의 소스를 연결하거나 `sources/`의 동일 버전 구현과 기존 테스트를 함께 살펴볼 수 있습니다. JPA나 Security가 필요한 실험에서는 해당 의존성을 `build.gradle`에 추가합니다.
