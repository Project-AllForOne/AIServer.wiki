## 3. 코드 설명

### 3.1 **llm_router.py**
`llm_router.py`는 `/process-input` 엔드포인트를 정의합니다.  
사용자의 입력을 받아 `LLMService`를 통해 처리하고 결과를 반환합니다.

- **관련 파일**:
  - [코드 보기: llm_service.py](#llm-servicepy): 사용자 입력을 분석하고 GPT를 통해 결과를 생성.
  - [코드 보기: db_service.py](#db-servicepy): 데이터베이스에서 향료 및 향수 데이터를 조회.
  - [코드 보기: prompt_loader.py](#prompt-loaderpy): 프롬프트 템플릿 로드.

---

### 3.2 **llm_service.py**
`llm_service.py`는 사용자 입력을 분석하고, GPT 및 데이터베이스를 활용하여 적절한 결과를 생성합니다.

- **주요 역할**:
  - 입력 의도를 분류 (Chat 또는 Recommendation 모드).
  - 향 계열 이름을 추출하여 관련 데이터를 데이터베이스에서 조회.
  - GPT를 통해 대화 응답 또는 향수 추천을 생성.
- **관련 파일**:
  - [코드 보기: db_service.py](#db-servicepy): 향료 및 향수 데이터를 데이터베이스에서 조회.
  - [코드 보기: prompt_loader.py](#prompt-loaderpy): 템플릿 기반의 GPT 프롬프트를 관리.

---

### 3.3 **db_service.py**
`db_service.py`는 데이터베이스와의 상호작용을 처리합니다.

- **주요 역할**:
  - 특정 향 계열(line_id)에 속하는 향료 목록을 조회.
  - 주어진 향료 리스트를 바탕으로 추천할 향수 목록 조회.
- **관련 파일**:
  - [코드 보기: llm_service.py](#llm-servicepy): 데이터베이스 조회 결과를 활용하여 최종 결과 생성.

---

### 3.4 **prompt_loader.py**
`prompt_loader.py`는 GPT 프롬프트 템플릿을 관리합니다.

- **주요 역할**:
  - JSON 템플릿 파일에서 대화 또는 추천에 필요한 프롬프트를 로드.
  - 각 작업 모드(Chat/Recommendation)에 맞는 프롬프트를 제공.
- **관련 파일**:
  - [코드 보기: llm_service.py](#llm-servicepy): 템플릿 기반의 프롬프트를 GPT로 전달.

---