# Vue3 + AUIGrid에서 10분 단위 생산실적 동적 컬럼 만들기

## 분류

- 문서 유형: 개발 문서
- 업무 분류: 생산실적 / 생산 모니터링
- 기술 분류: Vue3 / JavaScript / AUIGrid
- 핵심 개념: 동적 컬럼 / 시간 계산 / 데이터 바인딩

---

# 무엇을 하는 기능인가?

MES에서는 생산실적을 시간대별로 보여주는 화면이 있다.

예를 들어 생산수량을 10분 단위로 집계하면 다음과 같다.

```text
08:00~08:10    12
08:10~08:20    15
08:20~08:30    11
```

그런데 생산 시작시간이 항상 08:00이라고 정해져 있는 것은 아니다.

서버에서 기준 시작시간을

```text
08:00
```

으로 내려줄 수도 있고,

```text
20:00
```

으로 내려줄 수도 있다.

따라서 프론트에서 시간을 고정하지 않고

**서버의 시작시간을 기준으로 AUIGrid 컬럼을 동적으로 만들어야 한다.**

전체 흐름은 다음과 같다.

```text
Vue 화면 조회
    ↓
API 호출
    ↓
생산실적 조회
    ↓
기준 시작시간 확인
    ↓
10분 단위 ColumnLayout 생성
    ↓
AUIGrid.changeColumnLayout()
    ↓
AUIGrid.setGridData()
    ↓
Grid 표시
```

---

# 코드/로직 분석

## 1. 어떤 조건을 확인하는가?

먼저 API에서 조회한 데이터가 존재하는지 확인한다.

```javascript
if (!rows || rows.length === 0) {
  AUIGrid.setGridData(gridId, []);
  return;
}
```

데이터가 없다면 동적 컬럼을 만들 필요가 없다.

기존 Grid 데이터만 비우고 처리를 종료한다.

데이터가 있다면 첫 번째 데이터에서 기준 시작시간을 확인한다.

```javascript
const baseStartTime = rows[0].BASESTARTTIME;
```

예를 들어 다음과 같은 값이다.

```text
2026-10-22 08:00:00
```

여기서 필요한 것은

```text
08:00
```

이다.

---

## 2. 어떤 데이터를 조회하는가?

서버에서는 생산라인별 생산실적을 조회한다고 가정한다.

예를 들면 다음과 같은 구조다.

```json
[
  {
    "LINEID": "LINE_A",
    "LINENAME": "A라인",
    "BASESTARTTIME": "2026-10-22 08:00:00",
    "SLOT_000": 12,
    "SLOT_001": 15,
    "SLOT_002": 11
  },
  {
    "LINEID": "LINE_B",
    "LINENAME": "B라인",
    "BASESTARTTIME": "2026-10-22 08:00:00",
    "SLOT_000": 10,
    "SLOT_001": 13,
    "SLOT_002": 14
  }
]
```

여기서

```text
LINEID
LINENAME
```

은 고정 데이터다.

반면

```text
SLOT_000
SLOT_001
SLOT_002
...
SLOT_143
```

은 시간대별 생산실적이다.

하루는 24시간이고 1시간은 60분이다.

```text
24 × 60
= 1440분
```

10분 단위로 나누면

```text
1440 ÷ 10
= 144개
```

가 된다.

따라서 하루 전체를 10분 단위로 표현하면

```text
SLOT_000
~
SLOT_143
```

총 144개의 구간을 사용할 수 있다.

---

## 3. 어떤 처리를 하는가?

### 3-1. AUIGrid 최초 생성

Vue3에서는 화면이 생성된 이후 Grid를 초기화해야 한다.

예를 들어 `onMounted()`에서 AUIGrid를 생성할 수 있다.

```javascript
import { onMounted } from "vue";

const gridId = "productionGrid";

const columnLayout = [
  {
    dataField: "LINEID",
    headerText: "라인ID",
    width: 120,
  },
  {
    dataField: "LINENAME",
    headerText: "라인명",
    width: 150,
  },
];

const gridProps = {
  editable: false,
};

onMounted(() => {
  AUIGrid.create(
    gridId,
    columnLayout,
    gridProps
  );
});
```

여기서 역할을 구분해야 한다.

```text
onMounted()
→ Vue3 생명주기

AUIGrid.create()
→ AUIGrid 생성
```

`onMounted()`가 AUIGrid 기능인 것은 아니다.

Vue 화면이 DOM에 연결된 이후
AUIGrid를 생성하기 위해 사용하는 것이다.

---

### 3-2. 조회 버튼을 누른다

