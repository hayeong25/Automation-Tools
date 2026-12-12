# 장부 은행 대조

계좌와 통화별로 장부 거래와 은행 입출금을 대조해 금액과 거래일의 차이와 미결 거래를 확인합니다.

## 필요한 파일

장부 은행 대조.exe 사용 시, `장부 거래`, `은행 입출금` Excel 파일(`.xlsx`)이 필요합니다.
각 파일의 첫 시트 1행에 아래 표의 필수 열 이름을 입력합니다.

### 장부 거래.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 장부 거래 | `ledger_transaction_id`, `bank_account_id`, `currency_code`, `transaction_date`, `transaction_amount`, `transaction_reference` |

**샘플 엑셀 화면**

![장부 거래 샘플 엑셀 화면](https://github.com/user-attachments/assets/e6e019cf-7e35-4251-ae56-cd099ae2a247)

### 은행 입출금.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 은행 입출금 | `bank_transaction_id`, `bank_account_id`, `currency_code`, `transaction_date`, `transaction_amount`, `transaction_reference` |

**샘플 엑셀 화면**

![은행 입출금 샘플 엑셀 화면](https://github.com/user-attachments/assets/70b7ded6-af40-4632-9df6-63078743250a)

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `ledger_transaction_id` | 장부 거래 ID |
| `bank_transaction_id` | 은행 입출금 거래 ID |
| `bank_account_id` | 두 파일에 동일하게 사용하는 은행 계좌 ID |
| `currency_code` | 거래 통화 코드(`KRW`, `USD` 등) |
| `transaction_date` | 장부 거래일 또는 은행 입출금일 |
| `transaction_amount` | 거래 금액(입금은 양수, 출금은 음수) |
| `transaction_reference` | 같은 거래의 공통 참조값(예: 지급 번호, 없으면 공란) |

입금은 양수, 출금은 음수로 입력합니다.
앱의 **허용 일수**는 0~365일이며 기본값은 0일입니다.
샘플 파일은 허용 일수를 `1일`로 설정합니다.

## 실행 화면

2개 파일을 각각 업로드하고 **대조 실행**을 누릅니다.

대조가 끝나면 저장 창에서 결과 XLSX의 이름과 위치를 선택합니다.

![장부 은행 대조 EXE 시작 화면](https://github.com/user-attachments/assets/78f32eb8-76da-40f9-a992-70118a06cc8a)

**대조가 끝난 후의 저장 창 팝업**

![장부 은행 대조 결과 저장 창](https://github.com/user-attachments/assets/33bf636e-a994-4bcd-aec3-8d05583f7b70)

**결과 XLSX**

![장부 은행 대조 결과 XLSX 대조 결과 시트](https://github.com/user-attachments/assets/cdf68eb0-1b82-475a-8aa0-e6a8d4c3a238)
