# TIM과 PWM

타이머의 입력 클럭을 PSC로 분주하고 CNT가 ARR까지 카운트한다. 일반적인 up-counting에서:
- f_counter = f_timer / (PSC + 1)
- f_update = f_counter / (ARR + 1)
- PWM mode 1, active high, edge-aligned 기준 duty = CCR / (ARR + 1)

예: 타이머 클럭 84MHz, PSC=83, ARR=999이면 1MHz 카운터와 1kHz PWM. CCR=500이면 50% duty. 실제 timer clock은 APB 분주 및 클럭 설정을 확인해야 한다.

PWM은 일정 주기의 HIGH 비율을 조절한다. 모터의 실제 속도는 전원, 부하, 드라이버 손실 등에 따라 달라져 duty와 정확히 비례하지 않는다.

TIM2/3/4를 사용한 실습에서는 채널 설정, AF 매핑, 타이머 비트 폭과 ARR 범위를 확인하는 것이 중요했다. STM32F411 TIM2/5는 32비트, TIM3/4는 16비트 타이머이다.

복습: PSC와 ARR의 +1 이유, CCR 역할, PWM 주파수와 duty가 각각 모터에 미치는 영향.
