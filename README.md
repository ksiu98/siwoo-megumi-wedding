# 모바일 청첩장 사이트 (GitHub Pages용)

빌드 없이 그대로 올리는 정적 사이트입니다. 모든 자산 경로가 상대 경로라
`https://<계정>.github.io/<저장소>/` 같은 하위 경로에서도 그대로 동작합니다.

## 깃허브에 올리기 (로컬과 동기화)
1. 깃허브에서 새 저장소를 만듭니다 (이름은 추측하기 어렵게).
2. 이 zip을 풀어 `index.html`, `assets/`, `.nojekyll`을 저장소 루트에 올립니다.
   - 웹에서: 저장소 → Add file → Upload files 로 폴더째 드래그
   - 또는 로컬에서: `git init && git add . && git commit -m init && git push`
3. 저장소 Settings → Pages → Source: Deploy from a branch, Branch: main / (root) → Save.
4. 몇 분 뒤 `https://<계정>.github.io/<저장소>/` 로 열립니다.
5. 수정할 때는 로컬 파일을 고쳐 다시 커밋/업로드하면 자동으로 재배포됩니다.

## 카카오톡 미리보기
제목·설명은 index.html에 이미 들어 있습니다. 미리보기 이미지가 안 잡히면
Pages 주소가 정해진 뒤 index.html의 `og:image`를
`https://<계정>.github.io/<저장소>/assets/cover.jpg` 같은 절대 주소로 바꿔 다시 올리세요.

## 결혼식 후 호스팅 닫기 (로컬 파일은 유지)
1. Settings → Pages → 사이트 비활성화(Unpublish / None 선택).
2. 저장소 자체를 삭제하면 공개 기록까지 가장 깔끔하게 정리됩니다
   (Settings → 맨 아래 Danger Zone → Delete this repository).
3. 로컬의 이 zip과 풀어둔 폴더는 그대로 남아 있으니, 필요하면 언제든 다시 올릴 수 있습니다.

검색엔진 제외(noindex)와 .nojekyll이 포함되어 있습니다.
