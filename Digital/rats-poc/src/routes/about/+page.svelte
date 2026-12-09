
<svelte:head>
	<title>Oh, RATS! | About the Game</title>
</svelte:head>

<div class="page-container">
	<main class="about-screen">

		<a href="/" class="back-button">BACK</a>

		<section class="story-panel">
			<h2>ABOUT</h2>

			<p class="intro">
				A hungry little Rat has one big mission..
				get to the fridge
			</p>

			<p>
				Explore the house, search for the missing key
				and find your way to the kitchen. But watch out!
				A grumpy big fat Cat is on patrol, and there are plenty
				of surprises along the way.
			</p>

			<div class="about-divider"></div>

			<h3>YOUR MISSION</h3>
			<p>
				Find the key, avoid danger and unlock the fridge
				to claim your prize!
			</p>

			<div class="about-divider"></div>

			<h3>WATCH OUT!</h3>
			<p>
				Plan your moves, explore your surroundings
				and try not to get caught by the Cat.
			</p>

			<p class="ending">
				The fridge is waiting. Good luck!
			</p>
		</section>

	</main>
</div>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		background: #390b35;
		font-family: Arial, sans-serif;
	}

	.page-container {
		min-height: 100vh;
		min-height: 100svh;
		display: flex;
		justify-content: center;
		background: #390b35;
	}

	.about-screen {
		position: relative;
		width: min(100vw, 66.67svh);
		aspect-ratio: 2 / 3;
		background-image: url('/images/about-game.png');
		background-size: 100% 100%;
		background-position: center;
		background-repeat: no-repeat;
	}

	.back-button {
		position: absolute;
		top: 3%;
		left: 5%;
		color: #ffcf60;
		font-weight: bold;
		font-size: 13px;
		text-decoration: none;
	}

	.story-panel {
		position: absolute;
		top: 32%;
		right: 5%;
		width: 47%;
		height: 55%;
		padding: 5% 4%;
		border: 3px solid #3a123c;
		border-radius: 15px;
		background: #ffebc9;
		color: #390b35;
		text-align: center;
		display: flex;
		flex-direction: column;
		justify-content: center;
		gap: 2%;
		overflow: hidden;
	}

	.story-panel h2 {
		font-size: clamp(13px, 1.5vw, 18px);
		margin: 0 0 3%;
		color: #71335f;
		letter-spacing: 2px;
	}

	.story-panel h3 {
		font-size: clamp(9px, 1vw, 12px);
		margin: 1% 0;
		color: #a65348;
		letter-spacing: 1px;
	}

	.story-panel p {
		font-size: clamp(9px, 1.05vw, 13px);
		line-height: 1.45;
		margin: 1% 0;
	}

	.story-panel .intro {
		font-weight: bold;
	}

	.about-divider {
		width: 65%;
		height: 2px;
		background: #e4c69c;
		margin: 2% auto;
		flex-shrink: 0;
	}

	.story-panel .ending {
		font-weight: bold;
		color: #a65348;
		margin-top: 3%;
	}

	@media (max-width: 500px) {
		.story-panel {
			border-width: 2px;
			border-radius: 10px;
			padding: 4% 3%;
			gap: 1%;
		}

		.story-panel p {
			line-height: 1.3;
		}
	}
</style>
