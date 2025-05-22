## 언제?
- 날짜 : 2025.05.20
- 종류 : 버그
- 중요도 : 🔴

***
## 1. 발생 현상

- 게임 화면을 선택했다가 브라우저 새로고침 혹은 뒤로 가기/앞으로 가기(`popstate`)를 하면,
- 기존에 삽입된 `<object>`가 제거되지 않고 **새로 또 하나**가 추가돼서 객체가 두 개 이상 쌓임

***

## 2. 원인 분석

- `pushState` → `popstate` 로직에서 매번 무조건 새 `<object>`만 생성
- 이전에 생성된 `<object>`를 가리키는 참조(`currentObj`)를 관리하지 않아, 기존 DOM에서 제거되지 않고 남아 버림

***

## 3. 발생 코드

```jsx
// 매 클릭 시 무조건 새 object 생성
selection.querySelectorAll(':scope > div').forEach(icon => {
  icon.addEventListener('click', () => {
    history.pushState({ view: 'game', key }, '', `/#${key}`);
    gameScreen.innerHTML = ''; // ← 이러면 popstate에서 기존을 못 잡음

    const obj = document.createElement('object');
    obj.data = url;
    …
    gameScreen.appendChild(obj);
  });
});

// popstate에서도 무조건 append
window.addEventListener('popstate', e => {
  if (state.view === 'game') {
    const obj = document.createElement('object');
    …
    gameScreen.appendChild(obj);
  }
});

```

- `innerHTML = ''` 로 싹 다 지웠지만, **popstate** 로 다시 append 할 땐 이전 참조를 모르니 중복 발생

***

## 4. 수정 코드

```jsx
// 뒤로/앞으로 가기 처리
window.addEventListener('popstate', e => {
  const state = (e.state as any) || { view: 'menu' };

  if (state.view === 'menu') {
    if (currentObj) {
      currentObj.hidden = true;
      currentObj.style.display = 'none';
    }
    selection.style.display = 'grid';
  }
  
});
```

- `currentObj.dataset.key`로 **재활용 조건** 검사
- 히스토리 변경 시에도 `currentObj`만 조작 → **중복 제거**