<script lang="ts">
	import { onMount, onDestroy } from 'svelte';
	import { fade } from 'svelte/transition';

	// Game state
	let gameLoop: number;
	let score = 0;
	let lives = 3;
	let gameOver = false;
	let gameWon = false;
	let playing = false;
	let paused = false;
	let showTutorial = false;
	let tutorialStep = 0;

	const TUTORIAL_STEPS = [
		"Hello Munashe! <br/> I'm so happy you're here!",
		"Listen carefully! A swarm of <span style='color: #7a1230'>Broken Hearts</span> is coming to steal your love!",
		"Use your <span style='color: #ff4d6d'>Cupid's Bow</span> to shoot them down before they reach the bottom.",
		'Earn points to buy magical upgrades in the Shop (Press ESC). <br/><br/><strong>Protect your heart!</strong>'
	];

	// Audio Context
	let audioCtx: AudioContext;

	function initAudio() {
		if (!audioCtx) {
			audioCtx = new (window.AudioContext || (window as any).webkitAudioContext)();
		}
		if (audioCtx.state === 'suspended') {
			audioCtx.resume();
		}
	}

	function playSound(type: 'shoot' | 'hit' | 'explosion' | 'powerup' | 'win' | 'lose') {
		if (!audioCtx) return;

		const osc = audioCtx.createOscillator();
		const gain = audioCtx.createGain();
		osc.connect(gain);
		gain.connect(audioCtx.destination);

		const now = audioCtx.currentTime;

		switch (type) {
			case 'shoot':
				// Pew pew: High pitch sliding down rapidly
				osc.type = 'square';
				osc.frequency.setValueAtTime(600, now);
				osc.frequency.exponentialRampToValueAtTime(200, now + 0.1);
				gain.gain.setValueAtTime(0.1, now);
				gain.gain.exponentialRampToValueAtTime(0.01, now + 0.1);
				osc.start(now);
				osc.stop(now + 0.1);
				break;

			case 'hit':
				// Short blip
				osc.type = 'triangle';
				osc.frequency.setValueAtTime(800, now);
				gain.gain.setValueAtTime(0.1, now);
				gain.gain.exponentialRampToValueAtTime(0.01, now + 0.05);
				osc.start(now);
				osc.stop(now + 0.05);
				break;

			case 'explosion':
				// Noise-like effect (approximated with low freq sawtooth + modulation)
				osc.type = 'sawtooth';
				osc.frequency.setValueAtTime(100, now);
				osc.frequency.exponentialRampToValueAtTime(10, now + 0.3);
				gain.gain.setValueAtTime(0.2, now);
				gain.gain.exponentialRampToValueAtTime(0.01, now + 0.3);
				osc.start(now);
				osc.stop(now + 0.3);
				break;

			case 'powerup':
				// Ascending happy arpeggio
				osc.type = 'sine';
				osc.frequency.setValueAtTime(400, now);
				osc.frequency.setValueAtTime(600, now + 0.1);
				osc.frequency.setValueAtTime(800, now + 0.2);
				gain.gain.setValueAtTime(0.1, now);
				gain.gain.linearRampToValueAtTime(0, now + 0.4);
				osc.start(now);
				osc.stop(now + 0.4);
				break;

			case 'win':
				// Victory melody
				const notes = [523.25, 659.25, 783.99, 1046.5]; // C E G C
				notes.forEach((note, i) => {
					const o = audioCtx.createOscillator();
					const g = audioCtx.createGain();
					o.connect(g);
					g.connect(audioCtx.destination);
					o.type = 'square';
					o.frequency.value = note;
					g.gain.setValueAtTime(0.1, now + i * 0.1);
					g.gain.exponentialRampToValueAtTime(0.01, now + i * 0.1 + 0.2);
					o.start(now + i * 0.1);
					o.stop(now + i * 0.1 + 0.2);
				});
				break;

			case 'lose':
				// Sad slide down
				osc.type = 'sawtooth';
				osc.frequency.setValueAtTime(400, now);
				osc.frequency.linearRampToValueAtTime(100, now + 1);
				gain.gain.setValueAtTime(0.2, now);
				gain.gain.linearRampToValueAtTime(0, now + 1);
				osc.start(now);
				osc.stop(now + 1);
				break;
		}
	}

	// Entities
	let playerX = 50; // Percentage 0-100
	const PLAYER_Y = 90; // Fixed vertical position %
	let projectiles: { id: number; x: number; y: number }[] = [];
	interface Enemy {
		id: number;
		x: number;
		y: number;
		hp: number;
		maxHp: number;
		type: 'red' | 'purple' | 'black';
		color: string;
		scoreValue: number;
	}
	let enemies: Enemy[] = [];
	let particles: {
		id: number;
		x: number;
		y: number;
		vx: number;
		vy: number;
		life: number;
		decay: number;
		color: string;
		size: number;
	}[] = [];

	// Config
	const PROJECTILE_SPEED = 1.5; // % height per frame
	const ENEMY_SPEED = 0.15; // % height per frame
	let spawnRate = 1000; // ms (dynamic)
	let lastSpawn = 0;
	let nextId = 0;

	// Enemy Types Configuration
	const ENEMY_TYPES = {
		red: { hp: 1, color: '#ff4d6d', darkColor: '#7a1230', score: 10, chance: 0.7 },
		purple: { hp: 2, color: '#9d4edd', darkColor: '#5a189a', score: 30, chance: 0.2 },
		black: { hp: 3, color: '#495057', darkColor: '#212529', score: 50, chance: 0.1 }
	};

	// SVGs for pixel art
	const pixelHeart = `
		<svg viewBox="0 0 12 11" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M3 0h2v1h-2z M7 0h2v1h-2z M2 1h1v1h-1z M5 1h2v1h-2z M9 1h1v1h-1z M1 2h1v1h-1z M10 2h1v1h-1z M0 3h1v3h-1z M11 3h1v3h-1z M1 6h1v1h-1z M10 6h1v1h-1z M2 7h1v1h-1z M9 7h1v1h-1z M3 8h1v1h-1z M8 8h1v1h-1z M4 9h1v1h-1z M7 9h1v1h-1z M5 10h2v1h-2z" fill="currentColor"/>
			<path d="M3 1h2v1h-2z M7 1h2v1h-2z M2 2h3v1h-3z M7 2h3v1h-3z M1 3h10v3h-10z M2 6h8v1h-8z M3 7h6v1h-6z M4 8h4v1h-4z M5 9h2v1h-2z" fill="#ff4d6d"/>
			<rect x="2" y="2" width="1" height="1" fill="#fff" opacity="0.5"/>
		</svg>`;

	function getEnemySvg(mainColor: string, darkColor: string) {
		return `
		<svg viewBox="0 0 12 11" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M3 0h2v1h-2z M7 0h2v1h-2z M2 1h1v1h-1z M5 1h2v1h-2z M9 1h1v1h-1z M1 2h1v1h-1z M10 2h1v1h-1z M0 3h1v3h-1z M11 3h1v3h-1z M1 6h1v1h-1z M10 6h1v1h-1z M2 7h1v1h-1z M9 7h1v1h-1z M3 8h1v1h-1z M8 8h1v1h-1z M4 9h1v1h-1z M7 9h1v1h-1z M5 10h2v1h-2z" fill="currentColor"/>
			<path d="M3 1h2v1h-2z M7 1h2v1h-2z M2 2h3v1h-3z M7 2h3v1h-3z M1 3h4v1h-4z M7 3h4v1h-4z M1 4h3v1h-3z M8 4h3v1h-3z M1 5h4v1h-4z M7 5h4v1h-4z M2 6h2v1h-2z M6 6h4v1h-4z M3 7h2v1h-2z M7 7h2v1h-2z M4 8h1v1h-1z M7 8h1v1h-1z M5 9h2v1h-2z" fill="${mainColor}"/>
			<path d="M5 2h2v1h-2z M5 3h2v2h-2z M4 4h1v2h-1z M6 4h2v2h-2z M4 6h2v1h-2z M5 7h2v1h-2z M5 8h2v1h-2z" fill="${darkColor}"/>
		</svg>`;
	}

	const pixelBrokenHeart = `
		<svg viewBox="0 0 12 11" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M3 0h2v1h-2z M7 0h2v1h-2z M2 1h1v1h-1z M5 1h2v1h-2z M9 1h1v1h-1z M1 2h1v1h-1z M10 2h1v1h-1z M0 3h1v3h-1z M11 3h1v3h-1z M1 6h1v1h-1z M10 6h1v1h-1z M2 7h1v1h-1z M9 7h1v1h-1z M3 8h1v1h-1z M8 8h1v1h-1z M4 9h1v1h-1z M7 9h1v1h-1z M5 10h2v1h-2z" fill="currentColor"/>
			<path d="M3 1h2v1h-2z M7 1h2v1h-2z M2 2h3v1h-3z M7 2h3v1h-3z M1 3h4v1h-4z M7 3h4v1h-4z M1 4h3v1h-3z M8 4h3v1h-3z M1 5h4v1h-4z M7 5h4v1h-4z M2 6h2v1h-2z M6 6h4v1h-4z M3 7h2v1h-2z M7 7h2v1h-2z M4 8h1v1h-1z M7 8h1v1h-1z M5 9h2v1h-2z" fill="#ff4d6d"/>
			<path d="M5 2h2v1h-2z M5 3h2v2h-2z M4 4h1v2h-1z M6 4h2v2h-2z M4 6h2v1h-2z M5 7h2v1h-2z M5 8h2v1h-2z" fill="#7a1230"/>
		</svg>`;

	const pixelBow = `
		<svg viewBox="0 0 16 16" shape-rendering="crispEdges" width="100%" height="100%">
			<!-- Bow -->
			<path d="M1 4h2v2H1z M3 6h2v2H3z M5 8h6v2H5z M11 6h2v2h-2z M13 4h2v2h-2z" fill="#8b4513"/>
			<path d="M1 2h2v2H1z M13 2h2v2h-2z" fill="#a0522d"/>
			<!-- String -->
			<path d="M2 3h12v1H2z" fill="#eee" opacity="0.6"/>
			<!-- Arrow -->
			<path d="M7 0h2v2H7z M7 2h2v8H7z" fill="#eee"/> <!-- Shaft -->
			<path d="M7 0h2v2H7z" fill="#d3d3d3"/> <!-- Tip base -->
			<path d="M7 0h2v1H7z" fill="#a9a9a9"/> <!-- Tip -->
			<path d="M6 1h1v3H6z M9 1h1v3H9z" fill="#ff4d6d"/> <!-- Fletching -->
		</svg>`;

	const pixelFire = `
		<svg viewBox="0 0 10 12" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M2 9h6v2h-6z M1 6h2v3h-2z M7 6h2v3h-2z M3 4h4v2h-4z M4 1h2v3h-2z" fill="#ff4d6d"/>
			<path d="M3 9h4v1h-4z M2 7h2v1h-2z M6 7h2v1h-2z M4 5h2v1h-2z" fill="#ffb3c7"/>
		</svg>`;

	const pixelBurst = `
		<svg viewBox="0 0 12 12" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M5 0h2v2H5z M5 10h2v2H5z M0 5h2v2H0z M10 5h2v2H10z" fill="#ff4d6d"/>
			<path d="M2 2h2v2H2z M8 2h2v2H8z M2 8h2v2H2z M8 8h2v2H8z" fill="#ffb3c7"/>
			<path d="M4 4h4v4H4z" fill="#fff"/>
		</svg>`;

	const pixelBomb = `
		<svg viewBox="0 0 12 14" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M4 4h4v8H4z M2 6h2v4H2z M8 6h2v4H8z" fill="#333"/>
			<path d="M5 2h2v2H5z" fill="#555"/> <!-- Fuse Cap -->
			<path d="M6 0h1v2H6z" fill="#d4af37"/> <!-- Fuse -->
			<path d="M6 0h1v1H6z" fill="#ff4d6d"/> <!-- Spark -->
			<path d="M3 6h2v2H3z" fill="#666"/> <!-- Highlight -->
		</svg>`;

	const pixelCloud = `
		<svg viewBox="0 0 16 10" shape-rendering="crispEdges" width="100%" height="100%">
			<path d="M4 2h3v-1h-3z M7 1h4v1h-4z M11 2h2v2h-2z M13 4h1v2h-1z M14 6h-1v2h-2v1h-8v-1h-2v-2h-1v-2h1v-2h2v-2z" fill="#fff" opacity="0.4"/>
			<!-- Simple blocky cloud shape -->
			<path d="M4 1h3v1h-3z M7 0h4v1h-4z M11 1h2v1h-2z M2 2h2v1h-2z M13 2h2v2h-2z M1 3h1v2h-1z M14 4h2v2h-2z M0 5h1v3h-1z M15 6h1v2h-1z M1 8h1v1h-1z M14 8h1v1h-1z M2 9h12v1h-12z" fill="#fff" opacity="0.6"/>
		</svg>`;

	const pixelAngel = `
		<svg viewBox="0 0 16 16" shape-rendering="crispEdges" width="100%" height="100%">
			<!-- Wings -->
			<path d="M1 5h3v-1h-3z M2 4h3v-1h-3z M10 4h3v1h-3z M11 5h3v1h-3z" fill="#fff" opacity="0.8"/>
			<path d="M2 6h2v2h-2z M11 6h2v2h-2z" fill="#fff" opacity="0.6"/>
			<!-- Halo -->
			<path d="M6 1h4v1h-4z" fill="#ffd700"/>
			<!-- Head -->
			<path d="M6 2h4v4h-4z" fill="#ffe0bd"/>
			<path d="M6 2h1v1h-1z M9 2h1v1h-1z" fill="#f4c2c2"/> <!-- Cheeks -->
			<!-- Body -->
			<path d="M6 6h4v6h-4z" fill="#fff"/>
			<!-- Bow -->
			<path d="M11 7h1v4h-1z" fill="#d4af37"/>
			<path d="M10 6h1v1h-1z M10 11h1v1h-1z" fill="#d4af37"/>
			<!-- Arrow -->
			<path d="M9 8h4v1h-4z" fill="#333" opacity="0.5"/>
		</svg>`;

	// Background clouds configuration
	const clouds = Array.from({ length: 6 }, (_, i) => ({
		id: `cloud-${i}`,
		top: Math.random() * 90 + 5,
		scale: 2 + Math.random() * 3,
		opacity: 0.2 + Math.random() * 0.3,
		duration: 35 + Math.random() * 40,
		delay: -Math.random() * 70
	}));

	const bgHearts = Array.from({ length: 12 }, (_, i) => ({
		id: `bg-heart-${i}`,
		top: Math.random() * 95,
		scale: 0.5 + Math.random() * 0.8,
		opacity: 0.1 + Math.random() * 0.15,
		duration: 15 + Math.random() * 25, // Faster drift
		delay: -Math.random() * 50
	}));

	const bgAngels = Array.from({ length: 3 }, (_, i) => ({
		id: `angel-${i}`,
		top: Math.random() * 60 + 5,
		scale: 1.5 + Math.random() * 1,
		opacity: 0.6,
		duration: 45 + Math.random() * 20, // Slow drift
		delay: -Math.random() * 60
	}));

	// Shop state
	const SHOP_ITEMS = [
		{
			id: 'life',
			name: "Cupid's Blessing",
			description: '+1 Life (Max 5)',
			cost: 200,
			icon: pixelHeart,
			action: () => {
				if (lives < 5) lives++;
			}
		},
		{
			id: 'speed',
			name: 'Hearts on Fire',
			description: 'Triple Shot Upgrade',
			cost: 400,
			icon: pixelFire,
			action: () => {
				rapidFire = true;
			}
		},
		{
			id: 'autofire',
			name: 'Endless Love',
			description: 'Automatic Rapid Fire',
			cost: 800,
			icon: pixelBurst,
			action: () => {
				autoFire = true;
			}
		},
		{
			id: 'nuke',
			name: 'Love Bomb',
			description: 'Clear All Enemies',
			cost: 600,
			icon: pixelBomb,
			action: () => {
				enemies = [];
			}
		}
	];

	let rapidFire = false;
	let autoFire = false;
	let lastAutoFire = 0;
	const AUTO_FIRE_RATE = 200; // ms

	// Canvas/Screen sizing for collisions (simplified to % for logic)
	let gameArea: HTMLDivElement;

	function startGame() {
		initAudio();
		score = 0;
		lives = 3;
		rapidFire = false;
		autoFire = false;
		gameOver = false;
		gameWon = false;
		paused = false;
		projectiles = [];
		enemies = [];
		playing = true;

		// Start Tutorial
		showTutorial = true;
		tutorialStep = 0;
		// Don't start loop yet
	}

	function nextTutorialStep() {
		playSound('hit');
		tutorialStep++;
		if (tutorialStep >= TUTORIAL_STEPS.length) {
			showTutorial = false;
			lastSpawn = performance.now();
			requestAnimationFrame(loop);
		}
	}

	function togglePause() {
		if (gameOver || gameWon || !playing) return;
		paused = !paused;
		if (!paused) {
			lastSpawn = performance.now(); // Reset timer delta so we don't spawn a million enemies
			lastAutoFire = performance.now();
			loop(performance.now());
		}
	}

	function buyItem(item: (typeof SHOP_ITEMS)[0]) {
		// Safety checks
		if (item.id === 'life' && lives >= 5) return;
		if (item.id === 'speed' && rapidFire) return;
		if (item.id === 'autofire' && autoFire) return;

		if (score >= item.cost) {
			score -= item.cost;
			item.action();
			playSound('powerup');
		}
	}

	function spawnEnemy() {
		// Determine enemy type based on random chance and score difficulty
		const rand = Math.random();
		let type: 'red' | 'purple' | 'black' = 'red';

		// Increase chance of stronger enemies as score increases
		const difficulty = Math.min(1, score / 3000);

		if (rand < ENEMY_TYPES.black.chance * difficulty) {
			type = 'black';
		} else if (rand < (ENEMY_TYPES.black.chance + ENEMY_TYPES.purple.chance) * difficulty) {
			type = 'purple';
		}

		const config = ENEMY_TYPES[type];

		enemies.push({
			id: nextId++,
			x: Math.random() * 90 + 5, // 5% to 95% width
			y: -10, // Start slightly above screen
			hp: config.hp,
			maxHp: config.hp,
			type: type,
			color: config.color,
			scoreValue: config.score
		});
	}

	function fire() {
		if (!playing || paused) return;

		// Adjusted spawn point to be closer to the bow's center to eliminate gap
		// 90 (Player Y) - 2 (approx offset) = 88%
		const tipY = PLAYER_Y - 2;

		// Improved Muzzle Flash colors for better visibility against pink bg
		createParticles(playerX, tipY, '#ffd700', 10, 1.2, 0.1, 5); // Gold sparks
		createParticles(playerX, tipY, '#ff006e', 6, 0.8, 0.1, 4); // Hot pink sparks

		playSound('shoot');

		projectiles.push({
			id: nextId++,
			x: playerX,
			y: tipY
		});

		if (rapidFire) {
			setTimeout(() => {
				if (playing && !paused) {
					createParticles(playerX - 2, tipY, '#ffd700', 6, 1.0, 0.1, 3);
					projectiles.push({ id: nextId++, x: playerX - 3, y: tipY });
					projectiles.push({ id: nextId++, x: playerX + 3, y: tipY });
				}
			}, 100);
		}
	}

	function createParticles(
		x: number,
		y: number,
		color: string,
		count: number = 8,
		speedMultiplier: number = 1.0,
		decay: number = 0.05,
		size: number = 4
	) {
		for (let i = 0; i < count; i++) {
			const angle = (Math.PI * 2 * i) / count;
			const speed = (Math.random() * 0.5 + 0.2) * speedMultiplier;
			particles.push({
				id: nextId++,
				x,
				y,
				vx: Math.cos(angle) * speed,
				vy: Math.sin(angle) * speed,
				life: 1.0,
				decay,
				color,
				size
			});
		}
	}

	function update(timestamp: number) {
		if (!playing || paused) return;

		// Difficulty scaling: spawn faster as score increases
		// Cap at 200ms
		const difficultyMultiplier = Math.min(0.9, score / 2000); // Faster ramp up (max difficulty at 2000 score)
		const currentSpawnRate = Math.max(150, spawnRate * (1 - difficultyMultiplier)); // Faster max speed

		// Spawn enemies
		if (timestamp - lastSpawn > currentSpawnRate) {
			spawnEnemy();
			lastSpawn = timestamp;
		}

		// Move projectiles
		projectiles = projectiles
			.map((p) => ({ ...p, y: p.y - PROJECTILE_SPEED }))
			.filter((p) => p.y > -10);

		// Move enemies
		enemies = enemies.map((e) => ({ ...e, y: e.y + ENEMY_SPEED }));

		// Move particles
		particles = particles
			.map((p) => ({
				...p,
				x: p.x + p.vx,
				y: p.y + p.vy,
				life: p.life - p.decay
			}))
			.filter((p) => p.life > 0);

		// Collision Detection (Approximate based on %)
		// Assuming hitbox is roughly 5% width/height
		const HITBOX = 5;

		projectiles.forEach((p) => {
			const hitIndex = enemies.findIndex(
				(e) => Math.abs(e.x - p.x) < HITBOX && Math.abs(e.y - p.y) < HITBOX
			);

			if (hitIndex !== -1) {
				const enemy = enemies[hitIndex];
				// Hit logic
				enemy.hp--;

				// Remove projectile
				p.y = -100;

				if (enemy.hp <= 0) {
					// Enemy destroyed
					score += enemy.scoreValue;
					createParticles(enemy.x, enemy.y, enemy.color);
					enemies.splice(hitIndex, 1);
					playSound('explosion');
				} else {
					// Enemy hit but not destroyed - maybe flash effect or small particle?
					createParticles(enemy.x, enemy.y, enemy.color, 3);
					playSound('hit');
				}
			}
		});

		// Clean up spent projectiles
		projectiles = projectiles.filter((p) => p.y > -10);

		// Enemy reached bottom or player hit logic
		// Simplified: if enemy hits bottom, lose life.
		const escapedEnemies = enemies.filter((e) => e.y > 90);
		if (escapedEnemies.length > 0) {
			lives -= escapedEnemies.length;
			enemies = enemies.filter((e) => e.y <= 90);
			if (lives <= 0) endGame(false);
		}

		// Win check
		if (score >= 2000) {
			// Increased win score since we have upgrades
			endGame(true);
			playSound('win');
		}

		if (playing && !paused) {
			// Auto Fire Logic
			if (autoFire && timestamp - lastAutoFire > AUTO_FIRE_RATE) {
				fire();
				lastAutoFire = timestamp;
			}
			gameLoop = requestAnimationFrame(update);
		}
	}

	function loop(timestamp: number) {
		update(timestamp);
	}

	function endGame(won: boolean) {
		playing = false;
		gameOver = !won;
		gameWon = won;
		cancelAnimationFrame(gameLoop);
		if (!won) playSound('lose');
	}

	function handleMouseMove(e: MouseEvent) {
		if (paused || !playing) return;
		if (!gameArea) return;
		const rect = gameArea.getBoundingClientRect();
		const x = e.clientX - rect.left;
		playerX = (x / rect.width) * 100;
		// Clamp
		playerX = Math.max(5, Math.min(95, playerX));
	}

	onMount(() => {
		// Clean up on unmount
		return () => cancelAnimationFrame(gameLoop);
	});
