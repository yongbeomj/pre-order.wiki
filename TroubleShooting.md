## 동시성 문제 해결

### 테스트 시나리오
- 예약 구매 상품 A가 있으며, 초기 재고 수량은 10개이다.
- 상품 A는 특정 시간에 구매가 활성화 되며, 특정 시간에 몰려서 구매한다. (동시 접속 고객 수 : 10000명)
- 사전 테스트 진행 : 시나리오 실행 전 상품 재고 2개, 동시 접속 고객 10명 조건

<img src="https://www.notion.so/image/https%3A%2F%2Fprod-files-secure.s3.us-west-2.amazonaws.com%2F13307607-94e8-4639-b757-5509f1e05e95%2Fc2bf9d7f-f2ef-4caa-8555-1d4768d63938%2FUntitled.png?table=block&id=a28faacd-0254-4164-b3f2-87aa728746a7&spaceId=13307607-94e8-4639-b757-5509f1e05e95&width=2000&userId=820ad261-413f-4158-870b-573545483443&cache=v2" width="800" height="450"/>

### 문제 정의
시나리오에 따르면 결제 프로세스에 진입할 때 재고를 차감하고 고객이 변심하여 이탈하거나 결제 실패할 경우 재고를 추가해야 한다. 이 때, 여러 Thread가 동시에 접근하면서 결제 완료된 재고 수량이 실제 재고를 초과하는 문제가 발생했다.

### 사실 수집
사전 테스트 시, 결제 성공 기대값은 2건으로 예상했으나 실제로는 10건 모두 결제 성공 되었다.<br>

![image](https://github.com/yongbeomj/pre-order/assets/87436495/5789ae33-8129-47c2-9bfc-61906981b7ab)

### 원인 추론
여러 쓰레드가 하나의 자원에 동시에 접근 가능 <br>
하나의 쓰레드 작업이 완료되기 전 다른 쓰레드에서 접근하여 데이터 정합성 문제가 발생 (Race condition 발생) <br>

![제목 없는 다이어그램 drawio (1)](https://github.com/yongbeomj/pre-order/assets/87436495/bcf91481-22a5-47c4-93b8-366cae38b9f9)


### 조치 방안
동시성 이슈 해결 방안으로 여러 방법을 찾을 수 있었는데, 그 중 자바에서 해결할 수 있는 방법을 시도해보았다. `synchronized`, `volatile`, `Atomic.class` 키워드를 사용하는 방법이 있었다. 하지만 `volatile`는 쓰기 작업을 단일 쓰레드에서 진행할 경우만 안정성이 보장된다. 테스트를 생각했을 때 각 쓰레드 모두 재고에 접근해서 조회와 수정 작업을 하므로 `volatile`는 부적합하다고 생각했다.

**[문제 해결 1] - synchronized**

`synchronized`를 통해 하나의 쓰레드만 접근 가능하도록 하여 순차적으로 데이터에 접근할 수 있도록 한다.

```java
// 주문 생성
public synchronized Order createOrder(OrderCreateRequest request) {
	// 재고 부족 여부 확인
	validateOrder(request.getProductId(), request.getQuantity());

	// 재고 차감
	stockClient.decreaseStock(request.getProductId(), request.getQuantity());

	return orderRepository.save(request.toEntity());
}
```

사전 테스트 시 2건의 결제 성공 결과가 나왔고, 동시성 제어가 되고 있는 것을 확인했다. <br>
그러나 `synchronized`는 하나의 프로세스에서만 보장되어 서버가 2대 이상일 경우 원활하게 동작하지 않는다. 해당 프로젝트는 현재 재고 서버가 1개라 동시성 제어가 되고 있지만, 추후 Scale out을 통해 서버 확장을 한다면 `synchronized` 만으로 동시성 문제를 해결할 수 없다. 또한, Lock을 확보하지 못한 쓰레드는 Blocking 상태가 되어 비용이 많이 드는 단점이 있다.

**[문제 해결 2] - Atomic.class**

`Atomic.class`의 핵심은 `synchronized`와 달리 non-blocking 방식을 사용한다는 점이다. 즉, 하나의 쓰레드에서 값이 업데이트 되는 중에도 다른 쓰레드의 접근을 허용한다. 그러므로 `synchronized`보다 성능이 더 좋다.

