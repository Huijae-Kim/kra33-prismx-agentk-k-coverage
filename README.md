# KRA33 PRISMX AgentK K-Coverage

`kra33-prismx-agentk-k-coverage`는 한국 읍면동 단위의 **의료·시설 접근성 / K-coverage 분석**을 Claude에서 대화하듯 수행할 수 있도록 구성한 연구 산출물 저장소입니다.

핵심 분석 엔진은 기존 GIS accessibility MCP 서버를 기반으로 하며, 제출용 저장소명만 공식 산출물 규격에 맞춰 변경했습니다.

> 저장소명은 `kra33-prismx-agentk-k-coverage`로 변경되었지만, 기존 설치 흐름과의 호환성을 위해 MCP 서버 ID는 계속 `gis-accessibility`와 `gis-filesystem`을 사용합니다.

> 이 서버는 Claude Desktop 및 Claude Code(CLI)와 함께 동작합니다.

---

## 지원 분석 지표

| 방법 | 설명 | 논문 분류 |
|------|------|-----------|
| `MIN` | 최근접 시설까지의 최소 거리 | Proximity-based |
| `K_AVG` | k개 최근접 시설까지의 평균 거리 | Proximity-based |
| `COM` | 누적 기회 지표 (threshold 내 시설 수) | Opportunity-based (threshold) |
| `GRAVITY` | 중력 모형 기반 접근성 | Opportunity-based (distance-decay) |
| `PPR` | 행정 단위 공급량÷인구 (비공간 기준선, threshold 불필요) | Opportunity-based (non-spatial baseline) |
| `2SFCA` | 두 단계 부동 집수 구역법 | Competition-adjusted |
| `E2SFCA` | 향상된 2SFCA (거리 감쇠 적용) | Competition-adjusted |

