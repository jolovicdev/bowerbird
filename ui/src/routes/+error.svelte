<script lang="ts">
	import { page } from '$app/state';
	import Logo from '#lib/components/Logo.svelte';
</script>

<svelte:head><title>{page.status === 404 ? 'Page not found' : 'Error'} · Bowerbird</title></svelte:head>

<div class="page">
	<header><Logo /></header>
	<main>
		{#if page.status === 404}
			<h1>Page not found</h1>
			<p>There is nothing at this address.</p>
		{:else}
			<h1>Something went wrong</h1>
			<p>{page.error?.message}</p>
		{/if}
		<p><a href="/">Go to your notebooks</a></p>
	</main>
</div>

<style>
	.page {
		width: min(100% - 2.5rem, 46rem);
		margin: 0 auto;
	}
	header {
		padding: 1rem 0 0.7rem;
		border-bottom: 1px solid var(--line);
	}
	main {
		padding-top: 4rem;
	}
	h1 {
		margin: 0 0 1.75rem;
		font-size: var(--t-display);
		font-weight: 500;
		font-variation-settings: 'opsz' 72;
		line-height: 1.08;
		letter-spacing: -0.015em;
	}
	@media (max-width: 719px) {
		main {
			padding-top: 2.5rem;
		}
		h1 {
			font-size: var(--t-xxl);
		}
	}
</style>
