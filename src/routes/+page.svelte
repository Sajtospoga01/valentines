<script lang="ts">
	import { spring } from 'svelte/motion';
	import { fade } from 'svelte/transition';

	let accepted = false;

	let coords = spring(
		{ x: 0, y: 0 },
		{
			stiffness: 0.05,
			damping: 0.25
		}
	);

	let noPos = { top: 60, left: 50 };
	let noBtn: HTMLButtonElement;

	// SVGs for pixel art buttons
	const pixelHeart = `
		<svg viewBox="0 0 12 11" shape-rendering="crispEdges" width="16" height="16" style="vertical-align: middle;">
			<path d="M3 0h2v1h-2z M7 0h2v1h-2z M2 1h1v1h-1z M5 1h2v1h-2z M9 1h1v1h-1z M1 2h1v1h-1z M10 2h1v1h-1z M0 3h1v3h-1z M11 3h1v3h-1z M1 6h1v1h-1z M10 6h1v1h-1z M2 7h1v1h-1z M9 7h1v1h-1z M3 8h1v1h-1z M8 8h1v1h-1z M4 9h1v1h-1z M7 9h1v1h-1z M5 10h2v1h-2z" fill="#fff"/>
			<path d="M3 1h2v1h-2z M7 1h2v1h-2z M2 2h3v1h-3z M7 2h3v1h-3z M1 3h10v3h-10z M2 6h8v1h-8z M3 7h6v1h-6z M4 8h4v1h-4z M5 9h2v1h-2z" fill="currentColor"/>
			<rect x="2" y="2" width="1" height="1" fill="#fff" opacity="0.5"/>
		</svg>`;

	const pixelBrokenHeart = `
		<svg viewBox="0 0 12 11" shape-rendering="crispEdges" width="16" height="16" style="vertical-align: middle;">
			<path d="M3 0h2v1h-2z M7 0h2v1h-2z M2 1h1v1h-1z M5 1h2v1h-2z M9 1h1v1h-1z M1 2h1v1h-1z M10 2h1v1h-1z M0 3h1v3h-1z M11 3h1v3h-1z M1 6h1v1h-1z M10 6h1v1h-1z M2 7h1v1h-1z M9 7h1v1h-1z M3 8h1v1h-1z M8 8h1v1h-1z M4 9h1v1h-1z M7 9h1v1h-1z M5 10h2v1h-2z" fill="currentColor"/>
			<path d="M3 1h2v1h-2z M7 1h2v1h-2z M2 2h3v1h-3z M7 2h3v1h-3z M1 3h4v1h-4z M7 3h4v1h-4z M1 4h3v1h-3z M8 4h3v1h-3z M1 5h4v1h-4z M7 5h4v1h-4z M2 6h2v1h-2z M6 6h4v1h-4z M3 7h2v1h-2z M7 7h2v1h-2z M4 8h1v1h-1z M7 8h1v1h-1z M5 9h2v1h-2z" fill="#ff4d6d"/>
			<path d="M5 2h2v1h-2z M5 3h2v2h-2z M4 4h1v2h-1z M6 4h2v2h-2z M4 6h2v1h-2z M5 7h2v1h-2z M5 8h2v1h-2z" fill="#7a1230"/>
		</svg>`;

	const pixelController = `
		<svg viewBox="0 0 16 12" shape-rendering="crispEdges" width="16" height="16" style="vertical-align: middle;">
			<path d="M2 1h12v1h-12z M1 2h14v1h-14z M0 3h16v6h-16z M1 9h14v1h-14z M2 10h12v1h-12z" fill="#333"/>
			<path d="M2 4h4v4h-4z M10 5h1v1h-1z M12 5h1v1h-1z M11 6h1v1h-1z M13 6h1v1h-1z" fill="#555"/>
			<path d="M3 5h1v2h-1z M2 6h3v1h-3z" fill="#111"/> <!-- D-pad -->
			<path d="M10 5h1v1h-1z" fill="#ff4d6d"/> <!-- A button -->
			<path d="M12 5h1v1h-1z" fill="#ff4d6d"/> <!-- B button -->
		</svg>`;

	function handleMove(event: MouseEvent) {
		const { clientX, clientY } = event;
		coords.set({ x: clientX, y: clientY });

		// Manual collision detection because 'Yes' button might block pointer events
		if (noBtn && !accepted) {
			const rect = noBtn.getBoundingClientRect();
			const buffer = 50; // Distance to trigger dodge

			// Check if mouse is near the "No" button
			if (
				clientX > rect.left - buffer &&
				clientX < rect.right + buffer &&
				clientY > rect.top - buffer &&
				clientY < rect.bottom + buffer
			) {
				dodge();
			}
		}
	}

	function dodge() {
		noPos = {
			top: Math.random() * 80 + 10,
			left: Math.random() * 80 + 10
		};
	}
