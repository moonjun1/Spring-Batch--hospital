# 🏥 병원 관리 배치 시스템

## 📋 프로젝트 개요

Spring Boot와 Spring Batch를 활용한 종합적인 **병원 관리 및 의료 데이터 처리** 시스템입니다.
![시스템 메인 대시보드](docs/images/main-<img width="1408" height="610" alt="스크린샷 2025-08-28 184007" src="https://github.com/user-attachments/assets/23aebfd5-e065-4698-93e2-3a817e84b83d" />
<img width="1408" height="610" alt="스크린샷 2025-08-28 184007" src="https://github.com/user-attachments/assets/f644b163-3822-4297-860b-57c0231cffbd" />
<img width="1373" height="864" alt="스크린샷 2025-08-28 184003" src="https://github.com/user-attachments/assets/019e6aad-6947-4608-922d-d0d0a0366fc1" />
<img width="1394" height="890" alt="스크린샷 2025-08-28 183958" src="https://github.com/user-attachments/assets/8f24358f-0c4b-4b33-aada-9b6e75b83840" />

### 🎯 시스템 특징
- 🏥 **종합 병원 관리**: 환자, 의료진, 예약, 병상을 통합 관리
- 📊 **배치 처리 시스템**: Spring Batch 기반 대용량 데이터 처리
- 🔒 **보안 강화**: 의료 데이터 보호 및 접근 권한 관리
- 📈 **실시간 모니터링**: 병원 운영 현황 실시간 추적
- 🚀 **확장 가능한 구조**: 마이크로서비스 아키텍처 지원

## ✨ 주요 기능

### 👥 환자 관리 시스템
- 환자 등록 및 개인정보 관리
- 진료 이력 및 처방전 추적
- 보험 정보 및 수납 관리

### 👨‍⚕️ 의료진 관리
- 의사/간호사 정보 및 전문분야 관리
- 근무 스케줄 및 당직 관리
- 업무 배정 및 성과 추적

### 📅 예약 및 스케줄 관리
- 실시간 예약 현황 모니터링
- 자동 예약 알림 발송
- 대기열 및 응급 환자 우선 처리

### 🛏️ 병상 및 시설 관리
- 병상 현황 실시간 추적
- 입퇴원 처리 자동화
- 의료 장비 관리 및 유지보수 스케줄

### 📊 배치 처리 및 통계
- **일일 운영 통계**: 진료 건수, 병상 가동률 집계
- **알림 배치**: 예약 알림, 검진 안내 자동 발송
- **데이터 정리**: 오래된 기록 아카이브 및 정리
- **보고서 자동 생성**: 월간/분기별 운영 보고서

## 🛠️ 기술 스택

### Backend
- **Java 17** - 최신 LTS 버전
- **Spring Boot 3.2+** - 메인 프레임워크
- **Spring Batch** - 대용량 배치 처리
- **Spring Data JPA** - 데이터 접근 계층
- **Spring Security** - 인증 및 보안
- **H2 Database** - 개발용 인메모리 DB

### Frontend & UI
- **Thymeleaf** - 서버사이드 템플릿
- **Bootstrap 5** - 반응형 UI 프레임워크
- **Chart.js** - 통계 차트 및 그래프
- **jQuery** - DOM 조작 및 AJAX

### 개발 도구
- **Gradle** - 빌드 관리 도구
- **JUnit 5** - 단위 테스트
- **Mockito** - 모킹 프레임워크
- **Lombok** - 코드 간소화

## 🚀 설치 및 실행

### 시스템 요구사항
- Java 17 이상
- Gradle 8.0 이상
- 최소 4GB RAM 권장

### 설치 방법

```bash
# 1. 프로젝트 클론
git clone https://github.com/moonjun1/Spring-Batch--hospital.git
cd hospital-management-batch

# 2. 의존성 설치 및 빌드
./gradlew build

# 3. 애플리케이션 실행
./gradlew bootRun
```

### 접속 정보
- **메인 시스템**: http://localhost:8082
- **관리자 대시보드**: http://localhost:8082/admin
- **H2 데이터베이스 콘솔**: http://localhost:8082/h2-console
  - JDBC URL: `jdbc:h2:mem:hospitaldb`
  - Username: `sa`
  - Password: (공백)

## 📊 주요 화면

![메인 대시보드 화면](docs/images/dashboard-overview.png)

### 메인 대시보드
- 실시간 병원 운영 현황 모니터링
- 오늘의 예약 및 진료 현황
- 병상 가동률 및 의료진 현황
- 긴급 알림 및 공지사항

### 환자 관리 시스템
![환자 관리 화면](docs/images/patient-management.png)
- 환자 등록 및 정보 수정
- 진료 이력 조회 및 관리
- 예약 현황 및 스케줄 관리

### 배치 모니터링
![배치 처리 현황](docs/images/batch-monitoring.png)
- 실행 중인 배치 작업 현황
- 작업 실행 이력 및 로그
- 성능 지표 및 처리량 통계

## 🗄️ 데이터베이스

![ERD 다이어그램](docs/images/erd-diagram.png)

### 주요 테이블 구조
- **PATIENT**: 환자 기본 정보 및 개인정보
- **DOCTOR**: 의료진 정보 및 전문분야
- **APPOINTMENT**: 예약 정보 및 스케줄
- **MEDICAL_RECORD**: 진료 기록 및 처방전
- **BED**: 병상 정보 및 현황
- **BATCH_JOB_EXECUTION**: 배치 작업 실행 이력

### 데이터베이스 관리
- **H2 콘솔**: http://localhost:8082/h2-console
- **백업 및 복구**: 자동 백업 스케줄 설정
- **성능 모니터링**: 쿼리 성능 및 인덱스 최적화

## 📖 개발 가이드

### 프로젝트 구조
```
src/main/java/com/hospital/
├── HospitalBatchApplication.java    # 메인 애플리케이션
├── entity/                          # JPA 엔티티
│   ├── Patient.java                 # 환자 엔티티
│   ├── Doctor.java                  # 의료진 엔티티
│   ├── Appointment.java             # 예약 엔티티
│   ├── MedicalRecord.java           # 진료기록 엔티티
│   └── Bed.java                     # 병상 엔티티
├── repository/                      # JPA 리포지토리
├── service/                         # 비즈니스 로직
├── controller/                      # 웹 컨트롤러
├── config/                          # Spring Batch 설정
│   ├── BatchConfig.java             # 배치 작업 설정
│   └── DatabaseConfig.java          # 데이터베이스 설정
└── batch/                           # 배치 작업 정의
    ├── job/                         # Job 정의
    ├── step/                        # Step 정의
    └── tasklet/                     # Tasklet 구현
```

### 개발 문서
자세한 개발 가이드는 `docs/` 폴더의 문서를 참고하세요:

1. [시스템 아키텍처](docs/architecture.md)
2. [API 문서](docs/api-guide.md)
3. [배치 작업 개발 가이드](docs/batch-development.md)
4. [테스트 가이드](docs/testing-guide.md)

## 🧪 테스트

```bash
# 전체 테스트 실행
./gradlew test

# 특정 테스트 클래스 실행
./gradlew test --tests "com.hospital.service.PatientServiceTest"

# 통합 테스트 실행
./gradlew integrationTest

# 배치 작업 테스트
./gradlew test --tests "*BatchTest"

# 테스트 커버리지 리포트 생성
./gradlew jacocoTestReport
```

### 테스트 구조
```
src/test/java/com/hospital/
├── integration/          # 통합 테스트
├── unit/               # 단위 테스트
│   ├── service/        # 서비스 레이어 테스트
│   ├── repository/     # 리포지토리 테스트
│   └── batch/          # 배치 작업 테스트
└── testdata/           # 테스트 데이터
```

## 🔒 보안 및 규정 준수

### 개인정보 보호
- 환자 데이터 암호화 저장
- 접근 권한 기반 데이터 조회
- 개인정보 처리 로그 기록

### 의료 정보 보안
- HIPAA 규정 준수
- 데이터 백업 및 복구 시스템
- 감사 로그 자동 생성

⚠️ **중요 공지**: 이 시스템은 개발 및 학습 목적으로 제작되었습니다. 실제 의료 데이터나 환자 정보는 절대 사용하지 마세요.

## 📈 모니터링 및 관리

### 시스템 모니터링
- 애플리케이션 성능 메트릭
- 메모리 및 CPU 사용량 추적
- 데이터베이스 성능 모니터링

### 배치 작업 관리
![배치 관리 화면](docs/images/batch-admin.png)
- 배치 작업 스케줄 관리
- 실행 결과 및 로그 조회
- 실패한 작업 재실행 기능

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/새로운기능`)
3. Commit your Changes (`git commit -m 'feat: 새로운 기능 추가'`)
4. Push to the Branch (`git push origin feature/새로운기능`)
5. Open a Pull Request

### 커밋 메시지 규칙
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드 추가
- `chore`: 빌드 업무 수정

## 📝 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

## 📞 문의 및 지원

- **이슈 등록**: [GitHub Issues](https://github.com/moonjun1/Spring-Batch--hospital/issues)
- **개발 문의**: moonjun1@example.com
- **기술 지원**: 위키 문서 및 FAQ 참조

---

<div align="center">

**🏥 안전하고 효율적인 병원 관리 시스템을 만들어가요!**

Made with ❤️ using Spring Boot & Spring Batch

</div>
