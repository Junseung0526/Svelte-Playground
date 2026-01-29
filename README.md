# Svelte vs React 비교 - 초심자용

같은 TodoList를 만들 때 어떻게 다른지 비교해보세요!

---

## 코드 비교

### Svelte (src/routes/+page.svelte)
```svelte
let todos = $state([...]);  // 이게 끝!
```

### React (React-비교.tsx)
```tsx
const [todos, setTodos] = useState<Todo[]>([...]);  // setter 함수 필요
```

---

## 핵심 차이점 (초심자 관점)

### 1. 상태 업데이트

**Svelte - 일반 JavaScript처럼**
```svelte
todos.push({ id: 1, text: '새 할일' });  // 그냥 push
newTodoText = '';  // 그냥 재할당
```

**React - 특별한 방식 필요**
```tsx
setTodos([...todos, { id: 1, text: '새 할일' }]);  // spread 필요
setNewTodoText('');  // setter 함수 호출
```

---

### 2. 입력창 연결 (양방향 바인딩)

**Svelte - 한 줄로 끝**
```svelte
<input bind:value={newTodoText} />
```

**React - 두 가지 다 작성해야 함**
```tsx
<input
  value={newTodoText}
  onChange={(e) => setNewTodoText(e.target.value)}
/>
```

---

### 3. 체크박스

**Svelte - 자동으로 객체 업데이트**
```svelte
<input type="checkbox" bind:checked={todo.done} />
```
→ 체크하면 자동으로 `todo.done`이 바뀜!

**React - 함수를 따로 만들어야 함**
```tsx
<input
  type="checkbox"
  checked={todo.done}
  onChange={() => toggleTodo(todo.id)}  // 이 함수를 따로 정의해야 함
/>

function toggleTodo(id: number) {
  setTodos(todos.map(t =>
    t.id === id ? { ...t, done: !t.done } : t
  ));
}
```

---

### 4. 계산된 값

**Svelte**
```svelte
let remaining = $derived(todos.filter(t => !t.done).length);
```

**React**
```tsx
const remaining = useMemo(
  () => todos.filter(t => !t.done).length,
  [todos]  // 의존성 배열 신경써야 함
);
```

---

## 왜 Svelte가 초심자에게 좋은가?

1. **JavaScript에 가까움** - 특별한 문법이 적음
2. **직관적** - "당연히 이렇게 하면 되겠지?" 했던 게 실제로 작동함
3. **보일러플레이트 적음** - 반복적으로 작성하는 코드가 적음
4. **bind 디렉티브** - 양방향 바인딩이 너무 편함

---

## 실제로 체험해보기

1. **http://localhost:5174** 열기
2. 할 일 입력하고 엔터 or 추가 버튼 클릭
3. 체크박스 클릭 → 자동으로 취소선 생김
4. 삭제 버튼 클릭

코드를 보면서 실행해보면 Svelte의 장점이 확 느껴질 거예요!

---

## 파일 위치

- **Svelte 버전**: `src/routes/+page.svelte` ← 현재 실행 중
- **React 비교 코드**: `React-비교.tsx` ← 참고용
- **이 문서**: `비교-설명.md`