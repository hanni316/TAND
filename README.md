# TAND 프로젝트

## 📝 개요

'TAND'는 여행 일정을 계획하고 관리해주는 웹 애플리케이션입니다. 사용자는 OpenAI(GPT) API를 활용하여 여행 계획 초안을 생성하고, 이를 바탕으로 자신만의 일정을 편집하고 완성할 수 있습니다.

이 프로젝트는 진로탐색학점제 과제의 일환으로 개발되었습니다.

## 🛠️ 사용 기술

### Backend
- **Python**
- **Flask**: 웹 프레임워크
- **OpenAI API**: 인공지능을 활용한 여행 계획 초안 생성
- **Pandas**: 데이터 처리

### Frontend
- **HTML**
- **CSS**
- **JavaScript**

## 📂 프로젝트 구조

```
TAND-main/
├── Backend/
│   ├── app.py              # 메인 Flask 애플리케이션
│   ├── requirements.txt    # Python 의존성 목록
│   ├── static/             # CSS, JavaScript, 이미지 등 정적 파일
│   └── templates/          # HTML 템플릿 파일
├── Frontend/               # 프론트엔드 프로토타입 및 소스 코드
└── documents/              # 프로젝트 관련 문서 및 보고서
```

- **`Backend/`**: Flask 기반의 웹 서버와 핵심 로직이 포함되어 있습니다.
- **`Frontend/`**: 초기 디자인 프로토타입 및 관련 프론트엔드 소스 코드가 포함되어 있습니다.
- **`documents/`**: 진로탐색학점제 관련 보고서 및 제출물이 저장되어 있습니다.

## 🚀 실행 방법

1.  **저장소 복제**
    ```bash
    git clone <repository-url>
    cd TAND-main
    ```

2.  **OpenAI API 키 설정**
    - `Backend` 폴더에 `.env` 파일을 생성하고 아래와 같이 API 키를 추가합니다.
    ```
    OPENAI_API_KEY="여기에_API_키를_입력하세요"
    ```

3.  **백엔드 종속성 설치**
    ```bash
    cd Backend
    pip install -r requirements.txt
    ```

4.  **서버 실행**
    ```bash
    python app.py
    ```

5.  **웹 브라우저에서 접속**
    - 웹 브라우저를 열고 `http://127.0.0.1:5000` 주소로 접속합니다.
