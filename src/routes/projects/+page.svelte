<script lang="ts">
</script>

<section class="page">
	<header class="page-header">
		<h1 class="page-title">PROJECTS</h1>
		<p class="page-subtitle">A curated selection of architectural works</p>
	</header>

	<div class="projects-grid">
		<a href="/projects/cantilever-house" class="project-card">
			<div class="project-image">
				<img src="/hero/frames/frame_0001.jpg" alt="Cantilever House" />
			</div>
			<div class="project-info">
				<h2>CANTILEVER HOUSE</h2>
				<p>Residential — 2024</p>
			</div>
		</a>

		<div class="project-card coming-soon">
			<div class="project-image placeholder"></div>
			<div class="project-info">
				<h2>PROJECT 02</h2>
				<p>Coming Soon</p>
			</div>
		</div>

		<div class="project-card coming-soon">
			<div class="project-image placeholder"></div>
			<div class="project-info">
				<h2>PROJECT 03</h2>
				<p>Coming Soon</p>
			</div>
		</div>

		<div class="project-card coming-soon">
			<div class="project-image placeholder"></div>
			<div class="project-info">
				<h2>PROJECT 04</h2>
				<p>Coming Soon</p>
			</div>
		</div>
	</div>
</section>

<style>
	.page {
		min-height: 100vh;
		padding: 8rem 4rem 4rem;
		background-color: #EBECE9;
	}

	.page-header {
		margin-bottom: 4rem;
	}

	.page-title {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: clamp(4rem, 8vw, 8rem);
		letter-spacing: 0.1em;
		line-height: 0.9;
		color: #1A1A1A;
	}

	.page-subtitle {
		font-family: 'Oswald', sans-serif;
		font-weight: 300;
		font-size: clamp(1rem, 1.5vw, 1.25rem);
		letter-spacing: 0.3em;
		text-transform: uppercase;
		color: #888;
		margin-top: 1rem;
	}

	.projects-grid {
		display: grid;
		grid-template-columns: repeat(2, 1fr);
		gap: 2rem;
	}

	.project-card {
		text-decoration: none;
		color: inherit;
		overflow: hidden;
		transition: transform 0.4s ease;
	}

	.project-card:hover {
		transform: translateY(-4px);
	}

	.project-image {
		aspect-ratio: 16/10;
		overflow: hidden;
		background-color: #ddd;
	}

	.project-image img {
		width: 100%;
		height: 100%;
		object-fit: cover;
		transition: transform 0.6s ease;
	}

	.project-card:hover .project-image img {
		transform: scale(1.03);
	}

	.project-image.placeholder {
		background: linear-gradient(135deg, #e0e0de 0%, #d4d4d0 100%);
	}

	.project-info {
		padding: 1.5rem 0;
	}

	.project-info h2 {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: 1.75rem;
		letter-spacing: 0.08em;
		color: #1A1A1A;
	}

	.project-info p {
		font-family: 'Oswald', sans-serif;
		font-weight: 300;
		font-size: 0.875rem;
		letter-spacing: 0.2em;
		text-transform: uppercase;
		color: #888;
		margin-top: 0.25rem;
	}

	.coming-soon {
		opacity: 0.4;
		pointer-events: none;
	}

	@media (max-width: 768px) {
		.page {
			padding: 6rem 1.5rem 2rem;
		}
		.projects-grid {
			grid-template-columns: 1fr;
		}
	}
</style>
