
<script lang="ts">
	import { onMount } from 'svelte';

	type Direction = 'FRONT' | 'BACK' | 'LEFT' | 'RIGHT';
	type Room = 'wooden' | 'kitchen';

	let gameRoom: HTMLDivElement;

	let currentRoom = $state<Room>('wooden');

	let ratX = $state(50);
	let ratY = $state(85);
	let direction = $state<Direction>('FRONT');

	let hasKey = $state(false);
	let fridgeUnlocked = $state(false);

	let message = $state('Find the hidden key before heading to the kitchen!');

	// Key position in the wooden room
	const keyX = 30;
	const keyY = 75;

	const speed = 230;
	const keys = new Set<string>();

	const ratImages: Record<Direction, string> = {
		FRONT: '/images/RAT_FRONT.png',
		BACK: '/images/RAT_BACK.png',
		LEFT: '/images/RAT_LEFT.png',
		RIGHT: '/images/RAT_RIGHT.png'
	};

	onMount(() => {
		let animationFrame = 0;
		let lastTime = 0;

		function handleKeyDown(event: KeyboardEvent) {
			const key = event.key.toLowerCase();

			if (
				[
					'w', 'a', 's', 'd',
					'arrowup', 'arrowdown',
					'arrowleft', 'arrowright'
				].includes(key)
			) {
				event.preventDefault();
				keys.add(key);
			}
		}

		function handleKeyUp(event: KeyboardEvent) {
			keys.delete(event.key.toLowerCase());
		}

		function moveRat(time: number) {
			if (!gameRoom) {
				animationFrame = requestAnimationFrame(moveRat);
				return;
			}

			const delta = lastTime
				? Math.min((time - lastTime) / 1000, 0.05)
				: 0;

			lastTime = time;

			const roomWidth = gameRoom.clientWidth;
			const roomHeight = gameRoom.clientHeight;

			let dx = 0;
			let dy = 0;

			// WASD and arrow key movement
			if (keys.has('w') || keys.has('arrowup')) dy -= 1;
			if (keys.has('s') || keys.has('arrowdown')) dy += 1;
			if (keys.has('a') || keys.has('arrowleft')) dx -= 1;
			if (keys.has('d') || keys.has('arrowright')) dx += 1;

			if (dx !== 0 || dy !== 0) {
				// Keep diagonal movement at the same speed
				const length = Math.sqrt(dx * dx + dy * dy);
				dx /= length;
				dy /= length;

				const currentX = (ratX / 100) * roomWidth;
				const currentY = (ratY / 100) * roomHeight;

				let nextX = currentX + dx * speed * delta;
				let nextY = currentY + dy * speed * delta;

				const marginX = roomWidth * 0.035;
				const marginY = roomHeight * 0.07;

				// Keep the Rat inside the room
				nextX = Math.max(
					marginX,
					Math.min(roomWidth - marginX, nextX)
				);

				nextY = Math.max(
					marginY,
					Math.min(roomHeight - marginY, nextY)
				);

				let blocked = false;

				// Kitchen obstacles
				if (currentRoom === 'kitchen') {
					// Prevent walking into the back counters
					const counterBlocked =
						nextY < roomHeight * 0.25;

					// Prevent walking through the fridge
					const fridgeBlocked =
						nextX > roomWidth * 0.22 &&
						nextX < roomWidth * 0.37 &&
						nextY > roomHeight * 0.12 &&
						nextY < roomHeight * 0.40;

					if (counterBlocked || fridgeBlocked) {
						blocked = true;
					}
				}

				if (!blocked) {
					ratX = (nextX / roomWidth) * 100;
					ratY = (nextY / roomHeight) * 100;
				}

				// Update the Rat's direction
				if (Math.abs(dx) > Math.abs(dy)) {
					direction = dx < 0 ? 'LEFT' : 'RIGHT';
				} else if (dy < 0) {
					direction = 'BACK';
				} else if (dy > 0) {
					direction = 'FRONT';
				}
			}

			// Collect the key in the wooden room
			if (currentRoom === 'wooden' && !hasKey) {
				const keyDistance = Math.sqrt(
					Math.pow(ratX - keyX, 2) +
					Math.pow(ratY - keyY, 2)
				);

				if (keyDistance < 6) {
					hasKey = true;
					message = 'You found the key! Head through the doorway to the kitchen!';
				}
			}

			// Move from the wooden room into the kitchen
			// The doorway is on the right-hand side
			if (
				currentRoom === 'wooden' &&
				ratX >= 96 &&
				ratY > 48 &&
				ratY < 72
			) {
				currentRoom = 'kitchen';
				ratX = 8;
				ratY = 60;
				keys.clear();

				message = hasKey
					? 'You made it to the kitchen! Find the fridge!'
					: 'Explore the kitchen and remember to find the key!';
			}

			// Move from the kitchen back into the wooden room

			if (
				currentRoom === 'kitchen' &&
				ratX <= 4 &&
				ratY > 48 &&
				ratY < 72
			) {
				currentRoom = 'wooden';
				ratX = 92;
				ratY = 60;
				keys.clear();

				message = 'You are back in the wooden room!';
			}

			// Unlock the fridge when the Rat approaches it with the key
			if (currentRoom === 'kitchen' && hasKey && !fridgeUnlocked) {
				const nearFridge =
					ratX > 22 &&
					ratX < 37 &&
					ratY > 42 &&
					ratY < 51;

				if (nearFridge) {
					fridgeUnlocked = true;
					message = 'The fridge is unlocked! You did it!';
				}
			}

			animationFrame = requestAnimationFrame(moveRat);
		}

		window.addEventListener('keydown', handleKeyDown);
		window.addEventListener('keyup', handleKeyUp);

		animationFrame = requestAnimationFrame(moveRat);

		return () => {
			window.removeEventListener('keydown', handleKeyDown);
			window.removeEventListener('keyup', handleKeyUp);
			cancelAnimationFrame(animationFrame);
			keys.clear();
		};
	});
