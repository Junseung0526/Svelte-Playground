<script lang="ts">
	// 1. 상태 선언 (useState 대신 $state 사용)
	let todos = $state([
		{ id: 1, text: '스벨트 시작하기', done: true },
		{ id: 2, text: 'TodoList 만들기', done: false }
	]);
	let newTodoText = $state('');

	// 2. 파생 상태 ($derived: 리액트의 useMemo 역할)
	let remaining = $derived(todos.filter(t => !t.done).length);

	// 3. 비즈니스 로직 (일반 함수로 작성)
	function addTodo() {
		if (!newTodoText) return;
		todos.push({
			id: Date.now(),
			text: newTodoText,
			done: false
		});
		newTodoText = ''; // 입력창 초기화
	}

	function removeTodo(id: number) {
		todos = todos.filter(t => t.id !== id);
	}
</script>

<main>
	<div class="header">
		<h1>Svelte vs React 비교</h1>
		<p class="subtitle">같은 TodoList를 만들 때 코드가 얼마나 다를까요?</p>
	</div>

	<!-- 실제 동작하는 TodoList -->
	<div class="todo-container">
		<h2>나의 할 일 ({remaining})</h2>

		<div class="input-group">
			<input
				bind:value={newTodoText}
				placeholder="할 일을 입력하세요"
				onkeydown={(e) => e.key === 'Enter' && addTodo()}
			/>
			<button onclick={addTodo}>추가</button>
		</div>

		<ul>
			{#each todos as todo (todo.id)}
				<li>
					<input type="checkbox" bind:checked={todo.done} />
					<span class:done={todo.done}>{todo.text}</span>
					<button onclick={() => removeTodo(todo.id)}>삭제</button>
				</li>
			{/each}
		</ul>
	</div>

	<!-- 코드 비교 섹션 -->
	<div class="comparison">
		<h2>코드 비교</h2>

		<div class="comparison-grid">
			<!-- Svelte -->
			<div class="code-section svelte">
				<h3>Svelte ✨ (56줄)</h3>
				<pre><code>&lt;script&gt;
  // 상태 선언
  let todos = $state([...]);
  let newText = $state('');

  // 파생 상태 (자동 추적!)
  let remaining = $derived(
    todos.filter(t =&gt; !t.done).length
  );

  // 상태 업데이트
  function addTodo() &#123;
    todos.push(&#123; id: 1, text: newText &#125;);
    newText = ''; // 그냥 재할당!
  &#125;
&lt;/script&gt;

&lt;!-- 양방향 바인딩 --&gt;
&lt;input bind:value=&#123;newText&#125; /&gt;

&lt;!-- 체크박스 자동 업데이트 --&gt;
&lt;input
  type="checkbox"
  bind:checked=&#123;todo.done&#125;
/&gt;

&lt;!-- 조건부 클래스 --&gt;
&lt;span class:done=&#123;todo.done&#125;&gt;
  &#123;todo.text&#125;
&lt;/span&gt;

&lt;!-- 리스트 렌더링 --&gt;
&#123;#each todos as todo (todo.id)&#125;
  &lt;li&gt;...&lt;/li&gt;
&#123;/each&#125;</code></pre>
			</div>

			<!-- React -->
			<div class="code-section react">
				<h3>React 😓 (72줄)</h3>
				<pre><code>import &#123; useState, useMemo &#125; from 'react';

function TodoList() &#123;
  // 상태 선언
  const [todos, setTodos] = useState([...]);
  const [newText, setNewText] = useState('');

  // 파생 상태 (의존성 배열 필요)
  const remaining = useMemo(
    () =&gt; todos.filter(t =&gt; !t.done).length,
    [todos]  // 직접 관리해야 함
  );

  // 상태 업데이트
  function addTodo() &#123;
    setTodos([...todos, &#123; id: 1, text: newText &#125;]);
    setNewText(''); // setter 함수 호출
  &#125;

  // 체크박스용 별도 함수 필요!
  function toggleTodo(id) &#123;
    setTodos(todos.map(t =&gt;
      t.id === id ? &#123; ...t, done: !t.done &#125; : t
    ));
  &#125;

  return (
    &lt;&gt;
      &#123;/* onChange 핸들러 필요 */&#125;
      &lt;input
        value=&#123;newText&#125;
        onChange=(e) =&gt; setNewText(e.target.value)
      /&gt;

      &#123;/* 체크박스도 onChange 필요 */&#125;
      &lt;input
        type="checkbox"
        checked=&#123;todo.done&#125;
        onChange=() =&gt; toggleTodo(todo.id)
      /&gt;

      &#123;/* 조건부 클래스 */&#125;
      &lt;span className=&#123;todo.done ? 'done' : ''&#125;&gt;
        &#123;todo.text&#125;
      &lt;/span&gt;

      &#123;/* 리스트 렌더링 */&#125;
      &#123;todos.map(todo =&gt; (
        &lt;li key=&#123;todo.id&#125;&gt;...&lt;/li&gt;
      ))&#125;
    &lt;/&gt;
  );
&#125;</code></pre>
			</div>
		</div>

		<!-- 핵심 차이점 -->
		<div class="highlights">
			<h3>왜 Svelte가 더 쉬울까?</h3>

			<div class="highlight-item">
				<strong>1. bind 디렉티브</strong>
				<p>
					Svelte: <code>bind:value=&#123;변수&#125;</code> (한 줄로 끝!)<br>
					React: value와 onChange 둘 다 작성해야 함
				</p>
				<span class="benefit">→ 코드가 50% 줄어듦!</span>
			</div>

			<div class="highlight-item">
				<strong>2. 체크박스 자동 업데이트</strong>
				<p>
					Svelte: <code>bind:checked=&#123;todo.done&#125;</code> (끝!)<br>
					React: toggleTodo 함수를 따로 만들어야 함
				</p>
				<span class="benefit">→ 함수 하나 안 만들어도 됨!</span>
			</div>

			<div class="highlight-item">
				<strong>3. 상태 업데이트가 직관적</strong>
				<p>
					Svelte: <code>count = count + 1</code> (일반 JS처럼!)<br>
					React: <code>setCount(count + 1)</code> (setter 필요)
				</p>
				<span class="benefit">→ 일반 JavaScript처럼 작성!</span>
			</div>

			<div class="highlight-item">
				<strong>4. 번들 사이즈</strong>
				<p>
					Svelte: 컴파일러가 순수 JS로 변환 → 작음<br>
					React: React 런타임 포함 필요 → 큼
				</p>
				<span class="benefit">→ 더 빠른 로딩!</span>
			</div>
		</div>
	</div>
</main>

<style>
	main {
		padding: 2rem;
		max-width: 1200px;
		margin: 0 auto;
	}

	.header {
		text-align: center;
		margin-bottom: 2rem;
		padding-bottom: 1rem;
		border-bottom: 3px solid #ff3e00;
	}

	.header h1 {
		font-size: 2.5rem;
		margin-bottom: 0.5rem;
		color: #ff3e00;
	}

	.subtitle {
		color: #666;
		font-size: 1.1rem;
	}

	/* TodoList 컨테이너 */
	.todo-container {
		background: #f9f9f9;
		padding: 1.5rem;
		border-radius: 8px;
		margin-bottom: 2rem;
		border: 2px solid #ff3e00;
	}

	.todo-container h2 {
		color: #ff3e00;
		margin-bottom: 1rem;
	}

	.input-group {
		display: flex;
		gap: 0.5rem;
		margin-bottom: 1rem;
	}

	.input-group input {
		flex: 1;
		padding: 0.5rem;
		border: 1px solid #ddd;
		border-radius: 4px;
		font-size: 1rem;
	}

	.input-group button {
		padding: 0.5rem 1rem;
		background: #ff3e00;
		color: white;
		border: none;
		border-radius: 4px;
		cursor: pointer;
		font-weight: bold;
	}

	.input-group button:hover {
		background: #e63900;
	}

	ul {
		list-style: none;
		padding: 0;
	}

	li {
		display: flex;
		gap: 8px;
		align-items: center;
		margin-bottom: 8px;
		padding: 0.5rem;
		background: white;
		border-radius: 4px;
	}

	li button {
		margin-left: auto;
		padding: 0.25rem 0.5rem;
		background: #dc3545;
		color: white;
		border: none;
		border-radius: 4px;
		cursor: pointer;
		font-size: 0.875rem;
	}

	li button:hover {
		background: #c82333;
	}

	.done {
		text-decoration: line-through;
		color: gray;
	}

	/* 비교 섹션 */
	.comparison {
		margin-top: 3rem;
	}

	.comparison h2 {
		text-align: center;
		font-size: 2rem;
		margin-bottom: 2rem;
		color: #333;
	}

	.comparison-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1.5rem;
		margin-bottom: 2rem;
	}

	.code-section {
		border-radius: 8px;
		overflow: hidden;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	.code-section h3 {
		padding: 1rem;
		margin: 0;
		color: white;
		font-size: 1.2rem;
	}

	.svelte h3 {
		background: #ff3e00;
	}

	.react h3 {
		background: #61dafb;
		color: #333;
	}

	.code-section pre {
		margin: 0;
		padding: 1rem;
		background: #1e1e1e;
		overflow-x: auto;
		max-height: 500px;
		overflow-y: auto;
	}

	.code-section code {
		color: #d4d4d4;
		font-family: 'Consolas', 'Monaco', monospace;
		font-size: 0.875rem;
		line-height: 1.6;
	}

	/* 하이라이트 섹션 */
	.highlights {
		background: #fffbf0;
		padding: 2rem;
		border-radius: 8px;
		border: 2px solid #ffc107;
	}

	.highlights h3 {
		color: #ff6b00;
		margin-bottom: 1.5rem;
		font-size: 1.5rem;
		text-align: center;
	}

	.highlight-item {
		background: white;
		padding: 1rem;
		margin-bottom: 1rem;
		border-radius: 6px;
		border-left: 4px solid #ff3e00;
	}

	.highlight-item strong {
		color: #ff3e00;
		font-size: 1.1rem;
		display: block;
		margin-bottom: 0.5rem;
	}

	.highlight-item p {
		margin: 0.5rem 0;
		line-height: 1.6;
	}

	.highlight-item code {
		background: #f5f5f5;
		padding: 0.2rem 0.4rem;
		border-radius: 3px;
		font-size: 0.9rem;
		color: #d63384;
	}

	.benefit {
		display: inline-block;
		margin-top: 0.5rem;
		color: #28a745;
		font-weight: bold;
		font-size: 0.95rem;
	}

	/* 반응형 */
	@media (max-width: 768px) {
		.comparison-grid {
			grid-template-columns: 1fr;
		}

		.header h1 {
			font-size: 1.8rem;
		}
	}
</style>