# 주문 정산 대조

## 도구 소개

주문액과 결제 승인액, 승인·환불과 정산액, 수수료 차감 후 정산액과 실제 입금액을 대조합니다.

## 입력 파일

역할별로 서로 다른 Excel 파일(`.xlsx`)을 선택하고, 각 파일의 첫 시트 1행에 아래 필수 열 이름을 넣습니다.

| 파일 | 필수 열 |
| --- | --- |
| 주문 내역 | `order_id`, `currency`, `ordered_amount` |
| 결제 내역 | `payment_event_id`, `order_id`, `currency`, `event_type`, `amount` |
| 정산 내역 | `settlement_line_id`, `payout_id`, `payment_event_id`, `currency`, `amount`, `fee` |
| 입금 내역 | `deposit_id`, `payout_id`, `currency`, `amount` |

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `order_id` | 주문과 결제 이벤트를 연결하는 주문 식별자 |
| `currency` | `KRW`, `USD` 등 영문 대문자 3자리 통화 코드 |
| `ordered_amount` | 0 이상의 주문 금액 |
| `payment_event_id` | 결제 승인 또는 환불을 정산 행과 연결하는 이벤트 식별자 |
| `event_type` | 결제 승인 `PAYMENT` 또는 환불 `REFUND` |
| `amount` | 결제는 승인과 환불 모두 양수, 정산은 승인 양수와 환불 음수, 실입금은 양수, 음수 또는 0 |
| `settlement_line_id` | 개별 정산 행 식별자 |
| `payout_id` | 정산 행과 실입금을 연결하는 지급 묶음 식별자 |
| `fee` | 정산 수수료, 차감 시 양수, 환급 시 음수, 수수료가 없으면 0 |
| `deposit_id` | 개별 실입금 행 식별자 |

## 실행 화면

![주문 정산 대조 EXE 시작 화면](./screenshot.png)
