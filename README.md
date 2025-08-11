# 재사용 가능한 가이드 오버레이 시스템

이 가이드 오버레이 시스템은 어떤 페이지에서든 쉽게 사용할 수 있도록 설계된 재사용 가능한 컴포넌트입니다.

## 파일 구조

```
dashboard/
├── js/guide-overlay.js          # 메인 가이드 오버레이 클래스
├── css/guide-overlay.css        # 가이드 오버레이 스타일
├── includes/guide_config.php    # PHP 설정 및 도우미 함수
├── example_guide_usage.php      # 사용 예시 페이지
└── GUIDE_OVERLAY_README.md      # 이 문서
```

## 기본 사용법

### 1. 필요한 파일 포함

HTML 페이지에 다음 파일들을 포함하세요:

```html
<!-- CSS -->
<link rel="stylesheet" href="css/guide-overlay.css">

<!-- JavaScript -->
<script src="js/guide-overlay.js"></script>
```

### 2. PHP에서 설정 및 스텝 정의

```php
<?php
// 가이드 설정 파일 포함
include 'includes/guide_config.php';

// 커스텀 설정
$customConfig = [
    'pageId' => 'my-page',
    'welcomeTitle' => '내 페이지 가이드',
    'welcomeMessage' => '이 페이지의 기능을 알아보세요!',
    'autoStart' => false,
    'showWelcomeMessage' => true
];

// 가이드 스텝 정의
$customSteps = [
    [
        'target' => '.header',
        'title' => '헤더',
        'content' => '페이지 제목과 주요 정보가 있는 곳입니다.',
        'position' => 'bottom',
        'arrow' => 'top'
    ],
    [
        'target' => '.nav-menu',
        'title' => '메뉴',
        'content' => '네비게이션 메뉴입니다.',
        'position' => 'bottom',
        'arrow' => 'top'
    ]
];

// 초기화 스크립트 생성
echo generateGuideInitScript('my-page', $customConfig);
?>
```

### 3. JavaScript에서 직접 사용

```javascript
// 가이드 스텝 정의
const steps = [
    {
        target: '.my-element',
        title: '요소 제목',
        content: '이 요소에 대한 설명입니다.',
        position: 'bottom',
        arrow: 'top'
    }
];

// 설정 정의
const config = {
    pageId: 'my-page',
    startButtonText: '가이드 시작',
    completeTitle: '완료!',
    completeMessage: '가이드를 완료했습니다.'
};

// 가이드 초기화
initGuideOverlay(config, steps);
```

## 설정 옵션

### 기본 설정

```javascript
{
    startButtonText: '가이드 보기',           // 시작 버튼 텍스트
    skipButtonText: '가이드 건너뛰기',        // 건너뛰기 버튼 텍스트
    completeTitle: '🎉 가이드 완료!',        // 완료 제목
    completeMessage: '이제 모든 기능을 자유롭게 사용하실 수 있습니다.',
    confirmButtonText: '확인',                // 확인 버튼 텍스트
    autoStart: false,                        // 자동 시작 여부
    showWelcomeMessage: true,                // 환영 메시지 표시 여부
    welcomeDelay: 3000,                      // 환영 메시지 표시 지연시간 (ms)
    welcomeDisplayTime: 5000,                // 환영 메시지 표시 시간 (ms)
    storagePrefix: 'guideCompleted',         // 로컬스토리지 키 접두사
    welcomeTitle: '가이드',                  // 환영 메시지 제목
    welcomeMessage: '새로운 사용자이신가요? 가이드를 통해 기능을 알아보세요!'
}
```

### 스텝 구조

```javascript
{
    target: '.css-selector',     // 대상 요소의 CSS 선택자
    title: '단계 제목',          // 가이드 단계 제목
    content: '단계 설명',        // 가이드 단계 설명
    position: 'bottom',          // 팝업 위치: 'top', 'bottom', 'left', 'right'
    arrow: 'top'                 // 화살표 방향: 'top', 'bottom', 'left', 'right'
}
```

## 사용 예시

### 1. 기본 사용

```php
<?php
include 'includes/guide_config.php';

// 기본 대시보드 가이드 사용
echo generateGuideInitScript('dashboard');
?>
```

### 2. 커스텀 설정