사용자가 조회 버튼을 누르면 API를 호출한다.

```javascript
async function search() {
  const response =
    await fetch("/api/production-result");

  const rows =
    await response.json();

  if (!rows || rows.length === 0) {
    AUIGrid.setGridData(gridId, []);
    return;
  }

  const newColumnLayout =
    makeTimeColumns(
      rows[0].BASESTARTTIME
    );

  AUIGrid.changeColumnLayout(
    gridId,
    newColumnLayout
  );

  AUIGrid.setGridData(
    gridId,
    rows
  );
}
```

처리 순서는 다음과 같다.

```text
API 호출
 ↓
rows 조회
 ↓
BASESTARTTIME 확인
 ↓
makeTimeColumns()
 ↓
새로운 ColumnLayout 생성
 ↓
changeColumnLayout()
 ↓
setGridData()
```

---

### 3-3. 시작시간을 분으로 변환한다

예를 들어 시작시간이

```text
08:30
```

이라고 하자.

이를 분으로 변경하면

```text
8 × 60 + 30
= 510
```

이 된다.

코드에서는 다음과 같이 계산할 수 있다.

```javascript
const [hour, minute] =
  String(baseStartTime)
    .substring(11, 16)
    .split(":")
    .map(Number);

const baseMinutes =
  hour * 60 + minute;
```

이렇게 하면 시간 계산을 단순하게 만들 수 있다.

---

### 3-4. 10분씩 증가시킨다

이제 반복문을 사용해서 144개의 시간 구간을 만든다.

```javascript
for (let i = 0; i < 144; i++) {
  const start =
    (baseMinutes + i * 10) % 1440;

  const end =
    (start + 10) % 1440;
}
```

예를 들어 시작시간이 08:00이면

```text
i = 0
08:00~08:10

i = 1
08:10~08:20

i = 2
08:20~08:30
```

형태로 증가한다.

---

### 3-5. 자정을 넘어가는 시간 처리

생산 시작시간이

```text
23:50
```

이라고 해보자.

10분 뒤는

```text
24:00
```

이 아니라

```text
00:00
```

이다.

그래서 `% 1440`을 사용한다.

```javascript
const end =
  (start + 10) % 1440;
```

하루 전체가 1440분이기 때문이다.

```text
23:50
= 1430분

1430 + 10
= 1440

1440 % 1440
= 0

0분
= 00:00
```

따라서

```text
23:50~00:00
```

으로 정상적으로 표현할 수 있다.

단, 이 방식은 **시각 표시**를 위한 계산이다.

실제 날짜까지 관리해야 한다면

```text
2026-10-22 23:50
→
2026-10-23 00:00
```

처럼 날짜 변경도 별도로 고려해야 한다.

---

### 3-6. AUIGrid ColumnLayout을 만든다

시간을 계산했다면 AUIGrid 컬럼으로 만든다.

```javascript
columns.push({
  dataField:
    `SLOT_${String(i).padStart(3, "0")}`,

  headerText:
    `${startHour}:${startMinute}` +
    `~${endHour}:${endMinute}`,

  dataType: "numeric",

  width: 100,
});
```

예를 들어 첫 번째 컬럼은 다음과 같이 만들어질 수 있다.

```javascript
{
  dataField: "SLOT_000",
  headerText: "08:00~08:10",
  dataType: "numeric",
  width: 100
}
```

여기서 중요한 것은

```text
dataField
```

와

```text
headerText
```

의 차이다.

`dataField`는 실제 조회 데이터의 키다.

```text
SLOT_000
```

반면 `headerText`는 사용자가 화면에서 보는 값이다.

```text
08:00~08:10
```

즉

```text
서버 데이터

SLOT_000 = 12
```

가

```text
Grid

08:00~08:10
12
```

처럼 표시되는 것이다.

---

### 3-7. 전체 동적 컬럼 함수

전체 함수는 다음과 같이 만들 수 있다.

```javascript
function makeTimeColumns(baseStartTime) {
  const columns = [
    {
      dataField: "LINEID",
      headerText: "라인ID",
      width: 120,
    },
    {
      dataField: "LINENAME",
      headerText: "라인명",
      width: 150,
    },
  ];

  const [hour, minute] =
    String(baseStartTime)
      .substring(11, 16)
      .split(":")
      .map(Number);

  const baseMinutes =
    hour * 60 + minute;

  for (let i = 0; i < 144; i++) {
    const start =
      (baseMinutes + i * 10) % 1440;

    const end =
      (start + 10) % 1440;

    const startHour =
      String(Math.floor(start / 60))
        .padStart(2, "0");

    const startMinute =
      String(start % 60)
        .padStart(2, "0");

    const endHour =
      String(Math.floor(end / 60))
        .padStart(2, "0");

    const endMinute =
      String(end % 60)
        .padStart(2, "0");

    columns.push({
      dataField:
        `SLOT_${String(i).padStart(3, "0")}`,

      headerText:
        `${startHour}:${startMinute}` +
        `~${endHour}:${endMinute}`,

      dataType: "numeric",

      width: 100,
    });
  }

  return columns;
}
```

