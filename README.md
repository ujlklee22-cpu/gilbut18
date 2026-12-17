# AI를 활용한 교육 데이터 분석 · 교사 특강 자료실

초·중·고 교사 대상 특강(이론 60분 + 실습 60분)의 자료를 내려받는 정적 홈페이지입니다.

## 폴더 구성

```
index.html                       홈페이지
.nojekyll                        GitHub Pages가 파일을 그대로 올리도록 하는 빈 파일
files/
  AI_data_analysis_all.zip       전체 자료 묶음
  AI_data_analysis_slides.pdf    특강 슬라이드 (28쪽)
  prompts.txt                    프롬프트 모음
  project_canvas.pdf             미니 프로젝트 6단계 캔버스 (A4)
  data/
    practice_data_all.xlsx       실습 데이터 모음 (시트 5개)
    lab1_math_raw.csv            실습 1 · 중2 수학 원본 (86행)
    lab2_survey.csv              실습 3 · 고1 수업 설문 (60행)
    projectA_elem_diagnosis.csv  프로젝트 A · 초4 기초학력 진단 (25행)
    projectC_high_trend.csv      프로젝트 C · 고2 학기 추이 (30행)
    lab1_answer_cleaned.csv      실습 1 정제 완료본 (81행)
```

파일 이름은 주소가 깨지지 않도록 영문으로 두었습니다. 내려받을 때는 한글 이름으로 저장됩니다.

## GitHub Pages에 올리기

1. GitHub에서 새 저장소를 만듭니다 (예: `ai-edu-data-lecture`, Public).
2. 이 폴더의 파일을 모두 저장소에 올립니다. `.nojekyll` 파일도 함께 올려야 합니다.
   - 웹에서 올릴 때: 저장소 화면의 **Add file → Upload files**에 폴더 안 내용을 끌어다 놓고 Commit
   - 명령어로 올릴 때:
     ```
     git init
     git add .
     git commit -m "특강 자료실"
     git branch -M main
     git remote add origin https://github.com/<아이디>/ai-edu-data-lecture.git
     git push -u origin main
     ```
3. 저장소 **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 `main` / `/ (root)`로 두고 저장합니다.
4. 1~2분 뒤 `https://<아이디>.github.io/ai-edu-data-lecture/` 주소로 열립니다. 이 주소(또는 QR 코드)를 수강생에게 안내하세요.

## 고칠 곳

- `index.html`에서 `[강사명 · 소속]`, `[연수 일자]`, `[강사 연락처]`를 바꿔 주세요.
- 슬라이드를 고친 뒤에는 새 PDF를 `files/AI_data_analysis_slides.pdf`로 덮어쓰고, ZIP도 다시 만들어 올리세요.

## 유의사항

- 실습 데이터는 모두 연수용으로 만든 가상의 가명 데이터입니다.
- Public 저장소의 GitHub Pages는 주소를 아는 누구나 볼 수 있습니다. 실제 학생 데이터는 절대 올리지 마세요.
