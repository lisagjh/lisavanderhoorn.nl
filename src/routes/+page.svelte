<svelte:head>
	<title>Lisa van der Hoorn, webdesigner & developer</title>
	<meta name="description" content="Freelance webdesigner en webdeveloper uit Kudelstaart" />
</svelte:head>

<section class="hero wrap">
	<div class="hero__text">
		<p class="pill enter" style="--delay: 0.05s">
			<span class="dot" aria-hidden="true"></span>
			certified web nerd
		</p>

		<h1 class="enter" style="--delay: 0.15s">Lisa van der Hoorn</h1>
		<p class="enter lead" style="--delay: 0.25s">Developer met oog voor design.</p>

		<div class="cluster enter" style="--delay: 0.4s; --cluster-gap: 1rem 1.75rem">
			<a class="btn" href="/contact">
				Kennis maken?
				<svg
					aria-hidden="true"
					width="18"
					height="18"
					viewBox="0 0 24 24"
					fill="none"
					stroke="currentColor"
					stroke-width="2"
					stroke-linecap="round"
					stroke-linejoin="round"
				>
					<path d="M5 12h14M13 6l6 6-6 6" />
				</svg>
			</a>
			<a class="link link-pill" href="/werk"><strong>Bekijk mijn werk</strong></a>
		</div>
	</div>

	<div class="hero__image-wrapper">
		<button aria-label="surprise button!"> x </button>
		<img src="src/lib/assets/IMG_1392.webp" alt="" class="hero__photo" style="--delay: 0.3s" />

		<p>nice to meet u!</p>
	</div>
</section>

<style>
	.hero {
		display: flex;
		flex-wrap: wrap;
		align-items: flex-end;
		gap: var(--space-12) var(--space-16);
		padding-block: var(--space-20) var(--space-16);
	}

	.hero__text {
		display: flex;
		flex-direction: column;
		align-items: flex-start;
		gap: var(--space-8);
		flex: 1 1 36rem;
		min-width: 0;
	}

	.dot {
		width: 0.5rem;
		height: 0.5rem;
		border-radius: 50%;
		background: var(--color-accent);
	}

	h1 {
		font-size: var(--text-4xl);
		max-width: 14em;
	}

	.lead {
		font-size: var(--text-lg);
		max-width: 35rem;
	}

	.hero__photo {
		aspect-ratio: 4 / 5;
		display: flex;
		border-radius: var(--radius-xl);
		background: #e6dfd0;
		color: var(--ink-muted);
		font-size: var(--text-sm);
		max-width: 400px;
		anchor-name: --photo;
	}

	.hero__image-wrapper {
		height: fit-content;
		width: 100%;
		display: flex;
		flex-direction: column;

		button {
			width: 4.5rem;
			height: 4.5rem;
			font-size: 2.5rem;
			font-weight: 800;
			background-color: var(--color-accent);
			color: var(--lime);
			border-radius: 100px;
			position: absolute;
			position-anchor: --photo;
			position-area: top right;
			top: 98%;
			right: 101%;
			animation: rolling 15s ease infinite;
			transition: 0.2s ease-in-out;

			&:hover {
				animation-play-state: paused;
				scale: 1.1;
			}
		}

		& p {
			position: absolute;
			position-anchor: --photo;
			position-area: end start;
			z-index: 100;
			width: fit-content;
			background-color: var(--lime);
		}
	}

	@keyframes rolling {
		0% {
			rotate: 0deg;
		}
		100% {
			rotate: 360deg;
		}
	}
</style>
