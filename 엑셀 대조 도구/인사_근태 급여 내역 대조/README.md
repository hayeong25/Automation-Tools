# 근태 급여 대조

사번과 급여기간별로 확정 근태와 급여에 반영된 정규 근무, 초과 근무 및 결근 시간을 대조합니다.

## 필요한 파일

근태 급여 대조.exe 사용 시, `근태 내역`, `급여 내역` Excel 파일(`.xlsx`)이 필요합니다.
각 파일의 첫 시트 1행에 아래 표의 필수 열 이름을 입력합니다.

### 근태 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 근태 내역(확정 기록) | `attendance_record_id`, `employee_id`, `payroll_period`, `work_date`, `regular_hours`, `overtime_hours`, `absence_hours` |

**샘플 엑셀 화면**

![근태 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/ea3b86ca-e178-477c-a123-55a2b4951420)

### 급여 내역.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 급여 내역(급여대장) | `payroll_record_id`, `employee_id`, `payroll_period`, `regular_hours`, `overtime_hours`, `absence_hours` |

**샘플 엑셀 화면**

![급여 내역 샘플 엑셀 화면](https://github.com/user-attachments/assets/cfa91d7e-4476-47d2-bf29-1c9a3937762d)

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `attendance_record_id` | 근태 내역 행 ID |
| `employee_id` | 두 파일에 동일하게 사용하는 직원 ID(사번) |
| `payroll_period` | 근태와 급여가 반영되는 대상 월(`YYYY-MM`) |
| `work_date` | 근태 기록의 실제 근무일 |
| `regular_hours` | 정규 근무 시간 |
| `overtime_hours` | 초과 근무 시간 |
| `absence_hours` | 결근 시간 |
| `payroll_record_id` | 급여대장 행 ID |

앱에서 **급여기간**을 체크하고 대조할 월을 선택합니다.
샘플 파일은 급여기간으로 `2026-11`을 선택합니다.

## 실행 화면

2개 파일을 각각 업로드하고 **대조 실행**을 누릅니다.

대조가 끝나면 저장 창에서 결과 XLSX의 이름과 위치를 선택합니다.

![근태 급여 대조 EXE 시작 화면](https://github.com/user-attachments/assets/13248ecc-4386-4bbd-ade4-96dcbb59e584)

**대조가 끝난 후의 저장 창 팝업**

![근태 급여 대조 결과 저장 창](https://github.com/user-attachments/assets/d978f01d-20fc-4902-854e-ee7af0314e23)

**결과 XLSX**

![근태 급여 대조 결과 XLSX 대조 결과 시트](https://github.com/user-attachments/assets/d29407bc-50a9-4294-a0ee-ca7e0ee7ef7e)
