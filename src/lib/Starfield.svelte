<script>
	/** @type {HTMLCanvasElement} */
	let canvas;

	$effect(() => {
		const ctx = canvas.getContext('2d');
		if (!ctx) return;

		let width = window.innerWidth;
		let height = window.innerHeight;
		let animationId = 0;

		canvas.width = width;
		canvas.height = height;

		const STAR_COUNT = 200;
		const GLOW_STAR_COUNT = 10;
		const COLORS = ['#ffffff', '#ffffff', '#ffffff', '#c0d8ff', '#c0d8ff', '#dbe6ff'];

		/** @typedef {{ x: number, y: number, radius: number, baseOpacity: number, phase: number, speed: number, color: string, glow: boolean }} Star */

		/** @type {Star[]} */
		const stars = [];

		for (let i = 0; i < STAR_COUNT; i++) {
			const isGlow = i < GLOW_STAR_COUNT;
			stars.push({
				x: Math.random() * width,
				y: Math.random() * height,
				radius: isGlow ? 1.2 + Math.random() * 1.0 : 0.5 + Math.random() * 1.5,
				baseOpacity: 0.3 + Math.random() * 0.7,
				phase: Math.random() * Math.PI * 2,
				speed: (Math.PI * 2) / (3000 + Math.random() * 5000),
				color: COLORS[Math.floor(Math.random() * COLORS.length)],
				glow: isGlow
			});
		}

		function draw(/** @type {number} */ time) {
			ctx.clearRect(0, 0, width, height);

			for (let i = 0; i < stars.length; i++) {
				const star = stars[i];
				const twinkle = Math.sin(time * star.speed + star.phase);
				const opacity = star.baseOpacity * (0.6 + 0.4 * twinkle);

				if (star.glow) {
					ctx.beginPath();
					ctx.arc(star.x, star.y, star.radius * 3, 0, Math.PI * 2);
					ctx.fillStyle = star.color;
					ctx.globalAlpha = opacity * 0.08;
					ctx.fill();

					ctx.beginPath();
					ctx.arc(star.x, star.y, star.radius * 1.8, 0, Math.PI * 2);
					ctx.globalAlpha = opacity * 0.15;
					ctx.fill();
				}

				ctx.beginPath();
				ctx.arc(star.x, star.y, star.radius, 0, Math.PI * 2);
				ctx.fillStyle = star.color;
				ctx.globalAlpha = opacity;
				ctx.fill();
			}

			ctx.globalAlpha = 1;
			animationId = requestAnimationFrame(draw);
		}

		animationId = requestAnimationFrame(draw);

		function handleResize() {
			width = window.innerWidth;
			height = window.innerHeight;
			canvas.width = width;
			canvas.height = height;

			for (let i = 0; i < stars.length; i++) {
				stars[i].x = Math.random() * width;
				stars[i].y = Math.random() * height;
			}
		}

		window.addEventListener('resize', handleResize);

		return () => {
			cancelAnimationFrame(animationId);
			window.removeEventListener('resize', handleResize);
		};
	});
</script>

<canvas bind:this={canvas}></canvas>

<style>
	canvas {
		position: fixed;
		top: 0;
		left: 0;
		width: 100vw;
		height: 100vh;
		z-index: -1;
		pointer-events: none;
	}
</style>
