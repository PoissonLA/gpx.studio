<script lang="ts">
    import * as Popover from '$lib/components/ui/popover';
    import { Input } from '$lib/components/ui/input';
    import { i18n } from '$lib/i18n/i18n.svelte';
    import { ChevronDown } from '@lucide/svelte';
    import { getSymbolKey, symbolCategories, symbols } from '$lib/data/symbols';

    let {
        value = $bindable(''),
        id,
        disabled = false,
    }: {
        value?: string;
        id?: string;
        disabled?: boolean;
    } = $props();

    let open = $state(false);
    let search = $state('');
    let category = $state(symbolCategories[0].id);

    let symbolKey = $derived(getSymbolKey(value));
    let locale = $derived(i18n.lang || undefined);
    let query = $derived(search.trim().toLocaleLowerCase(locale));

    function label(key: string) {
        return i18n._(`gpx.symbol.${key}`, symbols[key].value);
    }

    // The symbols of the page, or the ones of any page that match the search.
    let shownKeys = $derived(
        (query
            ? Object.keys(symbols).filter((key) =>
                  label(key).toLocaleLowerCase(locale).includes(query)
              )
            : [...(symbolCategories.find((c) => c.id === category)?.symbols ?? [])]
        ).sort((a, b) => label(a).localeCompare(label(b), locale))
    );

    function onOpenChange(isOpen: boolean) {
        if (isOpen) {
            // opens on the page of the current symbol
            search = '';
            category =
                symbolCategories.find((c) => symbolKey && c.symbols.includes(symbolKey))?.id ??
                category;
        }
    }

    function select(key: string) {
        value = symbols[key].value;
        open = false;
    }
</script>

<Popover.Root bind:open {onOpenChange}>
    <Popover.Trigger
        {id}
        {disabled}
        class="border-input dark:bg-input/30 dark:hover:bg-input/50 focus-visible:border-ring focus-visible:ring-ring/50 flex h-8 w-full items-center justify-between gap-1.5 rounded-lg border bg-transparent py-2 pr-2 pl-2.5 text-sm whitespace-nowrap transition-colors outline-none select-none focus-visible:ring-3 disabled:cursor-not-allowed disabled:opacity-50"
    >
        <span class="flex flex-row gap-1.5 items-center min-w-0">
            {#if symbolKey}
                {#if symbols[symbolKey].icon}
                    {@const Icon = symbols[symbolKey].icon}
                    <Icon size="14" class="shrink-0" />
                {/if}
                <span class="truncate">{label(symbolKey)}</span>
            {:else}
                <span class="truncate">{value}</span>
            {/if}
        </span>
        <ChevronDown class="text-muted-foreground size-4 shrink-0" />
    </Popover.Trigger>
    <Popover.Content align="start" class="w-80 gap-2 p-2">
        <div class="flex flex-row justify-between" role="tablist">
            {#each symbolCategories as c (c.id)}
                {@const Icon = c.icon}
                {@const selected = !query && c.id === category}
                {@const name = i18n._(`gpx.symbol_category.${c.id}`, c.id)}
                <button
                    type="button"
                    role="tab"
                    aria-selected={selected}
                    aria-label={name}
                    title={name}
                    class="size-7 flex items-center justify-center rounded-md hover:bg-accent hover:text-accent-foreground {selected
                        ? 'bg-accent text-accent-foreground'
                        : 'text-muted-foreground'}"
                    onclick={() => {
                        category = c.id;
                        search = '';
                    }}
                >
                    <Icon size="16" />
                </button>
            {/each}
        </div>
        <Input
            bind:value={search}
            type="search"
            placeholder={i18n._('docs.search.search')}
            aria-label={i18n._('docs.search.search')}
            class="h-8"
        />
        <div class="text-xs font-semibold text-muted-foreground px-1.5 h-4">
            {#if !query}
                {i18n._(`gpx.symbol_category.${category}`, category)}
            {/if}
        </div>
        <div class="grid grid-cols-2 content-start gap-0.5 h-56 overflow-y-auto">
            {#each shownKeys as key (key)}
                {@const Icon = symbols[key].icon}
                <button
                    type="button"
                    title={label(key)}
                    class="flex flex-row items-center gap-1.5 min-w-0 rounded-md px-1.5 py-1 text-left hover:bg-accent hover:text-accent-foreground {key ===
                    symbolKey
                        ? 'bg-accent text-accent-foreground'
                        : ''}"
                    onclick={() => select(key)}
                >
                    {#if Icon}
                        <Icon size="14" class="shrink-0" />
                    {:else}
                        <span class="w-3.5 shrink-0"></span>
                    {/if}
                    <span class="truncate">{label(key)}</span>
                </button>
            {/each}
        </div>
    </Popover.Content>
</Popover.Root>
