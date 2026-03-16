[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/Vd_7QAnK)
# 프로젝트 디렉토리 초기 구성 지시서

이 문서는 AI CLI가 아래와 같은 프로젝트 디렉토리 구조를 **정확히 생성**하도록 하기 위한 지시서이다.

## 작업 목표
현재 작업 디렉토리 아래에 `my_agent_project` 디렉토리를 만들고, 아래 트리와 동일한 폴더/파일 구조를 생성하라.

## 생성해야 할 디렉토리 구조

```text
my_agent_project/
├── main.py                   # 에이전트 실행의 진입점 (Entry Point)
├── AGENTS.md                 # 에이전트의 역할 및 고수준 지침 설정 파일
├── .env                      # 환경 변수 및 API 키 (보안 파일)
├── requirements.txt          # 패키지 의존성 관리
│
├── prompts/                  # 프롬프트 템플릿 보관 디렉토리
│   ├── system_prompt.yaml
│   └── evaluation_cases.json
│
├── tools/                    # 에이전트가 사용할 도구(함수) 디렉토리
│   ├── tools_schema.json     # 함수 호출(Function Calling)을 위한 JSON 스키마
│   └── api_tools.py          # 도구의 실제 Python 구현체
│
├── data/                     # RAG(검색 증강 생성)를 위한 원본 데이터
│   ├── company_policy.pdf
│   └── product_list.csv
│
└── memory/                   # 에이전트의 상태와 대화 기록
    └── chat_history.db       # SQLite 등 로컬 데이터베이스
```

## 작업 지시
1. `my_agent_project` 루트 디렉토리를 생성하라.
2. 위 트리에 나온 모든 하위 디렉토리와 파일을 **이름 하나도 다르지 않게** 생성하라.
3. 파일이 비어 있어도 괜찮지만, 가능한 경우 아래의 최소 placeholder 내용을 넣어라.
4. 이미 같은 이름의 파일/디렉토리가 존재하면 삭제하지 말고 유지하되, 누락된 항목만 추가하라.
5. 최종적으로 생성 결과를 트리 형태로 출력하라.

## 파일별 최소 placeholder 내용

### `main.py`
```python
# Entry point for the agent

if __name__ == "__main__":
    print("my_agent_project initialized")
```

### `AGENTS.md`
```md
# AGENTS

이 파일은 에이전트의 역할, 목표, 제약사항, 운영 지침을 정의한다.
```

### `.env`
```env
# Environment variables
# API_KEY=
```

### `requirements.txt`
```text
# Add Python dependencies here
```

### `prompts/system_prompt.yaml`
```yaml
role: system
instruction: |
  Define the high-level behavior of the agent here.
```

### `prompts/evaluation_cases.json`
```json
[]
```

### `tools/tools_schema.json`
```json
{
  "tools": []
}
```

### `tools/api_tools.py`
```python
# Tool implementations for the agent
```

### `data/company_policy.pdf`
빈 파일로 생성하라. 실제 PDF 내용은 나중에 추가한다.

### `data/product_list.csv`
```csv
id,name,price
```

### `memory/chat_history.db`
빈 파일로 생성하라.

## 권장 생성 명령 예시
AI CLI가 셸 명령을 사용할 수 있다면 아래와 같은 방식으로 작업하라.

```bash
mkdir -p my_agent_project/prompts my_agent_project/tools my_agent_project/data my_agent_project/memory

touch my_agent_project/main.py \
      my_agent_project/AGENTS.md \
      my_agent_project/.env \
      my_agent_project/requirements.txt \
      my_agent_project/prompts/system_prompt.yaml \
      my_agent_project/prompts/evaluation_cases.json \
      my_agent_project/tools/tools_schema.json \
      my_agent_project/tools/api_tools.py \
      my_agent_project/data/company_policy.pdf \
      my_agent_project/data/product_list.csv \
      my_agent_project/memory/chat_history.db
```

## 완료 조건
아래 조건을 모두 만족하면 작업 완료로 본다.

- `my_agent_project` 디렉토리가 생성되어 있다.
- 이미지와 동일한 파일/폴더 이름이 모두 존재한다.
- 최소 placeholder 내용이 각 텍스트 파일에 들어 있다.
- 최종 디렉토리 트리를 출력했다.

## 최종 응답 형식
작업이 끝나면 다음 순서로 응답하라.

1. 생성 완료 여부
2. 실제 생성된 디렉토리 트리
3. 누락되었거나 생성하지 못한 항목이 있으면 그 이유

