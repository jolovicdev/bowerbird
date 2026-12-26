<script lang="ts">
	import { onMount, tick } from 'svelte';
	import {
		api,
		describe,
		type ModelProfile,
		type Provider,
		type SearchBackend,
		type Settings,
		type Thinking
	} from '#lib/api.ts';
	import Choice from '#lib/components/Choice.svelte';
	import ModelBrowser from '#lib/components/ModelBrowser.svelte';
	import ModelProfiles from '#lib/components/ModelProfiles.svelte';
	import OcrScriptForm from '#lib/components/OcrScriptForm.svelte';

	let settings = $state<Settings | null>(null);
	let error = $state<string | null>(null);

	let model = $state('');
	let helperModel = $state('');
	let thinking = $state<Thinking>('default');
	let modelSaved = $state(false);
	let modelError = $state<string | null>(null);

	let testing = $state(false);
	let tested = $state<string | null>(null);
	let testError = $state<string | null>(null);

	/** The field the model list is open for. */
	let browsingFor = $state<'chat' | 'helper' | null>(null);
	let browseProvider = $state('');

	let server = $state('');
	let serverSaved = $state(false);
	let serverError = $state<string | null>(null);

	let backend = $state<SearchBackend>('duckduckgo');
	let searxng = $state('');
	let searchSaved = $state(false);
	let searchError = $state<string | null>(null);

	let editing = $state<string | null>(null);
	let key = $state('');
	let keyError = $state<string | null>(null);

	onMount(async () => {
		try {
			settings = await api.settings();
			model = settings.chat_model;
			helperModel = settings.helper_model ?? '';
			thinking = settings.thinking;
			server = settings.model_server ?? '';
			backend = settings.search.backend;
			searxng = settings.search.searxng_url ?? '';
		} catch (e) {
			error = describe(e);
		}
	});

	const modelChanged = $derived(
		settings !== null &&
			(model.trim() !== settings.chat_model ||
				helperModel.trim() !== (settings.helper_model ?? '') ||
				thinking !== settings.thinking)
	);

	const searchChanged = $derived(
		settings !== null &&
			(backend !== settings.search.backend || searxng.trim() !== (settings.search.searxng_url ?? ''))
	);

	const THINKING_ABOUT: Record<Thinking, string> = {
		default: "Leaves thinking up to the model. If a reasoning model thinks too long before answering, try Low or Off.",
		off: 'Asks the model to answer without a thinking step. Some models ignore or refuse this.',
		low: 'Keeps thinking short before the answer starts.',
		medium: 'Balanced thinking before the answer.',
		high: 'Allows longer thinking for harder questions. With a cloud model, Bowerbird stops waiting after 3 minutes of thinking with no answer.'
	};

	// Providers with a key first, so the ones in use are at hand.
	const providers = $derived(
		[...(settings?.providers ?? [])].sort((a, b) => Number(b.has_key) - Number(a.has_key) || a.name.localeCompare(b.name))
	);

	const status = (p: Provider) => (p.saved ? 'Key saved' : p.has_key ? 'Key from the environment' : 'No key');

	function openBrowser(target: 'chat' | 'helper') {
		browsingFor = browsingFor === target ? null : target;
	}

	function pickModel(id: string) {
		if (browsingFor === 'helper') helperModel = id;
		else model = id;
		modelSaved = false;
		forgetTest();
		browsingFor = null;
	}

	async function saveModel(event: SubmitEvent) {
		event.preventDefault();
		modelSaved = false;
		modelError = null;
		forgetTest();
		try {
			settings = await api.saveSettings({
				chat_model: model.trim(),
				helper_model: helperModel.trim(),
				thinking
			});
			model = settings.chat_model;
			helperModel = settings.helper_model ?? '';
			thinking = settings.thinking;
			modelSaved = true;
		} catch (e) {
			modelError = describe(e);
		}
	}

	async function useProfile(profile: ModelProfile) {
		modelSaved = false;
		modelError = null;
		forgetTest();
		try {
			settings = await api.saveSettings({ chat_model: profile.model, thinking: profile.thinking });
			model = settings.chat_model;
			thinking = settings.thinking;
			modelSaved = true;
		} catch (e) {
			modelError = describe(e);
		}
	}

	async function saveServer(event: SubmitEvent) {
		event.preventDefault();
		serverSaved = false;
		serverError = null;
		forgetTest();
		try {
			settings = await api.saveSettings({ model_server: server.trim() });
			server = settings.model_server ?? '';
			serverSaved = true;
			if (server) window.BowerbirdAndroid?.askForLocalNetwork();
		} catch (e) {
			serverError = describe(e);
		}
	}

	function forgetTest() {
		tested = null;
		testError = null;
	}

	async function testModel() {
		forgetTest();
		testing = true;
		try {
			const { provider } = await api.testModel();
			tested = `It works: ${provider} answered.`;
		} catch (e) {
			testError = describe(e);
		} finally {
			testing = false;
		}
	}

	const SEARCH_ABOUT: Record<SearchBackend, string> = {
		duckduckgo: 'Needs no setup. DuckDuckGo sometimes refuses automated searches; Bowerbird says so when it does.',
		searxng: 'A search engine you run yourself, free and private. Turn on JSON results in its settings.yml.',
		brave: 'Brave Search API, with your key. Its free plan covers a few thousand searches a month.',
		tavily: 'Tavily, a search API made for research tools, with your key.',
		exa: 'Exa, a search API that is good at finding papers and long articles, with your key.'
	};
	const KEY_FOR: Partial<Record<SearchBackend, string>> = {
		brave: 'BRAVE_SEARCH_API_KEY',
		tavily: 'TAVILY_API_KEY',
		exa: 'EXA_API_KEY'
	};
	const searchKey = $derived(settings?.search_keys.find((k) => k.key_env === KEY_FOR[backend]));

	async function saveSearch(event: SubmitEvent) {
		event.preventDefault();
		searchSaved = false;
		searchError = null;
		try {
			settings = await api.saveSettings({ search: { backend, searxng_url: searxng.trim() || undefined } });
			searchSaved = true;
		} catch (e) {
			searchError = describe(e);
		}
	}

	async function edit(env: string) {
		editing = env;
		key = '';
		keyError = null;
		await tick();
		document.getElementById(`key-${env}`)?.focus();
	}

	async function saveKey(event: SubmitEvent, env: string) {
		event.preventDefault();
		forgetTest();
		try {
			settings = await api.saveSettings({ keys: { [env]: key.trim() } });
			editing = null;
			key = '';
		} catch (e) {
			keyError = describe(e);
		}
	}

	async function removeKey(env: string) {
		forgetTest();
		try {
			settings = await api.saveSettings({ keys: { [env]: '' } });
		} catch (e) {
			error = describe(e);
		}
	}
