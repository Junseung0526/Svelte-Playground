<script lang="ts">
	import { onMount } from 'svelte';

	let email = $state('');
	let password = $state('');
	let showPassword = $state(false);
	let isPasswordFocused = $state(false);

	let mouseX = $state(0);
	let mouseY = $state(0);
	let eyeLeftX = $state(0);
	let eyeLeftY = $state(0);
	let eyeRightX = $state(0);
	let eyeRightY = $state(0);

	onMount(() => {
		const handleMouseMove = (e: MouseEvent) => {
			mouseX = e.clientX;
			mouseY = e.clientY;

			if (!isPasswordFocused) {
				const characterElement = document.querySelector('.character');
				if (characterElement) {
					const rect = characterElement.getBoundingClientRect();
					const centerX = rect.left + rect.width / 2;
					const centerY = rect.top + rect.height / 2;

					const angle = Math.atan2(e.clientY - centerY, e.clientX - centerX);
					const distance = Math.min(
						Math.sqrt(Math.pow(e.clientX - centerX, 2) + Math.pow(e.clientY - centerY, 2)) / 50,
						6
					);

					eyeLeftX = Math.cos(angle) * distance;
					eyeLeftY = Math.sin(angle) * distance;
					eyeRightX = Math.cos(angle) * distance;
					eyeRightY = Math.sin(angle) * distance;
				}
			}
		};

		window.addEventListener('mousemove', handleMouseMove);
		return () => window.removeEventListener('mousemove', handleMouseMove);
	});

	function handlePasswordFocus() {
		isPasswordFocused = true;
		eyeLeftX = 0;
		eyeLeftY = 0;
		eyeRightX = 0;
		eyeRightY = 0;
	}

	function handlePasswordBlur() {
		isPasswordFocused = false;
	}

	let isSubmitting = $state(false);

	async function handleSubmit(e: Event) {
		e.preventDefault();
		isSubmitting = true;

		const button = (e.target as HTMLFormElement).querySelector('button');
		if (button) {
			button.style.animation = 'buttonSuccess 0.6s ease-out';
		}

		await new Promise((resolve) => setTimeout(resolve, 600));

		console.log('Login:', { email, password });

		setTimeout(() => {
			isSubmitting = false;
			if (button) {
				button.style.animation = '';
			}
		}, 1000);
	}
</script>

