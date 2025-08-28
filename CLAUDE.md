# 병원 관리 시스템 개발 가이드

## 프로젝트 개요
Spring Boot와 Spring Batch를 활용한 병원 관리 및 의료 데이터 처리 시스템입니다.

## 빌드 & 실행 명령어
```bash
# 프로젝트 빌드
./gradlew build

# 애플리케이션 실행
./gradlew bootRun

# 테스트 실행
./gradlew test
```

## 시스템 접속 정보
- **메인 애플리케이션**: http://localhost:8082
- **H2 데이터베이스 콘솔**: http://localhost:8082/h2-console
  - JDBC URL: `jdbc:h2:mem:hospitaldb`
  - Username: `sa`
  - Password: (공백)

## 프로젝트 구조
```
src/main/java/com/hospital/
├── entity/          # 데이터베이스 엔티티 (환자, 의사, 예약 등)
├── repository/      # JPA 리포지토리
├── service/         # 비즈니스 로직 및 배치 처리
├── controller/      # 웹 컨트롤러
├── config/          # Spring Batch 설정
└── HospitalBatchApplication.java  # 메인 애플리케이션
```

## 구현된 주요 기능

### 1. 핵심 엔티티
- **Patient**: 환자 정보 관리
- **Doctor**: 의료진 정보 관리  
- **Appointment**: 예약 시스템
- **MedicalRecord**: 진료 기록
- **Bed**: 병상 관리

### 2. 배치 작업 계획
- **예약 알림 배치**: 진료 하루 전 알림 발송
- **의료 통계 배치**: 질병 발생 트렌드 분석
- **병상 관리 배치**: 가동률 최적화

## Git 커밋 컨벤션

### 커밋 메시지 형식
```
<타입>: <제목>

<본문>
```

### 주요 타입
- `feat`: 새로운 기능 추가
- `fix`: 버그 수정
- `docs`: 문서 수정
- `style`: 코드 포맷팅, 세미콜론 누락 등
- `refactor`: 코드 리팩토링
- `test`: 테스트 코드 추가
- `chore`: 빌드 업무, 패키지 매니저 설정 등

### 커밋 메시지 예시
```bash
# 기능 추가
git commit -m "feat: 환자 예약 시스템 구현

- 예약 생성, 수정, 취소 기능 추가
- 의사별 예약 가능 시간 체크 로직 구현
- 예약 상태별 필터링 기능 제공"

# 버그 수정
git commit -m "fix: 병상 배정 시 중복 체크 로직 개선

- 동시 요청 시 같은 병상이 중복 배정되는 문제 해결
- 트랜잭션 격리 수준 조정으로 데이터 일관성 보장"

# 배치 작업 추가
git commit -m "feat: 일일 의료 통계 생성 배치 작업 추가

- 부서별 진료 건수 집계 기능 구현
- 질병 코드별 발생 빈도 통계 생성
- 월간 트렌드 분석 데이터 산출"
```

### Git 워크플로우
```bash
# 작업 시작 전
git status
git pull origin main

# 커밋 준비
git add .
git commit -m "feat: 새로운 기능 구현"

# 원격 저장소에 푸시
git push origin main
```

## 개발 체크리스트

### 새 기능 개발 시
- [ ] 엔티티 클래스 작성
- [ ] 리포지토리 인터페이스 구현
- [ ] 서비스 로직 작성
- [ ] 컨트롤러 구현
- [ ] 테스트 코드 작성
- [ ] 문서 업데이트

### 배치 작업 개발 시
- [ ] BatchConfig 클래스 생성
- [ ] ItemReader, ItemProcessor, ItemWriter 구현
- [ ] Job 및 Step 정의
- [ ] 스케줄링 설정 (필요 시)
- [ ] 모니터링 로직 추가

### 커밋 전 확인사항
- [ ] 빌드 오류 없음
- [ ] 테스트 통과
- [ ] 코드 포맷팅 완료
- [ ] 불필요한 로그 제거
- [ ] 주석 및 문서 작성

## 주의사항
- 환자 개인정보는 테스트 데이터만 사용
- 실제 의료 데이터 절대 사용 금지
- 데이터베이스 설정은 개발 환경용만 유지
- 보안에 민감한 정보는 환경변수로 관리

## 문제 해결
- **포트 충돌**: application.yml에서 server.port 변경
- **H2 데이터베이스**: 메모리 DB 사용으로 재시작 시 데이터 초기화됨
- **배치 실행**: Spring Batch 설정에서 job.enabled=false로 자동 실행 방지