# EzNet 샘플 페이지

EzNet 상품 신청 & 전산 관리 시스템의 샘플 UI 페이지입니다.

## 📁 파일 구조

```
sample/
├── index.html              # 랜딩 페이지
├── admin-login.html        # 관리자 로그인
├── admin-home.html         # 관리자 홈
├── admin-dealers.html      # 관리자 대리점 정보
├── admin-inquiries.html    # 관리자 대리점 문의
├── dealer-login.html       # 대리점 로그인
├── dealer-home.html        # 대리점 홈
├── customer-order.html     # 고객 상품 신청
├── inquiry.html            # 대리점 문의
├── style.css               # 공통 스타일시트
└── README.md               # 이 파일
```

## 🌐 접속 방법

XAMPP를 실행하고 브라우저에서 접속:
```
http://localhost/Eznet/sample/index.html
```

## 🔐 테스트 계정

### 관리자 계정
- **ID**: admin
- **PW**: admin1234
- **접속**: [관리자 로그인](admin-login.html)

### 대리점 계정

#### 강남대리점
- **ID**: gangnam
- **PW**: dealer1234
- **대리점 코드**: ABC123XYZ

#### 강북대리점
- **ID**: gangbuk
- **PW**: dealer1234
- **대리점 코드**: DEF456UVW

**접속**: [대리점 로그인](dealer-login.html)

## 📝 주요 변경사항

### 1. 배경색 변경
- 전체 배경을 흰색(#ffffff)으로 변경

### 2. 이미지 연결
- 로고 이미지: `../IMG/EZworks_samle_logo.png`
- 상품 메인 이미지: `../IMG/Product1_main.png`
- 상품 상세 이미지: `../IMG/Product1_Detail.png`

### 3. 랜딩 페이지 상품 구매 신청
- "상품 구매 신청" 버튼은 관리자 신청 페이지로 연결 (`customer-order.html?dealer=ADMIN`)
- 신청 데이터는 관리자에게 전달

### 4. 대리점 문의 페이지
- **상품 구매 여부 필드 제거**
- 관리자 대시보드에서 자동으로 기존 고객 데이터와 매칭
- 신청자명과 전화번호로 구매 여부 자동 판단

### 5. 로그인 및 세션 관리
- SessionStorage를 사용한 간단한 로그인 구현
- 로그인하지 않으면 관리자/대리점 페이지 접근 불가
- 로그아웃 기능 추가

## 🎯 페이지별 기능

### 랜딩 페이지 (index.html)
- 3개 메인 버튼: 상품 구매 신청, 로그인, 대리점 문의
- 관리자 로그인 링크

### 관리자 페이지
#### 홈 (admin-home.html)
- 통계 카드: 대리점 개수, 상품 보유, 신청 대기 등
- 관리자 상품 판매 URL & QR코드
- 전체 고객 신청 대시보드
- 대리점 개설 모달

#### 대리점 정보 (admin-dealers.html)
- 대리점 목록 및 상세 정보
- 대리점별 통계
- 대리점 URL & QR코드 확인

#### 대리점 문의 (admin-inquiries.html)
- 문의 목록
- **상품 구매 여부 자동 표시** (신청자명 + 전화번호로 매칭)
- 문의 상세 및 처리

### 대리점 페이지 (dealer-home.html)
- 로그인한 대리점명 표시
- 대리점 고유 URL & QR코드 (자동 생성)
- 고객 신청 대시보드
- 검색 & 필터 기능

### 고객 페이지
#### 상품 신청 (customer-order.html)
- 상품 이미지 표시
- 상품 상세보기 (접힘/펼침)
- 신청 폼 (이름, 전화번호, 주소, 약관 동의)
- 전화번호 자동 포맷팅 (010-0000-0000)

#### 대리점 문의 (inquiry.html)
- 신청자명, 전화번호, 이메일, 문의 내용
- **상품 구매 여부 필드 제거됨**

## 💡 구현된 기능

### UI 기능
✅ 반응형 디자인
✅ 모달 창
✅ 드롭다운 메뉴
✅ 검색 & 필터
✅ 통계 카드
✅ 테이블 & 대시보드
✅ 상태 배지

### 인터랙티브 기능
✅ 로그인/로그아웃
✅ 세션 관리
✅ URL 복사
✅ 전화번호 자동 포맷팅
✅ 폼 검증
✅ 상품 상세보기 토글

## 🔄 워크플로우

1. **관리자 로그인** → 관리자 페이지
2. **대리점 계정 생성** (관리자)
3. **대리점 로그인** → 고유 URL/QR코드 확인
4. **고객이 URL/QR로 접속** → 상품 신청
5. **대리점 대시보드에서 확인** → 고객 연락 & 결제
6. **대리점 개설 문의** → 관리자가 구매 여부 자동 확인

## ⚠️ 주의사항

### 백엔드 미구현
- 현재는 **샘플 UI만** 구현됨
- 실제 데이터베이스 연결 없음
- 로그인은 SessionStorage 기반 (새로고침 시 유지, 브라우저 종료 시 삭제)

### 다음 단계
실제 구현 시 필요한 작업:
1. PHP 백엔드 개발
2. MySQL 데이터베이스 연결
3. QR코드 실제 생성 (qrcode.js 또는 phpqrcode)
4. 세션 관리 (PHP Session)
5. 데이터 CRUD 구현
6. 보안 강화 (SQL Injection, XSS 방지)

## 📊 데이터 매칭 로직 (구현 예정)

### 대리점 문의 - 상품 구매 여부 자동 판단

고객이 대리점 문의를 작성하면:

```sql
-- SQL 예시
SELECT o.*, d.dealer_name
FROM inquiries i
LEFT JOIN orders o
  ON i.name = o.customer_name
  AND i.phone = o.customer_phone
LEFT JOIN dealers d
  ON o.dealer_id = d.id
WHERE i.id = [문의ID]
```

- **매칭 성공**: "구매함" + 대리점명 표시
- **매칭 실패**: "미구매" 표시

## 🎨 디자인

- **메인 컬러**: #667eea (보라색)
- **배경**: #ffffff (흰색)
- **폰트**: Segoe UI
- **레이아웃**: 카드 기반, 반응형

## 📱 반응형

- 데스크톱: 1200px 이상
- 태블릿: 768px ~ 1199px
- 모바일: 767px 이하

## 🐛 알려진 이슈

1. QR코드는 플레이스홀더로 표시 (실제 생성 기능 미구현)
2. 대시보드 검색/필터는 UI만 구현 (실제 작동 안 함)
3. 데이터는 하드코딩되어 있음 (실제 DB 연동 필요)

## 📞 문의

프로젝트 관련 문의사항이 있으시면 개발자에게 연락주세요.
