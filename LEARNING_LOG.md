# STM32 학습 및 시행착오

2026년 11월 질문과 실습 내용을 일반화하여 기록한다.

| 주제 | 학습 내용 / 점검 |
|---|---|
| GPIO | MODER/OTYPER/ODR, PA5 출력, 비트 마스크 |
| 빌드 | make clean → make → make run (해당 교육 Makefile 기준) |
| UART | USART2 명령 입력, S/F/R 상태 기억 |
| 모터 | 방향 전환 전 정지 및 지연, GPIO 비트 오류 확인 |
| TIM / PWM | ARR 범위와 채널, AF, duty |
| EXTI | 버튼 인터럽트, pending 처리 |
| DMA | stream/channel, CPU와 데이터 이동 분리 |

복습할 때는 함수 이름보다 RCC → GPIO AF/모드 → 주변장치 설정 → 상태 플래그/인터럽트 → 실제 하드웨어 흐름을 먼저 그린다.

원본 실습 파일 전체를 복원한 것은 아니다. 특정 코드와 배선은 다시 확인한다.
