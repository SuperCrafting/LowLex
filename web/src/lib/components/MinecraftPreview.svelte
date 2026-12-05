<script lang="ts">
	import { t } from '#lib/i18n.svelte.ts';

	let { text }: { text: string } = $props();

	const COLORS: Record<string, string> = {
		'0': 'black', '1': 'dark_blue', '2': 'dark_green', '3': 'dark_aqua', '4': 'dark_red', '5': 'dark_purple',
		'6': 'gold', '7': 'gray', '8': 'dark_gray', '9': 'blue', a: 'green', b: 'aqua', c: 'red', d: 'light_purple',
		e: 'yellow', f: 'white'
	};
	const STYLES: Record<string, string> = { k: 'obfuscated', l: 'bold', m: 'strikethrough', n: 'underlined', o: 'italic' };

	// MiniMessage rejects legacy codes in strict mode, so §c / &c (and §x§r§r§g§g§b§b, &#rrggbb) become tags.
	// As in the game, a colour code also clears the styles before it.
	function legacyToMini(src: string): string {
		return src
			.replace(/[§&]x(?:[§&][0-9a-fA-F]){6}/g, (m) => '<reset><#' + m.slice(2).replace(/[§&]/g, '') + '>')
			.replace(/&#([0-9a-fA-F]{6})/g, '<reset><#$1>')
			.replace(/[§&]([0-9a-fk-or])/g, (m, c: string) =>
				c === 'r' ? '<reset>' : STYLES[c] ? '<' + STYLES[c] + '>' : '<reset><' + COLORS[c] + '>'
			);
	}

	let host = $state<HTMLElement | null>(null);
	let error = $state('');
	let mini: import('minimessage-js').MiniMessage | undefined;

	// The renderer is loaded the first time a preview opens, so the editor itself stays light.
	// toHTML(component, element) builds DOM nodes (no innerHTML), so the translation text cannot inject markup.
	$effect(() => {
		const el = host;
		const source = text;
		if (!el) return;
		let stale = false;
		(async () => {
			try {
				const { MiniMessage } = await import('minimessage-js');
				if (stale) return;
				mini ??= MiniMessage.miniMessage();
				const next = document.createElement('div');
				mini.toHTML(mini.deserialize(legacyToMini(source)), next);
				el.replaceChildren(...next.childNodes);
				error = '';
			} catch (e) {
				error = (e as Error).message;
			}
		})();
		return () => {
			stale = true;
		};
	});
</script>

<div class="preview" aria-label={t('editor.preview')}>
	<div class="mc" bind:this={host}></div>
	{#if error}<p class="error">{t('editor.previewError', { error })}</p>{/if}
</div>

<style>
	.preview {
		padding: var(--ca-space-3);
		background: #1b1b1b;
		border: 2px solid #3a3a3a;
		border-radius: var(--ca-radius-sm, 4px);
	}
	.mc {
		min-height: 1.5em;
		font-family: 'Monocraft', monospace;
		font-size: 14px;
		line-height: 1.5;
		color: #ffffff;
		white-space: pre-wrap;
		overflow-wrap: anywhere;
		font-variant-ligatures: none;
		text-shadow: 0.1em 0.1em 0 rgb(0 0 0 / 0.6);
	}
	.error {
		margin: var(--ca-space-2) 0 0;
		font-size: var(--ca-font-size-caption, 0.8rem);
		color: #ff7b7b;
	}
</style>
