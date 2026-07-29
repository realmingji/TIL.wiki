# Vue3 KeepAlive 탭에서 폴링을 관리하는 방법

* 업무 분류: MES 화면 상태 조회
* 기술 분류: Vue3, KeepAlive, 생명주기, 폴링

---

# 무엇을 하는 기능인가?

화면이 활성화되면 계측값과 외부 프로그램 상태를 일정한 간격으로 조회한다.

```text
탭 활성화
→ 폴링 시작
→ 상태 조회
→ 탭 비활성화
→ 폴링 중지
```

메뉴 페이지는 `BlankLayout`의 `<KeepAlive>`로 캐시된다.

따라서 다른 탭으로 이동해도 컴포넌트가 삭제되지 않으며, `onUnmounted()`도 바로 실행되지 않는다.

---

# 코드/로직 분석

## 1. 어떤 조건을 확인하는가?

현재 탭이 활성 상태인지 확인한다.

* 탭으로 돌아오면 `onActivated()`
* 다른 탭으로 이동하면 `onDeactivated()`
* 컴포넌트가 완전히 삭제되면 `onUnmounted()`

## 2. 어떤 데이터를 조회하는가?

* 현재 계측값
* 외부 프로그램 실행 상태

## 3. 어떤 처리를 하는가?

```javascript
onActivated(() => {
  startCurrentWeightPolling();
  startAgentStatePolling();
});

onDeactivated(() => {
  stopCurrentWeightPolling();
  stopAgentStatePolling();
});

onUnmounted(() => {
  stopCurrentWeightPolling();
  stopAgentStatePolling();
});
```

`onActivated()`에서는 폴링을 시작하고, `onDeactivated()`에서는 폴링을 중지한다.

`onUnmounted()`에도 중지 코드를 넣어 최종 안전망으로 사용한다.

브라우저를 새로고침하거나 닫는 상황은 Vue 탭 생명주기와 다르므로, 필요한 경우 `beforeunload`에서도 정리한다.

```javascript
onMounted(() => {
  window.addEventListener('beforeunload', stopPolling);
});
```

## 4. 최종 결과가 무엇인가?

활성 탭에서만 폴링이 실행되고, 사용하지 않는 탭에서는 불필요한 조회가 중지된다.

---

# 사용한 기술과 생명주기의 관계

`<KeepAlive>`가 적용된 컴포넌트는 탭을 이동해도 `unmount`되지 않는다.

```text
최초 화면 생성 → onMounted
탭으로 돌아옴 → onActivated
다른 탭으로 이동 → onDeactivated
최종 화면 삭제 → onUnmounted
브라우저 종료 → beforeunload
```

따라서 탭 전환에 따라 시작하거나 멈춰야 하는 로직은 `onActivated()`와 `onDeactivated()`에 작성해야 한다.

---

# 최종 처리 흐름

```text
메뉴 최초 진입
→ onMounted
→ onActivated
→ 폴링 시작

다른 탭으로 이동
→ onDeactivated
→ 폴링 중지

기존 탭으로 복귀
→ onActivated
→ 폴링 다시 시작

컴포넌트 최종 삭제
→ onUnmounted
→ 리소스 정리
```

---

# 데이터 조회, 저장, 수정 처리 방식

비동기 조회의 `await`가 끝났을 때 이미 탭이 비활성화될 수 있다.

따라서 DOM, 그리드 또는 상태를 변경하기 전에 반드시 상태를 확인해야 한다.

```javascript
const result = await getData();

if (isDeactivated.value || isUnmounted.value) {
  return;
}

gridData.value = result;
```

`route watcher`도 비활성 탭에서 실행될 수 있으므로 활성 탭일 때만 처리한다.

```javascript
watch(route, () => {
  if (isDeactivated.value) {
    return;
  }

  searchData();
});
```

---

# MES 업무 관점

MES 화면에서는 계측값이나 설비 상태를 반복 조회하는 경우가 많다.

비활성 탭에서도 폴링이 계속 실행되면 다음 문제가 발생할 수 있다.

* 불필요한 서버 요청 증가
* 같은 API 중복 호출
* 비활성 화면의 데이터 변경
* 브라우저 성능 저하

따라서 활성 탭에서만 폴링을 실행하도록 관리해야 한다.

---

# 오늘 알게 된 점

`<KeepAlive>` 화면은 탭을 이동해도 삭제되지 않기 때문에 `onUnmounted()`만으로는 폴링을 중지할 수 없다.

탭에서 벗어날 때는 `onDeactivated()`, 다시 돌아올 때는 `onActivated()`를 사용해야 한다.

---

# 한 줄 요약

KeepAlive 탭에서는 `onActivated()`로 작업을 시작하고, `onDeactivated()`로 중지하며, `onUnmounted()`를 최종 안전망으로 사용한다.
