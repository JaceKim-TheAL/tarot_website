# 타로 첫걸음

라이더–웨이트–스미스 타로 78장을 공부하고 복습하는 한국어 정적 웹앱입니다. 카드 도감과 퀴즈, 이름별 오늘의 카드, 질문형 세 장 리딩, 배경 테마 다섯 가지가 들어 있습니다.

## 로컬에서 열기

압축을 풀고 `dist/index.html`을 브라우저로 여세요. Python이 설치되어 있다면 프로젝트 폴더에서 `python -m http.server 8000 --directory dist`를 실행하고 `http://localhost:8000`을 열어도 됩니다. 별도의 빌드나 패키지 설치가 필요 없는 정적 사이트입니다.

## GitHub Pages에 배포하기

1. GitHub에 빈 저장소를 만들고, 압축을 푼 폴더의 `dist/`, `.github/`, `README.md`를 저장소 최상위에 커밋하세요.
2. 저장소의 **Settings → Pages**에서 **Source → GitHub Actions**를 선택하세요.
3. **Actions → Deploy Tarot to GitHub Pages → Run workflow**에서 기본 브랜치로 실행하세요. 이후 기본 브랜치에 푸시하면 자동으로 배포됩니다.
4. 배포가 성공하면 **Settings → Pages**에서 사이트 주소를 확인할 수 있어요.

참고 문서는 [GitHub Pages용 사용자 지정 워크플로](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)입니다.

## 사용 방법

- 질문형 리딩에서 주제와 세부 항목을 선택하세요. 빈 질문란에서 `Tab`을 누르면 예시가 채워지고 다음 버튼으로 이동합니다.
- 상단 **타로 첫걸음**을 누르면 배경과 카드 뒷면이 함께 바뀝니다.
- 오늘의 카드 결과는 같은 브라우저에서 이름별로 보관되며 한국 시간 자정에 새로 뽑을 수 있습니다.

## 참고문헌 및 이미지 출처

- A. E. Waite, [The Pictorial Key to the Tarot](https://en.wikisource.org/wiki/The_Pictorial_Key_to_the_Tarot)
- Pamela Colman Smith, [Rider–Waite–Smith 카드 삽화](https://commons.wikimedia.org/wiki/Category:Rider-Waite_tarot_deck)
- 배경과 카드 뒷면은 이 프로젝트를 위해 제작한 일러스트입니다.