</script>

{#snippet keyRow(provider: Provider)}
	<li>
		<div class="row">
			<span class="name">{provider.name}</span>
			<span class="status" class:ready={provider.has_key}>{status(provider)}</span>
			{#if editing !== provider.key_env}
				<span class="row-actions">
					<button class="action" onclick={() => edit(provider.key_env)}>
						{provider.has_key ? 'Replace key' : 'Add key'}
					</button>
					{#if provider.saved}
						<button class="action quiet" onclick={() => removeKey(provider.key_env)}>Remove</button>
					{/if}
				</span>
			{/if}
		</div>
		{#if editing === provider.key_env}
			<form class="inline key" onsubmit={(e) => saveKey(e, provider.key_env)}>
				<label class="visually-hidden" for="key-{provider.key_env}">{provider.name} API key</label>
				<input
					id="key-{provider.key_env}"
					type="password"
					autocomplete="off"
					placeholder={provider.key_env}
					bind:value={key}
					required
					onkeydown={(e) => e.key === 'Escape' && (editing = null)}
				/>
				<button class="primary" disabled={!key.trim()}>Save key</button>
				<button type="button" class="action quiet" onclick={() => (editing = null)}>Cancel</button>
			</form>
			{#if keyError}<p class="problem" role="alert">{keyError}</p>{/if}
		{/if}
	</li>
{/snippet}

<svelte:head><title>Settings · Bowerbird</title></svelte:head>

<div class="page">
	<nav><a href="/">Notebooks</a></nav>
	<h1>Settings</h1>

	{#if error}
		<p class="problem" role="alert">{error}</p>
	{/if}
	{#if settings}
		<section aria-labelledby="model-heading">
			<h2 id="model-heading">Model</h2>
			<form class="model" onsubmit={saveModel}>
				<div class="label-row">
					<label for="chat-model">Model for answers</label>
					<button type="button" class="action" onclick={() => openBrowser('chat')}>
						{browsingFor === 'chat' ? 'Close list' : 'Browse models'}
					</button>
				</div>
				<div class="field">
					<input
						id="chat-model"
						bind:value={model}
						placeholder={settings.default_model}
						aria-describedby="model-hint"
						autocapitalize="none"
						autocorrect="off"
						spellcheck="false"
						oninput={() => {
							modelSaved = false;
							forgetTest();
						}}
					/>
					<button class="primary" disabled={!modelChanged}>Save</button>
				</div>
				<p class="hint" id="model-hint">
					Use the name the provider gives the model. Bowerbird picks the provider from the name; to choose one
					yourself, put it in front, as in <code>groq::model-name</code>. Leave it empty for {settings.default_model}.
				</p>

				<div class="sub-field">
					<div class="label-row">
						<label for="helper-model">Helper model (optional)</label>
						<button type="button" class="action" onclick={() => openBrowser('helper')}>
							{browsingFor === 'helper' ? 'Close list' : 'Browse'}
						</button>
					</div>
					<div class="field">
						<input
							id="helper-model"
							bind:value={helperModel}
							placeholder="Same as model for answers"
							autocapitalize="none"
							autocorrect="off"
							spellcheck="false"
							oninput={() => {
								modelSaved = false;
								forgetTest();
							}}
						/>
					</div>
					<p class="hint">
						A fast, lightweight model for translating search queries, Deep search outlines, and web research queries.
					</p>
				</div>

				{#if browsingFor}
					<!-- Opening the list for the other field starts it afresh. -->
					{#key browsingFor}
						<ModelBrowser {providers} server={settings.model_server} bind:provider={browseProvider} onpick={pickModel} />
					{/key}
				{/if}

				<div class="thinking-choice">
					<Choice
						legend="Thinking"
						name="thinking"
						options={[
							{ value: 'default', label: 'Default' },
							{ value: 'off', label: 'Off' },
							{ value: 'low', label: 'Low' },
							{ value: 'medium', label: 'Medium' },
							{ value: 'high', label: 'High' }
						]}
						bind:value={thinking}
					/>
					<p class="hint">{THINKING_ABOUT[thinking]}</p>
				</div>
				{#if modelSaved && !modelChanged}<p class="hint" role="status">Saved. New questions use {settings.chat_model}.</p>{/if}
				{#if modelError}<p class="problem" role="alert">{modelError}</p>{/if}
				<p class="test">
					<button
						type="button"
						class="action"
						disabled={testing || modelChanged}
						onclick={testModel}
					>
						{testing ? 'Testing…' : 'Test model and key'}
					</button>
					<span class="hint">Sends one short message, which can cost a tiny amount.</span>
				</p>
				{#if tested && !modelChanged}<p class="hint" role="status">{tested}</p>{/if}
				{#if testError && !modelChanged}<p class="problem" role="alert">{testError}</p>{/if}
			</form>

			<ModelProfiles {settings} {model} {thinking} onsaved={(next) => (settings = next)} onuse={useProfile} />
		</section>

		<section aria-labelledby="ocr-heading">
			<h2 id="ocr-heading">Scanned PDFs (OCR)</h2>
			<OcrScriptForm
				{settings}
				onsaved={(next) => {
					settings = next;
					forgetTest();
				}}
			/>
		</section>

		<section aria-labelledby="server-heading">
			<h2 id="server-heading">Your own server</h2>
			<form class="model" onsubmit={saveServer}>
				<label for="model-server">Server address</label>
				<div class="field">
					<input
						id="model-server"
						bind:value={server}
						placeholder="http://192.168.1.20:11434"
						aria-describedby="server-hint"
						inputmode="url"
						autocapitalize="none"
						autocorrect="off"
						spellcheck="false"
						oninput={() => (serverSaved = false)}
					/>
					<button class="primary" disabled={server.trim() === (settings.model_server ?? '')}>Save</button>
				</div>
				<p class="hint" id="server-hint">
					Ollama on another computer, LM Studio, llama.cpp, or any server with an OpenAI-compatible API. The models that
					would go to Ollama on this device go there instead: names no cloud provider uses, and any name with
					<code>ollama::</code> in front. Leave it empty to use Ollama here.
				</p>
				{#if serverSaved}<p class="hint" role="status">Saved.</p>{/if}
				{#if serverError}<p class="problem" role="alert">{serverError}</p>{/if}
			</form>
		</section>

		<section aria-labelledby="search-heading">
			<h2 id="search-heading">Web search</h2>
			<p class="hint">Used by Find sources on the web, in Add sources.</p>
			<form class="model" onsubmit={saveSearch}>
				<Choice
					legend="Search with"
					name="search-backend"
					options={[
						{ value: 'duckduckgo', label: 'DuckDuckGo' },
						{ value: 'searxng', label: 'SearXNG' },
						{ value: 'brave', label: 'Brave' },
						{ value: 'tavily', label: 'Tavily' },
						{ value: 'exa', label: 'Exa' }
					]}
					bind:value={backend}
				/>
				<p class="hint">{SEARCH_ABOUT[backend]}</p>
				{#if backend === 'searxng'}
					<div class="sub-field">
						<label for="searxng-url">SearXNG address</label>
						<div class="field">
							<input id="searxng-url" type="url" bind:value={searxng} placeholder="http://localhost:8888" />
						</div>
					</div>
				{/if}
				<p><button class="primary" disabled={!searchChanged}>Save</button></p>
				{#if searchSaved && !searchChanged}<p class="hint" role="status">Saved.</p>{/if}
				{#if searchError}<p class="problem" role="alert">{searchError}</p>{/if}
			</form>
			{#if searchKey}
				<ul class="providers">{@render keyRow(searchKey)}</ul>
			{/if}
		</section>

		<section aria-labelledby="keys-heading">
			<h2 id="keys-heading">API keys</h2>
			<p class="hint">
				Keys stay on this computer, in a settings file only your user account can read. A key set as an environment
				variable works too; a key saved here takes its place.
			</p>
			<ul class="providers">
				{#each providers as provider (provider.key_env)}{@render keyRow(provider)}{/each}
			</ul>
		</section>
	{:else if !error}
		<p class="hint">Loading settings…</p>
	{/if}
</div>

<style>
	.page {
		width: min(100% - 2.5rem, 46rem);
		margin: 0 auto;
		padding: 0 0 6rem;
	}
	nav {
		margin-bottom: 2.5rem;
		padding: 1rem 0 0.7rem;
		border-bottom: 1px solid var(--line);
		font-size: var(--t-xs);
		font-style: italic;
	}
	nav a {
		color: var(--ink-2);
		text-decoration: none;
	}
	nav a::before {
		content: '‹ ';
	}
	nav a:hover {
		color: var(--ink);
	}
	h1 {
		margin: 0 0 1.75rem;
		font-size: var(--t-display);
		font-weight: 500;
		font-variation-settings: 'opsz' 72;
		line-height: 1.08;
		letter-spacing: -0.015em;
	}
	h2 {
		margin: 0 0 0.4rem;
		font-size: var(--t-xl);
		font-style: italic;
		font-weight: 400;
		font-variation-settings: 'opsz' 48;
	}
	section + section {
		margin-top: 2rem;
	}
	label {
		display: block;
		margin-bottom: 0.4rem;
		font-size: var(--t-xs);
		font-style: italic;
		color: var(--ink-2);
	}
	/* Every field ends on one line, with its button, if any, in the column beside it. */
	.field {
		display: grid;
		grid-template-columns: minmax(0, 1fr) 7rem;
		gap: 0.5rem;
	}
	.label-row {
		display: grid;
		grid-template-columns: minmax(0, 1fr) auto 7rem;
		column-gap: 0.5rem;
		align-items: baseline;
	}
	.inline {
		display: flex;
		gap: 0.5rem;
		align-items: center;
	}
	input {
		flex: 1;
		min-width: 0;
		padding: calc(0.5rem - var(--cap-lift)) 0.65rem calc(0.5rem + var(--cap-lift));
		border: 0;
		border-radius: 4px;
		background: var(--raised);
		box-shadow: inset 0 0 0 1px var(--edge);
	}
	input:focus {
		outline: 1px solid var(--ink);
		outline-offset: 0;
	}
	.primary {
		padding: calc(0.45rem - var(--cap-lift)) 1rem calc(0.45rem + var(--cap-lift));
		border: 1px solid var(--rubric);
		border-radius: 4px;
		background: var(--rubric);
		color: var(--on-accent);
		font-weight: 600;
		cursor: pointer;
	}
	.primary:disabled {
		border-color: var(--line);
		background: transparent;
		color: var(--ink-2);
		cursor: default;
	}
	.hint {
		margin: 0.5rem 0 0;
		font-size: var(--t-xs);
		font-style: italic;
		color: var(--ink-2);
	}
	.hint + form {
		margin-top: 1rem;
	}
	code {
		font-family: var(--mono);
	}
	.problem {
		margin: 0.5rem 0 0;
		color: var(--danger);
	}
	.providers {
		margin: 1.25rem 0 0;
		padding: 0;
		list-style: none;
		border-bottom: 1px solid var(--line);
	}
	.providers li {
		padding: 0.75rem 0;
		border-top: 1px solid var(--line);
	}
	.row {
		display: flex;
		gap: 1rem;
		align-items: baseline;
	}
	.name {
		font-weight: 600;
	}
	.status {
		font-size: var(--t-xs);
		font-style: italic;
		color: var(--ink-2);
	}
	.status.ready {
		color: var(--ink);
	}
	.row-actions {
		display: flex;
		gap: 1rem;
		margin-left: auto;
	}
	.action {
		padding: 0;
		border: 0;
		background: none;
		color: var(--rubric);
		font-size: var(--t-xs);
		font-weight: 600;
		cursor: pointer;
	}
	.action.quiet {
		color: var(--ink-2);
		font-weight: 400;
	}
	.action:disabled {
		color: var(--ink-2);
		cursor: default;
	}
	.thinking-choice {
		margin-top: 1rem;
	}
	.test {
		display: flex;
		flex-wrap: wrap;
		gap: 0.25rem 0.75rem;
		align-items: baseline;
		margin: 0.75rem 0 0;
	}
	.test .hint {
		margin: 0;
	}
	.key {
		margin-top: 0.6rem;
	}
	.sub-field {
		margin-top: 1rem;
	}
	/* Fingers need more than the text's height to hit these. */
	@media (pointer: coarse) {
		.action,
		nav a {
			padding: 0.65rem 0;
		}
		nav {
			padding: 0.35rem 0 0.05rem;
		}
		nav a {
			display: inline-block;
		}
	}
</style>
