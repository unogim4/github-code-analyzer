# 🔍 CodeAnalyzer - Advanced GitHub Code Assessment Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)](https://www.javascript.com/)
[![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?&style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?&style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)

GitHub 저장소를 분석하여 개발자의 코딩 실력을 평가하고 맞춤형 문제를 생성하는 고급 코드 평가 플랫폼입니다.

![CodeAnalyzer Demo](https://via.placeholder.com/800x400/2563eb/ffffff?text=CodeAnalyzer+Screenshot)

실제 실행화면

<img width="1372" alt="Image" src="https://github.com/user-attachments/assets/9752854f-fc06-436a-999d-7f517943c594" />

<img width="1019" alt="Image" src="https://github.com/user-attachments/assets/47974197-2464-4b80-b773-6a8be9072dc9" />

<img width="678" alt="Image" src="https://github.com/user-attachments/assets/b5ec6ef7-4f89-4659-ad26-7c80f4d9be10" />

<img width="677" alt="Image" src="https://github.com/user-attachments/assets/454332b3-c47e-4de2-bfb9-c20cb8eb99bd" />

<img width="674" alt="Image" src="https://github.com/user-attachments/assets/2f3d888b-47df-4dd0-8d39-aa6ac1fea0d1" />

## ✨ 주요 기능

### 🎯 지능형 코드 분석
- **실시간 저장소 분석**: GitHub API를 통한 저장소 구조 및 코드 패턴 분석
- **다중 언어 지원**: Python, JavaScript, Java, TypeScript, C++ 등 15개 이상 언어
- **알고리즘 복잡도 분석**: 시간/공간 복잡도 자동 평가
- **디자인 패턴 인식**: Singleton, Factory, Observer 등 주요 패턴 식별

### 📊 맞춤형 평가 시스템
- **4단계 난이도**: Surface → Intermediate → Deep → Expert
- **전문 분야별 평가**: 알고리즘, 아키텍처, 성능, 보안, 테스팅
- **적응형 문제 생성**: 사용자의 코드 스타일에 맞춘 개인화된 문제
- **상세한 결과 분석**: 정답률, 성능 레벨, 개선 방향 제시

### 🎨 모던 UI/UX
- **Glassmorphism 디자인**: 블러 효과와 반투명 요소
- **다크 테마**: 개발자 친화적인 색상 구성
- **반응형 레이아웃**: 모든 디바이스에서 최적화된 경험
- **인터랙티브 애니메이션**: 부드러운 전환 효과

## 🚀 빠른 시작

### 설치 및 실행

1. **저장소 클론**
   ```bash
   git clone https://github.com/yourusername/code-analyzer.git
   cd code-analyzer
   ```

2. **웹 서버 실행**
   ```bash
   # Python 3을 사용하는 경우
   python -m http.server 8000
   
   # Node.js를 사용하는 경우
   npx serve .
   
   # VS Code Live Server 확장 프로그램 사용 가능
   ```

3. **브라우저에서 접속**
   ```
   http://localhost:8000
   ```

### GitHub 토큰 설정 (선택사항)

API 제한을 피하기 위해 GitHub Personal Access Token을 사용하는 것을 권장합니다:

1. [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. "Generate new token" 클릭
3. 필요한 권한 선택: `public_repo` (공개 저장소용)
4. 애플리케이션에서 토큰 입력

## 🛠️ 사용 방법

### 1단계: GitHub 설정
```javascript
// GitHub 사용자명 입력
const username = "your-github-username";

// 선택사항: Personal Access Token
const token = "ghp_xxxxxxxxxxxxxxxxxxxx";
```

### 2단계: 분석 매개변수 설정
- **분석 깊이**: Surface, Intermediate, Deep, Expert
- **전문 분야**: 종합 분석, 알고리즘, 아키텍처, 패턴, 성능, 보안, 테스팅
- **문제 수**: 5-20개 (슬라이더로 조정)

### 3단계: 저장소 선택
- 최대 5개 저장소 선택 가능
- 최근 업데이트된 순서로 정렬
- 포크된 저장소 자동 제외

### 4단계: 코드 평가 수행
- 생성된 문제에 답변
- 실시간 답안 선택
- 즉시 제출 및 결과 확인

## 🔧 기술 스택

### Frontend
- **HTML5**: 시맨틱 마크업 구조
- **CSS3**: 
  - Custom Properties (CSS Variables)
  - Flexbox & CSS Grid
  - Backdrop-filter (Glassmorphism)
  - Responsive Design
- **Vanilla JavaScript**: 
  - ES6+ 문법
  - Async/Await
  - Fetch API
  - DOM Manipulation

### API 통합
- **GitHub REST API v3**: 저장소 및 사용자 정보
- **CORS 지원**: 브라우저 호환성

### 디자인 시스템
```css
:root {
  --primary: #2563eb;
  --accent: #06b6d4;
  --success: #10b981;
  --bg-primary: #0f172a;
  --glass: rgba(15, 23, 42, 0.8);
}
```

## 📋 평가 알고리즘

### 복잡도 분석 예시
```javascript
// 시간 복잡도 O(2^n) vs O(n) 비교
function fibonacci(n) {
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2); // O(2^n)
}

function memoizedFib(n, memo = {}) {
    if (n in memo) return memo[n];
    if (n <= 1) return n;
    memo[n] = memoizedFib(n - 1, memo) + memoizedFib(n - 2, memo); // O(n)
    return memo[n];
}
```

### 디자인 패턴 인식
```javascript
// Singleton 패턴 식별
class DatabaseConnection {
    constructor() {
        if (DatabaseConnection.instance) {
            return DatabaseConnection.instance;
        }
        this.connection = this.createConnection();
        DatabaseConnection.instance = this;
        return this;
    }
}
```

## 🎯 평가 기준

| 점수 범위 | 평가 등급 | 설명 |
|-----------|-----------|------|
| 90-100% | Exceptional | 전문가 수준의 이해도 |
| 80-89% | Excellent | 고급 숙련도 입증 |
| 70-79% | Good | 견고한 이해, 성장 여지 |
| 60-69% | Satisfactory | 기본 개념 이해 |
| 0-59% | Needs Improvement | 기초 복습 필요 |

## 🌟 지원하는 프로그래밍 언어

| 언어 | 색상 코드 | 특화 문제 |
|------|-----------|-----------|
| JavaScript | `#f1e05a` | 클로저, 이벤트 루프, 호이스팅 |
| Python | `#3572A5` | 가변 기본값, 데코레이터, GIL |
| Java | `#b07219` | OOP, 제네릭, 스레딩 |
| TypeScript | `#2b7489` | 타입 시스템, 제네릭 |
| C++ | `#f34b7d` | 메모리 관리, STL |
| Go | `#00ADD8` | 고루틴, 채널 |
| Rust | `#dea584` | 소유권, 라이프타임 |

## 📊 성능 최적화

### 메모리 효율성
```javascript
// 메모리 집약적 vs 스트림 처리 비교
class StreamProcessor {
    // Approach A: 전체 메모리 로드 O(n)
    processLargeDataset(data) {
        return data
            .filter(item => item.value > 100)
            .map(item => ({ ...item, processed: true }))
            .sort((a, b) => b.value - a.value)
            .slice(0, 1000);
    }
    
    // Approach B: 힙을 사용한 스트리밍 O(k)
    *processLargeDatasetStream(data) {
        const heap = new MinHeap(1000);
        for (const item of data) {
            if (item.value > 100) {
                heap.insert({ ...item, processed: true });
            }
        }
        while (!heap.isEmpty()) {
            yield heap.extractMin();
        }
    }
}
```

## 🔐 보안 고려사항

- GitHub Personal Access Token 안전한 보관
- HTTPS 연결 필수
- XSS 방지를 위한 HTML 이스케이프 처리
- API 요청 제한 관리

## 🤝 기여하기

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### 개발 가이드라인
- ES6+ 문법 사용
- 의미있는 변수명과 함수명
- 주석을 통한 코드 설명
- 반응형 디자인 고려

