<script>
	import { page } from '$app/stores';
</script>

<div class="container">
	<a href="/" class="back-link">← Back</a>

	<h1>Support</h1>

	<section>
		<h2>Contact</h2>
		<p>For bug reports, feedback, or questions:</p>
		<p>Email: <a href="mailto:justin@justinj.dev">justin@justinj.dev</a></p>
	</section>

	<section>
		<h2>How to Play</h2>
		<ul>
			<li>Drag between planets to create trade routes</li>
			<li>Ships automatically carry resources along your routes</li>
			<li>Deliver cargo to planets before their demand rings fill up</li>
			<li>Earn new ships by delivering cargo milestones</li>
			<li>Three critical failures ends the game</li>
		</ul>
	</section>

	<section>
		<h2>Tips</h2>
		<ul>
			<li>Match resource types: connect producers to consumers of the same resource</li>
			<li>Tap a route twice to delete it</li>
			<li>Use the pause button to plan your next move</li>
			<li>Try different ship classes and map variants as you unlock them</li>
		</ul>
	</section>
</div>

<style scoped>
	.container {
		max-width: 650px;
		margin: 0 auto;
		padding: 2rem 1.5rem;
	}

	.back-link {
		display: inline-block;
		margin-bottom: 2rem;
		color: var(--color-accent);
		text-decoration: none;
		transition: color 0.2s;
	}

	.back-link:hover {
		color: var(--color-accent-hover);
	}

	h1 {
		color: var(--color-text);
		margin-bottom: 2rem;
		font-size: 2rem;
		font-weight: 700;
	}

	section {
		margin-bottom: 2rem;
	}

	h2 {
		color: var(--color-accent);
		margin-bottom: 1rem;
		font-size: 1.25rem;
		font-weight: 600;
	}

	p {
		color: var(--color-text);
		margin-bottom: 1rem;
		line-height: 1.6;
	}

	a {
		color: var(--color-accent);
		text-decoration: none;
		transition: color 0.2s;
	}

	a:hover {
		color: var(--color-accent-hover);
	}

	ul {
		color: var(--color-text);
		margin-left: 1.5rem;
		line-height: 1.8;
	}

	li {
		margin-bottom: 0.75rem;
	}
</style>