</script>

<svelte:window on:mousemove={handleMove} />

<svelte:head>
	<title>{accepted ? 'Yay! 💖' : 'Will You Be My Valentine?'}</title>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<main class="valentine">
	{#if accepted}
		<div class="success" in:fade>
			<h1>Yay! I knew you'd say yes!<span class="icon">{@html pixelHeart}</span></h1>

			<a href="/minigame" class="minigame-btn">
				Go defend our love! <span class="icon">{@html pixelController}</span>
			</a>
		</div>
	{:else}
		<div class="question" out:fade>
			<h1>Will you be my Valentine?</h1>

			<button
				class="yes"
				style="top: {$coords.y}px; left: {$coords.x}px;"
				on:click={() => (accepted = true)}
			>
				Yes <span class="icon">{@html pixelHeart}</span>
			</button>

			<button class="no" bind:this={noBtn} style="top: {noPos.top}%; left: {noPos.left}%;">
				No <span class="icon">{@html pixelBrokenHeart}</span>
			</button>
		</div>
	{/if}
</main>

<style>
	:global(body) {
		margin: 0;
		font-family: 'Press Start 2P', cursive; /* Minecraft-style font */
		background: radial-gradient(circle at top, #ffe1ec, #ffb3c7);
		min-height: 100vh;
		overflow: hidden;
	}

	.valentine {
		min-height: 100vh;
		position: relative;
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		text-align: center;
		gap: 2rem;
		padding: 2rem;
		color: #7a1230;
		text-shadow: 2px 2px 0px #ffe1ec;
	}

	/* Wrapper divs for transition */
	.question,
	.success {
		display: flex;
		flex-direction: column;
		align-items: center;
		gap: 2rem; /* Increased gap for pixel font readability */
		width: 100%;
	}

	h1 {
		font-size: clamp(1.5rem, 3vw, 2.5rem); /* Slightly smaller for wide pixel font */
		line-height: 1.5;
		margin: 0;
		z-index: 10;
		pointer-events: none;
	}

	p {
		font-size: clamp(0.8rem, 1.5vw, 1rem);
		margin: 0;
		z-index: 10;
		pointer-events: none;
	}

	button {
		position: fixed;
		border: 4px solid #000; /* Chunky borders */
		font-family: 'Press Start 2P', cursive;
		font-size: 1rem;
		padding: 1rem 1.5rem;
		border-radius: 0; /* No round corners */
		cursor: pointer;
		z-index: 20;
		box-shadow: 4px 4px 0px #000; /* Hard shadow */
		image-rendering: pixelated;
	}

	button:active {
		box-shadow: 0px 0px 0px #000;
		transform: translate(4px, 4px) !important; /* Move down-right on click */
	}

	.yes {
		background: #ff4d6d;
		color: #fff;
		transform: translate(-50%, -50%);
		cursor: none;
		z-index: 100;
	}

	.yes:active {
		/* Override the default button:active transform for the centering logic */
		transform: translate(calc(-50% + 4px), calc(-50% + 4px)) !important;
	}

	.no {
		background: #fff;
		color: #ff4d6d;
		transform: translate(-50%, -50%);
		transition:
			top 0.3s ease,
			left 0.3s ease;
	}

	.minigame-btn {
		margin-top: 2rem;
		background: #fff;
		color: #ff4d6d;
		text-decoration: none;
		font-family: 'Press Start 2P', cursive;
		font-size: 0.9rem;
		padding: 1rem 1.5rem;
		border: 4px solid #000;
		border-radius: 0;
		box-shadow: 4px 4px 0px #000;
		transition: none;
		z-index: 50;
		pointer-events: auto;
		display: inline-block;
	}

	.minigame-btn:hover {
		background: #ffe1ec;
		transform: translate(-2px, -2px);
		box-shadow: 6px 6px 0px #000;
	}

	.minigame-btn:active {
		transform: translate(2px, 2px);
		box-shadow: 0px 0px 0px #000;
	}

	.icon {
		display: inline-block;
		vertical-align: text-top;
		width: 1em;
		height: 1em;
	}

	.icon :global(svg) {
		width: 100%;
		height: 100%;
		display: block;
	}
</style>
