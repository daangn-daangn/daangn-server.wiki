## 카카오 로그인 API 

- 프로젝트를 진행하며 API Server쪽에서 필요한 카카오 로그인 API 내용을 정리

### [사용자 정보 받아오기](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#req-user-info)

- 현재 로그인한 사용자의 정보를 불러옴
  - Client로부터 `accessToken`을 받아 사용자 정보를 조회할 때 사용
- 사용자 정보 조회 시 `프로필 사진`은 `필수 동의 항목`

| Name                     | Description                                                                                        |
|--------------------------|----------------------------------------------------------------------------------------------------|
| properties.profile_image | 서비스에서 쓰이는 사용자 프로필 사진 URL 기본 값은 앱연결시의 카카오계정 프로필 사진 URL(640* 640) |



### [로그아웃](https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api#logout)

- 아직 미적용