<script lang="ts">
	import Hero from '$lib/components/sections/Hero.svelte';
	import ArtistClients from '$lib/components/sections/ArtistClients.svelte';
	import Gallery from '$lib/components/sections/Gallery.svelte';
	import { heroContent } from '$lib/content';
</script>

<Hero hero={heroContent.studio} peek={heroContent.contact} />
<ArtistClients />
<Gallery />
