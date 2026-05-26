<script lang="ts">
	import '../app.css';
	import { onMount } from 'svelte';

	let { children } = $props();
	let navbar: HTMLElement;
	let sideText: HTMLElement;
	let loader: HTMLElement;
	let loaderVideo: HTMLVideoElement;
	let isLoaded = $state(false);

	onMount(async () => {
		const { gsap } = await import('gsap');
		const { ScrollTrigger } = await import('gsap/ScrollTrigger');
		gsap.registerPlugin(ScrollTrigger);

		// Lock scroll during loading
		document.body.style.overflow = 'hidden';

		// Listen for frames loaded event
		const onFramesLoaded = () => {
			isLoaded = true;
		};
		window.addEventListener('frames-loaded', onFramesLoaded, { once: true });

		// When video ends, check if frames are loaded
		// If not, wait for them. If yes, dismiss loader.
		loaderVideo.addEventListener('ended', () => {
			const dismiss = () => {
				gsap.to(loader, {
					opacity: 0,
					duration: 0.8,
					ease: 'power2.inOut',
					onComplete: () => {
						loader.style.display = 'none';
						document.body.style.overflow = '';
						gsap.to(sideText, { opacity: 1, duration: 0.6, ease: 'power2.out' });
						initScrollAnimations();
					}
				});
			};

			if (isLoaded) {
				dismiss();
			} else {
				// Wait for frames to finish loading
				window.addEventListener('frames-loaded', () => {
					dismiss();
				}, { once: true });
			}
		});

		function initScrollAnimations() {
			gsap.set(sideText, {
				left: '3rem',
				top: '3rem',
				rotation: 0,
				xPercent: 0,
				yPercent: 0
			});

			const tl = gsap.timeline({
				scrollTrigger: {
					trigger: document.body,
					start: 'top top',
					end: '+=300%',
					scrub: 1
				}
			});

			tl.to(sideText, {
				left: '-5rem',
				top: '50%',
				yPercent: -50,
				rotation: -90,
				ease: 'power2.inOut'
			});

			ScrollTrigger.create({
				trigger: document.body,
				start: 'top top',
				end: '+=300%',
				onLeave: () => {
					gsap.to(navbar, { opacity: 1, y: 0, duration: 0.5, ease: 'power2.out' });
					gsap.to(sideText, { opacity: 0, duration: 0.4, ease: 'power2.out' });
				},
				onEnterBack: () => {
					gsap.to(navbar, { opacity: 0, y: -20, duration: 0.3, ease: 'power2.in' });
					gsap.to(sideText, { opacity: 1, duration: 0.4, ease: 'power2.out' });
				}
			});
		}

		return () => {
			ScrollTrigger.getAll().forEach(t => t.kill());
			window.removeEventListener('frames-loaded', onFramesLoaded);
		};
	});
</script>

<!-- Loading screen -->
<div bind:this={loader} class="loader">
	<video
		bind:this={loaderVideo}
		src="/hero/logo-intro.mp4"
		autoplay
		muted
		playsinline
		class="loader-video"
	></video>
</div>

<!-- Side text -->
<div bind:this={sideText} class="side-text">
	<div class="side-text-inner">
		<span class="side-name">CAMILA TAFUR</span>
		<span class="side-portfolio">PORTFOLIO</span>
	</div>
</div>

<!-- Floating navbar -->
<nav bind:this={navbar} class="floating-nav">
	<span class="nav-name">CAMILA TAFUR</span>
	<div class="nav-links">
		<a href="/projects">PROJECTS</a>
		<a href="/about">ABOUT</a>
		<a href="/contact">CONTACT</a>
	</div>
</nav>

{@render children()}

<style>
	.loader {
		position: fixed;
		inset: 0;
		z-index: 9999;
		background-color: #FFFFFF;
		display: flex;
		align-items: center;
		justify-content: center;
	}

	.loader-video {
		width: 500px;
		height: 500px;
		object-fit: contain;
	}

	.side-text {
		position: fixed;
		z-index: 100;
		pointer-events: none;
		white-space: nowrap;
		opacity: 0;
	}

	.side-text-inner {
		display: flex;
		flex-direction: column;
		gap: 0.25rem;
	}

	.side-name {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: clamp(4rem, 8vw, 7rem);
		letter-spacing: 0.1em;
		line-height: 0.9;
		color: #1A1A1A;
	}

	.side-portfolio {
		font-family: 'Oswald', sans-serif;
		font-weight: 300;
		font-size: clamp(1.2rem, 2.5vw, 2rem);
		letter-spacing: 0.5em;
		color: #555;
	}

	.floating-nav {
		position: fixed;
		top: 2rem;
		left: 50%;
		transform: translateX(-50%) translateY(-20px);
		z-index: 100;
		opacity: 0;
		display: flex;
		align-items: baseline;
		gap: 5rem;
		pointer-events: auto;
	}

	.nav-name {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: 2.5rem;
		letter-spacing: 0.1em;
		color: #1A1A1A;
	}

	.nav-links {
		display: flex;
		gap: 4rem;
	}

	.nav-links a {
		font-family: 'Oswald', sans-serif;
		font-weight: 300;
		font-size: 1.2rem;
		letter-spacing: 0.15em;
		color: #555;
		text-decoration: none;
		transition: color 0.2s;
	}

	.nav-links a:hover {
		color: #1A1A1A;
	}
</style>
