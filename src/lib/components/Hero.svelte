<script lang="ts">
	import { onMount, createEventDispatcher } from 'svelte';
	import { gsap } from 'gsap';
	import { ScrollTrigger } from 'gsap/ScrollTrigger';

	const dispatch = createEventDispatcher<{ ready: void }>();

	const FRAME_COUNT = 451;
	let heroContainer: HTMLElement;
	let canvas: HTMLCanvasElement;

	onMount(() => {
		gsap.registerPlugin(ScrollTrigger);

		const ctx = canvas.getContext('2d')!;
		const images: HTMLImageElement[] = [];
		let loadedCount = 0;
		const currentFrame = { value: 0 };

		const resize = () => {
			canvas.width = window.innerWidth;
			canvas.height = window.innerHeight;
			drawFrame(Math.round(currentFrame.value));
		};

		const drawFrame = (index: number) => {
			const img = images[index];
			if (!img?.complete) return;

			const cw = canvas.width;
			const ch = canvas.height;
			const iw = img.naturalWidth;
			const ih = img.naturalHeight;

			const scale = Math.max(cw / iw, ch / ih);
			const w = iw * scale;
			const h = ih * scale;
			const x = (cw - w) / 2;
			const y = (ch - h) / 2;

			ctx.clearRect(0, 0, cw, ch);
			ctx.drawImage(img, x, y, w, h);
		};

		for (let i = 0; i < FRAME_COUNT; i++) {
			const img = new Image();
			const num = String(i + 1).padStart(4, '0');
			img.src = `/hero/frames/frame_${num}.jpg`;
			img.onload = () => {
				loadedCount++;
				if (loadedCount === 1) {
					resize();
				}
				if (loadedCount === FRAME_COUNT) {
					dispatch('ready');
				}
			};
			images.push(img);
		}

		ScrollTrigger.create({
			trigger: heroContainer,
			start: 'top top',
			end: '+=300%',
			pin: true,
			scrub: 0.3,
			onUpdate: (self) => {
				const frameIndex = Math.min(
					FRAME_COUNT - 1,
					Math.floor(self.progress * FRAME_COUNT)
				);
				currentFrame.value = frameIndex;
				drawFrame(frameIndex);
			}
		});

		window.addEventListener('resize', resize);

		return () => {
			ScrollTrigger.getAll().forEach(t => t.kill());
			window.removeEventListener('resize', resize);
		};
	});
</script>

<section bind:this={heroContainer} class="hero">
	<canvas bind:this={canvas} class="hero-canvas"></canvas>
</section>

<style>
	.hero {
		position: relative;
		width: 100%;
		height: 100vh;
		overflow: hidden;
		background-color: #EBECE9;
	}

	.hero-canvas {
		width: 100%;
		height: 100%;
		display: block;
	}
</style>
