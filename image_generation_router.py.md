### 2.3 **/generate-image** (Image Generation Router)

- **역할**: 텍스트 기반 프롬프트를 사용해 이미지를 생성하고, 생성된 이미지 파일 경로를 반환합니다.
- **주요 기능**:
  - Stability AI API를 호출하여 이미지를 생성.
  - 생성된 이미지를 로컬 디렉토리에 저장하고 URL 경로 반환.
- **관련 코드**:
  - [코드 보기: image_generation_router.py](#image-generation-routerpy): 라우터 정의.
  - [코드 보기: image_generation_service.py](#image-generation-servicepy): 이미지 생성 및 파일 저장 로직.

---

### **image_generation_router.py**
`image_generation_router.py`는 `/generate-image` 라우터를 정의하며, 다음 주요 작업을 수행합니다:
- **FastAPI 라우터 구성**:
  - `ImageRequest` 모델을 사용하여 사용자 입력 프롬프트를 받음.
  - `ImageGenerationService`를 호출하여 이미지 생성 요청 처리.
  - 생성된 이미지의 파일 경로를 JSON 형태로 반환.
- **에러 처리**:
  - 잘못된 입력에 대해 HTTP 400 에러 반환.
  - 예상치 못한 내부 오류에 대해 HTTP 500 에러 반환.

---

### **image_generation_service.py**
`image_generation_service.py`는 Stability AI API를 활용하여 텍스트 기반 프롬프트로 이미지를 생성합니다:
- **이미지 생성 프로세스**:
  - Stability AI API에 텍스트 프롬프트를 전달.
  - 성공적으로 생성된 이미지를 로컬 디렉토리에 저장.
- **경로 반환**:
  - 로컬 저장 경로와 함께 URL 형태로 반환하여 클라이언트에서 이미지 접근 가능.
- **환경 변수 의존성**:
  - `STABILITY_API_KEY`: Stability AI API 호출을 위한 인증 키.
  - `IMAGE_FOLDER`: 생성된 이미지를 저장할 디렉토리 경로.

---