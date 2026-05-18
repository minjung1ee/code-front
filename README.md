# 🚀 Code-Front: Git to AWS Deployment Pipeline
# AWS 연동 예정

> Git에 코드를 모아 AWS에 자동으로 배포하는 CI/CD 파이프라인 프로젝트

![Architecture Diagram](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-blue?style=flat-square) ![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3%20%7C%20CloudFront-orange?style=flat-square) ![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)

---

## 📋 목차

- [프로젝트 개요](#프로젝트-개요)
- [아키텍처](#아키텍처)
- [주요 기능](#주요-기능)
- [기술 스택](#기술-스택)
- [설치 및 설정](#설치-및-설정)
- [사용 방법](#사용-방법)
- [배포 프로세스](#배포-프로세스)
- [문제 해결](#문제-해결)
- [기여](#기여)

---

## 프로젝트 개요

**Code-Front**는 Git 저장소의 코드를 자동으로 수집하여 AWS 인프라에 배포하는 통합 CI/CD 솔루션입니다.

### 🎯 목표
- ✅ Git Push 시 자동 배포
- ✅ 빌드 및 테스트 자동화
- ✅ AWS 리소스 자동 관리
- ✅ 배포 모니터링 및 로깅

---

## 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                          Git Repository                          │
│                    (GitHub / GitLab / Bitbucket)                 │
└────────────────────────┬────────────────────────────────────────┘
                         │
                    Git Push Event
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      GitHub Actions / CI                         │
│              ┌──────────────────────────────────────┐             │
│              │  1. Code Checkout & Build            │             │
│              │  2. Run Tests                         │             │
│              │  3. Build Docker Image (Optional)     │             │
│              │  4. Generate Artifacts                │             │
│              └──────────────────────────────────────┘             │
└────────────────────────┬────────────────────────────────────────┘
                         │
              AWS API / CloudFormation
                         │
         ┌───────────────┼───────────────┐
         │               │               │
         ▼               ▼               ▼
    ┌─────────┐    ┌──────────┐    ┌──────────────┐
    │   EC2   │    │    S3    │    │  CloudFront  │
    │ (AppServer)  │ (Storage)│    │   (CDN)      │
    └─────────┘    └──────────┘    └──────────────┘
         │               │               │
         └───────────────┼───────────────┘
                         │
                         ▼
              ┌─────────────────────┐
              │   Website / API     │
              │    (Production)     │
              └─────────────────────┘
```

---

## 주요 기능

| 기능 | 설명 | 상태 |
|------|------|------|
| **자동 배포** | Git Push 시 자동으로 배포 시작 | ✅ 구현됨 |
| **자동 빌드** | 소스 코드 컴파일 및 번들링 | ✅ 구현됨 |
| **자동 테스트** | Unit, Integration 테스트 자동 실행 | ✅ 구현됨 |
| **환경 관리** | Dev/Staging/Prod 환경 자동 관리 | ✅ 구현됨 |
| **배포 롤백** | 실패 시 이전 버전으로 자동 롤백 | 🔄 개발중 |
| **모니터링** | CloudWatch 통합 모니터링 | ✅ 구현됨 |
| **알림 시스템** | Slack/Email 배포 알림 | ✅ 구현됨 |
| **로그 관리** | 중앙화된 로그 수집 및 분석 | ✅ 구현됨 |

---

## 기술 스택

| 계층 | 기술 | 버전 |
|------|------|------|
| **소스 관리** | Git / GitHub | Latest |
| **CI/CD** | GitHub Actions | Latest |
| **컨테이너** | Docker | 20.10+ |
| **클라우드** | AWS (EC2, S3, CloudFront) | Latest |
| **모니터링** | CloudWatch, X-Ray | Latest |
| **IaC** | CloudFormation / Terraform | Latest |
| **Frontend** | React, Vue, Angular | v16+ / v3+ / v12+ |
| **Backend** | Node.js, Python, Go | LTS |

---

## 설치 및 설정

### 사전 요구사항

```bash
- Git CLI 2.30+
- AWS CLI 2.0+
- Docker 20.10+
- Node.js 16+ (Frontend 프로젝트의 경우)
- GitHub Account with repo access
```

### 1. 저장소 클론

```bash
git clone https://github.com/minjung1ee/code-front.git
cd code-front
```

### 2. AWS 자격증명 설정

```bash
aws configure

# 또는 환경 변수 설정
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=ap-northeast-2
```

### 3. GitHub Secrets 설정

GitHub Repository Settings → Secrets and variables → Actions에서 다음을 추가하세요:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
AWS_ACCOUNT_ID
SLACK_WEBHOOK_URL (선택사항)
```

### 4. 워크플로우 파일 설정

`.github/workflows/deploy.yml` 파일을 생성하거나 기존 파일을 수정하세요:

```yaml
name: Deploy to AWS

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
      
      - name: Build application
        run: npm run build
      
      - name: Run tests
        run: npm test
      
      - name: Deploy to S3
        run: aws s3 sync dist/ s3://your-bucket-name
      
      - name: Invalidate CloudFront
        run: aws cloudfront create-invalidation --distribution-id ${{ secrets.CLOUDFRONT_DIST_ID }} --paths "/*"
```

---

## 사용 방법

### 로컬 개발

```bash
# 의존성 설치
npm install

# 개발 서버 실행
npm start

# 테스트 실행
npm test
```

### 배포 트리거

```bash
# 메인 브랜치에 푸시 (자동 프로덕션 배포)
git add .
git commit -m "feat: 새로운 기능 추가"
git push origin main

# develop 브랜치에 푸시 (자동 스테이징 배포)
git push origin develop
```

---

## 배포 프로세스

```
단계별 배포 플로우:

1️⃣  Git Push
        ↓
2️⃣  GitHub Actions 트리거
        ↓
3️⃣  코드 체크아웃 및 의존성 설치
        ↓
4️⃣  빌드 (npm build, etc.)
        ↓
5️⃣  테스트 (Unit, Integration)
        ↓
6️⃣  테스트 성공 여부 확인
        ├─ ✅ 성공 → 다음 단계
        └─ ❌ 실패 → Slack 알림 및 중단
        ↓
7️⃣  빌드 결과물 생성
        ↓
8️⃣  AWS S3에 업로드
        ↓
9️⃣  CloudFront 캐시 무효화
        ↓
🔟 배포 완료 알림
```

### 환경별 배포 설정

| 환경 | 브랜치 | 자동 배포 | URL |
|------|--------|---------|-----|
| **Development** | develop | ✅ Yes | dev.example.com |
| **Staging** | staging | ✅ Yes | staging.example.com |
| **Production** | main | ✅ Yes | www.example.com |

---

## 문제 해결

### 배포 실패 시 확인 사항

#### 1. GitHub Actions 로그 확인

```bash
# GitHub UI에서 Actions 탭 → 실패한 워크플로우 → 로그 확인
```

#### 2. AWS 자격증명 확인

```bash
aws sts get-caller-identity

# 출력:
# {
#     "UserId": "AIDAI...",
#     "Account": "123456789",
#     "Arn": "arn:aws:iam::123456789:user/..."
# }
```

#### 3. S3 버킷 권한 확인

```bash
aws s3api head-bucket --bucket your-bucket-name
```

#### 4. CloudFront 배포 확인

```bash
aws cloudfront list-distributions
```

### 일반적인 오류 및 해결

| 오류 | 원인 | 해결 방법 |
|------|------|---------|
| **AccessDenied** | AWS 자격증명 문제 | GitHub Secrets 재설정, IAM 권한 확인 |
| **NoSuchBucket** | S3 버킷 이름 오류 | 버킷 이름 확인, `aws s3 ls` 실행 |
| **Build failed** | 빌드 스크립트 오류 | 로컬에서 `npm run build` 실행하여 확인 |
| **Test failed** | 테스트 실패 | 로컬에서 `npm test` 실행하여 확인 |

---

## 배포 모니터링

### CloudWatch 대시보드

```bash
# CloudWatch 메트릭 확인
aws cloudwatch list-metrics --namespace AWS/S3

# 로그 그룹 확인
aws logs describe-log-groups
```

### 배포 히스토리 조회

```bash
# GitHub Actions 실행 히스토리
gh run list

# AWS CodeDeploy 배포 히스토리
aws deploy list-deployments --region ap-northeast-2
```

---

## 기여

### 기여 방법

1. 포크(Fork)하기
2. 기능 브랜치 생성하기 (`git checkout -b feature/AmazingFeature`)
3. 변경사항 커밋하기 (`git commit -m 'Add some AmazingFeature'`)
4. 브랜치에 푸시하기 (`git push origin feature/AmazingFeature`)
5. Pull Request 열기

### 코드 스타일 가이드

- JavaScript/TypeScript: ESLint + Prettier
- Python: Black + Flake8
- YAML: yamllint

### 커밋 메시지 컨벤션

```
feat: 새로운 기능
fix: 버그 수정
docs: 문서 수정
style: 코드 스타일 수정
refactor: 코드 리팩토링
perf: 성능 개선
test: 테스트 추가
chore: 빌드, 의존성 등 기타 작업
```

---

## 📊 프로젝트 통계

- **활성 개발자**: 👨‍💻 1명
- **마지막 업데이트**: 2026년 5월
- **라이선스**: MIT
- **저장소**: https://github.com/minjung1ee/code-front

---

## 📞 연락처

- **GitHub**: [@minjung1ee](https://github.com/minjung1ee)
- **Email**: [your-email@example.com](mailto:your-email@example.com)

---

## 📄 라이선스

이 프로젝트는 [MIT License](LICENSE)를 따릅니다.

---

## 🙏 감사의 말

- AWS 공식 문서
- GitHub Actions 커뮤니티
- 모든 기여자들

---

**⭐ 이 프로젝트가 도움이 되었다면 별(Star)을 눌러주세요!**
