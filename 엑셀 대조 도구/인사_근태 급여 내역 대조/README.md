# 근태 급여 대조

## 도구 소개

사번과 급여기간별로 확정 근태와 급여에 반영된 정규·초과·결근 시간을 대조합니다.

## 입력 파일

역할별로 서로 다른 Excel 파일(`.xlsx`)을 선택하고, 각 파일의 첫 시트 1행에 아래 필수 열 이름을 넣습니다.

| 파일 | 필수 열 |
| --- | --- |
| 근태 내역(확정 기록) | `attendance_id`, `employee_id`, `period`, `work_date`, `regular_hours`, `overtime_hours`, `absence_hours` |
| 급여 내역(급여대장) | `payroll_id`, `employee_id`, `period`, `regular_hours`, `overtime_hours`, `absence_hours` |

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `attendance_id` | 근태 기록 한 행의 고유 ID |
| `employee_id` | 두 파일에서 동일하게 쓰는 사번 |
| `period` | 근태와 급여가 반영되는 대상 월(`YYYY-MM`) |
| `work_date` | 근태 기록의 실제 근무일 |
| `regular_hours` | 정규 근무 시간 |
| `overtime_hours` | 초과 근무 시간 |
| `absence_hours` | 결근 시간 |
| `payroll_id` | 급여대장 한 행의 고유 ID |

앱에서 **급여기간**을 체크하고 대조할 월을 선택합니다.
샘플 파일은 급여기간으로 `2026-01`을 선택합니다.

## 실행 화면

![근태 급여 대조 EXE 시작 화면](./screenshot.png)
