# 재고 실사 대조

같은 스냅샷의 시스템 재고와 확정 실사 수량을 창고, 위치, 품목, 로트, 단위를 기준으로 대조합니다.

## 필요한 파일

재고 실사 대조.exe 사용 시, `시스템 재고`, `실사 수량` Excel 파일(`.xlsx`)이 필요합니다.
각 파일의 첫 시트 1행에 아래 표의 필수 열 이름을 입력합니다.

### 시스템 재고.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 시스템 재고 | `inventory_snapshot_id`, `warehouse_id`, `storage_location_id`, `item_code`, `lot_id`, `unit_of_measure`, `quantity` |

**샘플 엑셀 화면**

![시스템 재고 샘플 엑셀 화면](https://github.com/user-attachments/assets/57779ac6-65d7-47ef-86d1-339d6debac06)

### 실사 수량.xlsx

| 파일 | 필수 열 |
| --- | --- |
| 실사 수량(확정 내역) | `inventory_snapshot_id`, `warehouse_id`, `storage_location_id`, `item_code`, `lot_id`, `unit_of_measure`, `quantity`, `stocktake_line_id` |

**샘플 엑셀 화면**

![실사 수량 샘플 엑셀 화면](https://github.com/user-attachments/assets/0c65f696-b062-41ec-abef-4721ca78a122)

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `inventory_snapshot_id` | 두 파일과 앱에 동일하게 사용하는 재고 스냅샷 ID |
| `warehouse_id` | 창고 ID |
| `storage_location_id` | 창고 내 보관 위치 ID |
| `item_code` | 품목 코드 |
| `lot_id` | 로트 ID, 미지정 시 빈 값 |
| `unit_of_measure` | 수량 단위 코드, 예시 `EA` 또는 `BOX` |
| `quantity` | 시스템 파일의 재고 수량 또는 실사 파일의 확정 실사 수량 |
| `stocktake_line_id` | 확정 실사 내역 행의 고유 ID |

앱의 **스냅샷 ID**에 두 파일의 `inventory_snapshot_id`와 같은 값을 입력합니다.
테스트 파일의 스냅샷 ID는 `STOCKTAKE-2026-11-30-ICN`입니다.

## 실행 화면

2개 파일을 각각 업로드하고 **대조 실행**을 누릅니다.

대조가 끝나면 저장 창에서 결과 XLSX의 이름과 위치를 선택합니다.

![재고 실사 대조 EXE 시작 화면](https://github.com/user-attachments/assets/5f428588-52e9-48f4-bff4-c0b7d81a411a)

**대조가 끝난 후의 저장 창 팝업**

![재고 실사 대조 결과 저장 창](https://github.com/user-attachments/assets/b10ce502-7633-4b97-9afb-712d39bacaf9)

**결과 XLSX**

![재고 실사 대조 결과 XLSX 대조 결과 시트](https://github.com/user-attachments/assets/356d9805-b047-4de0-aa3a-56985c3c05b2)