<div class="login-container">
	<div class="login-box">
		<div class="character" class:password-focused={isPasswordFocused}>
			<svg width="280" height="340" viewBox="0 0 280 340">
				<!-- Shadow -->
				<ellipse cx="140" cy="325" rx="75" ry="12" fill="#00000015" />

				<!-- Body -->
				<ellipse cx="140" cy="250" rx="70" ry="80" fill="#8B6F47" />
				<ellipse cx="140" cy="255" rx="55" ry="65" fill="#D4A574" />

				<!-- Legs/Bottom -->
				<ellipse cx="115" cy="310" rx="25" ry="30" fill="#8B6F47" />
				<ellipse cx="165" cy="310" rx="25" ry="30" fill="#8B6F47" />
				<ellipse cx="115" cy="318" rx="18" ry="12" fill="#D4A574" />
				<ellipse cx="165" cy="318" rx="18" ry="12" fill="#D4A574" />

				<!-- Head -->
				<ellipse cx="140" cy="110" rx="75" ry="80" fill="#8B6F47" />

				<!-- Snout area -->
				<ellipse cx="140" cy="130" rx="50" ry="45" fill="#D4A574" />

				<!-- Ears -->
				<circle cx="80" cy="65" r="28" fill="#8B6F47" />
				<circle cx="200" cy="65" r="28" fill="#8B6F47" />
				<circle cx="80" cy="65" r="18" fill="#D4A574" />
				<circle cx="200" cy="65" r="18" fill="#D4A574" />

				<!-- Nose -->
				<ellipse cx="140" cy="135" rx="18" ry="14" fill="#4A3728" />
				<ellipse cx="135" cy="132" rx="5" ry="4" fill="#FFFFFF80" />

				<!-- Arms (when not covering eyes) -->
				{#if !isPasswordFocused}
					<g class="arms-down">
						<!-- Left arm -->
						<ellipse
							cx="80"
							cy="260"
							rx="22"
							ry="60"
							fill="#8B6F47"
							transform="rotate(-10 80 260)"
						/>
						<!-- Left paw -->
						<circle cx="65" cy="310" r="28" fill="#8B6F47" />
						<ellipse cx="65" cy="315" rx="20" ry="16" fill="#D4A574" />
						<!-- Paw pads -->
						<circle cx="58" cy="308" r="4" fill="#6B5239" />
						<circle cx="65" cy="306" r="4" fill="#6B5239" />
						<circle cx="72" cy="308" r="4" fill="#6B5239" />

						<!-- Right arm -->
						<ellipse
							cx="200"
							cy="260"
							rx="22"
							ry="60"
							fill="#8B6F47"
							transform="rotate(10 200 260)"
						/>
						<!-- Right paw -->
						<circle cx="215" cy="310" r="28" fill="#8B6F47" />
						<ellipse cx="215" cy="315" rx="20" ry="16" fill="#D4A574" />
						<!-- Paw pads -->
						<circle cx="208" cy="308" r="4" fill="#6B5239" />
						<circle cx="215" cy="306" r="4" fill="#6B5239" />
						<circle cx="222" cy="308" r="4" fill="#6B5239" />
					</g>
				{/if}

				<!-- Eyes -->
				{#if !isPasswordFocused}
					<!-- Normal eyes with pupils following mouse -->
					<g class="eyes">
						<!-- Left eye -->
						<circle cx="110" cy="100" r="16" fill="white" />
						<circle
							cx={110 + eyeLeftX}
							cy={100 + eyeLeftY}
							r="9"
							fill="#2C1810"
							style="transition: all 0.1s ease-out;"
						/>
						<circle
							cx={112 + eyeLeftX}
							cy={98 + eyeLeftY}
							r="3"
							fill="white"
							style="transition: all 0.1s ease-out;"
						/>

						<!-- Right eye -->
						<circle cx="170" cy="100" r="16" fill="white" />
						<circle
							cx={170 + eyeRightX}
							cy={100 + eyeRightY}
							r="9"
							fill="#2C1810"
							style="transition: all 0.1s ease-out;"
						/>
						<circle
							cx={172 + eyeRightX}
							cy={98 + eyeRightY}
							r="3"
							fill="white"
							style="transition: all 0.1s ease-out;"
						/>
					</g>
				{:else}
					<!-- Surprised eyes -->
					<g class="eyes-surprised">
						<!-- Left eye -->
						<circle cx="110" cy="100" r="18" fill="white" />
						<circle cx="110" cy="102" r="12" fill="#2C1810" />
						<circle cx="112" cy="99" r="4" fill="white" />

						<!-- Right eye -->
						<circle cx="170" cy="100" r="18" fill="white" />
						<circle cx="170" cy="102" r="12" fill="#2C1810" />
						<circle cx="172" cy="99" r="4" fill="white" />
					</g>
				{/if}

				<!-- Mouth -->
				{#if isPasswordFocused}
					<ellipse cx="140" cy="153" rx="12" ry="15" fill="#4A3728" />
				{:else}
					<path d="M 115 150 Q 140 158 165 150" stroke="#4A3728" stroke-width="2.5" fill="none" stroke-linecap="round" />
				{/if}

				<!-- Arms covering eyes (when password focused) -->
				{#if isPasswordFocused}
					<g class="arms-covering">
						<!-- Left arm raised -->
						<g style="animation: raiseLeftArm 0.5s ease-out;">
							<ellipse
								cx="95"
								cy="145"
								rx="22"
								ry="60"
								fill="#8B6F47"
								transform="rotate(-40 95 145)"
							/>
							<!-- Left paw covering eye -->
							<g transform="translate(110, 100)">
								<circle cx="0" cy="0" r="30" fill="#8B6F47" />
								<ellipse cx="0" cy="0" rx="25" ry="20" fill="#D4A574" transform="rotate(-15)" />
								<!-- Paw details -->
								{#if showPassword}
									<!-- Spread paw pads (peeking) -->
									<g class="paw-spread">
										<ellipse
											cx="-20"
											cy="-5"
											rx="6"
											ry="10"
											fill="#6B5239"
											transform="rotate(-50)"
										/>
										<ellipse
											cx="-12"
											cy="-12"
											rx="6"
											ry="11"
											fill="#6B5239"
											transform="rotate(-30)"
										/>
										<ellipse cx="0" cy="-15" rx="6" ry="11" fill="#6B5239" transform="rotate(-10)" />
										<ellipse cx="10" cy="-12" rx="6" ry="10" fill="#6B5239" transform="rotate(15)" />
										<ellipse cx="16" cy="-5" rx="6" ry="9" fill="#6B5239" transform="rotate(40)" />
										<ellipse cx="0" cy="8" rx="9" ry="11" fill="#6B5239" />
									</g>
								{:else}
									<!-- Closed paw pads -->
									<g class="paw-closed">
										<ellipse
											cx="-15"
											cy="-3"
											rx="6"
											ry="9"
											fill="#6B5239"
											transform="rotate(-40)"
										/>
										<ellipse
											cx="-8"
											cy="-10"
											rx="6"
											ry="10"
											fill="#6B5239"
											transform="rotate(-20)"
										/>
										<ellipse cx="0" cy="-12" rx="6" ry="10" fill="#6B5239" />
										<ellipse cx="8" cy="-10" rx="6" ry="10" fill="#6B5239" transform="rotate(20)" />
										<ellipse cx="15" cy="-3" rx="6" ry="9" fill="#6B5239" transform="rotate(40)" />
										<ellipse cx="0" cy="8" rx="9" ry="11" fill="#6B5239" />
									</g>
								{/if}
							</g>
						</g>

						<!-- Right arm raised -->
						<g style="animation: raiseRightArm 0.5s ease-out;">
							<ellipse
								cx="185"
								cy="145"
								rx="22"
								ry="60"
								fill="#8B6F47"
								transform="rotate(40 185 145)"
							/>
							<!-- Right paw covering eye -->
							<g transform="translate(170, 100)">
								<circle cx="0" cy="0" r="30" fill="#8B6F47" />
								<ellipse cx="0" cy="0" rx="25" ry="20" fill="#D4A574" transform="rotate(15)" />
								<!-- Paw details -->
								{#if showPassword}
									<!-- Spread paw pads (peeking) -->
									<g class="paw-spread">
										<ellipse cx="20" cy="-5" rx="6" ry="10" fill="#6B5239" transform="rotate(50)" />
										<ellipse cx="12" cy="-12" rx="6" ry="11" fill="#6B5239" transform="rotate(30)" />
										<ellipse cx="0" cy="-15" rx="6" ry="11" fill="#6B5239" transform="rotate(10)" />
										<ellipse cx="-10" cy="-12" rx="6" ry="10" fill="#6B5239" transform="rotate(-15)" />
										<ellipse cx="-16" cy="-5" rx="6" ry="9" fill="#6B5239" transform="rotate(-40)" />
										<ellipse cx="0" cy="8" rx="9" ry="11" fill="#6B5239" />
									</g>
								{:else}
									<!-- Closed paw pads -->
									<g class="paw-closed">
										<ellipse cx="15" cy="-3" rx="6" ry="9" fill="#6B5239" transform="rotate(40)" />
										<ellipse cx="8" cy="-10" rx="6" ry="10" fill="#6B5239" transform="rotate(20)" />
										<ellipse cx="0" cy="-12" rx="6" ry="10" fill="#6B5239" />
										<ellipse cx="-8" cy="-10" rx="6" ry="10" fill="#6B5239" transform="rotate(-20)" />
										<ellipse cx="-15" cy="-3" rx="6" ry="9" fill="#6B5239" transform="rotate(-40)" />
										<ellipse cx="0" cy="8" rx="9" ry="11" fill="#6B5239" />
									</g>
								{/if}
							</g>
						</g>
					</g>
				{/if}
			</svg>
		</div>

		<h1>로그인</h1>

		<form onsubmit={handleSubmit}>
			<div class="form-group">
				<label for="email">이메일</label>
				<input
					type="email"
					id="email"
					bind:value={email}
					placeholder="your@email.com"
					required
				/>
			</div>

			<div class="form-group">
				<label for="password">비밀번호</label>
				<input
					type={showPassword ? 'text' : 'password'}
					id="password"
					bind:value={password}
					placeholder="••••••••"
					onfocus={handlePasswordFocus}
					onblur={handlePasswordBlur}
					required
				/>
			</div>

			<div class="form-group checkbox-group">
				<label>
					<input type="checkbox" bind:checked={showPassword} />
					<span>비밀번호 보기</span>
				</label>
			</div>

			<button type="submit" class="login-button" disabled={isSubmitting}>
				{isSubmitting ? '로그인 중...' : '로그인'}
			</button>
		</form>
	</div>
</div>

<style>
	.login-container {
		min-height: 100vh;
		display: flex;
		align-items: center;
		justify-content: center;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		padding: 20px;
		position: relative;
		overflow: hidden;
	}

	.login-container::before {
		content: '';
		position: absolute;
		width: 200%;
		height: 200%;
		background: radial-gradient(circle, rgba(255, 255, 255, 0.1) 1px, transparent 1px);
		background-size: 50px 50px;
		animation: backgroundMove 20s linear infinite;
		pointer-events: none;
	}

	@keyframes backgroundMove {
		0% {
			transform: translate(0, 0);
		}
		100% {
			transform: translate(50px, 50px);
		}
	}

	.login-box {
		background: white;
		border-radius: 20px;
		padding: 40px;
		box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
		width: 100%;
		max-width: 400px;
		animation: boxFloatIn 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
		position: relative;
		z-index: 1;
	}

	@keyframes boxFloatIn {
		0% {
			opacity: 0;
			transform: translateY(30px) scale(0.95);
		}
		100% {
			opacity: 1;
			transform: translateY(0) scale(1);
		}
	}

	.character {
		display: flex;
		justify-content: center;
		margin-bottom: 30px;
		animation: characterAppear 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) 0.2s backwards;
	}

	@keyframes characterAppear {
		0% {
			opacity: 0;
			transform: scale(0.3) translateY(-50px);
		}
		50% {
			transform: scale(1.1) translateY(0px);
		}
		100% {
			opacity: 1;
			transform: scale(1) translateY(0);
		}
	}

	h1 {
		text-align: center;
		color: #333;
		margin-bottom: 30px;
		font-size: 28px;
		animation: titleSlideIn 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) 0.3s backwards;
		position: relative;
	}

	@keyframes titleSlideIn {
		0% {
			opacity: 0;
			transform: translateX(-30px);
		}
		100% {
			opacity: 1;
			transform: translateX(0);
		}
	}

	h1::after {
		content: '';
		position: absolute;
		bottom: -10px;
		left: 50%;
		transform: translateX(-50%);
		width: 0;
		height: 3px;
		background: linear-gradient(90deg, #667eea, #764ba2);
		animation: underlineGrow 0.6s ease-out 0.8s forwards;
		border-radius: 2px;
	}

	@keyframes underlineGrow {
		0% {
			width: 0;
		}
		100% {
			width: 60px;
		}
	}

	.form-group {
		margin-bottom: 20px;
		animation: formGroupFadeIn 0.5s ease-out backwards;
	}

	.form-group:nth-child(1) {
		animation-delay: 0.4s;
	}

	.form-group:nth-child(2) {
		animation-delay: 0.5s;
	}

	.form-group:nth-child(3) {
		animation-delay: 0.6s;
	}

	@keyframes formGroupFadeIn {
		0% {
			opacity: 0;
			transform: translateY(20px);
		}
		100% {
			opacity: 1;
			transform: translateY(0);
		}
	}

	label {
		display: block;
		margin-bottom: 8px;
		color: #555;
		font-weight: 500;
		transition: all 0.3s ease;
		position: relative;
		padding-left: 4px;
	}

	label::before {
		content: '';
		position: absolute;
		left: 0;
		top: 50%;
		transform: translateY(-50%);
		width: 0;
		height: 100%;
		background: linear-gradient(90deg, #667eea, transparent);
		transition: width 0.3s ease;
		border-radius: 2px;
	}

	.form-group:focus-within label {
		color: #667eea;
		transform: translateX(4px);
	}

	.form-group:focus-within label::before {
		width: 3px;
	}

	input[type='email'],
	input[type='password'],
	input[type='text'] {
		width: 100%;
		padding: 12px;
		border: 2px solid #e0e0e0;
		border-radius: 8px;
		font-size: 16px;
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
		box-sizing: border-box;
		background: linear-gradient(to bottom, #ffffff, #fafafa);
	}

	input[type='email']:hover,
	input[type='password']:hover,
	input[type='text']:hover {
		border-color: #c0c0c0;
		transform: translateY(-1px);
		box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
	}

	input[type='email']:focus,
	input[type='password']:focus,
	input[type='text']:focus {
		outline: none;
		border-color: #667eea;
		box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1), 0 4px 12px rgba(102, 126, 234, 0.15);
		transform: translateY(-2px);
		background: #ffffff;
		animation: inputFocusPulse 0.6s ease-out;
	}

	@keyframes inputFocusPulse {
		0% {
			box-shadow: 0 0 0 0 rgba(102, 126, 234, 0.4);
		}
		50% {
			box-shadow: 0 0 0 8px rgba(102, 126, 234, 0);
		}
		100% {
			box-shadow: 0 0 0 4px rgba(102, 126, 234, 0.1), 0 4px 12px rgba(102, 126, 234, 0.15);
		}
	}

	/* Typing indicator animation */
	input[type='email']:not(:placeholder-shown),
	input[type='password']:not(:placeholder-shown),
	input[type='text']:not(:placeholder-shown) {
		border-color: #a0a0a0;
	}

	/* Loading shimmer effect on inputs */
	input[type='email'],
	input[type='password'],
	input[type='text'] {
		position: relative;
	}

	input[type='email']::placeholder,
	input[type='password']::placeholder,
	input[type='text']::placeholder {
		color: #b0b0b0;
		transition: all 0.3s ease;
	}

	input[type='email']:focus::placeholder,
	input[type='password']:focus::placeholder,
	input[type='text']:focus::placeholder {
		color: #d0d0d0;
		transform: translateX(5px);
	}

	.checkbox-group {
		margin-bottom: 25px;
	}

	.checkbox-group label {
		display: flex;
		align-items: center;
		cursor: pointer;
		user-select: none;
		transition: all 0.3s ease;
		padding: 8px;
		margin: -8px;
		border-radius: 6px;
	}

	.checkbox-group label:hover {
		background: rgba(102, 126, 234, 0.05);
	}

	.checkbox-group input[type='checkbox'] {
		width: 20px;
		height: 20px;
		margin-right: 10px;
		cursor: pointer;
		appearance: none;
		border: 2px solid #d0d0d0;
		border-radius: 4px;
		transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
		position: relative;
		background: white;
	}

	.checkbox-group input[type='checkbox']:hover {
		border-color: #667eea;
		transform: scale(1.1);
	}

	.checkbox-group input[type='checkbox']:checked {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border-color: #667eea;
		animation: checkboxBounce 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
	}

	@keyframes checkboxBounce {
		0% {
			transform: scale(0.8);
		}
		50% {
			transform: scale(1.2);
		}
		100% {
			transform: scale(1);
		}
	}

	.checkbox-group input[type='checkbox']:checked::after {
		content: '✓';
		position: absolute;
		color: white;
		font-size: 14px;
		font-weight: bold;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		animation: checkmarkAppear 0.3s ease-out;
	}

	@keyframes checkmarkAppear {
		0% {
			opacity: 0;
			transform: translate(-50%, -50%) scale(0) rotate(-45deg);
		}
		100% {
			opacity: 1;
			transform: translate(-50%, -50%) scale(1) rotate(0deg);
		}
	}

	.checkbox-group span {
		font-size: 14px;
		transition: color 0.3s ease;
	}

	.checkbox-group label:hover span {
		color: #667eea;
	}

	.login-button {
		width: 100%;
		padding: 14px;
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		color: white;
		border: none;
		border-radius: 8px;
		font-size: 16px;
		font-weight: 600;
		cursor: pointer;
		transition: all 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
		position: relative;
		overflow: hidden;
		animation: buttonFadeIn 0.5s ease-out 0.7s backwards;
	}

	@keyframes buttonFadeIn {
		0% {
			opacity: 0;
			transform: translateY(20px);
		}
		100% {
			opacity: 1;
			transform: translateY(0);
		}
	}

	.login-button::before {
		content: '';
		position: absolute;
		top: 50%;
		left: 50%;
		width: 0;
		height: 0;
		border-radius: 50%;
		background: rgba(255, 255, 255, 0.3);
		transform: translate(-50%, -50%);
		transition: width 0.6s ease, height 0.6s ease;
	}

	.login-button:hover::before {
		width: 300px;
		height: 300px;
	}

	.login-button:hover {
		transform: translateY(-3px) scale(1.02);
		box-shadow: 0 15px 35px rgba(102, 126, 234, 0.4), 0 5px 15px rgba(0, 0, 0, 0.1);
	}

	.login-button:active {
		transform: translateY(-1px) scale(0.98);
		box-shadow: 0 5px 15px rgba(102, 126, 234, 0.3);
	}

	.login-button:disabled {
		opacity: 0.7;
		cursor: not-allowed;
		animation: buttonLoading 1s ease-in-out infinite;
	}

	@keyframes buttonLoading {
		0%,
		100% {
			opacity: 0.7;
		}
		50% {
			opacity: 1;
		}
	}

	@keyframes buttonSuccess {
		0% {
			transform: scale(1);
		}
		25% {
			transform: scale(0.95);
		}
		50% {
			transform: scale(1.05);
			background: linear-gradient(135deg, #51cf66 0%, #37b24d 100%);
		}
		100% {
			transform: scale(1);
		}
	}

	/* Floating particles effect */
	@keyframes floatUp {
		0% {
			transform: translateY(0) scale(1);
			opacity: 1;
		}
		100% {
			transform: translateY(-100px) scale(0);
			opacity: 0;
		}
	}

	/* Glow effect for password input */
	input[type='password']:focus {
		animation: inputFocusPulse 0.6s ease-out, passwordGlow 2s ease-in-out infinite;
	}

	@keyframes passwordGlow {
		0%,
		100% {
			filter: drop-shadow(0 0 0px rgba(102, 126, 234, 0));
		}
		50% {
			filter: drop-shadow(0 0 8px rgba(102, 126, 234, 0.3));
		}
	}

	/* Smooth form appearance on load */
	form {
		animation: formAppear 0.8s cubic-bezier(0.34, 1.56, 0.64, 1) 0.4s backwards;
	}

	@keyframes formAppear {
		0% {
			opacity: 0;
			transform: scale(0.9);
		}
		100% {
			opacity: 1;
			transform: scale(1);
		}
	}

	/* Add a subtle gradient animation to the login box */
	@keyframes gradientShift {
		0% {
			background-position: 0% 50%;
		}
		50% {
			background-position: 100% 50%;
		}
		100% {
			background-position: 0% 50%;
		}
	}

	/* Hover effects for entire login box */
	.login-box:hover {
		box-shadow: 0 25px 70px rgba(0, 0, 0, 0.35), 0 10px 25px rgba(102, 126, 234, 0.2);
	}

	/* Ear movement when focused */
	.character.password-focused svg circle:nth-of-type(5),
	.character.password-focused svg circle:nth-of-type(7) {
		animation: earAlert 0.5s ease-out;
	}

	@keyframes earAlert {
		0% {
			transform: rotate(0deg);
		}
		25% {
			transform: rotate(-15deg) translateY(-3px);
		}
		50% {
			transform: rotate(10deg) translateY(-5px);
		}
		75% {
			transform: rotate(-5deg) translateY(-2px);
		}
		100% {
			transform: rotate(0deg);
		}
	}

	/* Add micro-interactions for all interactive elements */
	input,
	button,
	label {
		-webkit-tap-highlight-color: transparent;
	}

	/* Custom scrollbar for the page */
	:global(body)::-webkit-scrollbar {
		width: 8px;
	}

	:global(body)::-webkit-scrollbar-track {
		background: #f1f1f1;
	}

	:global(body)::-webkit-scrollbar-thumb {
		background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
		border-radius: 4px;
	}

	:global(body)::-webkit-scrollbar-thumb:hover {
		background: linear-gradient(135deg, #5568d3 0%, #663a8e 100%);
	}

	/* Add ripple effect on button click */
	@keyframes ripple {
		0% {
			transform: translate(-50%, -50%) scale(0);
			opacity: 1;
		}
		100% {
			transform: translate(-50%, -50%) scale(4);
			opacity: 0;
		}
	}

	/* Smooth transitions for password visibility toggle */
	input[type='text'],
	input[type='password'] {
		font-family: inherit;
		letter-spacing: 0.05em;
	}

	input[type='password'] {
		letter-spacing: 0.3em;
	}

	/* Add focus ring animation */
	*:focus-visible {
		outline: 2px solid #667eea;
		outline-offset: 2px;
		border-radius: 4px;
		animation: focusRing 0.3s ease-out;
	}

	@keyframes focusRing {
		0% {
			outline-color: transparent;
			outline-width: 0;
		}
		100% {
			outline-color: #667eea;
			outline-width: 2px;
		}
	}

	/* Add subtle shine effect on login box */
	.login-box::before {
		content: '';
		position: absolute;
		top: -50%;
		left: -50%;
		width: 200%;
		height: 200%;
		background: linear-gradient(
			45deg,
			transparent 30%,
			rgba(255, 255, 255, 0.1) 50%,
			transparent 70%
		);
		animation: shine 8s ease-in-out infinite;
		pointer-events: none;
	}

	@keyframes shine {
		0% {
			transform: translateX(-100%) translateY(-100%) rotate(45deg);
		}
		100% {
			transform: translateX(100%) translateY(100%) rotate(45deg);
		}
	}

	/* Character tilt on hover */
	.character:not(.password-focused):hover svg {
		animation: characterTilt 0.6s ease-in-out;
	}

	@keyframes characterTilt {
		0%,
		100% {
			transform: rotate(0deg);
		}
		25% {
			transform: rotate(-3deg);
		}
		75% {
			transform: rotate(3deg);
		}
	}

	/* Ultra smooth arm raising animations with bounce */
	@keyframes raiseLeftArm {
		0% {
			transform: translateY(180px) translateX(-30px) rotate(-20deg);
			opacity: 0;
			filter: blur(2px);
		}
		40% {
			transform: translateY(60px) translateX(-10px) rotate(-10deg);
			opacity: 0.8;
			filter: blur(0.5px);
		}
		65% {
			transform: translateY(-8px) translateX(2px) rotate(3deg);
			opacity: 1;
			filter: blur(0px);
		}
		80% {
			transform: translateY(3px) translateX(-1px) rotate(-2deg);
		}
		100% {
			transform: translateY(0) translateX(0) rotate(0deg);
			opacity: 1;
			filter: blur(0px);
		}
	}

	@keyframes raiseRightArm {
		0% {
			transform: translateY(180px) translateX(30px) rotate(20deg);
			opacity: 0;
			filter: blur(2px);
		}
		40% {
			transform: translateY(60px) translateX(10px) rotate(10deg);
			opacity: 0.8;
			filter: blur(0.5px);
		}
		65% {
			transform: translateY(-8px) translateX(-2px) rotate(-3deg);
			opacity: 1;
			filter: blur(0px);
		}
		80% {
			transform: translateY(3px) translateX(1px) rotate(2deg);
		}
		100% {
			transform: translateY(0) translateX(0) rotate(0deg);
			opacity: 1;
			filter: blur(0px);
		}
	}

	/* Paw spread animation - very detailed */
	.paw-spread {
		animation: spreadPaw 0.6s cubic-bezier(0.34, 1.56, 0.64, 1);
	}

	@keyframes spreadPaw {
		0% {
			transform: scale(0.7) rotate(-10deg);
			opacity: 0.8;
		}
		30% {
			transform: scale(1.15) rotate(5deg);
			opacity: 1;
		}
		50% {
			transform: scale(0.95) rotate(-3deg);
		}
		70% {
			transform: scale(1.05) rotate(2deg);
		}
		100% {
			transform: scale(1) rotate(0deg);
			opacity: 1;
		}
	}

	/* Paw close animation */
	.paw-closed {
		animation: closePaw 0.4s cubic-bezier(0.4, 0, 0.2, 1);
	}

	@keyframes closePaw {
		0% {
			transform: scale(1.2) rotate(5deg);
		}
		50% {
			transform: scale(0.9) rotate(-3deg);
		}
		100% {
			transform: scale(1) rotate(0deg);
		}
	}

	/* Idle arm swing animation */
	.arms-down {
		animation: idleArmsSwing 4s ease-in-out infinite;
		transform-origin: center top;
	}

	@keyframes idleArmsSwing {
		0%,
		100% {
			transform: rotate(0deg) translateY(0px);
		}
		25% {
			transform: rotate(-1deg) translateY(-2px);
		}
		50% {
			transform: rotate(1deg) translateY(0px);
		}
		75% {
			transform: rotate(-0.5deg) translateY(-1px);
		}
	}

	/* Breathing animation for body */
	:global(.character svg ellipse:nth-of-type(2)) {
		animation: breathe 3s ease-in-out infinite;
		transform-origin: center;
	}

	@keyframes breathe {
		0%,
		100% {
			transform: scale(1);
		}
		50% {
			transform: scale(1.02);
		}
	}

	/* Eye animations */
	.eyes {
		animation: blink 5s ease-in-out infinite;
	}

	@keyframes blink {
		0%,
		90%,
		100% {
			transform: scaleY(1);
		}
		92%,
		96% {
			transform: scaleY(0.1);
		}
		94% {
			transform: scaleY(0.05);
		}
	}

	.eyes-surprised {
		animation: eyesSurprised 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
	}

	@keyframes eyesSurprised {
		0% {
			transform: scale(0.8);
		}
		50% {
			transform: scale(1.15);
		}
		100% {
			transform: scale(1);
		}
	}

	/* Shadow pulse */
	:global(.character svg ellipse:first-of-type) {
		animation: shadowPulse 3s ease-in-out infinite;
	}

	@keyframes shadowPulse {
		0%,
		100% {
			transform: scale(1) translateY(0);
			opacity: 0.08;
		}
		50% {
			transform: scale(1.05) translateY(1px);
			opacity: 0.12;
		}
	}

	/* Ear wiggle when not focused */
	:global(.character:not(.password-focused) svg circle:nth-of-type(5)),
	:global(.character:not(.password-focused) svg circle:nth-of-type(7)) {
		animation: earWiggle 6s ease-in-out infinite;
		transform-origin: center;
	}

	@keyframes earWiggle {
		0%,
		90%,
		100% {
			transform: rotate(0deg);
		}
		92% {
			transform: rotate(-5deg);
		}
		94% {
			transform: rotate(5deg);
		}
		96% {
			transform: rotate(-3deg);
		}
		98% {
			transform: rotate(0deg);
		}
	}

	/* Character container animations */
	.character {
		transition: transform 0.3s cubic-bezier(0.34, 1.56, 0.64, 1);
	}

	.character:hover {
		transform: translateY(-5px);
	}

	/* Smooth transitions for all SVG elements */
	:global(.character svg *) {
		transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
	}

	/* Nose wiggle animation */
	:global(.character svg ellipse:nth-of-type(8)) {
		animation: noseWiggle 2s ease-in-out infinite;
		transform-origin: center;
	}

	@keyframes noseWiggle {
		0%,
		100% {
			transform: scale(1);
		}
		50% {
			transform: scale(1.1);
		}
	}
</style>
