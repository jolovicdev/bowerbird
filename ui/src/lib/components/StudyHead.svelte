<script lang="ts">
	import type { Snippet } from 'svelte';
	import { goto } from '$app/navigation';
	import { api, describe } from '#lib/api.ts';
	import Confirm from './Confirm.svelte';

	let {
		slug,
		id,
		notebookTitle,
		title,
		tools
	}: {
		slug: string;
		id: string;
		notebookTitle: string;
		/** Name of the study set, once it is loaded. */
		title: string | undefined;
		/** The page's own buttons, each with the class `action`. */
		tools: Snippet;
	} = $props();

	const notebook = $derived(`/n/${encodeURIComponent(slug)}`);
	let confirming = $state(false);
	let problem = $state<string | null>(null);

	async function remove() {
		try {
			await api.deleteStudy(slug, id);
			await goto(notebook);
		} catch (e) {
			problem = describe(e);
		}
	}
</script>

<nav class="head">
	<a class="back" href={notebook}>{notebookTitle || 'Notebook'}</a>
	{#if title}
		<span class="tools">
			{@render tools()}
			<button class="action" onclick={() => (confirming = true)}>Delete</button>
		</span>
	{/if}
</nav>
{#if confirming}
	<Confirm action="Delete set" onconfirm={remove} oncancel={() => (confirming = false)}>
		Delete {title}? This can't be undone.
	</Confirm>
{/if}
{#if problem}<p class="problem" role="alert">{problem}</p>{/if}

<style>
	.head {
		display: flex;
		flex-wrap: wrap;
		gap: 0 1.5rem;
		align-items: baseline;
		padding: 1rem 0 0.7rem;
		border-bottom: 1px solid var(--line);
		font-size: var(--t-xs);
		font-style: italic;
	}
	.back {
		margin-right: auto;
		padding: 0.3rem 0;
		color: var(--ink-2);
		text-decoration: none;
	}
	.back::before {
		content: '‹ ';
		font-style: normal;
	}
	.back:hover {
		color: var(--ink);
	}
	.tools {
		display: flex;
		flex-wrap: wrap;
		gap: 0.25rem 1.25rem;
	}
	.tools :global(.action) {
		padding: 0.3rem 0;
		border: 0;
		background: none;
		color: var(--rubric);
		font-size: inherit;
		font-style: normal;
		font-weight: 600;
		cursor: pointer;
	}
	.problem {
		color: var(--danger);
	}
	@media (pointer: coarse) {
		.back,
		.tools :global(.action) {
			padding: 0.65rem 0;
		}
	}
	@media print {
		.head {
			display: none;
		}
	}
</style>