</script>

<svelte:window
	on:keydown={(e) => {
		if (e.code === 'Space') fire();
		if (e.code === 'Escape') togglePause();
	}}
/>

<svelte:head>
	<title>Love Invaders</title>
	<link
		href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<main class="game-container">
	<div
		class="game-area"
		bind:this={gameArea}
		on:mousemove={handleMouseMove}
		on:click={fire}
		role="button"
		tabindex="0"
	>
		<!-- Background Elements -->
		{#each bgHearts as heart (heart.id)}
			<div
				class="bg-heart"
				style="
				top: {heart.top}%;
				left: -10%;
				width: {heart.scale}rem;
				opacity: {heart.opacity};
				animation-duration: {heart.duration}s;
				animation-delay: {heart.delay}s;
				color: #ff4d6d;
			"
			>
				{@html pixelHeart}
			</div>
		{/each}

		{#each clouds as cloud (cloud.id)}
			<div
				class="cloud"
				style="
				top: {cloud.top}%;
				left: -20%;
				width: {cloud.scale * 3}rem;
				opacity: {cloud.opacity};
				animation-duration: {cloud.duration}s;
				animation-delay: {cloud.delay}s;
			"
			>
				{@html pixelCloud}
			</div>
		{/each}

		{#each bgAngels as angel (angel.id)}
			<div
				class="bg-angel"
				style="
				top: {angel.top}%;
				left: -15%;
				width: {angel.scale * 2}rem;
				opacity: {angel.opacity};
				animation-duration: {angel.duration}s;
				animation-delay: {angel.delay}s;
			"
			>
				{@html pixelAngel}
			</div>
		{/each}

		<div class="hud">
			<div class="score">Score: {score}</div>
			<div class="lives">
				{#each Array(lives) as _}
					{@html pixelHeart}
				{/each}
			</div>
			<div class="hint">Press ESC for Shop</div>
		</div>

		{#if showTutorial}
			<div class="overlay" in:fade>
				<div class="tutorial-angel">
					{@html pixelAngel}
				</div>
				<div class="dialog-box">
					<p>{@html TUTORIAL_STEPS[tutorialStep]}</p>
					<button on:click|stopPropagation={nextTutorialStep}>
						{tutorialStep === TUTORIAL_STEPS.length - 1 ? "Let's Go!" : 'Next >'}
					</button>
				</div>
			</div>
		{/if}

		{#if !playing && !gameOver && !gameWon}
			<div class="overlay" in:fade>
				<h1>Love Invaders</h1>
				<p>Shoot the heartbreaks <span class="icon">{@html pixelBrokenHeart}</span></p>
				<p class="controls">Move mouse to aim • Click or Space to shoot</p>
				<button on:click|stopPropagation={startGame}>Start Game</button>
			</div>
		{/if}

		{#if paused && playing}
			<div class="overlay shop" in:fade>
				<h1>Cupid's Shop <span class="icon">{@html pixelBow}</span></h1>
				<p>Spend your love points!</p>

				<div class="shop-items">
					{#each SHOP_ITEMS as item}
						{@const isOwned =
							(item.id === 'speed' && rapidFire) || (item.id === 'autofire' && autoFire)}
						{@const isMaxed = item.id === 'life' && lives >= 5}

						<button
							class="shop-item"
							disabled={score < item.cost || isOwned || isMaxed}
							on:click|stopPropagation={() => buyItem(item)}
						>
							<div class="item-info">
								<span class="icon">{@html item.icon}</span>
								<div class="text">
									<span class="name">{item.name}</span>
									<span class="description">{item.description}</span>
								</div>
							</div>
							<div class="status">
								{#if isOwned}
									<span class="owned">OWNED</span>
								{:else if isMaxed}
									<span class="maxed">MAXED</span>
								{:else}
									<span class="cost">{item.cost} pts</span>
								{/if}
							</div>
						</button>
					{/each}
				</div>

				<button class="resume-btn" on:click|stopPropagation={togglePause}>Resume Game</button>
			</div>
		{/if}

		{#if gameOver}
			<div class="overlay" in:fade>
				<h1>Oh no! <span class="icon">{@html pixelBrokenHeart}</span></h1>
				<p>Love hurts...</p>
				<button on:click|stopPropagation={startGame}>Try Again</button>
			</div>
		{/if}

		{#if gameWon}
			<div class="overlay" in:fade>
				<h1>You Win! <span class="icon">{@html pixelHeart}</span></h1>
				<p>Love conquers all!</p>
				<p>Happy Valentine's Day!</p>
			</div>
		{/if}

		<!-- Player -->
		<div class="player" style="left: {playerX}%; top: {PLAYER_Y}%">
			{@html pixelBow}
		</div>

		<!-- Projectiles -->
		{#each projectiles as p (p.id)}
			<div class="projectile" style="left: {p.x}%; top: {p.y}%">
				{@html pixelHeart}
			</div>
		{/each}

		<!-- Enemies -->
		{#each enemies as e (e.id)}
			<div class="enemy" style="left: {e.x}%; top: {e.y}%">
				{@html getEnemySvg(ENEMY_TYPES[e.type].color, ENEMY_TYPES[e.type].darkColor)}
			</div>
		{/each}

		<!-- Particles -->
		{#each particles as p (p.id)}
			<div
				class="particle"
				style="left: {p.x}%; top: {p.y}%; background: {p.color}; opacity: {p.life}; width: {p.size}px; height: {p.size}px;"
			/>
		{/each}
	</div>
</main>

<style>
	:global(body) {
		margin: 0;
		font-family: 'Press Start 2P', cursive;
		background: radial-gradient(circle at top, #ffe1ec, #ffb3c7);
		overflow: hidden;
		user-select: none;
	}

	.game-container {
		width: 100vw;
		height: 100vh;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.game-area {
		width: 100%;
		max-width: 600px;
		height: 100%;
		position: relative;
		overflow: hidden;
		cursor: crosshair;
		border-left: 4px solid #000;
		border-right: 4px solid #000;
		background: rgba(255, 255, 255, 0.2);
	}

	.hud {
		position: absolute;
		top: 20px;
		left: 20px;
		right: 20px;
		display: flex;
		justify-content: space-between;
		align-items: flex-start;
		z-index: 10;
		color: #7a1230;
		text-shadow: 2px 2px 0px #ffe1ec;
		pointer-events: none;
	}

	.score {
		font-size: 1.2rem;
	}

	.lives {
		display: flex;
		gap: 0.2rem;
	}

	.lives :global(svg) {
		width: 1.5rem;
		height: 1.5rem;
		display: block;
	}

	.hint {
		position: absolute;
		bottom: -90vh; /* Hacky positioning to bottom of screen */
		left: 50%;
		transform: translateX(-50%);
		font-size: 0.8rem;
		opacity: 0.7;
	}

	.player {
		position: absolute;
		transform: translate(-50%, -50%);
		width: 4rem;
		height: 4rem;
		z-index: 5;
		filter: drop-shadow(4px 4px 0px rgba(0, 0, 0, 0.2));
	}

	.projectile {
		position: absolute;
		transform: translate(-50%, -50%);
		width: 2rem;
		height: 2rem;
		z-index: 4;
	}

	/* Simple pure CSS trail effect using a pseudo-element */
	.projectile::after {
		content: '';
		position: absolute;
		top: 50%;
		left: 50%;
		transform: translate(-50%, -50%);
		width: 60%;
		height: 200%;
		background: linear-gradient(to top, rgba(255, 77, 109, 0), rgba(255, 77, 109, 0.4));
		z-index: -1;
		pointer-events: none;
		border-radius: 4px;
	}

	.enemy {
		position: absolute;
		transform: translate(-50%, -50%);
		width: 3rem;
		height: 3rem;
		z-index: 4;
		filter: drop-shadow(4px 4px 0px rgba(0, 0, 0, 0.2));
	}

	.overlay {
		position: absolute;
		inset: 0;
		background: rgba(255, 179, 199, 0.9);
		display: flex;
		flex-direction: column;
		justify-content: center;
		align-items: center;
		text-align: center;
		gap: 2rem;
		z-index: 20;
		color: #7a1230;
		text-shadow: 2px 2px 0px #ffe1ec;
	}

	.shop-items {
		display: grid;
		gap: 1rem;
		width: 80%;
	}

	.shop-item {
		display: flex;
		justify-content: space-between;
		align-items: center;
		width: 100%;
		background: #fff;
		font-size: 0.8rem;
		text-align: left; /* Ensure text alignment for multiline */
		padding: 0.8rem 1rem;
	}

	.item-info {
		display: flex;
		align-items: center;
		gap: 1rem;
	}

	.text {
		display: flex;
		flex-direction: column;
		gap: 0.2rem;
	}

	.name {
		color: #7a1230; /* Dark red for name */
	}

	.description {
		font-size: 0.6rem;
		color: #000; /* Black description text as requested */
		opacity: 0.8;
	}

	.status {
		font-size: 0.7rem;
		font-weight: bold;
	}

	.owned,
	.maxed {
		color: #555;
	}

	.cost {
		color: #7a1230;
		white-space: nowrap;
	}

	.shop-item:disabled {
		opacity: 0.5;
		cursor: not-allowed;
		box-shadow: none;
		transform: none;
	}

	h1 {
		font-size: 2rem;
		margin: 0;
		line-height: 1.5;
	}

	.controls {
		font-size: 0.8rem;
		margin-top: -1rem;
		opacity: 0.8;
	}

	button {
		font-family: 'Press Start 2P', cursive;
		font-size: 1rem;
		padding: 1rem 1.5rem;
		background: #ff4d6d;
		color: #fff;
		border: 4px solid #000;
		box-shadow: 4px 4px 0px #000;
		cursor: pointer;
		image-rendering: pixelated;
	}

	button:active {
		transform: translate(4px, 4px);
		box-shadow: none;
	}

	button:hover:not(:disabled) {
		transform: translate(-2px, -2px);
		box-shadow: 6px 6px 0px #000;
	}

	.resume-btn {
		margin-top: 1rem;
		background: #7a1230;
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

	.particle {
		position: absolute;
		width: 4px;
		height: 4px;
		pointer-events: none;
		z-index: 10; /* Increased z-index to appear on top of player/projectiles */
		border-radius: 50%; /* Make them round for a spark effect */
		box-shadow: 0 0 4px currentColor; /* Add glow */
	}

	.cloud {
		position: absolute;
		pointer-events: none;
		z-index: 0;
		animation: drift linear infinite;
	}

	.bg-heart {
		position: absolute;
		pointer-events: none;
		z-index: 0;
		animation: drift linear infinite;
	}

	.bg-angel {
		position: absolute;
		pointer-events: none;
		z-index: 1; /* Slightly above clouds */
		animation: drift linear infinite;
	}

	.tutorial-angel {
		width: 8rem;
		height: 8rem;
		margin-bottom: 1rem;
		animation: bounce 2s infinite ease-in-out;
	}

	.dialog-box {
		background: #fff;
		border: 4px solid #000;
		padding: 1.5rem;
		max-width: 80%;
		position: relative;
		box-shadow: 8px 8px 0px rgba(0, 0, 0, 0.2);
	}

	.dialog-box::after {
		content: '';
		position: absolute;
		top: -10px;
		left: 50%;
		transform: translateX(-50%);
		border-left: 10px solid transparent;
		border-right: 10px solid transparent;
		border-bottom: 10px solid #000;
	}

	@keyframes drift {
		from {
			transform: translateX(0);
		}
		to {
			transform: translateX(120vw);
		}
	}

	@keyframes bounce {
		0%,
		100% {
			transform: translateY(0);
		}
		50% {
			transform: translateY(-10px);
		}
	}
</style>
