# AgentK K-Coverage

이 저장소는 **AgentK: 자연어 기반 K-coverage 분석 핵심 기술**을 실행하기 위한 공식 코드 저장소입니다.

AgentK는 한국 읍면동 단위에서 의료·생활 인프라의 접근성, 커버리지, 공급-수요 불균형을 자연어로 탐색할 수 있도록 구성된 분석 도구입니다. Claude Desktop 또는 Claude Code에서 대화하듯 질문하면 데이터 조회, 파라미터 구성, 분석 실행, 결과 파일 생성까지 한 흐름으로 진행할 수 있습니다.

---

## 지원 분석 지표

| 방법 | 설명 | 논문 분류 |
|------|------|-----------|
| `MIN` | 최근접 시설까지의 최소 거리 | Proximity-based |
| `K_AVG` | k개 최근접 시설까지의 평균 거리 | Proximity-based |
| `COM` | 반경 내 시설 수를 합산하는 누적 기회 지표 | Opportunity-based (threshold) |
| `GRAVITY` | 거리 감쇠를 반영한 중력 모형 접근성 | Opportunity-based (distance-decay) |
| `PPR` | 행정 단위 공급량 ÷ 인구의 비공간 기준선 지표 | Opportunity-based (non-spatial baseline) |
| `2SFCA` | 두 단계 부동 집수 구역법 | Competition-adjusted |
| `E2SFCA` | 거리 감쇠를 적용한 향상된 2SFCA | Competition-adjusted |

