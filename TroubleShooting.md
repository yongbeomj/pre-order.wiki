## 동시성 문제 해결

### 테스트 시나리오
- 예약 구매 상품 A가 있으며, 초기 재고 수량은 10개이다.
- 상품 A는 특정 시간에 구매가 활성화 되며, 특정 시간에 몰려서 구매한다. (예상 고객 수 : 10000명)

<img src="https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F13307607-94e8-4639-b757-5509f1e05e95%2Fc2bf9d7f-f2ef-4caa-8555-1d4768d63938%2FUntitled.png?table=block&id=a28faacd-0254-4164-b3f2-87aa728746a7&spaceId=13307607-94e8-4639-b757-5509f1e05e95&width=2000&userId=820ad261-413f-4158-870b-573545483443&cache=v2" width="800" height="450"/>

### 문제 상황
결제 프로세스에 진입하면 재고를 차감하고 고객이 변심하여 이탈하거나 결제 실패할 경우 재고를 추가해야 한다.<br>
이 때, 여러 Thread가 동시에 접근하면서 결제 완료된 재고 수량이 실제 재고를 초과하는 문제가 발생했다.

### 사실 수집

### 원인 추론

### 조치 방안