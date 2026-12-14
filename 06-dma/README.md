# DMA

Direct Memory Access는 CPU가 데이터를 매번 복사하지 않고 DMA 컨트롤러가 메모리와 주변장치 간 데이터 이동을 수행하도록 하는 기능이다.

STM32F411에서는 DMA stream과 channel 선택, peripheral/memory 주소, 전송 길이, 증가 모드, 자료 폭, 방향을 설정한다. 실제 주변장치 요청과 stream/channel 매핑은 레퍼런스 매뉴얼의 DMA request mapping 표를 확인한다.

```mermaid
flowchart LR
 A[CPU: DMA 설정] --> B[DMA controller]
 C[주변장치 요청] --> B
 B --> D[메모리 / 주변장치 전송]
 D --> E[완료 / 오류 IRQ]
 E --> A
```

CPU 작업을 줄일 수 있지만 설정, 데이터 소유권, 완료 시점, 동시 접근은 여전히 관리해야 한다. 이 문서는 DMA 개념 복습이며 DMA를 적용한 프로젝트 성공 기록은 아니다.
