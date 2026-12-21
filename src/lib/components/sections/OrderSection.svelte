<script lang="ts">
	import Section from '$lib/components/ui/Section.svelte';
	import Container from '$lib/components/ui/Container.svelte';
	import OrderForm from './OrderForm.svelte';
	import Strengths from './Strengths.svelte';

	let { formToken, photo = false }: { formToken: string; photo?: boolean } = $props();
</script>

<Section id="order" tone="surface" contained={false} fullHeight>
	<Container>
		<OrderForm {formToken} {photo} />
	</Container>

	{#if !photo}
		<Strengths />
	{/if}
</Section>
