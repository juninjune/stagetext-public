# StageText

> 전문 연극 무대 관리를 위한 Flutter 애플리케이션

StageText는 연극 및 공연 제작을 위해 설계된 전문적인 무대 자막 도구입니다. 직관적인 3-패널 인터페이스를 통해 큐(cue), 대화, 무대 지시사항을 효율적으로 관리할 수 있으며, 편집 모드와 전용 프리젠테이션 쇼 윈도우로 구성된 이중 모드 작업 환경을 제공합니다.

## 🎭 주요 기능

### 이중 모드 작업 환경

- **편집 모드**: 3-패널 인터페이스로 콘텐츠 생성 및 편집
- **쇼 모드**: 전용 출력 창에서 프리젠테이션용 렌더링

### 고급 콘텐츠 관리

- **계층적 데이터 구조**: Project → Track → Cue → Cell → Line
- **문자 기반 스타일링**: 각 라인은 개별 캐릭터/역할을 나타내며 독립적인 시각적 스타일 적용
- **다층 스타일 시스템**: Font, Paragraph, Transform 스펙으로 구성된 포괄적인 스타일링

### 실시간 미리보기

- **동적 스타일 해석**: 백분율 기반 단위를 픽셀로 자동 변환
- **라이브 업데이트**: 편집 내용이 실시간으로 미리보기에 반영
- **블랙아웃 기능**: 프리젠테이션 중 화면 차단 기능

### 전문적인 편집 도구

- **무제한 실행 취소/다시 실행**: 히스토리 관리자를 통한 완전한 편집 히스토리
- **멀티레벨 편집**: 셀 레벨과 라인 레벨 편집 지원
- **키보드 단축키**: 전문적인 워크플로우를 위한 포괄적인 단축키 시스템

## 🏗️ 시스템 아키텍처

### 이중 엔트리 포인트

```dart
void main() => runApp(const StageTextApp());          // 편집 모드
void showModeMain() => runApp(const ShowModeApp());   // 쇼 모드
```

### 상태 관리 아키텍처

```
ProjectStore (ChangeNotifier)
├── Project 모델 관리
├── 히스토리 관리 (실행 취소/다시 실행)
└── 파일 I/O 작업

ShowState (ChangeNotifier)
├── 선택 상태 관리
├── 편집 모드 제어
└── 쇼 윈도우 통신
```

### 메소드 채널 통신

- **project_context_channel**: 프로젝트 컨텍스트를 쇼 윈도우에 전달
- **show_window_manager**: 큐 렌더링 및 쇼 윈도우 상태 관리
- **show_mode_channel**: 실시간 큐 업데이트

### 스타일 해석 시스템

```dart
// 스타일 스펙 정의
TransformSpec(x: 50, y: 25, unit: TransformUnit.percentage)

// 런타임 픽셀 변환
StyleResolver.resolveStyle()
// → x: 960px (1920px * 0.5), y: 270px (1080px * 0.25)
```

## 📁 프로젝트 구조

```
lib/
├── main.dart                    # 이중 엔트리 포인트
├── shell/                       # 메인 스캐폴드 및 레이아웃
├── panes/                       # UI 패널
│   ├── preview_pane.dart       # 상단 미리보기 패널
│   ├── table_pane.dart         # 큐 데이터 테이블
│   └── inspector_pane.dart     # 우측 속성 편집 패널
├── widgets/                     # 재사용 가능한 UI 컴포넌트
├── models/                      # 데이터 모델
│   ├── project.dart            # 프로젝트 구조
│   ├── cue.dart               # 큐 및 셀 정의
│   └── style_specs.dart       # 스타일 명세
├── services/                    # 서비스 레이어
│   ├── style_resolver.dart     # 스타일 해석 엔진
│   ├── project_actions.dart    # 중앙화된 액션 서비스
│   └── file_service.dart       # 파일 I/O 처리
├── persistence/                 # 상태 관리
│   └── project_store.dart      # 프로젝트 상태 관리자
├── session/                     # 세션 상태
│   └── show_state.dart         # 쇼 모드 상태 관리
└── windows/                     # 쇼 윈도우 구현
    └── show_window.dart        # 독립적인 프리젠테이션 윈도우
```

## 🎯 핵심 개념

### 데이터 모델 계층구조

```
Project
├── Tracks (대화, 무대 지시사항 등의 콘텐츠 열)
├── Styles (Typography, Layout, Transform 정의)
├── LineTypes (캐릭터별 스타일 오버라이드)
├── Surfaces (디스플레이 출력 정의)
└── Cues
    └── Cells (Track별 콘텐츠)
        └── Lines (개별 스타일 적용 가능한 텍스트 세그먼트)
```

### 스타일 시스템

- **FontStyleSpec**: Typography (폰트, 크기, 굵기, 색상, 줄 높이, 자간)
- **ParagraphStyleSpec**: 레이아웃 (정렬)
- **TransformSpec**: 위치 및 크기 (x, y, width, height, 앵커 포인트)
- **LineType**: 캐릭터별 스타일 오버라이드 (접두사/접미사 지원)

### 편집 모드 시스템

```
CellEditMode.none      // 기본 선택 모드
CellEditMode.lineList  // 라인 목록 선택 모드
CellEditMode.lineEdit  // 개별 라인 편집 모드
```

## 🔧 개발 환경

### 필수 요구사항

- Flutter SDK ^3.9.0
- Dart SDK ^3.9.0

### 주요 의존성

```yaml
dependencies:
  provider: ^6.1.5+1 # 상태 관리
  window_manager: ^0.5.1 # 멀티윈도우 관리
  file_picker: ^8.1.4 # 파일 선택 다이얼로그
  lucide_icons_flutter: ^3.1.0 # 아이콘 패키지
```

