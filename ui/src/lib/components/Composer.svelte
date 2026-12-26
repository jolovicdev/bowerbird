<script lang="ts">
	import type { ModelProfile } from '#lib/api.ts';

	let {
		sourceCount,
		busy = false,
		profiles = [],
		selectedProfile = $bindable(''),
		onask,
		onstop
	}: {
		sourceCount: number;
		busy?: boolean;
		profiles?: ModelProfile[];
		/** Name of a saved profile selected for this question, or '' for notebook/Settings default. */
		selectedProfile?: string;
		onask: (question: string, deep: boolean) => void;
		onstop: () => void;
	} = $props();

	let question = $state('');
	let deep = $state(false);
	let field: HTMLTextAreaElement;

	export function focus() {
		field.focus();
	}

	/** Puts a question back after its answer failed, unless a new one is already typed. */
	export function restore(text: string) {
		if (question.trim()) return;
		question = text;
		requestAnimationFrame(grow);
	}

	/** Clears a restored question once it's asked again some other way. */
	export function forget(text: string) {
		if (question.trim() !== text) return;
		question = '';
		requestAnimationFrame(grow);
	}

	function grow() {
		field.style.height = 'auto';
		field.style.height = `${field.scrollHeight}px`;
	}

	function submit(event: SubmitEvent) {
		event.preventDefault();
		const q = question.trim();
		if (!q || busy) return;
		onask(q, deep);
		question = '';
		deep = false;
		requestAnimationFrame(grow);
	}

	function keydown(event: KeyboardEvent) {
		if (event.key === 'Enter' && !event.shiftKey && !event.isComposing) {
			event.preventDefault();
			field.form?.requestSubmit();
		}
	}
</script>

<form class="composer" onsubmit={submit}>
	<label class="visually-hidden" for="question">Question</label>
	<textarea
		id="question"
		rows="1"
		placeholder={sourceCount === 1 ? 'Ask this source' : `Ask the ${sourceCount} sources`}
		bind:value={question}
		bind:this={field}
		oninput={grow}
		onkeydown={keydown}
	></textarea>
	<div class="controls">
		{#if profiles.length > 0}
			<select class="profile-select" aria-label="Model profile" bind:value={selectedProfile} disabled={busy}>
				<option value="">Default model</option>
				{#each profiles as p (p.name)}
					<option value={p.name}>{p.name}</option>
				{/each}
			</select>
		{/if}
		<label class="deep">
			<input class="check" type="checkbox" bind:checked={deep} aria-describedby="deep-hint" />
			Deep search
		</label>
		{#if busy}
			<button type="button" class="stop" onclick={onstop}>Stop</button>
		{:else}
			<button type="submit" disabled={!question.trim()}>Ask</button>
		{/if}
	</div>
</form>
<p id="deep-hint" class={deep ? 'hint' : 'visually-hidden'}>
	Deep search reads every source's outline first, then whole sections that fit. Slower, finds more.
</p>

<style>
	.composer {
		display: flex;
		flex-wrap: wrap;
		gap: 0.25rem 0.75rem;
		align-items: flex-end;
		padding: 0.55rem 0.55rem 0.55rem 1rem;
		border-radius: 6px;
		background: var(--raised);
		box-shadow: inset 0 0 0 1px var(--edge);
	}
	.composer:focus-within {
		box-shadow: inset 0 0 0 1px var(--ink);
	}
	/* Where the question would get less than its basis, the controls go below
	   it. Beside it, their share of the spare room is next to nothing. */
	textarea {
		flex: 999 1 18rem;
		min-width: 0;
		max-height: 12rem;
		padding: 0.4rem 0;
		border: 0;
		outline: 0;
		background: transparent;
		font-size: var(--t-m);
		line-height: 1.45;
		resize: none;
	}
	textarea::placeholder {
		color: var(--ink-2);
		font-style: italic;
	}
	.controls {
		display: flex;
		flex: 1 1 auto;
		gap: 0.75rem;
		align-items: center;
		justify-content: space-between;
		min-width: 0;
	}
	.profile-select {
		min-width: 0;
		max-width: 9.5rem;
		padding: 0.25rem 0.45rem;
		border: 1px solid var(--line);
		border-radius: 4px;
		background: var(--page);
		color: var(--ink-2);
		font-size: var(--t-xs);
		font-style: italic;
	}
	.profile-select:focus {
		outline: 1px solid var(--ink);
		color: var(--ink);
	}
	.deep {
		display: flex;
		gap: 0.45rem;
		align-items: center;
		padding: 0.45rem 0.1rem;
		font-size: var(--t-xs);
		font-style: italic;
		color: var(--ink-2);
		white-space: nowrap;
		cursor: pointer;
	}
	.deep:has(:checked) {
		color: var(--ink);
	}
	button {
		/* "Ask" and "Stop" take turns here; the controls beside them stay put. */
		min-width: 4.5rem;
		padding: calc(0.45rem - var(--cap-lift)) 1rem calc(0.45rem + var(--cap-lift));
		border: 1px solid var(--rubric);
		border-radius: 4px;
		background: var(--rubric);
		color: var(--on-accent);
		font-size: var(--t-s);
		font-weight: 600;
		cursor: pointer;
	}
	button:disabled {
		border-color: var(--line);
		background: transparent;
		color: var(--ink-2);
		cursor: default;
	}
	.stop {
		background: transparent;
		color: var(--rubric);
	}
	.hint {
		margin: 0.45rem 0 0;
		font-size: var(--t-xs);
		font-style: italic;
		color: var(--ink-2);
	}
</style>
