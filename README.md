<!-- Profile portfolio · f31142/f31142 -->
<p align="center">
  <img src="assets/portfolio/profile-header.svg" width="100%" alt="Jinpyo Jeon — Developer Portfolio: Mobile apps, Web services, Image processing">
</p>

# 전진표 | Jinpyo Jeon

컴퓨터인공지능학부에서 공부하며 **사용자에게 필요한 기능을 설계하고, 구현 결과를 직접 확인하는 과정**을 쌓고 있습니다. 모바일 앱부터 웹 서비스, 의료영상 처리까지 다양한 프로젝트를 경험하고, 그 과정에서 Git을 통한 협업과 문제 해결 능력을 기르고 있습니다.

<p align="center">
  <a href="https://f31142.github.io/Portfolio26/"><strong>Personal Portfolio ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/f31142?tab=repositories"><strong>Repositories ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/f31142/Project_A/pulls?q=is%3Apr+is%3Aclosed+author%3Af31142"><strong>Team Contributions ↗</strong></a>
</p>

## Project Highlights

| 프로젝트 | 기간 · 구분 | 담당 분야 |
| :--- | :--- | :--- |
| [MyLab](#01-mylab) | 2026.07–08 · 5인 팀 | 팀장 · Flutter 온보딩 및 홈 |
| [Adviser](#02-adviser) | 2026.09 · 개인 | 서비스 기획 · 웹앱 개발 |
| [Portfolio26](#03-portfolio26) | 2026.11 · 개인 | 포트폴리오 구축 · 배포 검증 |
| [Project_A](#04-project_a) | 2026.09–12 · 4인 팀 | 팀장 · DICOM CT 뷰어 · Canny 영상처리 |

## Technologies

| 분야 | 프로젝트에 사용한 기술 |
| :--- | :--- |
| Languages | Python · Dart · TypeScript · JavaScript · C/C++ 학습 |
| App & Web | Flutter · Riverpod · React · Vite · Node.js · Streamlit · Hugo |
| Data & Imaging | Firebase · Cloud Firestore · SQLite · pydicom · NumPy · OpenCV |
| Collaboration & Deployment | Git · GitHub · Pull Request · GitHub Actions · GitHub Pages · JCloud |

---

## 01. MyLab

**AI 기반 스킨케어 실험 앱**  
`멋쟁이사자처럼대학 14기 중앙해커톤` `2026.07–08` `5인 팀 · 완료`

사용자의 보유 제품이나 피부 고민에 맞는 실험을 AI가 제안하고, 매일 피부 상태를 기록하여 변화를 살펴보는 모바일 앱입니다.

<p align="center">
  <a href="https://f31142.github.io/Portfolio26/projects/mylab/"><img src="assets/portfolio/mylab-preview.jpg" width="850" alt="MyLab 실제 실행 화면: 이용 안내, 피부 타입 설문, 나의 실험실 홈, 새 실험 선택"></a>
  <br><sub>직접 구현한 화면 · 이용 안내 → 피부 타입 설문 → 홈 → 새 실험 선택</sub>
</p>

**팀 주요 기능**  
이메일 로그인·회원가입, 피부 타입 설문, AI 실험 생성, 일일 기록, 진행 상태 확인, 결과 리포트.

**나의 역할 · 기여**
- 팀장으로 서비스 기획과 역할 분담을 조율하고, Flutter 온보딩 및 홈 화면을 담당했습니다.
- 이용 안내와 피부 타입 설문을 구현하여 설문 완료 후 홈으로 연결했습니다.
- 홈에서 진행 중·완료된 실험을 구분하고 제품 기반/피부 고민 기반 새 실험을 선택하도록 구성했습니다. 진행 중인 실험과 중복해서 시작하지 않도록 막았습니다.
- 팀에서 합의한 데이터 구조와 화면 이동 규칙에 맞춰 다른 팀원의 실험·기록 화면과 연결했습니다.

**팀 기술 스택** · Flutter / Dart, Riverpod, go_router, Firebase Authentication / Cloud Firestore, Firebase AI Logic / Gemini 3.1 Flash-Lite

**자료** · [팀 코드 저장소(비공개·권한 필요)](https://github.com/f31142/MyLab) · [개인 기여 상세](https://f31142.github.io/Portfolio26/projects/mylab/) · [온보딩·홈 시연 영상](https://f31142.github.io/Portfolio26/media/mylab-demo.mp4)

<details>
<summary><strong>실행 방법</strong></summary>

팀 저장소 접근 권한과 팀 Firebase 설정이 필요합니다. Flutter SDK를 설치하고 접근 권한이 있는 상태에서 실행합니다.

```bash
git clone https://github.com/f31142/MyLab.git
cd MyLab
flutter pub get
flutter run
```

저장소에 접근할 수 없는 경우 위 공개 영상에서 제가 담당한 화면의 동작을 확인할 수 있습니다.

</details>

---

## 02. Adviser

**자소서·서류 첨삭 및 초안 작성 서비스 웹앱**  
`2026.09` `개인 프로젝트 · 주요 기능 구현`

고객이 서류 첨삭·초안 작성을 신청하고 관리자가 요청을 검토하여 작업을 진행한 뒤, 고객이 결과물을 확인할 수 있는 서비스입니다. 고객과 관리자의 업무 흐름을 한 화면 체계로 연결하는 데 초점을 두었습니다.

<p align="center">
  <a href="https://f31142.github.io/Portfolio26/projects/adviser/"><img src="assets/portfolio/adviser-preview.jpg" width="850" alt="Adviser 실제 공개 화면: 서류 첨삭과 초안 작성 선택, 신청부터 결과물 확인까지의 단계"></a>
  <br><sub>서비스 선택 화면 · 신청부터 완료까지의 이용 흐름</sub>
</p>

**주요 기능**  
역할별 로그인·메뉴, 신청 설문 및 파일 제출, 관리자 승인·반려, 결제 단계, 작업별 채팅·알림, 결과물 전달 및 완료 확인.

**나의 역할 · 기여**
- 고객·관리자별 요구사항과 승인 우선의 업무 흐름을 설계하고, 이를 웹앱에 반영했습니다.
- 공통 로그인 화면과 역할별 작업 화면을 구성했습니다.
- 새로고침하면 메인 화면으로 돌아가던 문제를 발견해 화면 복원 기능을 개선하고, 작업 내 채팅이 새로고침 없이 갱신되도록 수정했습니다. [관련 변경 기록](https://github.com/f31142/Adviser/commit/3de5ebdcd13bb2166dbd4bcb5d3d84abd22f7fdd)
- 빌드 및 테스트 명령과 배포·운영 전 준비 사항을 문서화했습니다.

**기술 스택** · React, TypeScript, Vite, Tailwind CSS, Node.js 24, SQLite

**자료** · [코드 및 README](https://github.com/f31142/Adviser) · [실행 화면 및 개발 과정](https://f31142.github.io/Portfolio26/projects/adviser/)

<details>
<summary><strong>실행 방법</strong></summary>

Node.js 24를 설치하고 저장소 루트에서 실행합니다.

```bash
git clone https://github.com/f31142/Adviser.git
cd Adviser
npm ci
cp .env.example .env
```

`.env`에 초기 관리자 비밀번호를 직접 설정한 후:

```bash
npm run dev
```

[localhost:3000](http://localhost:3000/)에서 접속합니다. 빌드와 테스트는 `npm run build`, `npm test`로 확인합니다. 실제 가맹점 키를 이용한 결제 승인·환불은 검증되지 않았으며, 운영 배포를 위해서는 서버와 별도의 환경 설정이 필요합니다.

</details>

---

## 03. Portfolio26

**개인 프로젝트와 학습 경험을 기록하는 한국어 포트폴리오**  
`2026.11` `개인 프로젝트 · GitHub Pages 배포`

프로젝트의 결과만 나열하지 않고, 어떤 문제를 해결하려 했고 어떤 역할을 담당했는지 실행 화면과 함께 보여주도록 제작한 정적 웹사이트입니다.

> **[공개 포트폴리오 사이트 ↗](https://f31142.github.io/Portfolio26/)**  
> [활동별 상세 페이지](https://f31142.github.io/Portfolio26/projects/) · [GitHub Actions 배포 기록](https://github.com/f31142/Portfolio26/actions/runs/42375683177)

**주요 기능**  
한국어 프로필, 활동 목록·상세 페이지, 프로젝트별 시연 자료, 반응형 화면, 다크 모드, GitHub Pages 자동 배포.

**나의 역할 · 기여**
- Hugo Coder 테마를 기반으로 소개 및 활동 내용을 구성하고, 프로젝트별 역할과 기여를 정리했습니다.
- 실제 MyLab 영상과 Adviser 화면 등 프로젝트 결과물을 상세 페이지에 연결하고, 모바일 화면과 접근성을 보완했습니다.
- 배포 환경과 로컬 환경의 경로 차이로 발생할 수 있는 오류를 방지하도록 빌드 절차를 정리했습니다.
- Python으로 공개 결과물의 주요 페이지·내부 링크·파일·앵커를 확인하는 검사 절차를 추가하고, GitHub Actions에서 검증 및 자동 배포를 연결했습니다. [검사 코드 변경 기록](https://github.com/f31142/Portfolio26/commit/74b97ea) · [배포 워크플로 변경 기록](https://github.com/f31142/Portfolio26/commit/f616b24)

**기술 스택** · Hugo Extended, HTML, SCSS, JavaScript, Python, GitHub Actions, GitHub Pages  
**자료** · [코드 및 README](https://github.com/f31142/Portfolio26) · [실제 배포 화면](https://f31142.github.io/Portfolio26/)

<details>
<summary><strong>실행 방법</strong></summary>

저장소 README 기준 Python 3.12, Node.js 24, Go, Hugo Extended, Dart Sass 설치 후 Git Bash에서 실행합니다. 상세 버전은 [로컬 빌드 안내](https://github.com/f31142/Portfolio26#로컬-빌드)를 참고합니다.

```bash
git clone https://github.com/f31142/Portfolio26.git
cd Portfolio26
python .github/pages_build.py --dependencies
SITE_BASE_URL=http://127.0.0.1:8000/ python .github/pages_build.py --build
python -m http.server 8000 --bind 127.0.0.1 --directory public
```

[localhost:8000](http://127.0.0.1:8000/)에서 확인합니다. 공개 배포 URL 기준 검사는 기본 설정으로 다시 빌드한 뒤 `python .github/verify_public.py`로 실행합니다.

</details>

<sub>기반 테마: <a href="https://github.com/luizdepra/hugo-coder">Hugo Coder</a> (MIT). 테마 자체의 저작권은 원저작자에게 있습니다.</sub>

---

## 04. Project_A

**간 CT 검토실 — 교육용 웹 PACS**  
`초급 프로젝트 Term Project` `2026.09–12` `4인 팀 · 팀장`

공개 간암 CT와 대응 SEG(종양 영역 정보)를 활용해 CT 영상을 등록·조회하고 영상처리, 영역 비교 및 측정, 검토 이력 저장을 수행하는 교육용 웹 PACS입니다.

<p align="center">
  <a href="https://youtu.be/qXdR_l8CFQQ"><img src="assets/portfolio/pacs-canny-preview.jpg" width="850" alt="실제 CT 관심 영역의 원본과 Canny 임계값 20/60, 50/150, 100/200 비교. 하늘색 Canny 경계와 노란색 참조 SEG 윤곽."></a>
  <br><sub>담당 알고리즘 검증 화면 · 원본 ROI와 3개 Canny 임계값 비교</sub>
</p>

**팀 주요 기능**  
DICOM CT·SEG 등록 및 검색, CT 뷰어, ROI 분석, 4종 영상처리(CLAHE·양방향 필터·Canny·2D 연결 성분 분석), 종양 면적·부피, 사전학습 LiteMedSAM 윤곽 추정 및 비교, 역할별 로그인·검토·이력 관리.

**나의 역할 · 기여**
- **DICOM CT 뷰어:** `dicom_ct.py`, `ct_case.py`, `assets/ct_slice_preview.js`에서 시리즈 식별과 촬영 위치·방향 기반 단면 정렬, HU/표시 변환, 단면 탐색·실시간 드래그 미리보기·확대/축소·이동·초기화를 구현했습니다.
- **CT·SEG 정합 및 측정:** `dicom_seg.py`, `ct_analysis.py`에서 CT와 SEG의 참조 UID·좌표·픽셀 간격 등을 대조하여 윤곽을 연결하고, 참조 SEG 기반 측정값을 뷰어에 표시하도록 했습니다.
- **영상처리 알고리즘:** `processing_canny.py`, `processing_canny_ui.py`에서 OpenCV Canny 경계 검출을 구현했습니다. 전체 단면에서 검출한 경계와 같은 위치의 ROI를 비교하고, 임계값 조절 및 참조 SEG 윤곽 표시를 연결했습니다. 원본 CT와 SEG에 기반한 측정값은 보존했습니다.
- **오류 해결 및 협업:** Canny 위젯과 Session State의 중복 초기화 경고를 수정하고 설정 유지 동작을 검증했습니다. 처리 이력의 설정값과 저장 시각 표시도 개선했습니다. 등록 기능과의 연동 약속·PR 충돌 해결·동료 코드리뷰에 참여하고 팀 시연 영상을 촬영했습니다.

**개인 기여 확인**  
[PR #9 · DICOM·CT 뷰어](https://github.com/f31142/Project_A/pull/9) · [PR #21 · Canny 기능](https://github.com/f31142/Project_A/pull/21) · [Canny 위젯 오류 수정](https://github.com/f31142/Project_A/commit/9476a01b54482eaa9672a1b9d1f041e28895e999) · [처리 이력 표시 개선](https://github.com/f31142/Project_A/commit/b2f81ed9f1f5ce9547c7abafd117e074835559b9)

**팀 기술 스택** · Python, Streamlit, pydicom, NumPy, OpenCV, Firebase Authentication, Cloud Firestore, JCloud

**자료** · [코드 및 README](https://github.com/f31142/Project_A) · [팀 전체 시연 영상 (5분)](https://youtu.be/qXdR_l8CFQQ) · [JCloud 배포 화면](http://s.jedutools.io:51199/) (테스트 계정 필요)

<details>
<summary><strong>실행 방법</strong></summary>

`uv`를 설치하고 저장소를 받은 뒤, README 안내에 따라 팀 Firebase 프로젝트에 대한 접근 권한, 로컬 비밀 설정 및 공개 DICOM CT·SEG 자료를 준비합니다.

```bash
git clone https://github.com/f31142/Project_A.git
cd Project_A
uv run --no-project --managed-python --python 3.12 --with-requirements requirements.txt python -B -m streamlit run app.py
```

브라우저에서 Streamlit의 로컬 주소를 열어 케이스 등록과 CT 검토를 확인합니다. AI 기능을 시연하려면 README의 LiteMedSAM 가중치 준비 절차와 AI 포함 실행 명령을 사용합니다. Firebase 키와 계정 비밀번호는 공개하지 않습니다.

</details>

<sub>영상 출처: Moawad, A. W., Fuentes, D., Morshid, A., Khalaf, A. M., Elmohr, M. M., Abusaif, A., Hazle, J. D., Kaseb, A. O., Hassan, M., Mahvash, A., Szklaruk, J., Qayyom, A., &amp; Elsayes, K. (2021). Multimodality annotated HCC cases with and without advanced imaging segmentation [Data set]. The Cancer Imaging Archive. <a href="https://doi.org/10.7937/TCIA.5FNA-0924">DOI: 10.7937/TCIA.5FNA-0924</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>. 원본 CT를 ROI로 잘라 Canny 경계와 SEG 윤곽을 표시한 교육용 처리 결과입니다. 실제 의료 진단용이 아닙니다.</sub>

---

## Development Notes

팀 프로젝트는 팀 전체의 결과와 제가 맡은 구현을 구분했습니다. 직접 확인한 화면, 코드 변경 기록과 PR을 함께 남기며, 개발 과정에서 AI를 요구사항 정리·코드 작성·디버깅·문서화·테스트 보조에 활용했습니다.

학습 기록 · [백준 문제 풀이](https://github.com/f31142/f31142/tree/main/%EB%B0%B1%EC%A4%80)  
<sub>2026년 12월 업데이트 · <a href="https://github.com/f31142">f31142</a></sub>
