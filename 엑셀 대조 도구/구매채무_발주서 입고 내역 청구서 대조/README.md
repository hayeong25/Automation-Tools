# 구매채무 대조

## 도구 소개

발주 건의 품목별 발주·입고·청구 수량과 단가를 대조하고 청구 세전 순액을 검증합니다.

## 입력 파일

역할별로 서로 다른 Excel 파일(`.xlsx`)을 선택하고, 각 파일의 첫 시트 1행에 아래 필수 열 이름을 넣습니다.

| 파일 | 필수 열 |
| --- | --- |
| 발주서 | `vendor_id`, `po_id`, `line_id`, `sku`, `uom`, `currency`, `ordered_qty`, `unit_price` |
| 입고 내역 | `receipt_line_id`, `vendor_id`, `po_id`, `line_id`, `sku`, `uom`, `received_qty` |
| 청구서 | `invoice_line_id`, `vendor_id`, `po_id`, `line_id`, `sku`, `uom`, `currency`, `billed_qty`, `unit_price`, `net_amount` |

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `vendor_id` | 공급사 식별자 |
| `po_id` | 발주서 식별자 |
| `line_id` | 발주서 내 품목 행 식별자 |
| `sku` | 품목 코드 |
| `uom` | 수량 단위 코드 |
| `currency` | 발주 또는 청구 금액의 통화 코드 |
| `receipt_line_id` | 입고 기록 행의 고유 식별자 |
| `invoice_line_id` | 청구서 행의 고유 식별자 |
| `ordered_qty` | 발주서에 기재된 발주 수량 |
| `received_qty` | 입고 기록에 기재된 입고 수량 |
| `billed_qty` | 청구서에 기재된 청구 수량 |
| `unit_price` | 발주서 또는 청구서에 기재된 단위당 금액 |
| `net_amount` | 청구서 행에 기재된 세전 순액 |

## 실행 화면

![구매채무 대조 EXE 시작 화면](./screenshot.png)
