<script lang="ts">
	import { page } from '$app/state';

	const links = [
		{ href: '/werk', label: 'Werk' },
		{ href: '/#werkwijze', label: 'Werkwijze' },
		{ href: '/#over', label: 'Over mij' },
		{ href: '/notities', label: 'Notities' }
	];

	let open = $state(false);

	const isActive = (href: string) => page.url.pathname === href;

	// Close the mobile menu whenever the route changes
	$effect(() => {
		page.url.pathname;
		open = false;
	});
</script>

<header class="site-header">
	<div class="wrap bar">
		<a class="brand" href="/" aria-label="Lisa van der Hoorn, naar home">
			<span class="brand__mark" aria-hidden="true">lh</span>
			<span class="brand__name">Lisa van der Hoorn</span>
		</a>

		<nav id="main-nav" class="nav" class:open aria-label="Hoofdmenu">
			{#each links as link}
				<a class="link" href={link.href} aria-current={isActive(link.href) ? 'page' : undefined}>
					{link.label}
				</a>
			{/each}
			<a class="btn btn--sm" href="/contact">Contact</a>
		</nav>

		<button
			class="btn btn--sm btn--ghost menu-toggle"
			aria-expanded={open}
			aria-controls="main-nav"
			onclick={() => (open = !open)}
		>
			{open ? 'Sluit' : 'Menu'}
		</button>
	</div>
</header>

<style>
	.site-header {
		position: relative;
		z-index: var(--z-header);
		border-bottom: var(--border);
	}

	.bar {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: var(--space-6);
		padding-block: var(--space-6);
	}

	.brand {
		display: flex;
		align-items: center;
		gap: var(--space-3);
		font-family: var(--font-display);
		font-weight: var(--weight-bold);
		font-size: 1.25rem;
		letter-spacing: var(--tracking-tight);
	}

	.brand__mark {
		display: grid;
		place-items: center;
		width: 2.5rem;
		height: 2.5rem;
		border-radius: 12px;
		background: var(--color-accent);
		color: #fff;
		font-size: 1.125rem;
		transition: transform var(--dur-base) var(--ease-spring);
	}

	.brand:hover .brand__mark {
		transform: rotate(-8deg);
	}

	.nav {
		display: flex;
		align-items: center;
		gap: var(--space-8);
		font-weight: var(--weight-medium);
		font-size: 1rem;
	}

	.menu-toggle {
		display: none;
	}

	@media (max-width: 760px) {
		.menu-toggle {
			display: inline-flex;
		}

		.nav {
			display: none;
			position: absolute;
			inset: 100% 0 auto 0;
			flex-direction: column;
			align-items: flex-start;
			gap: var(--space-5);
			padding: var(--space-6) var(--gutter) var(--space-8);
			background: var(--color-bg);
			border-bottom: var(--border);
			font-size: 1.25rem;
		}

		.nav.open {
			display: flex;
		}
	}
</style>