```php
<?php
include 'includes/guide_config.php';

$config = [
    'pageId' => 'custom-page',
    'autoStart' => true,
    'autoStartDelay' => 2000,
    'welcomeTitle' => '커스텀 가이드',
    'completeMessage' => '커스텀 가이드를 완료했습니다!'
];

echo generateGuideInitScript('custom-page', $config);
?>
```

### 3. JavaScript에서 동적 생성

```javascript
// 동적으로 가이드 생성
function showProductGuide() {
    const steps = [
        {
            target: '.product-image',
            title: '상품 이미지',
            content: '상품의 이미지를 확인할 수 있습니다.',
            position: 'right',
            arrow: 'left'
        },
        {
            target: '.add-to-cart',
            title: '장바구니 추가',
            content: '이 버튼을 클릭하여 장바구니에 추가하세요.',
            position: 'top',
            arrow: 'bottom'
        }
    ];

    const config = {
        pageId: 'product-guide',
        startButtonText: '상품 가이드',
        showWelcomeMessage: false
    };

    initGuideOverlay(config, steps);
}
```

## 메서드

### initGuideOverlay(config, steps)
새 가이드 인스턴스를 생성하고 초기화합니다.

- `config`: 가이드 설정 객체
- `steps`: 가이드 스텝 배열

### 인스턴스 메서드

```javascript
// 가이드 시작
window.guideOverlay.start();

// 가이드 중지
window.guideOverlay.skip();

// 가이드 재시작 (완료 상태 초기화)
window.guideOverlay.restart();

// 완료 상태 확인
window.guideOverlay.isCompleted();

// 스텝 설정
window.guideOverlay.setSteps(newSteps);

// 페이지 ID 설정
window.guideOverlay.setPageId('new-page-id');

// 설정 업데이트
window.guideOverlay.updateConfig({ startButtonText: '새 텍스트' });
```

## PHP 도우미 함수

### getGuideConfig($pageId, $customConfig)
특정 페이지의 가이드 설정을 반환합니다.

### getGuideConfigJson($pageId, $customConfig)
가이드 설정을 JSON 문자열로 반환합니다.

### generateGuideInitScript($pageId, $customConfig)
가이드 초기화 JavaScript 코드를 생성합니다.

## 미리 정의된 페이지

다음 페이지 ID들에 대해 기본 가이드 스텝이 미리 정의되어 있습니다:

- `dashboard`: 대시보드 페이지
- `viewer`: 영상 시청 페이지
- `viewer-class`: 클래스 영상 페이지
- `viewer-playlist`: 플레이리스트 영상 페이지
- `search`: 검색 페이지
- `playlist`: 플레이리스트 관리 페이지

## 커스터마이징

### CSS 스타일 커스터마이징

`css/guide-overlay.css` 파일을 수정하거나 추가 CSS로 덮어쓸 수 있습니다:

```css
/* 가이드 스텝 배경색 변경 */
.guide-step {
    background: #your-color;
}

/* 시작 버튼 스타일 변경 */
.guide-start-btn {
    background: #your-brand-color;
}
```

### 새로운 페이지 타입 추가

`includes/guide_config.php`에서 새로운 페이지 타입과 스텝을 정의할 수 있습니다:

```php
function getMyCustomGuideSteps() {
    return [
        [
            'target' => '.my-element',
            'title' => '내 요소',
            'content' => '내 요소에 대한 설명',
            'position' => 'bottom',
            'arrow' => 'top'
        ]
    ];
}
```

## 문제 해결

### 가이드가 시작되지 않을 때
1. `guide-overlay.js`가 올바르게 로드되었는지 확인
2. 대상 요소(target)가 페이지에 존재하는지 확인
3. 브라우저 콘솔에서 오류 메시지 확인

### 대상 요소를 찾을 수 없을 때
- 가이드 스텝의 `target` 선택자가 올바른지 확인
- 요소가 동적으로 생성되는 경우 가이드 시작 전에 요소가 존재하는지 확인

### 스타일이 올바르게 적용되지 않을 때
- `guide-overlay.css`가 올바르게 로드되었는지 확인
- CSS 우선순위 충돌이 없는지 확인

## 예시 파일

`example_guide_usage.php` 파일에서 다양한 사용 예시를 확인할 수 있습니다.
