# 재고 실사 대조

## 도구 소개

같은 스냅샷의 시스템 재고와 확정 실사 수량을 창고·위치·품목·로트·단위별로 대조합니다.

## 입력 파일

역할별로 서로 다른 Excel 파일(`.xlsx`)을 선택하고, 각 파일의 첫 시트 1행에 아래 필수 열 이름을 넣습니다.

| 파일 | 필수 열 |
| --- | --- |
| 시스템 재고 | `snapshot_id`, `warehouse_id`, `location_id`, `sku`, `lot_id`, `uom`, `quantity` |
| 실사 수량(확정 내역) | `snapshot_id`, `warehouse_id`, `location_id`, `sku`, `lot_id`, `uom`, `quantity`, `count_id` |

앱의 **스냅샷 ID**에 두 파일의 `snapshot_id`와 같은 값을 입력합니다.
테스트 파일의 스냅샷 ID는 `DEMO-01`입니다.

### 열 설명

| 열 | 입력 데이터 |
| --- | --- |
| `snapshot_id` | 앱에 입력한 스냅샷 ID와 일치하는 재고 스냅샷 ID |
| `warehouse_id` | 창고 ID |
| `location_id` | 창고 내 보관 위치 ID |
| `sku` | 품목 코드 |
| `lot_id` | 로트 ID, 미지정 시 빈 값 |
| `uom` | 수량 단위 코드, 예시 `EA` 또는 `BOX` |
| `quantity` | 시스템 파일의 재고 수량 또는 실사 파일의 확정 실사 수량 |
| `count_id` | 확정 실사 파일에만 필요한 실사 행의 고유 ID |

## 실행 화면

![재고 실사 대조 EXE 시작 화면](./screenshot.png)
