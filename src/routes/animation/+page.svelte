<script lang="ts">
	import { fade, fly, slide, scale } from 'svelte/transition';
	import { flip } from 'svelte/animate';

	let items = $state([
		{ id: 1, text: '아이템 1' },
		{ id: 2, text: '아이템 2' },
		{ id: 3, text: '아이템 3' }
	]);

	let showBox = $state(true);
	let newItemText = $state('');

	function addItem() {
		if (!newItemText) return;
		items.push({
			id: Date.now(),
			text: newItemText
		});
		newItemText = '';
	}

	function removeItem(id: number) {
		items = items.filter(item => item.id !== id);
	}

	function shuffle() {
		items = items.sort(() => Math.random() - 0.5);
	}
</script>

<div class="container">
	<div class="header">
		<h1>애니메이션 예제</h1>
		<p class="subtitle">Svelte의 transition과 animate - 코드 한 줄로 부드러운 애니메이션!</p>
	</div>

	<!-- 토글 애니메이션 -->
	<div class="section">
		<h2>1. Transition (등장/사라짐 애니메이션)</h2>

		<button onclick={() => showBox = !showBox} class="toggle-btn">
			{showBox ? '숨기기' : '보이기'}
		</button>

		<div class="animation-demos">
			{#if showBox}
				<div class="demo-box fade" transition:fade>
					<strong>fade</strong>
					<code>transition:fade</code>
				</div>
			{/if}

			{#if showBox}
				<div class="demo-box fly" transition:fly={{ y: 50 }}>
					<strong>fly</strong>
					<code>transition:fly</code>
				</div>
			{/if}

			{#if showBox}
				<div class="demo-box slide" transition:slide>
					<strong>slide</strong>
					<code>transition:slide</code>
				</div>
			{/if}

			{#if showBox}
				<div class="demo-box scale" transition:scale>
					<strong>scale</strong>
					<code>transition:scale</code>
				</div>
			{/if}
		</div>
	</div>

	<!-- 리스트 애니메이션 -->
	<div class="section">
		<h2>2. Animate (리스트 재정렬 애니메이션)</h2>

		<div class="list-controls">
			<input
				bind:value={newItemText}
				placeholder="새 아이템 추가"
				onkeydown={(e) => e.key === 'Enter' && addItem()}
			/>
			<button onclick={addItem}>추가</button>
			<button onclick={shuffle} class="shuffle-btn">섞기</button>
		</div>

		<ul class="animated-list">
			{#each items as item (item.id)}
				<li
					transition:fly={{ x: -20 }}
					animate:flip={{ duration: 300 }}
				>
					<span>{item.text}</span>
					<button onclick={() => removeItem(item.id)}>삭제</button>
				</li>
			{/each}
		</ul>
	</div>

	<!-- 코드 비교 -->
	<div class="comparison">
		<h2>React와 비교</h2>

		<div class="code-grid">
			<div class="code-box svelte">
				<h3>Svelte - 한 줄로 끝!</h3>
				<pre><code>import &#123; fade, fly &#125; from 'svelte/transition';
import &#123; flip &#125; from 'svelte/animate';

&#123;#if show&#125;
  &lt;div transition:fade&gt;
    페이드 인/아웃!
  &lt;/div&gt;
&#123;/if&#125;

&#123;#each items as item (item.id)&#125;
  &lt;li transition:fly animate:flip&gt;
    &#123;item.text&#125;
  &lt;/li&gt;
&#123;/each&#125;</code></pre>
			</div>

			<div class="code-box react">
				<h3>React - 라이브러리 필요</h3>
				<pre><code>// 외부 라이브러리 설치 필요:
// npm install framer-motion

import &#123; motion, AnimatePresence &#125;
  from 'framer-motion';

&lt;AnimatePresence&gt;
  &#123;show &amp;&amp; (
    &lt;motion.div
      initial=&#123;&#123; opacity: 0 &#125;&#125;
      animate=&#123;&#123; opacity: 1 &#125;&#125;
      exit=&#123;&#123; opacity: 0 &#125;&#125;
    &gt;
      페이드 인/아웃
    &lt;/motion.div&gt;
  )&#125;
&lt;/AnimatePresence&gt;

// 리스트 애니메이션도 복잡함
&lt;AnimatePresence&gt;
  &#123;items.map(item =&gt; (
    &lt;motion.li
      key=&#123;item.id&#125;
      layout
      initial=&#123;&#123; opacity: 0, x: -20 &#125;&#125;
      animate=&#123;&#123; opacity: 1, x: 0 &#125;&#125;
      exit=&#123;&#123; opacity: 0 &#125;&#125;
    &gt;
      &#123;item.text&#125;
    &lt;/motion.li&gt;
  ))&#125;
&lt;/AnimatePresence&gt;</code></pre>
			</div>
		</div>

		<div class="summary">
			<h3>정리</h3>
			<ul>
				<li>Svelte: 애니메이션 내장, <code>transition:fade</code> 한 줄로 끝</li>
				<li>React: 별도 라이브러리 설치 + 복잡한 설정 필요</li>
				<li>Svelte의 <code>animate:flip</code>은 리스트 재정렬을 자동으로 부드럽게!</li>
			</ul>
		</div>
	</div>
</div>

<style>
	.container {
		max-width: 1200px;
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

	.section {
		background: white;
		padding: 2rem;
		border-radius: 12px;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
		margin-bottom: 2rem;
	}

	.section h2 {
		color: #333;
		margin-bottom: 1.5rem;
	}

	.toggle-btn {
		padding: 0.75rem 1.5rem;
		background: #ff3e00;
		color: white;
		border: none;
		border-radius: 8px;
		font-size: 1rem;
		font-weight: bold;
		cursor: pointer;
		margin-bottom: 1.5rem;
	}

	.toggle-btn:hover {
		background: #e63900;
	}

	.animation-demos {
		display: grid;
		grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
		gap: 1rem;
	}

	.demo-box {
		padding: 2rem;
		border-radius: 8px;
		text-align: center;
		color: white;
	}

	.demo-box.fade {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
	}

	.demo-box.fly {
		background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
	}

	.demo-box.slide {
		background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
	}

	.demo-box.scale {
		background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
	}

	.demo-box strong {
		display: block;
		font-size: 1.2rem;
		margin-bottom: 0.5rem;
	}

	.demo-box code {
		background: rgba(0, 0, 0, 0.2);
		padding: 0.3rem 0.6rem;
		border-radius: 4px;
		font-size: 0.85rem;
	}

	.list-controls {
		display: flex;
		gap: 0.5rem;
		margin-bottom: 1.5rem;
	}

	.list-controls input {
		flex: 1;
		padding: 0.75rem;
		border: 2px solid #ddd;
		border-radius: 6px;
		font-size: 1rem;
	}

	.list-controls button {
		padding: 0.75rem 1.5rem;
		background: #ff3e00;
		color: white;
		border: none;
		border-radius: 6px;
		font-weight: bold;
		cursor: pointer;
	}

	.list-controls .shuffle-btn {
		background: #8b5cf6;
	}

	.animated-list {
		list-style: none;
		padding: 0;
	}

	.animated-list li {
		display: flex;
		justify-content: space-between;
		align-items: center;
		padding: 1rem;
		margin-bottom: 0.5rem;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border-radius: 8px;
		font-weight: 500;
	}

	.animated-list button {
		padding: 0.5rem 1rem;
		background: rgba(255, 255, 255, 0.2);
		color: white;
		border: 1px solid white;
		border-radius: 6px;
		cursor: pointer;
		font-weight: bold;
	}

	.animated-list button:hover {
		background: rgba(255, 255, 255, 0.3);
	}

	.comparison {
		margin-top: 3rem;
	}

	.comparison h2 {
		text-align: center;
		font-size: 2rem;
		margin-bottom: 2rem;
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

	.summary {
		background: #f0fdf4;
		padding: 2rem;
		border-radius: 8px;
		border: 2px solid #4ade80;
	}

	.summary h3 {
		color: #15803d;
		margin-bottom: 1rem;
	}

	.summary ul {
		list-style: none;
		padding: 0;
	}

	.summary li {
		padding: 0.75rem;
		margin-bottom: 0.5rem;
		background: white;
		border-radius: 6px;
		border-left: 4px solid #4ade80;
	}

	.summary code {
		background: #f5f5f5;
		padding: 0.2rem 0.4rem;
		border-radius: 3px;
		color: #d63384;
	}

	@media (max-width: 768px) {
		.content-grid,
		.code-grid,
		.animation-demos {
			grid-template-columns: 1fr;
		}
	}
</style>