> 지표 선택 기준은 [Ahn et al. (2026)](#관련-논문)과 `AGENTK-K-COVERAGE-SKILL.zip` 내 `references/methodology.md`를 참고하세요.

---

## 빠른 시작

### 0. 사전 요구사항

아래 소프트웨어가 설치되어 있어야 합니다.

| 소프트웨어 | 설명 | 다운로드 |
|---|---|---|
| **Python 3.9 이상** | 분석 엔진 실행 | [python.org](https://www.python.org/downloads/) |
| **Node.js 18 이상** | 결과 파일 접근 MCP(`agentk-filesystem`) | [nodejs.org](https://nodejs.org/) |
| **Git** | 저장소 다운로드 | [git-scm.com](https://git-scm.com/downloads) |
| **Claude Desktop** | GUI 환경 *(둘 중 하나)* | [claude.ai/download](https://claude.ai/download) |
| **Claude Code CLI** | 터미널 환경 *(둘 중 하나)* | `npm install -g @anthropic-ai/claude-code` |

> Claude Desktop과 Claude Code CLI 중 하나만 있어도 됩니다.
> Node.js가 없어도 핵심 분석은 가능하지만, 결과 파일을 Claude가 직접 읽게 하려면 필요합니다.

### 1. 저장소 클론

**Mac / Linux**

```bash
git clone https://github.com/<owner>/kra33-prismx-agentk-k-coverage.git
cd kra33-prismx-agentk-k-coverage
```

**Windows PowerShell**

```powershell
git clone https://github.com/<owner>/kra33-prismx-agentk-k-coverage.git
cd kra33-prismx-agentk-k-coverage
```

### 2. 자동 설치

설치 전에 Claude Desktop을 완전히 종료하세요.

- Mac: 메뉴바 Claude 아이콘 우클릭 → Quit 또는 `Cmd+Q`
- Windows: 시스템 트레이 Claude 아이콘 우클릭 → 종료

**Mac / Linux**

```bash
bash install.sh
```

**Windows PowerShell**

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
.\install.ps1
```

이 스크립트가 자동으로 다음을 수행합니다.

1. Python 가상환경 생성 및 패키지 설치
2. 데이터 다운로드
3. Claude Desktop에 `agentk-k-coverage`, `agentk-filesystem` MCP 등록
4. Claude Code CLI에 `agentk-k-coverage`, `agentk-filesystem` MCP 등록
5. `AGENTK-K-COVERAGE-SKILL.zip`과 `/agentk-k-coverage` 명령 준비

### 3. Claude에서 활성화

설치 후 Claude Desktop을 다시 실행하세요.

- 커넥터 목록에 `agentk-k-coverage`, `agentk-filesystem`이 보이면 정상입니다.
- Claude Desktop 스킬 업로드: `AGENTK-K-COVERAGE-SKILL.zip`
- Claude Code CLI 명령: `/agentk-k-coverage`

---

## 수동 설치

### 패키지 설치

```bash
pip install -r requirements.txt
```

### 데이터 다운로드

```bash
python download_data.py
```

수동으로 받을 경우 [data.zip](https://drive.google.com/file/d/1yQ97HCBKR1W_G_R2-a2iP_O4jcWTNsrz/view?usp=sharing)을 내려받아 압축 해제한 뒤 `_data/` 폴더를 저장소 루트에 두면 됩니다.

사용 데이터 기준 시점:

- 인구 데이터: `2024년 6월` ~ `2024년 11월`
- 병의원 데이터: `2024년 12월`
- 행정구역 경계: `2024년 기준`

자세한 원출처와 이용 메모는 [DATA_SOURCES.md](./DATA_SOURCES.md)를 참고하세요.

필수 파일:

- `POPULATION_DONG_FINAL.csv`
- `HOSPITALS_FINAL.csv`
- `BND_ADM_DONG_PG.shp` 및 관련 파일
- `BND_SIGUNGU_PG.shp` 및 관련 파일

### Claude Desktop MCP 수동 등록

설정 파일 위치:

- Mac: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "agentk-k-coverage": {
      "command": "/절대경로/kra33-prismx-agentk-k-coverage/.venv/bin/python3",
      "args": ["/절대경로/kra33-prismx-agentk-k-coverage/agentk_k_coverage.py"]
    },
    "agentk-filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/절대경로/kra33-prismx-agentk-k-coverage"]
    }
  }
}
```

> `agentk-filesystem`은 `_results/` 폴더 결과 파일을 Claude가 직접 읽을 수 있도록 도와줍니다.

### Claude Code CLI MCP 수동 등록

```bash
claude mcp add agentk-k-coverage /절대경로/kra33-prismx-agentk-k-coverage/.venv/bin/python3 /절대경로/kra33-prismx-agentk-k-coverage/agentk_k_coverage.py
```

### Skill 수동 설치

**Mac / Linux**

```bash
mkdir -p ~/.claude/commands
unzip -p AGENTK-K-COVERAGE-SKILL.zip "AGENTK-K-COVERAGE-SKILL/SKILL.md" > ~/.claude/commands/agentk-k-coverage.md
```

**Windows PowerShell**

```powershell
$dest = "$env:USERPROFILE\.claude\commands"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
$tmp = "$env:TEMP\agentk-skill-tmp"
Expand-Archive -Path AGENTK-K-COVERAGE-SKILL.zip -DestinationPath $tmp -Force
Copy-Item "$tmp\AGENTK-K-COVERAGE-SKILL\SKILL.md" "$dest\agentk-k-coverage.md" -Force
Remove-Item $tmp -Recurse -Force
```

---

## 사용 예시

```text
서울특별시 소아과 접근성을 2SFCA 방법으로 분석해줘
```

```text
충청권 정신건강의학과 의료 공백 지역이 어디야?
```

```text
대전광역시 내과 커버리지를 PPR 지표로 빠르게 보여줘
```

결과 파일(지도 이미지, CSV)은 `_results/` 폴더에 저장됩니다.

---

## 파일 구조

```text
kra33-prismx-agentk-k-coverage/
├── agentk_k_coverage.py          # MCP 서버 메인 코드
├── requirements.txt              # Python 패키지 목록
├── download_data.py              # 데이터 다운로드 스크립트
├── install.sh                    # 자동 설치 스크립트 (Mac/Linux)
├── install.ps1                   # 자동 설치 스크립트 (Windows)
├── AGENTK-K-COVERAGE-SKILL.zip   # Claude Skill 패키지
├── DATA_SOURCES.md               # 데이터 원출처 및 이용 메모
├── LICENSE                       # 코드·문서 라이선스 안내
├── _data/                        # 데이터 폴더 (Git 제외)
└── _results/                     # 분석 결과 폴더
```

---

## 데이터 출처

이 저장소에서 사용하는 데이터의 기준 시점과 이용 메모는 [DATA_SOURCES.md](./DATA_SOURCES.md)에 정리되어 있습니다.

중요:
공공데이터 원본과 이를 바탕으로 만든 가공 데이터는 이 저장소의 코드 라이선스로 재라이선스되지 않습니다. 데이터 사용 시에는 각 원제공기관의 조건과 출처표시 요구사항을 함께 확인해야 합니다.

---

## 관련 논문

Ahn, J., Kim, H., & Lee, T. (2026). *A Conceptual Framework for Spatial Accessibility: Aligning Metrics with Urban Service Determinants*. KAIST ISysE Preprint.

---

## 라이선스

이 저장소에 포함된 원저작 코드와 문서는 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 기준으로 제공합니다. 자세한 범위는 [LICENSE](./LICENSE)를 참고하세요.

다음 항목은 위 라이선스 적용 대상이 아닙니다.

- 공공데이터 원본
- 공공데이터 기반 가공본 (`_data/`, `data.zip` 등)
- 각 원제공기관의 로고, 상표, 제3자 저작물

데이터 관련 이용조건은 반드시 [DATA_SOURCES.md](./DATA_SOURCES.md)를 먼저 확인하세요.

---

## 사사

This research was supported by the **Center for Advanced Urban Systems (CAUS)** of Korea Advanced Institute of Science and Technology (KAIST), funded by **GS E&C**.

본 연구는 **GS건설**이 지원하는 한국과학기술원(KAIST) **CAUS**의 지원을 받아 수행되었습니다.
