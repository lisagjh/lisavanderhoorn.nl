<script lang="ts">
	const year = new Date().getFullYear();
</script>

<footer class="site-footer">
	<div class="wrap bar">
		<p>© {year} Lisa van der Hoorn · Kudelstaart</p>
		<ul class="social" role="list">
			<li><a class="link" href="https://github.com/lisagjh" target="_blank">GitHub</a></li>
			<li><a class="link" href="https://www.linkedin.com/in/lisavanderhoorn" target="_blank">LinkedIn</a></li>
		</ul>
	</div>
</footer>

<style>
	.site-footer {
		border-top: var(--border);
		font-size: var(--text-sm);
	}

	.bar {
		display: flex;
		flex-wrap: wrap;
		justify-content: space-between;
		gap: var(--space-3) var(--space-8);
		padding-block: var(--space-8);
	}

	.social {
		display: flex;
		gap: var(--space-6);
	}
</style>