---

### 3-8. AUIGrid에 새로운 컬럼 적용

만들어진 ColumnLayout을 Grid에 적용한다.

```javascript
AUIGrid.changeColumnLayout(
  gridId,
  newColumnLayout
);
```

여기서 중요한 점은

`changeColumnLayout()`은 데이터를 변경하는 것이 아니라
**Grid의 컬럼 구조를 변경하는 역할**이라는 것이다.

```text
기존

라인ID | 라인명
```

에서

```text
라인ID
| 라인명
| 08:00~08:10
| 08:10~08:20
| 08:20~08:30
| ...
```

형태로 변경된다.

---

### 3-9. 데이터를 Grid에 넣는다

마지막으로 조회 결과를 AUIGrid에 설정한다.

```javascript
AUIGrid.setGridData(
  gridId,
  rows
);
```

이제 AUIGrid는

```text
ColumnLayout
+
조회 데이터
```

를 연결한다.

예를 들어

```text
Column

dataField = SLOT_000
```

과

```text
Data

SLOT_000 = 12
```

가 연결되어

```text
08:00~08:10

12
```

로 표시된다.

---

## 4. 최종 결과가 무엇인가?

서버의 기준 시작시간이

```text
08:00
```

이라면 Grid는 다음과 같이 만들어진다.

```text
라인 | 08:00~08:10 | 08:10~08:20 | 08:20~08:30
-------------------------------------------------
A라인 |      12      |      15      |      11
B라인 |      10      |      13      |      14
```

기준 시작시간이

```text
20:00
```

으로 변경되면 같은 SLOT 데이터 구조를 사용하면서
헤더는 다음과 같이 변경할 수 있다.

```text
라인 | 20:00~20:10 | 20:10~20:20 | 20:20~20:30
-------------------------------------------------
A라인 |      12      |      15      |      11
B라인 |      10      |      13      |      14
```

즉 데이터 필드는 그대로 유지하면서
조회 결과의 시작시간에 따라 화면의 시간 표현을 변경하는 것이다.

---

# 사용한 기술과 생명주기의 관계

Vue3와 AUIGrid의 역할을 구분하는 것이 중요하다.

```text
Vue3
onMounted()
    ↓
화면 DOM 생성 완료
    ↓
AUIGrid.create()
    ↓
Grid 생성
```

이후 사용자가 조회하면

```text
search()
    ↓
API 조회
    ↓
동적 컬럼 생성
    ↓
AUIGrid.changeColumnLayout()
    ↓
AUIGrid.setGridData()
```

즉 `onMounted()`는 Vue3 생명주기이고,

```text
create()
changeColumnLayout()
setGridData()
```

는 AUIGrid에서 사용하는 API다.

두 개념을 같은 것으로 생각하면 안 된다.

---

# 최종 처리 흐름

전체 흐름을 다시 정리하면 다음과 같다.

```text
Vue 화면 진입
        ↓
onMounted()
        ↓
AUIGrid.create()
        ↓
Grid 최초 생성
        ↓
사용자 조회 버튼 클릭
        ↓
API 호출
        ↓
생산실적 데이터 수신
        ↓
BASESTARTTIME 확인
        ↓
시간 → 분 변환
        ↓
10분 단위 144개 구간 계산
        ↓
AUIGrid ColumnLayout 생성
        ↓
AUIGrid.changeColumnLayout()
        ↓
AUIGrid.setGridData()
        ↓
생산실적 표시
```

---

# 데이터 조회, 저장, 수정 처리 방식

이번 기능은 데이터를 저장하거나 수정하는 기능이 아니다.

주요 목적은 **조회 데이터를 화면에 표현하는 것**이다.

```text
DB
 ↓
Backend
 ↓
API
 ↓
Vue
 ↓
rows
 ↓
AUIGrid
```

Vue에서는 조회 결과 자체를 변경하기보다

```text
BASESTARTTIME
```

을 이용해서 AUIGrid의 화면 구조를 만든다.

즉

