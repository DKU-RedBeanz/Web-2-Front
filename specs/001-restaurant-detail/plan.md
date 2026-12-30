# 식당 상세 화면 연동 계획

[App.tsx](../../src/App.tsx)에 `/restaurants/:restaurantId` 경로가 있다. [RestaurantDetailPage.tsx](../../src/pages/user/restaurant/RestaurantDetailPage.tsx)는 현재 모든 ID에 고정된 ‘정든식당’ 정보를 보여준다. 실제 API 연결은 아직 남아 있다.

## 구현 순서

1. **FR-001** 기존 경로에서 `useParams`로 ID를 읽고 Axios로 [백엔드 상세 조회 API](https://github.com/DKU-RedBeanz/Web-2-Back/blob/f37b0ae3aa5a8b04e1e48736b89f97d0d11b49ee/specs/001-restaurant-detail/plan.md)를 호출한다. 로컬에서는 [Vite 설정](../../vite.config.ts)에 `/api` 프록시를 추가해 실행 중인 백엔드로 전달한다.
2. **FR-001, FR-002** 요청을 시작하면 이전 데이터를 비우고 로딩 문구를 표시한다. ID가 바뀌면 이전 요청을 취소하고 최신 응답의 `name`, `address`만 표시한다. [팀 원칙](../../.specify/memory/constitution.md)에 따라 샘플 평점이나 메뉴 등은 숨긴다.
3. **FR-003** 404와 그 밖의 요청 실패를 구분해 [명세](spec.md)의 안내 문구만 표시한다. 취소한 요청의 오류는 무시한다.

## 확인 방법

실제 DB의 식당 두 곳과 존재하지 않는 ID 하나를 사용한다. 브라우저에서 상세 주소를 바꿔 보고, 느린 네트워크와 연결 실패도 재현한다. [작업 목록](tasks.md)에 따라 화면과 응답을 대조한다.
