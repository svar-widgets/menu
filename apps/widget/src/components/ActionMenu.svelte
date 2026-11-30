<script lang="ts">
	import type { Snippet } from "svelte";
	import { Portal } from "@svar-ui/svelte-core";
	import Menu from "./Menu.svelte";
	import { filterMenu } from "../helpers/index.js";
	import { locateID, type TPosition } from "@svar-ui/lib-dom";
	import type {
		IMenuOption,
		IMenuOptionClick,
		TMenuFilter,
		TMenuMount,
		TMenuResolver,
	} from "../types.js";

	type Props = {
		options?: IMenuOption[];
		at?: TPosition;
		resolver?: TMenuResolver | null;
		dataKey?: string;
		filter?: TMenuFilter | null;
		css?: string;
		children?: Snippet;
		onclick?: (ev: IMenuOptionClick) => void;
	};

	let {
		options = [],
		at = "bottom",
		resolver = null,
		dataKey = "contextId",
		filter = null,
		css = "",
		children,
		onclick,
	}: Props = $props();

	const attrName = $derived(
		`data-${dataKey.replace(/([a-z0-9])([A-Z])/g, "$1-$2").toLowerCase()}`
	);

	const filteredOptions = $derived.by(() => {
		if (item !== null && filter) {
			return filterMenu(options, v => filter(v, item));
		}
		return options;
	});

	let item = $state<any>(null);
	let parent = $state<HTMLElement | null>(null);
	let left = $state(0),
		top = $state(0);

	function onClick(ev: IMenuOptionClick) {
		parent = null;
		onclick?.(ev);
	}

	export function show(ev: MouseEvent | null, obj?: any) {
		if (!ev) {
			parent = null;
			return;
		}

		if (ev.defaultPrevented) return;

		const target = ev.target as HTMLElement | null;
		if (target && target.dataset && target.dataset.menuIgnore) return;

		left = ev.clientX + 1;
		top = ev.clientY + 1;

		item =
			typeof obj !== "undefined"
				? obj
				: locateID(target as HTMLElement, attrName);
		if (resolver) {
			item = resolver(item, ev);
			if (!item) return;
		}

		parent = target;

		ev.preventDefault();
	}
	// about #key in markup below
	// we need to be sure that menu is closed before it is shown again
	// it's the only way to reinit click-outside
	// otherwise, the menu will be hidden as click-outside occurs after show call
</script>

{#if children}
	<!-- svelte-ignore a11y_click_events_have_key_events -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<span onclick={show} data-menu-ignore="true">
		{@render children?.()}
	</span>
{/if}

{#if parent}
	<Portal>
		{#snippet children({ mount }: { mount: TMenuMount })}
			{#key parent}
				<Menu
					{css}
					{at}
					{top}
					{left}
					{mount}
					{parent}
					context={item}
					onclick={onClick}
					options={filteredOptions}
				/>
			{/key}
		{/snippet}
	</Portal>
{/if}