### 개발 도구

```yaml
dev_dependencies:
  flutter_lints: ^5.0.0 # 코드 린팅 규칙
```

## 🚀 시작하기

### 설치 및 실행

```bash
# 의존성 설치
flutter pub get

# 애플리케이션 실행
flutter run

# 플랫폼별 실행
flutter run -d windows
flutter run -d macos
```

### 개발 도구

```bash
# 코드 분석
flutter analyze

# 빌드
flutter build windows
flutter build macos
```

## ⌨️ 키보드 단축키

### 네비게이션

- **스페이스바**: 다음 큐로 이동
- **↑/↓ 화살표**: 큐 간 이동
- **←/→ 화살표**: 트랙 간 이동
- **Escape**: 쇼 모드 종료 및 편집 모드로 복귀

### 편집

- **Enter**: 선택된 셀 편집 모드 진입
- **Ctrl/Cmd + Z**: 실행 취소
- **Ctrl/Cmd + Y**: 다시 실행
- **Delete**: 선택된 큐 삭제

### 셀 편집 모드

- **↑/↓ 화살표**: 라인 간 이동
- **Enter**: 라인 편집 모드 진입
- **Delete**: 선택된 라인 삭제
- **Escape**: 편집 모드 종료

> 📝 **참고**: 텍스트 필드가 포커스된 상태에서는 편집 간섭을 방지하기 위해 단축키가 비활성화됩니다.

## 🎨 사용자 인터페이스

### 3-패널 레이아웃

1. **상단 미리보기 패널** (120px-600px 높이 조절 가능)

   - 실시간 콘텐츠 렌더링
   - 블랙아웃 미리보기 기능

2. **하단 좌측: 테이블 패널**

   - 큐 데이터 그리드
   - 라인별 색상 칩으로 캐릭터 구분
   - 인라인 편집 지원

3. **하단 우측: 인스펙터 패널** (240px-500px 너비 조절 가능)
   - 선택된 요소의 속성 편집
   - Font, Paragraph, Transform 에디터
   - 실시간 스타일 미리보기

### 레이아웃 특성

- **크기 조절 가능한 분할 창**: 사용자 정의 가능한 패널 크기
- **축소 가능한 인스펙터**: 220px 임계점에서 스냅 동작 및 재열기 버튼
- **반응형 레이아웃**: 최소 너비 제약 (좌측 320px, 인스펙터 300px)
- **시각적 피드백**: 축소 영역에 대한 사시 핸들 및 히스테리시스 (80px)

## 📄 파일 형식

### 네이티브 프로젝트 형식 (.stxt)

```json
{
  "id": "project-uuid",
  "schemaVersion": 1,
  "title": "Project Title",
  "tracks": { ... },
  "cues": [ ... ],
  "styles": { ... },
  "lineTypes": { ... }
}
```

### 지원 가져오기 형식

- **JSON**: 기존 프로젝트 파일 가져오기
- **PDF**: Python 변환 스크립트를 통한 PDF 텍스트 추출 및 구조화

## 🧰 고급 기능

### PDF 변환 시스템

```
scripts/pdf_converter/
├── main.py                  # 메인 변환 엔트리 포인트
├── src/
│   ├── analysis/           # 텍스트 분석 및 구조화
│   ├── detection/          # 캐릭터 및 대화 감지
│   └── output/            # StageText 형식 출력
└── requirements.txt        # Python 의존성
```

### 히스토리 관리

```dart
class HistoryManager {
  // 명령 패턴을 사용한 실행 취소/다시 실행
  executeCommand(Command command, Project project)
  undo(Project project)
  redo(Project project)
}
```

### 멀티윈도우 아키텍처

- **주 편집 윈도우**: 콘텐츠 생성 및 편집 전용
- **쇼 윈도우**: 독립적인 Flutter 인스턴스로 프리젠테이션 렌더링
- **메소드 채널 통신**: 창 간 실시간 데이터 동기화

## 🔮 개발 로드맵

### 계획된 기능

- 설정 시스템 구현
- 다중 디스플레이 지원 확장
- 내보내기 기능 (PDF, 이미지)
- 템플릿 시스템
- 플러그인 아키텍처

### 기술적 개선사항

- 성능 최적화
- 메모리 사용량 개선
- 더 나은 오류 처리
- 포괄적인 테스트 커버리지

## 🤝 기여하기

### 개발 워크플로우

1. 저장소 포크
2. 기능 브랜치 생성
3. 변경사항 구현
4. 테스트 실행
5. Pull Request 제출

### 코딩 규칙

- Flutter/Dart 공식 린팅 규칙 준수
- 기존 코드 스타일 유지
- 포괄적인 주석 작성
- 단위 테스트 포함

## 📊 테스트

### 테스트 유틸리티

- **BasicEditTestProject** (`lib/test/basic_edit_test_project.dart`): 기본 기능 테스트용 최소 프로젝트
- **ComprehensiveStyleTestProject** (`lib/test/comprehensive_style_test_project.dart`): 복잡한 스타일링 시나리오를 위한 완전한 기능의 프로젝트

### 테스트 실행

```bash
flutter test
```

## 📝 라이선스

이 프로젝트는 적절한 라이선스 하에 제공됩니다. 자세한 내용은 LICENSE 파일을 참조하세요.

---

**StageText**는 현대적인 연극 제작의 복잡한 요구사항을 충족하기 위해 설계된 전문적인 도구입니다. 직관적인 사용자 경험과 강력한 기능을 통해 연극 전문가들의 창작 과정을 지원합니다.
