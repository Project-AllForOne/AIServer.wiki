### 2.4 **/process-image** (Image Processing Router)

- **역할**: 업로드된 이미지를 처리하여 이미지 설명과 감성적인 분석 결과를 반환합니다.
- **주요 기능**:
  - 이미지를 분석하여 기본적인 설명 생성.
  - GPT를 활용해 설명을 감성적이고 창의적인 방식으로 변환.
  - 이미지와 어울리는 향수 추천 텍스트 생성.
- **관련 코드**:
  - [코드 보기: image_processing_router.py](#image-processing-routerpy): 라우터 정의.
  - [코드 보기: image_processing_service.py](#image-processing-servicepy): 이미지 처리와 설명 생성 로직.

---

### **image_processing_router.py**
`image_processing_router.py`는 `/process-image` 라우터를 정의하며, 다음 주요 작업을 수행합니다:
- **FastAPI 라우터 구성**:
  - `UploadFile`을 통해 사용자가 업로드한 이미지 파일을 처리.
  - 이미지 데이터를 `ImageProcessingService`에 전달하여 분석 요청.
- **에러 처리**:
  - 이미지 파일이 없거나 유효하지 않을 경우 HTTP 400 에러 반환.
  - 내부 서버 오류 발생 시 HTTP 500 에러 반환.

---

### **image_processing_service.py**
`image_processing_service.py`는 업로드된 이미지를 처리하고 분석 결과를 생성합니다:
- **이미지 설명 생성**:
  - `BlipProcessor`와 `BlipForConditionalGeneration` 모델을 활용해 이미지를 분석하고 설명 생성.
- **감성 분석**:
  - GPT를 통해 생성된 이미지 설명을 감성적으로 변환하고 창의적인 추천 문구 추가.
- **결과 반환**:
  - 설명(description)과 감성(feeling)을 포함한 JSON 형태로 반환.

---
