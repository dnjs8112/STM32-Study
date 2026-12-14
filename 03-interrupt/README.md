# EXTI와 NVIC

버튼 입력을 계속 확인하는 polling과 달리, 인터럽트는 지정 이벤트가 발생했을 때 핸들러가 실행되는 방식이다.

```mermaid
flowchart LR
 A[GPIO 입력 변화] --> B[SYSCFG EXTICR 매핑]
 B --> C[EXTI edge / mask]
 C --> D[NVIC]
 D --> E[ISR]
 E --> F[플래그 기록 / pending clear]
 F --> G[메인 루프에서 처리]
```

EXTICR은 같은 핀 번호의 여러 GPIO 포트 중 EXTI에 연결할 포트를 선택한다. RTSR/FTSR은 rising/falling edge, IMR은 인터럽트 마스크이다. F411 EXTI PR은 해당 pending 비트에 1을 써서 지운다.

ISR에서는 가능한 짧게 처리한다. 버튼 바운스 때문에 실제 한 번 누른 입력이 여러 이벤트가 될 수 있다. 디바운스는 별도 설계가 필요하다.

Linux hard IRQ와 MCU ISR은 실행 환경은 다르지만 긴 작업을 피하고 후속 처리로 넘기는 설계 이유가 유사하다.
