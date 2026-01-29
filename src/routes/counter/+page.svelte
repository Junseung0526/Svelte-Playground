<script lang="ts">
	// Svelte: 상태 선언이 이렇게 간단!
	let count = $state(0);
	let step = $state(1);

	// 파생 상태 (자동으로 count가 바뀌면 재계산)
	let doubled = $derived(count * 2);
	let isEven = $derived(count % 2 === 0);
</script>

<div class="container">
	<div class="header">
		<h1>카운터 예제</h1>
		<p class="subtitle">Svelte 반응성의 기초를 배워보세요</p>
	</div>

	<div class="counter-box">
		<div class="display">
			<div class="count">{count}</div>
			<div class="info">
				<span class="badge" class:even={isEven} class:odd={!isEven}>
					{isEven ? '짝수' : '홀수'}
				</span>
				<span class="derived">x2 = {doubled}</span>
			</div>
		</div>

		<div class="controls">
			<button onclick={() => count -= step}>-{step}</button>
			<button onclick={() => count = 0} class="reset">리셋</button>
			<button onclick={() => count += step}>+{step}</button>
		</div>

		<div class="step-control">
			<label>
				증감 크기:
				<input type="number" bind:value={step} min="1" max="10" />
			</label>
		</div>
	</div>

	<!-- 코드 비교 -->
	<div class="comparison">
		<h2>코드 비교</h2>

		<div class="code-grid">
			<div class="code-box svelte">
				<h3>Svelte</h3>
				<pre><code>&lt;script&gt;
  let count = $state(0);
  let step = $state(1);

  // 자동으로 count 변경 감지!
  let doubled = $derived(count * 2);
  let isEven = $derived(count % 2 === 0);
&lt;/script&gt;

&lt;button onclick=&#123;() =&gt; count += step&#125;&gt;
  +&#123;step&#125;
&lt;/button&gt;

&lt;input type="number" bind:value=&#123;step&#125; /&gt;</code></pre>
			</div>

			<div class="code-box react">
				<h3>React</h3>
				<pre><code>import &#123; useState, useMemo &#125; from 'react';

function Counter() &#123;
  const [count, setCount] = useState(0);
  const [step, setStep] = useState(1);

  // 의존성 배열 관리 필요
  const doubled = useMemo(
    () =&gt; count * 2,
    [count]
  );
  const isEven = useMemo(
    () =&gt; count % 2 === 0,
    [count]
  );

  // setter 함수로 업데이트
  function increment() &#123;
    setCount(count + step);
  &#125;

  return (
    &lt;div&gt;
      &lt;button onClick=&#123;increment&#125;&gt;
        증가
      &lt;/button&gt;

      &lt;input
        type="number"
        value=&#123;step&#125;
        onChange=&#123;(e) =&gt; setStep(+e.target.value)&#125;
      /&gt;
    &lt;/div&gt;
  );
&#125;</code></pre>
			</div>
		</div>

		<div class="points">
			<h3>핵심 포인트</h3>
			<ul>
				<li><strong>상태 업데이트</strong>: <code>count += step</code> vs <code>setCount(count + step)</code></li>
				<li><strong>파생 상태</strong>: <code>$derived</code>가 자동 추적 (의존성 배열 불필요)</li>
				<li><strong>입력 바인딩</strong>: <code>bind:value</code> vs <code>value + onChange</code></li>
				<li><strong>조건부 클래스</strong>: <code>class:even=&#123;isEven&#125;</code> - 한 줄로 끝!</li>
			</ul>
		</div>
	</div>
</div>

<style>
	.container {
		max-width: 900px;
		margin: 0 auto;
		padding: 2rem;
	}

	.header {
		text-align: center;
		margin-bottom: 3rem;
	}

	.header h1 {
		font-size: 2.5rem;
		color: #ff3e00;
		margin-bottom: 0.5rem;
	}

	.subtitle {
		color: #666;
		font-size: 1.1rem;
	}

	.counter-box {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		padding: 3rem;
		border-radius: 20px;
		box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
		margin-bottom: 3rem;
	}

	.display {
		text-align: center;
		margin-bottom: 2rem;
	}

	.count {
		font-size: 5rem;
		font-weight: bold;
		color: white;
		margin-bottom: 1rem;
	}

	.info {
		display: flex;
		gap: 1rem;
		justify-content: center;
		align-items: center;
	}

	.badge {
		padding: 0.5rem 1rem;
		border-radius: 20px;
		font-weight: bold;
		font-size: 1rem;
	}

	.badge.even {
		background: #4ade80;
		color: #064e3b;
	}

	.badge.odd {
		background: #fb923c;
		color: #431407;
	}

	.derived {
		color: white;
		font-size: 1.2rem;
		opacity: 0.9;
	}

	.controls {
		display: flex;
		gap: 1rem;
		justify-content: center;
		margin-bottom: 1.5rem;
	}

	.controls button {
		padding: 1rem 2rem;
		font-size: 1.5rem;
		font-weight: bold;
		border: none;
		border-radius: 10px;
		cursor: pointer;
		transition: transform 0.1s, box-shadow 0.2s;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	.controls button:hover {
		transform: translateY(-2px);
		box-shadow: 0 6px 12px rgba(0, 0, 0, 0.15);
	}

	.controls button:active {
		transform: translateY(0);
	}

	.controls button:first-child,
	.controls button:last-child {
		background: white;
		color: #667eea;
	}

	.controls button.reset {
		background: #ef4444;
		color: white;
	}

	.step-control {
		text-align: center;
	}

	.step-control label {
		color: white;
		font-size: 1.1rem;
		display: flex;
		align-items: center;
		justify-content: center;
		gap: 0.5rem;
	}

	.step-control input {
		width: 80px;
		padding: 0.5rem;
		font-size: 1rem;
		border: 2px solid white;
		border-radius: 8px;
		text-align: center;
		background: rgba(255, 255, 255, 0.9);
	}

	/* 코드 비교 섹션 */
	.comparison {
		margin-top: 3rem;
	}

	.comparison h2 {
		text-align: center;
		font-size: 2rem;
		margin-bottom: 2rem;
		color: #333;
	}

	.code-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1.5rem;
		margin-bottom: 2rem;
	}

	.code-box {
		border-radius: 8px;
		overflow: hidden;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	.code-box h3 {
		padding: 1rem;
		margin: 0;
		color: white;
		text-align: center;
	}

	.svelte h3 {
		background: #ff3e00;
	}

	.react h3 {
		background: #61dafb;
		color: #333;
	}

	.code-box pre {
		margin: 0;
		padding: 1.5rem;
		background: #1e1e1e;
		overflow-x: auto;
	}

	.code-box code {
		color: #d4d4d4;
		font-family: 'Consolas', 'Monaco', monospace;
		font-size: 0.875rem;
		line-height: 1.6;
	}

	.points {
		background: #f0fdf4;
		padding: 2rem;
		border-radius: 8px;
		border: 2px solid #4ade80;
	}

	.points h3 {
		color: #15803d;
		margin-bottom: 1rem;
		text-align: center;
	}

	.points ul {
		list-style: none;
		padding: 0;
	}

	.points li {
		padding: 0.75rem;
		margin-bottom: 0.5rem;
		background: white;
		border-radius: 6px;
		border-left: 4px solid #4ade80;
	}

	.points code {
		background: #f5f5f5;
		padding: 0.2rem 0.4rem;
		border-radius: 3px;
		color: #d63384;
		font-size: 0.9rem;
	}

	@media (max-width: 768px) {
		.code-grid {
			grid-template-columns: 1fr;
		}

		.count {
			font-size: 3rem;
		}
	}
</style>
