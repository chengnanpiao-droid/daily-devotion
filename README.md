# 매일의 영성훈련 · 每日灵修操练

공동체가 함께 쓰는 매일 말씀묵상·기도·영적분별 안내 웹앱입니다. (한국어 / 中文)

## 파일 구성

```
index.html          앱 본체 (이 파일 하나만으로도 작동합니다)
content/ko.json     한국어 안내 콘텐츠  ← 여기만 고치면 됩니다
content/zh.json     중국어 안내 콘텐츠  ← 여기만 고치면 됩니다
PLAN.md             1년 선교적 묵상 계획표 (365일 본문 목록)
```

웹에 올린 상태에서는 `content/*.json`이 우선 적용됩니다.
`index.html` 안에도 같은 내용이 들어 있어서, 파일만 따로 열거나 JSON에 오류가 있어도 앱은 그대로 작동합니다.

## GitHub Pages로 올리기 (무료)

1. GitHub에서 새 저장소를 만듭니다 (예: `daily-devotion`, **Public**).
2. **Add file → Upload files**로 이 폴더의 파일을 모두 올립니다. `content` 폴더도 함께 올립니다.
3. **Settings → Pages**에서 Branch를 `main`, 폴더를 `/ (root)`로 정하고 **Save**를 누릅니다.
4. 1~2분 뒤 `https://<아이디>.github.io/daily-devotion/` 주소가 생깁니다.
   - 중국어로 바로 열려면 주소 끝에 `#zh`를 붙입니다.

## 안내글 추가·수정하기

GitHub 웹에서 `content/ko.json`(또는 `zh.json`)을 열고 연필 아이콘(Edit)을 눌러 고친 뒤 **Commit changes**를 누릅니다. 1~2분 뒤 앱에 반영됩니다.

### 안내글(guides) 형식

```json
{"title": "제목",
 "src": "출처 (책 이름, 장)",
 "tags": ["lazy", "lectio"],
 "text": "첫째 문단\n둘째 문단"}
```

`tags`에 넣은 화면에 "함께 읽을 글"로 나타납니다.

| 태그 | 화면 | 태그 | 화면 |
|---|---|---|---|
| `hard` | 분별 · 힘들어서 | `silence` | 침묵기도 |
| `sick` | 분별 · 아파서 | `examen` | 성찰기도 |
| `lazy` | 분별 · 귀찮아요 | `jesus` | 예수기도 |
| `busy` | 분별 · 바빠서 | `lectio` | 말씀묵상기도 |
| `forgot` | 분별 · 까먹었어요 | `write` | 쓰는 기도 |

사막 교부 금언(`sayings`)도 같은 태그를 씁니다.

### 1년 묵상 계획(plan)

`plan.weeks`에 52주가 있고, 주마다 주제(`t`), 연결 말씀(`l`), 선교적 질문(`q`), 7일 본문(`d`)이 들어 있습니다. 하루 본문은 `["본문", "제목"]` 형식입니다. 1월 1일이 1주차 첫날이고, 12월 31일은 `plan.extra` 본문입니다. 전체 목록은 `PLAN.md`에서 볼 수 있습니다.

### 성경 앱 주소(bible)

`{book}`은 책 번호(창세기 1 … 요한계시록 66), `{chapter}`는 장, `{usfm}`은 영문 약어(JHN 등)로 바뀝니다.

- 한국어: GOODTV 성경 `https://goodtvbible.goodtv.co.kr/onbibleread/0/{book}/{chapter}?version2=12`
- 중국어: Bible App 和合本 `https://www.bible.com/bible/48/{usfm}.{chapter}.CUNPSS-%E7%A5%9E`

### 주의

- JSON은 따옴표(`"`)와 쉼표(`,`)가 하나라도 틀리면 그 파일 전체가 무시됩니다. 고친 뒤 앱이 예전 내용을 보여 주면 쉼표를 먼저 확인하세요.
- 저작권이 있는 책은 **원문을 길게 옮기지 말고** 요약·해설로 쓰고, `src`에 출처를 밝혀 주세요.
- 책 PDF는 이 공개 저장소에 올리지 마세요. 필요하면 별도의 **Private** 저장소에 보관합니다.

## 공동체 기능에 대해

GitHub Pages 버전에서는 기록이 각자의 브라우저에만 저장됩니다. 공동체 현황과 기도제목 게시판은 Claude에서 공유한 버전에서 작동합니다. 웹 버전에도 넣으려면 Firebase 같은 로그인·저장 서비스를 연결해야 합니다.
