
<svelte:head>
	<title>How to Play | Oh, RATS!</title>
	<meta
		name="description"
		content="Learn how to explore the house, avoid the cat and reach the fridge in Oh, RATS!"
	/>
</svelte:head>

<script lang="ts">
	const instructions = [
		{
			title: 'MOVE AROUND',
			description:
				'Use W, A, S, D or the arrow keys to move around the house and explore each room.',
			image: '/images/RAT.png',
			alt: 'Rat running'
		},
		{
			title: 'EXPLORE THE HOUSE & FIND THE KEY',
			description:
				'Explore different rooms and search for the missing key to unlock the kitchen fridge.',
			image: '/images/KEY.png',
			alt: 'Golden key'
		},
		{
			title: 'WATCH YOUR STEP',
			description:
				'Keep an eye out for hidden traps as they can reduce your health.',
			image: '/images/TRAP.png',
			alt: 'Mouse trap'
		},
		{
			title: 'AVOID THE CAT',
			description:
				'The Cat patrols the house. If it spots you, it will chase you! Run away before it catches you.',
			image: '/images/CAT.png',
			alt: 'Cat'
		},
		{
			title: 'UNLOCK THE FRIDGE',
			description:
				'Find the key, avoid the Cat and make it back to the kitchen to unlock the fridge.',
			image: '/images/FRIDGE_ICON.png',
			alt: 'Open fridge'
		}
	];
</script>

<main class="page">
	<a href="/rat-menu" class="back-button">BACK</a>

	<section class="instructions-screen">
		<header class="page-header">
			<h1>HOW TO PLAY</h1>
			<p>A little guide to help you survive your adventure!</p>
		</header>

		<div class="instruction-grid">
			{#each instructions as instruction}
				<article class="instruction-card">
					<div class="icon-container">
						<img
							src={instruction.image}
							alt={instruction.alt}
						/>
					</div>

					<h2>{instruction.title}</h2>

					<p>{instruction.description}</p>
				</article>
			{/each}
		</div>
	</section>
</main>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		background: #390b35;
		font-family: Arial, sans-serif;
		color: #390b35;
	}

	.page {
		min-height: 100vh;
		min-height: 100svh;
		padding: 55px 25px 35px;
		display: flex;
		justify-content: center;
		align-items: center;
	}

	.back-button {
		position: absolute;
		top: 22px;
		left: 30px;
		color: #ffcf60;
		font-size: 14px;
		font-weight: bold;
		text-decoration: none;
		letter-spacing: 1px;
	}

	.back-button:hover {
		color: #ffe5a1;
	}

	.instructions-screen {
		width: 100%;
		max-width: 1050px;
		padding: 35px 45px 25px;
		border: 4px solid #572052;
		border-radius: 22px;
		background: #ffebc9;
		box-shadow: 0 8px 0 #210820;
	}

	.page-header {
		text-align: center;
		margin-bottom: 30px;
	}

	.page-header h1 {
		display: inline-block;
		margin: 0;
		padding: 12px 35px;
		background: #ffcf60;
		border: 3px solid #3a123c;
		border-radius: 15px;
		color: #390b35;
		font-size: clamp(25px, 4vw, 40px);
		font-weight: 900;
		letter-spacing: 2px;
	}

	.page-header p {
		margin: 12px 0 0;
		font-size: 15px;
		color: #572052;
	}

	/* Six-column grid lets us centre the final two cards */
	.instruction-grid {
		display: grid;
		grid-template-columns: repeat(6, minmax(0, 1fr));
		gap: 18px;
	}

	.instruction-card {
		grid-column: span 2;
		min-width: 0;
		min-height: 245px;
		padding: 18px 16px;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: flex-start;
		text-align: center;
		background: #fff5df;
		border: 3px solid #805080;
		border-radius: 16px;
		box-shadow: 0 4px 0 #d9b8a0;
	}

	/* Centre the bottom two cards */
	.instruction-card:nth-child(4) {
		grid-column: 2 / span 2;
	}

	.instruction-card:nth-child(5) {
		grid-column: 4 / span 2;
	}

	.icon-container {
		width: 105px;
		height: 100px;
		margin-bottom: 10px;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.icon-container img {
		max-width: 100%;
		max-height: 100%;
		object-fit: contain;
	}

	.instruction-card h2 {
		margin: 5px 0 9px;
		color: #572052;
		font-size: 16px;
		font-weight: 900;
		letter-spacing: 0.5px;
	}

	.instruction-card p {
		max-width: 260px;
		margin: 0;
		color: #49372c;
		font-size: 13px;
		line-height: 1.5;
	}

	/* Tablet and mobile layout */
	@media (max-width: 700px) {
		.page {
			padding: 65px 15px 25px;
			align-items: flex-start;
		}

		.instructions-screen {
			padding: 25px 18px;
		}

		.instruction-grid {
			grid-template-columns: repeat(2, minmax(0, 1fr));
			gap: 12px;
		}

		.instruction-card,
		.instruction-card:nth-child(4),
		.instruction-card:nth-child(5) {
			grid-column: auto;
			min-height: 225px;
			padding: 14px 10px;
		}

		.icon-container {
			width: 85px;
			height: 85px;
		}

		.instruction-card h2 {
			font-size: 13px;
		}

		.instruction-card p {
			font-size: 12px;
		}
	}

	/* Small mobile screens */
	@media (max-width: 400px) {
		.instruction-grid {
			grid-template-columns: 1fr;
		}

		.instruction-card {
			min-height: 200px;
		}
	}
</style>
