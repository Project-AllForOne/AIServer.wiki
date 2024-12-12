### 2.2 **/generate-image-description** (Image Description Router)

- **역할**: 사용자 입력을 기반으로 이미지에 대한 상세한 설명을 생성합니다.
- **주요 기능**:
  - GPT를 활용해 입력된 키워드를 바탕으로 이미지 프롬프트를 생성.
  - 상세하고 명확한 영어 텍스트 설명 반환.
- **관련 코드**:
  - [코드 보기: image_generation_description_router.py](#image-generation-description-routerpy): 라우터 정의.
  - [코드 보기: llm_img_service.py](#llm-img-servicepy): GPT를 활용한 이미지 프롬프트 생성 로직.
  - [코드 보기: prompt_loader.py](#prompt-loaderpy): 템플릿 기반 프롬프트 관리.

---

### **image_generation_description_router.py**
`image_generation_description_router.py`는 `/generate-image-description` 라우터를 정의하며, 아래의 주요 로직을 포함합니다:
- **FastAPI 라우터 구성**: 입력된 텍스트를 처리하여 GPT 기반 텍스트 생성 요청을 보냅니다.
- **의존성 주입**: `LLMImageService`를 라우터에 연결하여 GPT를 활용한 텍스트 설명 생성.

---

### **llm_img_service.py**
`llm_img_service.py`는 `GPTClient`를 통해 텍스트 설명을 생성하는 서비스 로직을 구현합니다:
- **텍스트 생성 로직**:
  - 입력된 키워드에 기반하여 텍스트 설명 생성 요청 프롬프트 작성.
  - GPT를 호출하여 최종 결과 반환.
- **에러 처리**: GPT 호출 실패 시 명확한 오류 메시지 반환.

---

### **prompt_loader.py**
`prompt_loader.py`는 프롬프트 템플릿을 로드하고 관리합니다:
- **템플릿 로드**: JSON 파일에서 템플릿을 읽어와 다양한 작업 모드(Chat, Recommendation 등)에 맞는 프롬프트 제공.
- **사용 목적**:
  - GPT 프롬프트의 일관성 유지.
  - 작업에 필요한 맞춤형 템플릿 제공.

---
