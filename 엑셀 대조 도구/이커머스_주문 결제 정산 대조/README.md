# 주문 정산 대조

주문액과 결제 승인액, 승인 및 환불 내역과 정산액, 수수료 차감 후 정산액과 실제 입금액을 각각 대조합니다.

## 필요한 파일

주문 정산 대조.exe 사용 시, `주문 내역`, `결제 내역`, `정산 내역`, `입금 내역` Excel 파일(`.xlsx`)이 필요합니다.
각 파일의 첫 시트 1행에 아래 표의 필수 열 이름을 입력합니다.

### 주문 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 주문 내역 | `order_id`, `currency_code`, `ordered_amount` |

**샘플 엑셀 화면**

![주문 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/38e85321-79b2-43dc-8792-bb1633d2ab33)

### 결제 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 결제 내역 | `payment_event_id`, `order_id`, `currency_code`, `event_type`, `amount` |

**샘플 엑셀 화면**

![결제 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/c9024842-b0cc-4b0a-aaa3-c949f14f4080)

### 정산 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 정산 내역 | `settlement_line_id`, `payout_id`, `payment_event_id`, `currency_code`, `amount`, `fee` |

**샘플 엑셀 화면**

![정산 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/7afc780e-746c-4dbc-9d9f-f6979846ac03)

### 입금 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 입금 내역 | `deposit_id`, `payout_id`, `currency_code`, `amount` |

**샘플 엑셀 화면**

![입금 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/c5d0bd58-147a-469b-ba54-acf8c67b41d6)

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `order_id` | 주문과 결제 내역을 연결하는 주문 ID |
| `currency_code` | `KRW`, `USD` 등 영문 대문자 3자리 통화 코드 |
| `ordered_amount` | 0 이상의 주문 금액 |
| `payment_event_id` | 결제 승인 또는 환불을 정산과 연결하는 이벤트 ID |
| `event_type` | 결제 승인 `PAYMENT` 또는 환불 `REFUND` |
| `amount` | 결제는 승인과 환불 모두 양수, 정산은 승인 양수와 환불 음수, 실입금은 양수, 음수 또는 0 |
| `settlement_line_id` | 정산 내역 행 ID |
| `payout_id` | 정산과 입금을 연결하는 지급 묶음 ID |
| `fee` | 정산 수수료, 차감 시 양수, 환급 시 음수, 수수료가 없으면 0 |
| `deposit_id` | 입금 내역 행 ID |

## 실행 화면

4개 파일을 각각 업로드하고 **대조 실행**을 누릅니다.

대조가 끝나면 저장 창에서 결과 XLSX의 이름과 위치를 선택합니다.

![주문 정산 대조 EXE 시작 화면](https://github.com/user-attachments/assets/7edabbdd-c84c-47f9-817f-373fb2176dbf)

**대조가 끝난 후의 저장 창 팝업**

![주문 정산 대조 결과 저장 창](https://github.com/user-attachments/assets/b9e3be27-c2a5-4287-9ef3-e2a529583dc1)

**결과 XLSX**

![주문 정산 대조 결과 XLSX 대조 결과 시트](https://github.com/user-attachments/assets/e6d9bb21-170b-4abf-a82a-495ac1b8604a)