```text
실제 데이터
→ SLOT_000, SLOT_001 ...

화면 표현
→ 08:00~08:10, 08:10~08:20 ...
```

처럼 데이터와 화면 표현을 분리해서 생각하는 것이 중요하다.

---

# MES 업무 관점

이 기능은 단순히 Grid 헤더를 예쁘게 만드는 기능이 아니다.

실제 목적은

**생산실적이 언제 발생했는지 시간대별로 확인하는 것**

이다.

예를 들어 생산관리 담당자는 다음과 같은 내용을 확인할 수 있다.

```text
08:00~08:10
생산량 12

08:10~08:20
생산량 15

08:20~08:30
생산량 11
```

이를 통해

- 어느 시간대에 생산량이 감소했는가?
- 특정 시간에 생산이 중단됐는가?
- 라인별 생산량 차이가 있는가?
- 계획 대비 실제 생산량이 어떤가?

등을 확인할 수 있다.

따라서 개발자는 단순히

```text
SLOT_000
```

이라는 컬럼만 보는 것이 아니라

```text
SLOT_000
=
특정 10분 구간의 생산실적
```

이라는 업무 의미까지 이해하는 것이 좋다.

---

# 오류 원인

## 시작시간을 프론트에서 고정한 경우

예를 들어 다음처럼 작성하면 문제가 생길 수 있다.

```javascript
const startHour = 8;
```

서버의 실제 시작시간이 20:00이라면

실제 데이터와 Grid 헤더의 시간이 달라진다.

---

## SLOT 순서와 시간 순서가 맞지 않는 경우

```text
SLOT_000
SLOT_001
SLOT_002
```

는 반드시

```text
첫 번째 시간
두 번째 시간
세 번째 시간
```

과 같은 순서로 연결되어야 한다.

---

## 자정 처리를 하지 않은 경우

23:50 다음 시간이

```text
24:00
```

으로 표시되면 잘못된 시간 표현이 된다.

```text
23:50~00:00
```

처럼 처리해야 한다.

---

## 조회 결과가 없는데 기존 데이터가 남아 있는 경우

새로운 조회 결과가 없는데 기존 Grid 데이터가 남아 있으면
사용자는 이전 조회 결과를 현재 결과라고 오해할 수 있다.

따라서 빈 결과도 처리해야 한다.

```javascript
AUIGrid.setGridData(
  gridId,
  []
);
```

---

# 해결 방법

조회 결과를 기준으로 처리 순서를 명확하게 유지한다.

```text
조회
 ↓
데이터 존재 확인
 ↓
시작시간 확인
 ↓
동적 컬럼 생성
 ↓
ColumnLayout 변경
 ↓
데이터 설정
```

그리고 시간은 프론트에서 고정하지 않고
서버에서 전달받은 기준시간을 사용한다.

---

# 예방 방법

시간대별 Grid를 개발할 때는 다음 항목을 먼저 확인한다.

1. 기준 시작시간은 어디에서 오는가?
2. 시간 간격은 몇 분인가?
3. 하루에 몇 개의 SLOT이 필요한가?
4. SLOT 번호와 시간 순서가 일치하는가?
5. 자정을 넘는 경우 어떻게 표시하는가?
6. 조회 결과가 없을 때 기존 데이터를 지우는가?
7. `dataField`와 `headerText`의 역할을 구분했는가?
8. Grid 컬럼 변경과 데이터 설정을 구분했는가?

---

# 오늘 알게 된 점

처음에는 10분 단위 생산실적을 보여주려면
AUIGrid 컬럼을 미리 144개 만들어야 한다고 생각할 수 있다.

하지만 실제로는 서버에서 받은 시작시간을 기준으로
JavaScript에서 ColumnLayout을 생성하고
AUIGrid에 적용할 수 있다.

특히

```text
dataField
```

와

```text
headerText
```

의 차이를 이해하는 것이 중요했다.

`SLOT_000`은 서버 데이터와 연결되는 값이고,

`08:00~08:10`은 사용자가 이해하기 위한 화면 표현이다.

또 Vue3의 `onMounted()`와 AUIGrid API도 서로 다른 역할을 가진다.

앞으로 동적 Grid를 개발할 때는

```text
데이터 구조
→ 화면 컬럼 구조
→ 데이터 바인딩
```

순서로 생각해야겠다.

---

# 한 줄 요약

**Vue3에서 생산실적을 조회한 뒤 서버의 시작시간을 기준으로 10분 단위 ColumnLayout을 생성하고, AUIGrid의 컬럼 변경과 데이터 설정 API를 이용해 시간대별 생산실적을 표시한다.**