# GPIO와 레지스터

## 핵심 흐름
RCC로 주변장치 클럭 활성화 → MODER로 핀 모드 선택 → OTYPER/PUPDR 등 전기적 설정 → ODR/BSRR로 출력, IDR로 입력.

STM32F411의 GPIOA base는 0x40020000이다. MODER는 핀당 2비트, ODR과 IDR은 핀당 1비트를 사용한다. PA5 출력 모드의 개념 예:

```c
GPIOA->MODER &= ~(3U << (5 * 2));
GPIOA->MODER |=  (1U << (5 * 2));
GPIOA->BSRR = (1U << 5);
```

먼저 GPIOA 클럭이 활성화되어 있어야 한다. BSRR 상위 16비트는 reset, 하위 16비트는 set에 사용한다. ODR read-modify-write는 동시 접근 시 주의한다.

| 레지스터 | 역할 |
|---|---|
| MODER | 입력, 출력, AF, 아날로그 |
| OTYPER | Push-pull / Open-drain |
| PUPDR | Pull-up / Pull-down |
| IDR | 실제 입력 상태 |
| ODR / BSRR | 출력 상태 / 비트 set-reset |
| AFRL / AFRH | Alternate Function 선택 |

Linux RP1의 IO/RIO/PADS와는 목적상 유사한 부분이 있지만 레지스터 배치와 제어 방식은 다르다.

참고: [STM32F411 제품 문서](https://www.st.com/en/microcontrollers-microprocessors/stm32f411.html)
