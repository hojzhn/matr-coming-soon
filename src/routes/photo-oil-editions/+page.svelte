<script lang="ts">
	import Hero from '$lib/components/sections/Hero.svelte';
	import OrderSection from '$lib/components/sections/OrderSection.svelte';
	import Faq from '$lib/components/sections/Faq.svelte';
	import Section from '$lib/components/ui/Section.svelte';
	import Heading from '$lib/components/ui/Heading.svelte';
	import LazyImage from '$lib/components/ui/LazyImage.svelte';
	import ArrowLink from '$lib/components/ui/ArrowLink.svelte';
	import { heroContent } from '$lib/content';
	import photo from '$lib/content/photo.json';

	let { data } = $props();
	const { story } = photo;
</script>

<Hero hero={heroContent.photo} />

<Section id="process" tone="surface" class="border-b-2 border-ink">
	<div class="grid items-center gap-8 md:grid-cols-2 lg:gap-16">
		<LazyImage src={story.image} alt={story.alt} class="order-last w-full md:order-first" />
		<div>
			<Heading level={2} size="2xl">{story.heading}</Heading>
			{#each [story.intro, story.body, story.finish] as paragraph}
				<Heading level={4} tag="p" weight="medium" leading="snug" balance={false} class="mt-5">{paragraph}</Heading>
			{/each}
			<ArrowLink href="#order" label="Price your print" size="sm" sizeMd="md" class="mt-8 border-2 px-6 py-3" />
		</div>
	</div>
</Section>

<OrderSection formToken={data.formToken} photo />
<Faq faqContent={photo.faq} />
