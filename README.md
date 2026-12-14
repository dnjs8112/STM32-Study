# STM32 Study

STM32F411 / NUCLEO-F411RE 기반 bare-metal C 학습 기록.

| 학습 주제 | 문서 |
|---|---|
| 레지스터와 GPIO | [GPIO](01-gpio/README.md) |
| USART 통신 | [UART](02-uart/README.md) |
| 외부 인터럽트 | [EXTI](03-interrupt/README.md) |
| 타이머와 PWM | [Timer / PWM](04-timer-pwm/README.md) |
| 모터 제어 | [DC Motor](05-motor/README.md) |
| DMA | [DMA](06-dma/README.md) |
| 빌드 및 오류 기록 | [학습 기록](LEARNING_LOG.md) |

```mermaid
flowchart LR
 A[C 코드] --> B[레지스터 접근]
 B --> C[GPIO / USART / TIM]
 C --> D[LED / 버튼 / 모터]
 D --> E[EXTI / NVIC]
 E --> A
```

2026년 11월 학습 질문을 기반으로 일반화한 복습 노트. 교육기관의 원본 예제 코드는 포함하지 않는다. 코드 조각은 설명용이며 별도 실행 검증이 필요하다.