</script>

<svelte:head>
	<title>Gameplay | Oh, RATS!</title>
</svelte:head>

<main class="game-page">
	<header>
		<a href="/" class="quit-button">QUIT</a>
		<h1>OH, RATS!</h1>
		<p>{currentRoom === 'wooden' ? 'EXPLORE THE HOUSE' : 'EXPLORE THE KITCHEN'}</p>
	</header>

	<section class="game-information">
		<div class="info-box">
			<span>OBJECTIVE</span>
			<strong>FIND THE KEY AND UNLOCK THE FRIDGE</strong>
		</div>

		<div class="info-box">
			<span>CONTROLS</span>
			<strong>W A S D / ARROW KEYS</strong>
		</div>
	</section>

	<div class="status-message">
		{message}
	</div>

	<div class="room-wrapper">
		<div class="game-room" bind:this={gameRoom}>

			{#if currentRoom === 'wooden'}
			
				<img
					src="/images/ROOM_2.png"
					alt="Wooden room"
					class="floor-image"
				/>

		
				{#if !hasKey}
					<img
						src="/images/KEY_TESTER.png"
						alt="Key to collect"
						class="key-image"
					/>
				{/if}

			{:else}
				
				<img
					src="/images/KITCHEN_FLOOR.png"
					alt="Kitchen"
					class="floor-image"
				/>

				<img
					src="/images/COUNTERS_TOP.png"
					alt="Kitchen counters"
					class="counters-image"
				/>

				<img
					src="/images/FRIDGE.png"
					alt="Kitchen fridge"
					class="fridge-image"
				/>

				{#if !fridgeUnlocked}
					<img
						src="/images/LOCK.png"
						alt="Locked fridge"
						class="lock-image"
					/>
				{/if}
			{/if}

			<img
				src={ratImages[direction]}
				alt="Player controlled Rat"
				class="rat-sprite"
				style:left="{ratX}%"
				style:top="{ratY}%"
			/>

		</div>
	</div>

	<p class="movement-hint">
		Use W, A, S, D or the arrow keys to move your Rat around!
	</p>
</main>

<style>
	:global(*) {
		box-sizing: border-box;
	}

	:global(body) {
		margin: 0;
		background: #3b0936;
		color: #fff2d7;
		font-family: Arial, sans-serif;
	}

	.game-page {
		min-height: 100vh;
		width: 100%;
		padding: 20px;
		display: flex;
		flex-direction: column;
		align-items: center;
	}

	header {
		position: relative;
		text-align: center;
		margin-bottom: 20px;
	}

	header h1 {
		color: #ffcf59;
		font-size: 30px;
		margin: 0 0 5px;
	}

	header p {
		font-size: 13px;
		letter-spacing: 2px;
		margin: 0;
	}

	.quit-button {
		position: absolute;
		top: 0;
		right: calc(100% + 30px);
		padding: 9px 18px;
		background: #ffcf59;
		color: #3b0936;
		border: 2px solid #e985dc;
		border-radius: 8px;
		font-size: 13px;
		font-weight: bold;
		text-decoration: none;
	}

	.game-information {
		display: flex;
		justify-content: center;
		gap: 12px;
		width: 100%;
		max-width: 600px;
		margin-bottom: 12px;
	}

	.info-box {
		flex: 1;
		background: #572052;
		border: 2px solid #805080;
		border-radius: 10px;
		padding: 12px;
		display: flex;
		flex-direction: column;
		gap: 5px;
		text-align: center;
	}

	.info-box span {
		font-size: 10px;
		letter-spacing: 1px;
	}

	.info-box strong {
		font-size: 13px;
	}

	.status-message {
		width: min(100%, 600px);
		min-height: 34px;
		margin-bottom: 12px;
		padding: 8px;
		border-radius: 8px;
		background: #572052;
		border: 1px solid #805080;
		text-align: center;
		font-size: 13px;
		font-weight: bold;
	}

	.room-wrapper {
		width: 100%;
		max-width: 1000px;
		display: flex;
		justify-content: center;
	}

	.game-room {
		position: relative;
		width: 100%;
		aspect-ratio: 3 / 2;
		overflow: hidden;
		background: #d7c58c;
		border: 4px solid #a8753f;
		border-radius: 8px;
	}

	.floor-image {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		object-fit: fill;
		z-index: 1;
		pointer-events: none;
	}

	.counters-image {
		position: absolute;
		top: 20%;
		left: 0;
		width: 100%;
		height: 23%;
		object-fit: fill;
		z-index: 2;
		pointer-events: none;
	}

	.fridge-image {
		position: absolute;
		top: 5%;
		left: 20.5%;
		width: 15%;
		height: 38%;
		object-fit: contain;
		z-index: 3;
		pointer-events: none;
	}

	.lock-image {
		position: absolute;
		left: 25.5%;
		top: 25%;
		width: 5%;
		height: 10%;
		object-fit: contain;
		z-index: 4;
		pointer-events: none;
	}

	.key-image {
		position: absolute;
		left: 30%;
		top: 75%;
		width: 6%;
		height: 10%;
		object-fit: contain;
		transform: translate(-50%, -50%);
		z-index: 4;
		pointer-events: none;
	}

	.rat-sprite {
		position: absolute;
		width: 11%;
		height: 24%;
		object-fit: contain;
		transform: translate(-50%, -50%);
		z-index: 5;
		pointer-events: none;
	}

	.movement-hint {
		text-align: center;
		font-size: 14px;
		margin-top: 18px;
		color: #fff2d7;
	}

	@media (max-width: 600px) {
		.game-page {
			padding: 12px;
		}

		header h1 {
			font-size: 24px;
		}

		.quit-button {
			position: static;
			display: inline-block;
			margin-bottom: 12px;
		}

		.game-information {
			gap: 7px;
		}

		.info-box {
			padding: 9px 5px;
		}

		.info-box strong {
			font-size: 10px;
		}

		.status-message {
			font-size: 11px;
		}

		.game-room {
			border-width: 2px;
		}
	}
</style>
