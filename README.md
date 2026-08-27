# explain-and-unfold

> An agent skill that explains concepts from the ground up and unfolds problems into options — adapting to the reader's actual level. Works with Claude Code and Codex. (Korean-language skill)

모르는 개념을 물으면 **뿌리부터 층을 올려가며** 설명하고, 만들거나 해결할 것을 물으면 **방법들을 펼쳐** 보이는 에이전트 스킬입니다.

마크다운 문서 셋뿐입니다. 실행 코드가 없습니다.

---

## 어떤 문제를 푸나

AI에게 개념을 물으면 대개 **정의부터** 나옵니다.

> "임베딩은 텍스트를 고차원 벡터 공간에 매핑하는 것입니다."

틀린 말은 아닙니다. 그런데 벡터를 모르면 이 문장은 걸리지 않습니다. 쉬운 말로 바꿔 써도 마찬가지입니다. **원인은 어려운 단어가 아니라 내가 아는 곳에서 그 개념까지의 거리**이기 때문입니다.

이 스킬은 그 거리를 층으로 쪼개고 아래에서부터 하나씩 올라갑니다. 각 층에서 **"그래서 뭐가 안 되나"**를 짚고, 그 남는 문제가 다음 층으로 올라가는 계단이 됩니다.

만들 것을 물었을 때는 반대로 합니다. 답을 하나 고르지 않고 **기능으로 쪼개 → 놓일 자리를 펴고 → 순서로 배열해** 방법 여럿을 만들어 보입니다. 어디가 막히는지는 읽는 사람이 직접 짚습니다.

---

## 설치

### 가장 쉬운 길 — 쓰는 AI에게 시킵니다

이 링크를 주면서 이렇게 말하면 됩니다.

> https://github.com/k153700-sys/explain-and-unfold 를 **개인 스킬로** 깔아줘. 모든 프로젝트에서 쓰게.

「개인 스킬로」를 빼면 AI가 어디에 깔지 되묻습니다. 그 한 마디가 갈림길을 없앱니다.

### 직접 깔기 — 자리를 지정해서 받습니다

받아서 옮기지 말고 처음부터 스킬 자리로 받으면 한 걸음입니다.

**Claude Code**
```bash
git clone https://github.com/k153700-sys/explain-and-unfold.git ~/.claude/skills/explain-and-unfold
```

**Codex**
```bash
git clone https://github.com/k153700-sys/explain-and-unfold.git ~/.agents/skills/explain-and-unfold
```

| | 자리 |
|---|---|
| 모든 프로젝트에서 쓴다 | 위 명령 그대로 |
| 이 프로젝트에서만 쓴다 | `~` 자리에 프로젝트 경로 — `<프로젝트>/.claude/skills/explain-and-unfold` |

> Windows PowerShell이면 `~` 대신 `$env:USERPROFILE`을 씁니다. Git Bash에서는 `~` 그대로 됩니다.

### 갱신

`.git`이 함께 들어가므로 그 폴더에서 당겨오면 됩니다.

```bash
cd ~/.claude/skills/explain-and-unfold && git pull
```

### git이 없다면

GitHub 페이지에서 **Code → Download ZIP**으로 받아 압축을 풀고, `explain-and-unfold` 폴더를 위 자리에 둡니다.

---

`SKILL.md`가 그 폴더 바로 아래에 있어야 합니다.

```
explain-and-unfold/
├── SKILL.md
└── references/
    ├── explaining.md
    └── unfolding.md
```

두 도구가 `SKILL.md` 규격(frontmatter의 `name`·`description`)과 `references/` 구조를 똑같이 쓰기 때문에 **파일을 고치지 않고 그대로 넣으면 됩니다.**

> 확인한 것은 이 둘입니다. 다른 도구에서도 자동으로 걸리지는 않더라도, 안의 내용을 규칙 파일(`CLAUDE.md`·`AGENTS.md`·Cursor rules 등)에 붙여 쓸 수 있습니다. 실행 코드가 없는 지시문이라서 그렇습니다.

### Codex에서 더 확실하게 걸리게 하려면

`AGENTS.md`에 한 줄 적어두면 됩니다.

```markdown
개념 설명이나 설계 요청이 들어오면 explain-and-unfold 스킬을 쓴다.
```

---

## 어떻게 도나

질문이 들어오면 두 갈래로 갈립니다.

| 질문 | 여는 파일 |
|---|---|
| "○○가 뭐야" · "왜 필요해" · "설명해줘" | `references/explaining.md` |
| "○○를 만들고 싶다" · "어떻게 하면 되나" | `references/unfolding.md` |

### 처음 한 번 — 네 가지를 묻습니다

설명을 읽는 사람 쪽 재료에 맞추기 위해서입니다.

1. 무슨 일을 하십니까?
2. 무엇을 만들어보셨습니까? 그중에 직접 손대신 부분은 어디까지입니까?
3. 평소에 어떤 도구를 쓰십니까?
4. 앞으로 설명할 개념과 도구를 파일로 모아둘까요?

답은 `user-profile.md`에 저장되고, **다음부터는 묻지 않습니다.** 켤 때마다 달라진 것이 있는지 한 줄로 확인만 합니다.

### 만들어지는 파일

| 파일 | 언제 | 무엇 |
|---|---|---|
| `user-profile.md` | 항상 | 쓰는 사람의 수준·재료 |
| `study_glossary.md` | 4번이 "모은다"일 때 | 설명받은 개념이 쌓인다 |
| `study_tools.md` | 4번이 "모은다"일 때 | 설명받은 도구·기능이 쌓인다 |

4번에 "안 모은다"고 하면 뒤의 둘은 만들지 않습니다.

### 수준에 맞춥니다

프로필을 보고 **뿌리를 어디로 잡을지, 용어를 풀어 쓸지, 비유를 넣을지, 코드를 보일지**가 달라집니다.

기본값은 비개발자입니다. 애매하면 아래로 잡습니다 — 모르는 사람에게 어렵게 말하면 아무것도 안 남지만, 아는 사람에게 쉽게 말하면 "그건 압니다" 한마디로 건너뛸 수 있기 때문입니다.

층을 몇 개로 나눌지는 미리 정해두지 않았습니다. **뿌리와 도착 사이의 거리**가 그때그때 정합니다.

---

## 두 파일을 관통하는 하나

> 덩어리로 쪼갠다 → 덩어리 사이를 본다 → 그 사이에서 다음 걸음을 찾는다. 판단은 사용자가 한다.

지식을 넣으면 `explaining.md`가 되고 일을 넣으면 `unfolding.md`가 됩니다.
앞의 것은 층을 **세워** 놓았고 뒤의 것은 순서를 **눕혀** 놓았을 뿐입니다 — 층 사이의 "그래서 뭐가 안 되나"와 기능 사이의 "이음매"는 같은 자리입니다.

---

## 라이선스

MIT
