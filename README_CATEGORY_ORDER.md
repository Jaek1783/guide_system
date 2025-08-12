# 카테고리 순서 관리 기능

## 개요
관리자가 카테고리의 순서를 드래그 앤 드롭으로 쉽게 변경할 수 있는 기능입니다.

## 주요 기능
- **드래그 앤 드롭**: 카테고리를 드래그하여 순서 변경
- **자동 저장**: 순서 변경 시 AJAX로 자동 저장
- **시각적 피드백**: 드래그 중인 항목과 드롭 위치 표시
- **실시간 알림**: 저장 성공/실패 메시지 표시

## 설치 방법

### 1. 데이터베이스 업데이트
`add_order_num_field.sql` 파일을 실행하여 데이터베이스의 `order_num` 필드를 확인하고 설정합니다:

```sql
-- MySQL에서 실행
source add_order_num_field.sql;
```

또는 수동으로 실행:

```sql
-- order_num 필드 확인
SELECT COLUMN_NAME FROM INFORMATION_SCHEMA.COLUMNS 
WHERE TABLE_NAME = 'guide_categories' AND COLUMN_NAME = 'order_num';

-- order_num 필드가 없다면 추가
ALTER TABLE guide_categories ADD COLUMN order_num INT DEFAULT 0;

-- 기존 데이터에 순서 값 설정
SET @row_number = 0;
UPDATE guide_categories 
SET order_num = (@row_number:=@row_number + 1) 
WHERE order_num = 0 OR order_num IS NULL
ORDER BY name ASC;

-- 인덱스 추가 (선택사항)
CREATE INDEX idx_order_num ON guide_categories(order_num);
```

### 2. 파일 업데이트 확인
- `categories.php`: 메인 카테고리 관리 페이지
- `functions.php`: `getAllCategories()` 함수가 `sort_order`로 정렬

## 사용법

### 카테고리 순서 변경
1. 카테고리 목록에서 순서 변경하고 싶은 카테고리를 찾습니다
2. 해당 행의 왼쪽에 있는 `⋮⋮` 아이콘을 클릭하고 드래그합니다
3. 원하는 위치로 이동한 후 마우스 버튼을 놓습니다
4. 순서가 자동으로 저장되고 성공 메시지가 표시됩니다

### 새 카테고리 추가
1. 새 카테고리를 추가하면 자동으로 목록의 맨 뒤에 추가됩니다
2. 필요시 드래그 앤 드롭으로 원하는 위치로 이동할 수 있습니다

## 기술적 세부사항

### 사용된 라이브러리
- **jQuery**: 기본 JavaScript 라이브러리
- **jQuery UI**: 드래그 앤 드롭 기능
- **Font Awesome**: 아이콘

### AJAX 처리
- 순서 변경 시 POST 요청으로 서버에 전송
- JSON 응답으로 성공/실패 상태 확인
- 실패 시 사용자에게 오류 메시지 표시

### 데이터베이스 구조
```sql
CREATE TABLE guide_categories (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    parent_id INT DEFAULT NULL,
    order_num INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    icon VARCHAR(100) DEFAULT NULL,
    color VARCHAR(7) DEFAULT '#007bff',
    is_active TINYINT(1) DEFAULT 1,
    guides_count INT DEFAULT 0
);
```

## 문제 해결

### 드래그가 작동하지 않는 경우
1. jQuery와 jQuery UI가 제대로 로드되었는지 확인
2. 브라우저 콘솔에서 JavaScript 오류 확인
3. CSS가 제대로 적용되었는지 확인

### 순서가 저장되지 않는 경우
1. 데이터베이스에 `order_num` 필드가 있는지 확인
2. 데이터베이스 권한 확인
3. PHP 오류 로그 확인
4. `add_order_num_field.sql` 스크립트 실행 여부 확인

### 성능 이슈
- 많은 카테고리가 있는 경우 `sort_order` 필드에 인덱스 추가
- 페이지네이션 고려

## 추가 개선 사항
- 순서 변경 히스토리 저장
- 일괄 순서 변경 기능
- 순서 미리보기 기능
- 순서 초기화 기능
