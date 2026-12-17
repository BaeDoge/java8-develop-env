# Windows용 Java 8 + Gradle 7.0.2 오프라인 준비 키트

[English README](README.md)

이 저장소는 외부 Windows PC에서 Java 8 JDK와 Gradle 7.0.2를 준비한 뒤, 승인된 반입 절차를 통해 폐쇄망 또는 오프라인 환경으로 전달하기 위한 CMD 전용 준비 키트입니다.

Windows 명령 프롬프트의 배치 파일만 사용합니다. PowerShell, Node.js, npm은 필요하지 않습니다.

## 제작 목적

![오프라인 Java 개발 환경 준비 흐름](docs/diagrams/offline-toolchain-workflow.svg)


일부 빌드 환경에는 Java Runtime Environment만 설치되어 있고 Java 컴파일러인 javac가 없는 경우가 있습니다. 이 키트는 해당 환경에 필요한 Java 8 JDK와 Gradle 배포본을 준비하고, Azul 메타데이터에서 제공하는 공식 SHA-256 값으로 JDK 다운로드 파일을 검증한 뒤 사용자 환경변수를 등록합니다.

Windows 아키텍처를 감지해 적합한 JDK를 선택합니다.

- 32비트 Windows: i686 JDK
- 64비트 Windows: x64 JDK

실행 중인 JVM이 보고하는 Java 아키텍처를 Windows 운영체제의 비트 수로 간주하지 않습니다.

## 폴더 구성

~~~text
tools/
  jdk8/                    압축 해제한 Java 8 JDK
  gradle-7.0.2/             압축 해제한 Gradle
  distributions/            원본 압축파일, 체크섬, 메타데이터
cache/
  gradle/                   Gradle 사용자 홈 및 의존성 캐시
project-meta/               반출이 승인된 빌드 메타데이터
output/                     오프라인 반입 패키지 출력
scripts/                    Windows CMD 배치 파일
~~~

## 요구 사항

- Windows 10 이상
- Windows CMD
- 외부 준비 PC에서 공식 JDK 및 Gradle 다운로드 주소에 접근할 수 있는 네트워크
- Windows 기본 도구 curl.exe, tar.exe, certutil.exe

사용자 환경변수를 등록하는 데 관리자 권한은 필요하지 않습니다.

## 외부 Windows PC에서 준비

CMD를 열고 키트 폴더로 이동합니다.

~~~cmd
cd /d <KIT_ROOT>
SETUP-CMD.bat
~~~

단계별로 실행할 수도 있습니다.

~~~cmd
scripts\01-prepare-jdk8.bat
scripts\02-prepare-gradle.bat
scripts\03-register-environment.bat
scripts\04-verify-environment.bat
~~~

준비 과정은 다음과 같습니다.

1. Windows 아키텍처를 감지합니다.
2. Azul Metadata API에서 해당 아키텍처에 맞는 Java 8 JDK 다운로드 URL과 공식 SHA-256을 조회합니다.
3. JDK 압축파일을 다운로드하고 체크섬을 검증합니다.
4. JDK를 압축 해제하고 java -version 및 javac -version을 확인합니다.
5. Gradle 7.0.2를 확인하고 압축 해제합니다.
6. JAVA_HOME, GRADLE_HOME, GRADLE_USER_HOME을 사용자 환경변수로 등록합니다.
7. 도구 버전과 명령어 경로를 검증합니다.

## PATH 설정

환경변수 등록 스크립트는 JAVA_HOME, GRADLE_HOME, GRADLE_USER_HOME을 생성하거나 갱신합니다. 기존 PATH 값을 자동으로 덮어쓰지는 않습니다.

Windows 사용자 환경변수 Path에 다음 두 항목을 추가합니다.

~~~text
%JAVA_HOME%\bin
%GRADLE_HOME%\bin
~~~

기존 Path 값을 교체하지 마세요. 환경변수 변경 후 새 CMD를 열고 다음 명령으로 확인합니다.

~~~cmd
java -version
javac -version
gradle --version
~~~

키트 폴더에서 scripts\04-verify-environment.bat를 실행해도 됩니다. 검증 스크립트는 JAVA_HOME과 GRADLE_HOME을 기준으로 도구를 확인합니다.

## 폐쇄망으로 반입

회사에서 승인한 반입 절차를 사용합니다. 준비된 항목은 다음과 같습니다.

- tools/jdk8/
- tools/gradle-7.0.2/
- tools/distributions/ (원본 압축파일, SHA-256 값, JDK 메타데이터)
- scripts/
- README.md 및 README.ko.md

내부망 PC의 동일한 위치에 폴더를 배치합니다. scripts\03-register-environment.bat를 실행하고 사용자 Path에 두 개의 bin 경로를 추가합니다.

## 애플리케이션 의존성은 별도로 준비해야 합니다

Gradle 배포본은 Gradle 빌드 도구 자체를 제공할 뿐, 애플리케이션 프로젝트가 사용하는 모든 플러그인과 Maven 의존성을 포함하지 않습니다.

실제 의존성은 프로젝트의 settings.gradle, build.gradle, gradle.properties, buildSrc, 포함 빌드 및 저장소 설정에 따라 달라집니다. 이 파일에는 사내 저장소 URL이나 인증정보가 포함될 수 있으므로 보안 검토 없이 외부로 반출하면 안 됩니다.

오프라인 빌드를 준비하려면 Gradle 의존성 해석 로그에서 누락된 Maven 좌표를 확인하고, 회사의 승인된 의존성 반입 절차를 이용해야 합니다. 확보한 아티팩트는 사내 Nexus/Artifactory 또는 승인된 오프라인 캐시에 등록합니다. 이 키트는 애플리케이션 의존성을 임의로 추측해 다운로드하지 않습니다.

## 체크섬 안내

- JDK 압축파일은 Azul Metadata API에서 제공한 SHA-256 값과 대조합니다.
- Gradle 압축파일은 다운로드 후 로컬 SHA-256을 기록합니다. 이 값은 Gradle 배포처에서 제공한 공식 체크섬이라고 표시하지 않습니다.

## 다운로드 문제 해결

일부 Windows 환경에서는 회사 프록시나 방화벽이 CRL/OCSP 주소에 접근하지 못해 인증서 폐기 여부 확인이 실패할 수 있습니다. 다운로드 스크립트는 이 특정 문제에 대해 curl의 --ssl-no-revoke 옵션을 사용합니다.

이 옵션은 인증서 폐기 여부 확인만 생략합니다. --insecure처럼 인증서 체인과 호스트 이름 검증까지 비활성화하지는 않습니다. 회사 보안 정책에서 허용하는 경우에만 사용하세요.

JDK 메타데이터 조회 또는 다운로드가 실패하면 다음을 확인합니다.

1. 최신 스크립트가 있는지 확인합니다.
2. 프록시나 방화벽에서 api.azul.com, cdn.azul.com, services.gradle.org 및 리다이렉트 대상에 접근할 수 있는지 확인합니다.
3. CMD 출력과 네트워크 정책을 점검합니다.
4. 인증서 검증을 비활성화하는 안전하지 않은 TLS 옵션으로 대체하지 않습니다.

## 라이선스

적용되는 라이선스가 있다면 저장소의 LICENSE 파일을 확인하세요.
