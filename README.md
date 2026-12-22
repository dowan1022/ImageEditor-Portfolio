# ImageEditor 이미지 편집기

C# WinForms와 OpenCV로 만든 팀 프로젝트입니다. 이미지를 불러와 밝기·대비·채도·색온도를 조절하고, 편집 결과를 미리 본 뒤 적용할 수 있습니다.

## 담당 기능

- 밝기·대비·채도·색온도 조절과 OpenCV 기반 얼굴 영역 자동 보정
- 편집 미리보기와 적용·취소·초기화
- 연속 슬라이더 입력을 모아 처리하고 최신 요청의 결과만 화면에 반영

## 실행 환경

Windows에서 Visual Studio의 .NET 데스크톱 개발 워크로드와 .NET 8 SDK로 `ImageEditor.sln`을 엽니다. NuGet 패키지를 복원한 뒤 빌드합니다.

회원 및 이력 기능의 로컬 MySQL 연결 설정은 `IMAGEEDITOR_DB_SERVER`, `IMAGEEDITOR_DB_PORT`, `IMAGEEDITOR_DB_NAME`, `IMAGEEDITOR_DB_USER`, `IMAGEEDITOR_DB_PASSWORD` 환경 변수로 지정합니다. 선택형 로컬 AI 기능의 설정은 [AI 서버 안내](AIIntegratedServer/README_KO.txt)를 참고하세요.

RealESRGAN x4plus 기능은 함께 제공되는 `real_esrgan_x4plus.data`를 `ImageEditor/Models/`에 둔 뒤 빌드해야 합니다. 이 가중치 파일은 저장소의 [Releases](../../releases)에 별도로 제공합니다.
