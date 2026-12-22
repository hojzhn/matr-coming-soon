<script lang="ts">
	import Hero from '$lib/components/sections/Hero.svelte';
	import Heading from '$lib/components/ui/Heading.svelte';
	import Section from '$lib/components/ui/Section.svelte';
	import Testimonials from '$lib/components/sections/Testimonials.svelte';
	import { handcraftedContent, heroContent } from '$lib/content';
</script>

<Hero hero={heroContent.home} peek={heroContent.oilEdition} logos />
<Section id="handcrafted" tone="surface">
	<Heading level={3} tag="p" size="md" sizeMd="lg" weight="medium" leading="snug" balance={false} class="max-w-[900px]">
		{handcraftedContent.body}
	</Heading>
</Section>
<Testimonials />