> 지표 선택 기준은 [Ahn et al. (2026)](#관련-논문) 논문 및 `GIS-ACCESSIBILITY-SKILL.zip` 내 `references/methodology.md` 참조.

---

## 빠른 시작 (Quick Start)

### 0. 사전 요구사항

아래 소프트웨어가 모두 설치되어 있어야 합니다.

| 소프트웨어 | 설명 | 다운로드 |
|---|---|---|
| **Python 3.9 이상** | 분석 엔진 | [python.org](https://www.python.org/downloads/) |
| **Node.js 18 이상** | 파일 접근 MCP(`gis-filesystem`) | [nodejs.org](https://nodejs.org/) |
| **Git** | 저장소 클론 | [git-scm.com](https://git-scm.com/downloads) |
| **Claude Desktop** | Claude GUI 클라이언트 *(둘 중 하나)* | [claude.ai/download](https://claude.ai/download) |
| **Claude Code CLI** | 터미널 Claude 클라이언트 *(둘 중 하나)* | `npm install -g @anthropic-ai/claude-code` |

> Claude Desktop과 Claude Code CLI 중 **하나만** 있어도 됩니다.
> Node.js가 없어도 핵심 분석 기능은 동작하지만, 결과 파일을 Claude가 직접 읽으려면 필요합니다.

**Git 설치 확인 방법:**

```bash
git --version
# 출력 예: git version 2.x.x
```

Git이 없다면 [git-scm.com/downloads](https://git-scm.com/downloads) 에서 설치 후 터미널(또는 PowerShell)을 **새로 열어** 다시 확인하세요.

---

### 1. 저장소 클론

**Mac / Linux — Terminal에서:**

```bash
git clone https://github.com/<owner>/kra33-prismx-agentk-k-coverage.git
cd kra33-prismx-agentk-k-coverage
```

**Windows — PowerShell에서:**

> ⚠️ Windows 사용자는 이후 `install.ps1` 실행도 **PowerShell**에서 진행해야 합니다. 처음부터 PowerShell을 사용하세요.

```powershell
git clone https://github.com/<owner>/kra33-prismx-agentk-k-coverage.git
cd kra33-prismx-agentk-k-coverage
```

> Git이 설치되어 있으면 PowerShell에서 바로 `git` 명령을 사용할 수 있습니다.
> 설치 직후에는 PowerShell을 **새로 열어야** 명령이 인식됩니다.
> 이관 완료 후 공식 소유자는 `urban-ai-institute`를 기준으로 사용하면 됩니다.

---

### 2. 한 번에 설치

> ⚠️ **설치 전에 Claude Desktop을 완전히 종료하세요.**
> Claude Desktop이 실행 중이면 설정 파일을 자신의 상태로 덮어써서 MCP 등록이 무효화됩니다.
> - **Mac:** 메뉴바 Claude 아이콘 우클릭 → Quit / `Cmd+Q`
> - **Windows:** 시스템 트레이 아이콘 우클릭 → 종료

**Mac / Linux:**

```bash
bash install.sh
```

**Windows (PowerShell):**

```powershell
# 최초 1회만 실행 (스크립트 실행 권한 허용)
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned

.\install.ps1
```

이 스크립트가 자동으로:
1. Python 가상환경(`.venv`) 생성 및 패키지 설치
2. 데이터 다운로드
3. Claude Desktop 설정 파일에 MCP 서버 등록 (`gis-accessibility` + `gis-filesystem`)
4. Claude Code CLI에 MCP 서버 등록
5. Skill 파일 준비 (`GIS-ACCESSIBILITY-SKILL.zip`, `~/.claude/commands/gis-accessibility.md`)

---

### 3. Claude Desktop 실행 및 Skill 활성화

설치가 완료되면 Claude Desktop을 실행하세요.

**+** → 커넥터에 `gis-accessibility`와 `gis-filesystem`이 보이면 정상입니다. (1-2분 정도 시간 소요)

**Skill 활성화 방법 (환경별 상이):**

| 환경 | 방법 |
|------|------|
| **Claude Desktop** | 상단 메뉴 → 사용자지정 → 스킬 → **+** → 스킬 업로드 → `GIS-ACCESSIBILITY-SKILL.zip` 선택 |
| **Claude Code CLI** | 터미널에서 `claude` 실행 → `/gis-accessibility` 입력 (자동 설치됨) |

---

## 수동 설치 (선택 사항)

자동 설치(`install.sh` / `install.ps1`)가 실패하거나 직접 설정하고 싶은 경우:

### 패키지 설치

```bash
pip install -r requirements.txt
```

### 데이터 다운로드

`_data/` 폴더에 필요한 데이터 파일(약 260MB)을 받습니다.

**방법 A: 자동 다운로드 (권장)**

```bash
python download_data.py
```

**방법 B: 수동 다운로드**

[여기](https://drive.google.com/file/d/1yQ97HCBKR1W_G_R2-a2iP_O4jcWTNsrz/view?usp=sharing)에서 `data.zip`을 다운받아 압축 해제하면 `_data/` 폴더가 생성됩니다. `_data/` 폴더를 `kra33-prismx-agentk-k-coverage` 폴더로 이동해주세요.

이 데이터 번들은 다음 시점의 가공본을 기준으로 합니다.

- 인구 데이터: `2024년 6월`부터 `2024년 11월`까지의 행정동 단위 주민등록 인구 통계
- 병의원 데이터: `2024년 12월` 기준 건강보험심사평가원 병의원 현황
- 행정구역 경계: `2024년 기준` 행정구역 경계 자료

정확한 원출처, 링크, 이용허락 메모는 [DATA_SOURCES.md](./DATA_SOURCES.md)에 정리했습니다.

> **필요한 파일 목록:**
> - `POPULATION_DONG_FINAL.csv`
> - `HOSPITALS_FINAL.csv`
> - `BND_ADM_DONG_PG.shp` (및 관련 파일)
> - `BND_SIGUNGU_PG.shp` (및 관련 파일)

### Claude Desktop MCP 수동 등록

설정 파일 위치:
- **Mac:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

아래 내용을 추가하세요:

```json
{
  "mcpServers": {
    "gis-accessibility": {
      "command": "/절대경로/kra33-prismx-agentk-k-coverage/.venv/bin/python3",
      "args": ["/절대경로/kra33-prismx-agentk-k-coverage/gis_analysis_v7.py"]
    },
    "gis-filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/절대경로/kra33-prismx-agentk-k-coverage"]
    }
  }
}
```

> Windows 경로 예시: `"command": "C:\\Users\\사용자명\\kra33-prismx-agentk-k-coverage\\.venv\\Scripts\\python.exe"`
>
> `gis-filesystem`은 Claude가 `_results/` 폴더의 분석 결과 파일을 직접 읽을 수 있도록 합니다. Node.js가 없으면 생략 가능합니다.

### Claude Code CLI MCP 수동 등록

```bash
claude mcp add gis-accessibility /절대경로/kra33-prismx-agentk-k-coverage/.venv/bin/python3 /절대경로/kra33-prismx-agentk-k-coverage/gis_analysis_v7.py
```

### Skill 수동 설치

**Mac / Linux:**

```bash
mkdir -p ~/.claude/commands
unzip -p GIS-ACCESSIBILITY-SKILL.zip "GIS-ACCESSIBILITY-SKILL/SKILL.md" > ~/.claude/commands/gis-accessibility.md
```

**Windows (PowerShell):**

```powershell
$dest = "$env:USERPROFILE\.claude\commands"
New-Item -ItemType Directory -Force -Path $dest | Out-Null
$tmp = "$env:TEMP\gis-skill-tmp"
Expand-Archive -Path GIS-ACCESSIBILITY-SKILL.zip -DestinationPath $tmp -Force
Copy-Item "$tmp\GIS-ACCESSIBILITY-SKILL\SKILL.md" "$dest\gis-accessibility.md" -Force
Remove-Item $tmp -Recurse -Force
```

---

## 사용 예시

Claude Desktop 또는 Claude Code에서 자연어로 대화:

```
서울특별시 소아과 접근성을 2SFCA 방법으로 분석해줘
```

```
충청권 정신건강의학과 의료 공백 지역이 어디야?
```

```
대전광역시 내과 접근성을 PPR 지표로 빠르게 확인해줘
```

결과 파일(지도 이미지, CSV)은 `_results/` 폴더에 저장됩니다.

---

## 파일 구조

```
kra33-prismx-agentk-k-coverage/
├── gis_analysis_v7.py          # MCP 서버 메인 코드
├── requirements.txt             # Python 패키지 목록
├── download_data.py             # 데이터 자동 다운로드 스크립트
├── install.sh                   # 원클릭 설치 스크립트 (Mac/Linux)
├── install.ps1                  # 원클릭 설치 스크립트 (Windows PowerShell)
├── GIS-ACCESSIBILITY-SKILL.zip  # Claude Skill 파일 (Desktop + Code)
│   ├── SKILL.md                 #   Claude Code CLI용 slash command
│   ├── gis-accessibility.skill  #   Claude Desktop용 skill 파일
│   └── references/
│       └── methodology.md       #   방법론 참고 자료
├── _data/                       # 데이터 폴더 (Git 제외, 별도 다운로드)
│   ├── POPULATION_DONG_FINAL.csv
│   ├── HOSPITALS_FINAL.csv
│   ├── BND_ADM_DONG_PG.shp
│   └── BND_SIGUNGU_PG.shp
└── _results/                    # 분석 결과 저장 (자동 생성)
    ├── result_2SFCA_서울특별시_산부인과.png
    └── result_2SFCA_서울특별시_산부인과.csv
```

---

## 데이터 출처

이 저장소에서 사용한 가공 데이터의 기준 시점은 아래와 같습니다.

- 인구 데이터: `2024년 6월`부터 `2024년 11월`까지
- 전국 병의원 현황: `2024년 12월` 기준
- 행정구역 경계: `2024년 기준` 경계 자료

원출처 링크, 이용허락 범위, 재배포 시 유의사항은 [DATA_SOURCES.md](./DATA_SOURCES.md)를 참고하세요.

중요:
원본 공공데이터 및 이를 바탕으로 만든 `_data/`, `data.zip` 등 데이터 산출물은 이 저장소의 코드 라이선스로 재라이선스되지 않습니다. 데이터 이용 시에는 반드시 각 원제공기관의 조건과 출처표시 요구사항을 함께 확인해야 합니다.

---

## 관련 논문

Ahn, J., Kim, H., & Lee, T. (2026). *A Conceptual Framework for Spatial Accessibility: Aligning Metrics with Urban Service Determinants*. KAIST ISysE Preprint.

---

## 라이선스

이 저장소에 직접 포함된 **원저작 코드와 문서**는 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 기준으로 제공합니다. 자세한 범위는 [LICENSE](./LICENSE)를 참고하세요.

다만 다음 항목은 위 라이선스의 적용 대상이 아닙니다.

- 공공데이터 원본
- 공공데이터 기반 가공본 (`_data/`, `data.zip` 등)
- 각 원제공기관의 로고, 상표, 제3자 저작물

데이터 관련 이용조건은 반드시 [DATA_SOURCES.md](./DATA_SOURCES.md)를 우선 확인하세요.

---

## 사사

This research was supported by the **Center for Advanced Urban Systems (CAUS)** of Korea Advanced Institute of Science and Technology (KAIST), funded by **GS E&C**.

본 연구는 **GS건설**이 지원하는 한국과학기술원(KAIST) **CAUS**의 지원을 받아 수행되었습니다.
