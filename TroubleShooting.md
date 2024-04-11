## 동시성 문제 해결

### 테스트 시나리오
- 예약 구매 상품 A가 있으며, 초기 재고 수량은 10개이다.
- 상품 A는 특정 시간에 구매가 활성화 되며, 특정 시간에 몰려서 구매한다. (동시 접속 고객 수 : 10000명)

#### 사전 테스트
- 목적 : 동시성 이슈 해결 여부 확인
- 시나리오 조건으로 실행 시 시간이 오래 걸려 샘플 사이즈 축소 실행
- 조건 : 상품 재고 2개, 동시 접속 고객 수 10명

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
동시성 이슈 해결 방안으로 아래의 방법을 찾을 수 있었다.
> 1. synchronized <br>
> 2. DB Lock <br>
> 3. Redis 분산락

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
그러나 `synchronized`는 해결책이 될 수 없다고 생각했다. 해당 프로젝트는 현재 재고 서버가 1개라 동시성 제어가 되고 있지만, 추후 Scale out을 통해 서버 확장을 한다면 `synchronized` 만으로 동시성 문제를 해결할 수 없다. 또한, Lock을 확보하지 못한 쓰레드는 Blocking 상태가 되어 비용이 많이 드는 단점이 있다.

**[문제 해결 2] - DB Lock**

DB Lock 중 `낙관적 락(Optimistic Lock)`과 `비관적 락(Pessimistic Lock)` 2가지를 생각했다. 그러나 둘 다 해결책은 될 수 없었다.<br>
먼저 낙관적 락은 버전 충돌이 발생했을 경우 별도 로직을 통해 롤백 처리를 해줘야 한다. 해당 프로젝트는 재고 관리 과정에서 트랜잭션 충돌이 빈번하게 발생하므로 낙관적 락은 적절하지 않다고 생각했다. <br>
그리고 비관적 락 또한 적절하지 않았다. MSA 환경에서 분산 DB를 사용하기 때문에 하나의 DB만 동시성 문제를 해결할 수 있는 DB Lock 방식은 해당 프로젝트에서 해결 방법이 될 수 없었다.

**[문제 해결 3] - Redis 분산락**

해당 프로젝트에서는 이미 Redis를 사용하고 있었다. 단지 Lock을 위해서 Redis를 운영하기에는 선택이 비합리적일 수도 있었겠지만, 그게 아니므로 Redis를 이용한 분산락 방식으로 동시성 제어를 할 수 있는데 

Redisson vs Lettuce
Lettuce는 setnx, setex 명령어를 이용해 지속적으로 락이 해제되었는지 확인하는 스핀락 방식이다.