# 구매채무 대조

발주 건의 품목별로 발주, 입고, 청구 수량과 단가를 대조하고 청구서의 세전 순액을 검증합니다.

## 필요한 파일

구매채무 대조.exe 사용 시, `발주서`, `입고 내역`, `청구서` Excel 파일(`.xlsx`)이 필요합니다.

### 발주서.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 발주서 | `supplier_id`, `purchase_order_id`, `purchase_order_line_id`, `item_code`, `unit_of_measure`, `currency_code`, `ordered_quantity`, `unit_price` |

**샘플 엑셀 화면**

![발주서 샘플 엑셀 화면](https://github.com/user-attachments/assets/473d4b06-d5f6-4ffd-b7f4-f2fc01bedbda)

### 입고 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 입고 내역 | `goods_receipt_line_id`, `supplier_id`, `purchase_order_id`, `purchase_order_line_id`, `item_code`, `unit_of_measure`, `received_quantity` |

**샘플 엑셀 화면**

![입고 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/045acb4e-42dc-4c35-bcf8-8ba62ca79c82)

### 청구서.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 청구서 | `invoice_line_id`, `supplier_id`, `purchase_order_id`, `purchase_order_line_id`, `item_code`, `unit_of_measure`, `currency_code`, `invoiced_quantity`, `unit_price`, `net_amount` |

**샘플 엑셀 화면**

![청구서 샘플 엑셀 화면](https://github.com/user-attachments/assets/55a0ca38-92de-484d-8f0b-0a6bc1b9cff5)

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `supplier_id` | 공급자 ID |
| `purchase_order_id` | 발주서 ID |
| `purchase_order_line_id` | 발주서 내 품목 행 ID |
| `item_code` | 품목 코드 |
| `unit_of_measure` | 수량 단위 코드 |
| `currency_code` | 발주 또는 청구 금액의 통화 코드 |
| `goods_receipt_line_id` | 입고 내역 행 ID |
| `invoice_line_id` | 청구서 행 ID |
| `ordered_quantity` | 발주서에 기재된 발주 수량 |
| `received_quantity` | 입고 기록에 기재된 입고 수량 |
| `invoiced_quantity` | 청구서에 기재된 청구 수량 |
| `unit_price` | 발주서 또는 청구서에 기재된 단위당 금액 |
| `net_amount` | 청구서 행에 기재된 세전 순액 |

## 실행 화면

3개 파일을 각각 업로드 하고 **대조 실행**을 누릅니다.

대조가 끝나면 저장 창에서 결과 XLSX의 이름과 위치를 선택합니다.

![구매채무 대조 EXE 시작 화면](https://github.com/user-attachments/assets/1a2d7575-bcf1-4b93-bbc8-bfb9d32f7d59)

**대조가 끝난 후의 저장 창 팝업**

![구매채무 대조 결과 저장 창](https://github.com/user-attachments/assets/d06d6649-8296-4b97-84a1-e2b6d7ce4929)

**결과 XLSX**

![구매채무 대조 결과 XLSX 대조 결과 시트](https://github.com/user-attachments/assets/9362658e-8b62-4078-b6bc-dba86d54b310)
