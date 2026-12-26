<script lang="ts">
	import { onMount, type Snippet } from 'svelte';

	let {
		action,
		onconfirm,
		oncancel,
		children
	}: {
		/** What the confirming button says, such as "Delete note". */
		action: string;
		onconfirm: () => void;
		oncancel: () => void;
		/** The question. */
		children: Snippet;
	} = $props();

	let cancel: HTMLButtonElement;

	onMount(() => {
		const asked = document.activeElement;
		cancel.focus();
		cancel.scrollIntoView({ block: 'nearest' });
		return () => asked instanceof HTMLElement && asked.focus();
	});
</script>

<!-- Caught on the way down, so Escape cancels without also closing the sheet
     that asks. -->
<svelte:window
	onkeydowncapture={(e) => {
		if (e.key !== 'Escape') return;
		e.preventDefault();
		oncancel();
	}}
/>

<div class="confirm" role="alert">
	<p>{@render children()}</p>
	<p class="actions">
		<button class="action" onclick={onconfirm}>{action}</button>
		<button class="action quiet" bind:this={cancel} onclick={oncancel}>Cancel</button>
	</p>
</div>

<style>
	.confirm {
		padding: 1rem var(--inset, 0);
		border-bottom: 1px solid var(--line);
		font-size: var(--t-s);
	}
	p {
		margin: 0;
	}
	.actions {
		display: flex;
		gap: 1rem;
		margin-top: 0.5rem;
	}
	.action {
		padding: 0.3rem 0;
		border: 0;
		background: none;
		color: var(--danger);
		font-size: var(--t-xs);
		font-weight: 600;
		cursor: pointer;
	}
	.action.quiet {
		color: var(--ink-2);
		font-weight: 400;
	}
	@media (pointer: coarse) {
		.action {
			padding: 0.65rem 0;
		}
	}
</style>
