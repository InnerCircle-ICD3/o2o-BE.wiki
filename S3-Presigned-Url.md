# 📦 S3 Presigned URL을 이용한 이미지 업로드 가이드 (React & Spring Boot)

## 🗺️ 전체 아키텍처 흐름

1. **프론트엔드**: 파일(들) 선택
2. **백엔드**: Presigned URL 발급 요청 (파일명/타입/폴더명 전달)
3. **백엔드**: S3 Presigned URL과 S3 Key 반환
4. **프론트엔드**: Presigned URL로 S3에 직접 파일 업로드
5. **프론트엔드**: S3 Key를 이미지 생성이 필요한 API에 string으로 포함하여 백엔드에 전달

```mermaid
sequenceDiagram
    participant FE as Frontend(React)
    participant BE as Backend(Spring Boot)
    participant S3 as AWS S3

    FE->>FE: 1. 파일(들) 선택
    FE->>BE: 2. Presigned URL 발급 요청 (파일명/타입/폴더명)
    BE-->>FE: 3. S3 Presigned URL, S3 Key 반환
    FE->>S3: 4. Presigned URL로 S3에 직접 파일 업로드
    FE->>BE: 5. 상품/매장 생성 API에 S3 Key(string) 포함하여 요청
    BE-->>FE: 상품/매장 생성 결과 응답

```

---

## 🛠️ 백엔드(Spring Boot) 구현

### Presigned URL 발급 API

#### 단일 Presigned URL 발급

```kotlin
@PostMapping("/presigned-url")
fun upload(@Valid @RequestBody uploadRequestDto: UploadRequestDto): UploadResponseDto =
    UploadResponseDto.from(
        fileUploadService.generatePreSignedUploadUrl(
            uploadRequestDto.fileName,
            uploadRequestDto.contentType,
            uploadRequestDto.folderPath
        )
    )
```

#### 다중 Presigned URL 발급

```kotlin
@PostMapping("/presigned-urls")
fun getPresignedUrls(@RequestBody uploadBatchRequestDto: UploadBatchRequestDto): List {
    return uploadBatchRequestDto.files.map { file ->
        UploadResponseDto.from(
            fileUploadService.generatePreSignedUploadUrl(
                file.fileName,
                file.contentType,
                file.folderPath
            )
        )
    }
}
```

### 요청/응답 DTO

```kotlin
data class UploadRequestDto(
    val fileName: String,
    val contentType: String,
    val folderPath: String
)

data class UploadBatchRequestDto(
    val files: List
)

data class UploadResponseDto(
    val preSignedUrl: String,
    val s3Key: String
)
```

---

## ⚛️ 프론트엔드(React) 연동 예시

### 1. Presigned URL 발급 요청

```javascript
const files = Array.from(fileInput.files);
const fileMetas = files.map(file => ({
  fileName: file.name,
  contentType: file.type,
  folderPath: "product" // or "store", "profile"
}));

const presignedRes = await fetch('/api/v1/image/presigned-urls', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ files: fileMetas })
});
const presignedUrls = await presignedRes.json(); // [{ preSignedUrl, s3Key }, ...]
```

### 2. S3에 직접 업로드

```javascript
await Promise.all(
  files.map((file, idx) =>
    fetch(presignedUrls[idx].preSignedUrl, {
      method: 'PUT',
      headers: { 'Content-Type': file.type },
      body: file
    })
  )
);
```

### 3. 상품/매장 생성 API 호출

```javascript
const s3Keys = presignedUrls.map(item => item.s3Key);
await fetch('/api/v1/products', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: '상품명',
    description: '설명',
    imageUrls: s3Keys // 여러 장일 경우
    // 기타 상품 데이터
  })
});
```

---

## 📝 예시 요청/응답

### Presigned URL 요청

```json
POST /api/v1/image/presigned-urls
{
  "files": [
    { "fileName": "샘플파일1.jpg", "contentType": "image/jpeg", "folderPath": "product" },
    { "fileName": "샘플파일2.png", "contentType": "image/png", "folderPath": "store" }
  ]
}
```

### Presigned URL 응답

```json
[
  {
    "preSignedUrl": "https://eatngo-app.s3.ap-northeast-2.amazonaws.com/store/샘플파일1.jpg?알고리즘=서명알고리즘&요청일시=YYYYMMDDTHHmmssZ&서명헤더=content-type%3Bhost&자격증명=액세스키/날짜/리전/서비스/요청유형&만료시간=600&서명=서명값",
    "s3Key": "product/샘플파일1.jpg"
  },
  {
    "preSignedUrl": "https://eatngo-app.s3.ap-northeast-2.amazonaws.com/store/샘플파일2.png?알고리즘=서명알고리즘&요청일시=YYYYMMDDTHHmmssZ&서명헤더=content-type%3Bhost&자격증명=액세스키/날짜/리전/서비스/요청유형&만료시간=600&서명=서명값",
    "s3Key": "store/샘플파일2.png"
  }
]
```

---

## ⚠️ 주의 및 참고 사항

- **Presigned URL은 파일 1개당 1개씩 발급**해야 하며, 여러 파일은 리스트로 요청/응답 처리
- **S3 Key**만 이미지 등록이 필요한(ex. 상품/매장 등록) API에 전달 (실제 이미지 URL은 백엔드에서 resolveImageUrl(key)로 변환해 응답)
- Presigned URL은 유효시간이 있으니(예: 10분) 그 안에 업로드해야 함

---

## 💡 FAQ

- **Q. 이미지 파일을 상품/매장을 등록할 때 생성 API에 바로 넣을 수 있나요?**  
  → 아니요. 반드시 S3에 먼저 업로드하고, 받은 s3Key를 imageUrl로 넣어야 합니다.

- **Q. S3 Key만 저장해도 되나요?**  
  → 네. 실제 URL은 백엔드에서 resolveImageUrl(key)로 변환해서 반환합니다.

---

## 🔗 참고자료

- [AWS 공식: Presigned URL 개념](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html)
- [Spring Cloud AWS 공식 문서](https://docs.awspring.io/spring-cloud-aws/docs/current/reference/html/index.html#parameter-store)
- [AWS Presigned URL Best Practices (PDF)](https://docs.aws.amazon.com/pdfs/prescriptive-guidance/latest/presigned-url-best-practices/presigned-url-best-practices.pdf)
- [React fetch로 S3 Presigned URL 업로드 예시](https://dev.to/sunil_yaduvanshi/uploading-files-to-s3-using-a-signed-url-ln1)