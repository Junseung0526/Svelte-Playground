<script lang="ts">
	// 폼 데이터
	let name = $state('');
	let email = $state('');
	let age = $state(20);
	let country = $state('korea');
	let agree = $state(false);
	let hobby = $state('coding');

	// 파생 상태: 폼이 유효한지 자동 계산
	let isValid = $derived(
		name.length > 0 &&
		email.includes('@') &&
		agree
	);

	// 제출된 데이터
	let submitted = $state<any>(null);

	function handleSubmit() {
		if (!isValid) return;

		submitted = {
			name,
			email,
			age,
			country,
			hobby,
			agree
		};
	}

	function reset() {
		name = '';
		email = '';
		age = 20;
		country = 'korea';
		agree = false;
		hobby = 'coding';
		submitted = null;
	}
</script>

<div class="container">
	<div class="header">
		<h1>폼 바인딩 예제</h1>
		<p class="subtitle">bind 디렉티브의 강력함을 체험하세요</p>
	</div>

	<div class="content-grid">
		<!-- 폼 -->
		<div class="form-section">
			<h2>회원가입 폼</h2>

			<div class="form-group">
				<label>이름</label>
				<input type="text" bind:value={name} placeholder="홍길동" />
			</div>

			<div class="form-group">
				<label>이메일</label>
				<input type="email" bind:value={email} placeholder="example@email.com" />
			</div>

			<div class="form-group">
				<label>나이: {age}세</label>
				<input type="range" bind:value={age} min="10" max="100" />
			</div>

			<div class="form-group">
				<label>국가</label>
				<select bind:value={country}>
					<option value="korea">한국</option>
					<option value="usa">미국</option>
					<option value="japan">일본</option>
					<option value="china">중국</option>
				</select>
			</div>

			<div class="form-group">
				<label>취미</label>
				<div class="radio-group">
					<label>
						<input type="radio" bind:group={hobby} value="coding" />
						코딩
					</label>
					<label>
						<input type="radio" bind:group={hobby} value="gaming" />
						게임
					</label>
					<label>
						<input type="radio" bind:group={hobby} value="reading" />
						독서
					</label>
				</div>
			</div>

			<div class="form-group">
				<label class="checkbox-label">
					<input type="checkbox" bind:checked={agree} />
					약관에 동의합니다
				</label>
			</div>

			<button
				onclick={handleSubmit}
				disabled={!isValid}
				class="submit-btn"
			>
				제출하기 {isValid ? '✓' : '✗'}
			</button>

			<button onclick={reset} class="reset-btn">초기화</button>
		</div>

		<!-- 실시간 프리뷰 -->
		<div class="preview-section">
			<h2>실시간 데이터 (자동 동기화!)</h2>

			<div class="preview-box">
				<div class="preview-item">
					<strong>이름:</strong> {name || '(입력 안됨)'}
				</div>
				<div class="preview-item">
					<strong>이메일:</strong> {email || '(입력 안됨)'}
				</div>
				<div class="preview-item">
					<strong>나이:</strong> {age}세
				</div>
				<div class="preview-item">
					<strong>국가:</strong> {country}
				</div>
				<div class="preview-item">
					<strong>취미:</strong> {hobby}
				</div>
				<div class="preview-item">
					<strong>약관 동의:</strong> {agree ? '✓ 동의함' : '✗ 미동의'}
				</div>
				<div class="preview-item">
					<strong>유효성:</strong>
					<span class:valid={isValid} class:invalid={!isValid}>
						{isValid ? '✓ 제출 가능' : '✗ 입력 필요'}
					</span>
				</div>
			</div>

			{#if submitted}
				<div class="submitted-data">
					<h3>제출된 데이터</h3>
					<pre>{JSON.stringify(submitted, null, 2)}</pre>
				</div>
			{/if}
		</div>
	</div>

	<!-- Svelte의 장점 설명 -->
	<div class="advantages">
		<h2>React였다면?</h2>

		<div class="advantage-item">
			<strong>각 입력마다 onChange 핸들러 필요</strong>
			<pre><code>onChange=(e) => setName(e.target.value)
onChange=(e) => setEmail(e.target.value)
onChange=(e) => setAge(+e.target.value)
onChange=(e) => setCountry(e.target.value)
...</code></pre>
		</div>

		<div class="advantage-item">
			<strong>Svelte는?</strong>
			<pre><code>bind:value=&#123;name&#125;
bind:value=&#123;email&#125;
bind:value=&#123;age&#125;
bind:value=&#123;country&#125;</code></pre>
			<p class="highlight">→ 이게 전부! 자동으로 동기화됩니다! 🚀</p>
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

	.content-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 2rem;
		margin-bottom: 3rem;
	}

	.form-section, .preview-section {
		background: white;
		padding: 2rem;
		border-radius: 12px;
		box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
	}

	.form-section h2, .preview-section h2 {
		color: #333;
		margin-bottom: 1.5rem;
	}

	.form-group {
		margin-bottom: 1.5rem;
	}

	.form-group label {
		display: block;
		margin-bottom: 0.5rem;
		font-weight: 600;
		color: #555;
	}

	.form-group input[type="text"],
	.form-group input[type="email"],
	.form-group input[type="number"],
	.form-group select {
		width: 100%;
		padding: 0.75rem;
		border: 2px solid #ddd;
		border-radius: 6px;
		font-size: 1rem;
		transition: border-color 0.2s;
	}

	.form-group input:focus,
	.form-group select:focus {
		outline: none;
		border-color: #ff3e00;
	}

	.form-group input[type="range"] {
		width: 100%;
	}

	.radio-group {
		display: flex;
		gap: 1rem;
	}

	.radio-group label {
		display: flex;
		align-items: center;
		gap: 0.3rem;
		font-weight: normal;
	}

	.checkbox-label {
		display: flex;
		align-items: center;
		gap: 0.5rem;
		cursor: pointer;
	}

	.submit-btn, .reset-btn {
		width: 100%;
		padding: 1rem;
		border: none;
		border-radius: 8px;
		font-size: 1.1rem;
		font-weight: bold;
		cursor: pointer;
		transition: all 0.2s;
		margin-bottom: 0.5rem;
	}

	.submit-btn {
		background: #ff3e00;
		color: white;
	}

	.submit-btn:hover:not(:disabled) {
		background: #e63900;
	}

	.submit-btn:disabled {
		background: #ccc;
		cursor: not-allowed;
	}

	.reset-btn {
		background: #6b7280;
		color: white;
	}

	.reset-btn:hover {
		background: #4b5563;
	}

	.preview-box {
		background: #f9fafb;
		padding: 1.5rem;
		border-radius: 8px;
		border: 2px solid #e5e7eb;
	}

	.preview-item {
		padding: 0.75rem;
		margin-bottom: 0.5rem;
		background: white;
		border-radius: 6px;
		border-left: 3px solid #ff3e00;
	}

	.preview-item strong {
		color: #ff3e00;
		margin-right: 0.5rem;
	}

	.valid {
		color: #16a34a;
		font-weight: bold;
	}

	.invalid {
		color: #dc2626;
		font-weight: bold;
	}

	.submitted-data {
		margin-top: 1.5rem;
		padding: 1rem;
		background: #dcfce7;
		border-radius: 8px;
		border: 2px solid #16a34a;
	}

	.submitted-data h3 {
		color: #15803d;
		margin-bottom: 0.5rem;
	}

	.submitted-data pre {
		background: white;
		padding: 1rem;
		border-radius: 6px;
		overflow-x: auto;
		color: #333;
	}

	/* 코드 비교 */
	.comparison h2 {
		text-align: center;
		margin-bottom: 2rem;
	}

	.code-grid {
		display: grid;
		grid-template-columns: 1fr 1fr;
		gap: 1.5rem;
		margin-bottom: 2rem;
	}

	.code-box h3 {
		padding: 1rem;
		margin: 0;
	}

	.code-box pre {
		background: #1e1e1e;
		padding: 1.5rem;
		margin: 0;
		overflow-x: auto;
	}

	.code-box code {
		color: #d4d4d4;
		font-family: 'Consolas', monospace;
		font-size: 0.875rem;
		line-height: 1.6;
	}

	.advantages {
		background: #fffbeb;
		padding: 2rem;
		border-radius: 12px;
		border: 2px solid #fbbf24;
	}

	.advantages h2 {
		text-align: center;
		color: #92400e;
		margin-bottom: 2rem;
	}

	.advantage-item {
		background: white;
		padding: 1.5rem;
		margin-bottom: 1rem;
		border-radius: 8px;
		border-left: 4px solid #fbbf24;
	}

	.advantage-item strong {
		display: block;
		color: #92400e;
		margin-bottom: 0.75rem;
		font-size: 1.1rem;
	}

	.advantage-item pre {
		background: #1e1e1e;
		padding: 1rem;
		border-radius: 6px;
		overflow-x: auto;
		margin: 0.5rem 0;
	}

	.advantage-item code {
		color: #d4d4d4;
		font-family: 'Consolas', monospace;
		font-size: 0.9rem;
		line-height: 1.6;
	}

	.highlight {
		color: #16a34a;
		font-weight: bold;
		font-size: 1.1rem;
		margin-top: 0.5rem;
	}

	@media (max-width: 768px) {
		.content-grid,
		.code-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
