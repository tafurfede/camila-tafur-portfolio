<script lang="ts">
	import Hero from '$lib/components/Hero.svelte';

	function onReady() {
		window.dispatchEvent(new CustomEvent('frames-loaded'));
	}
</script>

<Hero onready={onReady} />

<div class="min-h-screen flex items-center justify-center">
	<p class="text-xl text-neutral-400 font-mono tracking-widest uppercase">Projects coming soon</p>
</div>
