# 정보처리기사 실기 학습 사이트

정보처리기사 실기 학습용 정적 웹사이트입니다.

## 구성

- `public/index.html`: 메인 화면
- `public/theory.html`: 핵심 이론 및 단원 문제
- `public/past-exams.html`: 2021~2025 기출 복원 문제
- `firebase.json`: Firebase Hosting 설정

## 로컬 확인

```bash
firebase emulators:start --only hosting
```

## 배포

```bash
firebase deploy --only hosting
```

Firebase 프로젝트는 `.firebaserc`의 `jengbocheri`로 설정되어 있습니다.
