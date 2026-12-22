<script lang="ts">
	import Section from '$lib/components/ui/Section.svelte';
	import Container from '$lib/components/ui/Container.svelte';
	import Heading from '$lib/components/ui/Heading.svelte';
	import Icon from '$lib/components/ui/Icon.svelte';
	import { siteContent, testimonialsContent } from '$lib/content';
	import { loadInstagramEmbeds } from '$lib/embeds';
	import { onMount } from 'svelte';

	onMount(loadInstagramEmbeds);

	let scrollerEl = $state<HTMLDivElement>();

	function scrollByCard(direction: 1 | -1) {
		if (!scrollerEl) return;
		const card = scrollerEl.querySelector<HTMLElement>(':scope > *');
		const gap = 16;
		const amount = card ? card.getBoundingClientRect().width + gap : 320;
		scrollerEl.scrollBy({ left: direction * amount, behavior: 'smooth' });
	}

	function onKeydown(e: KeyboardEvent) {
		if (e.key === 'ArrowRight') {
			e.preventDefault();
			scrollByCard(1);
		} else if (e.key === 'ArrowLeft') {
			e.preventDefault();
			scrollByCard(-1);
		}
	}
</script>

<Section id="testimonials" tone="surface" contained={false} class="border-t-2 border-ink">
	<Container class="mb-4 flex items-center justify-between gap-2">
		<a href={siteContent.social.instagram} target="_blank" rel="noreferrer" class="inline-flex items-center gap-2 hover:underline">
			<Icon name="instagram" class="h-5 w-5 shrink-0" />
			<Heading level={2} size="base" sizeMd="lg">{testimonialsContent.postsLabel}</Heading>
		</a>
	<div class="flex items-center gap-2">

		<button
			type="button"
			aria-label="Scroll left"
			onclick={() => scrollByCard(-1)}
			class="flex h-9 w-9 items-center justify-center border border-line transition-colors hover:border-ink"
		>
			<Icon name="arrow-right" class="h-4 w-4 rotate-180" />
		</button>
		<button
			type="button"
			aria-label="Scroll right"
			onclick={() => scrollByCard(1)}
			class="flex h-9 w-9 items-center justify-center border border-line transition-colors hover:border-ink"
		>
			<Icon name="arrow-right" class="h-4 w-4" />
		</button>
		</div>
	</Container>

	<!-- svelte-ignore a11y_no_noninteractive_element_interactions -->
	<!-- svelte-ignore a11y_no_noninteractive_tabindex -->
	<!-- svelte-ignore a11y_no_static_element_interactions -->
	<div
		bind:this={scrollerEl}
		class="no-scrollbar flex scroll-px-container snap-x snap-proximity gap-4 overflow-x-auto px-container pb-2 outline-none focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-brand"
		tabindex="0"
		aria-label={testimonialsContent.postsLabel}
		onkeydown={onKeydown}
	>
		{#each testimonialsContent.posts as post (post.href)}
			<div class="w-81.5 shrink-0 snap-start overflow-hidden">
				<blockquote
					class="instagram-media"
					data-instgrm-permalink={post.href}
					data-instgrm-version="14"
					style="margin:0; width:100%;"
				></blockquote>
				<a href={post.href} target="_blank" rel="noreferrer" class="flex items-center justify-between gap-3 border-t border-line py-4 hover:underline">
					<Heading level={5} tag="span" weight="medium" balance={false}>{post.title}</Heading>
					<Icon name="arrow-right" class="h-4 w-4 shrink-0 -rotate-45" />
				</a>
			</div>
		{/each}
	</div>
</Section>
