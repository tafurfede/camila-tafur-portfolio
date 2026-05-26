<script lang="ts">
</script>

<section class="page">
	<div class="about-layout">
		<div class="about-content">
			<h1 class="page-title">ABOUT</h1>

			<div class="about-text">
				<p class="lead">
					Camila Tafur is an architect and interior designer focused on creating spaces
					that blend form, function, and emotion.
				</p>

				<p>
					With a deep appreciation for materiality and context, her work explores the
					relationship between built environments and the natural landscapes they inhabit.
					Each project is approached as an opportunity to craft meaningful spatial experiences
					that resonate with their surroundings.
				</p>

				<p>
					Her design philosophy centers on clean lines, honest materials, and a careful
					balance between openness and intimacy. From residential homes to interior
					transformations, every detail is considered with intention.
				</p>
			</div>

			<div class="about-details">
				<div class="detail-group">
					<h3>EDUCATION</h3>
					<p>Architecture & Interior Design</p>
				</div>

				<div class="detail-group">
					<h3>FOCUS</h3>
					<p>Residential Architecture</p>
					<p>Interior Design</p>
					<p>Spatial Experience</p>
				</div>

				<div class="detail-group">
					<h3>BASED IN</h3>
					<p>Colombia</p>
				</div>
			</div>
		</div>

		<div class="about-image">
			<div class="image-placeholder"></div>
		</div>
	</div>
</section>

<style>
	.page {
		min-height: 100vh;
		padding: 8rem 4rem 4rem;
		background-color: #EBECE9;
	}

	.about-layout {
		display: grid;
		grid-template-columns: 1.2fr 0.8fr;
		gap: 6rem;
		align-items: start;
	}

	.page-title {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: clamp(4rem, 8vw, 8rem);
		letter-spacing: 0.1em;
		line-height: 0.9;
		color: #1A1A1A;
		margin-bottom: 3rem;
	}

	.about-text {
		margin-bottom: 3rem;
	}

	.about-text .lead {
		font-family: 'Oswald', sans-serif;
		font-weight: 300;
		font-size: clamp(1.1rem, 1.8vw, 1.4rem);
		letter-spacing: 0.02em;
		line-height: 1.6;
		color: #333;
		margin-bottom: 2rem;
	}

	.about-text p {
		font-family: 'Inter', sans-serif;
		font-weight: 300;
		font-size: 1rem;
		line-height: 1.8;
		color: #555;
		margin-bottom: 1.25rem;
	}

	.about-details {
		display: flex;
		gap: 4rem;
	}

	.detail-group h3 {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: 1.25rem;
		letter-spacing: 0.1em;
		color: #1A1A1A;
		margin-bottom: 0.5rem;
	}

	.detail-group p {
		font-family: 'Inter', sans-serif;
		font-weight: 300;
		font-size: 0.875rem;
		color: #666;
		line-height: 1.6;
	}

	.about-image {
		position: sticky;
		top: 8rem;
	}

	.image-placeholder {
		aspect-ratio: 3/4;
		background: linear-gradient(135deg, #e0e0de 0%, #d4d4d0 100%);
	}

	@media (max-width: 768px) {
		.page {
			padding: 6rem 1.5rem 2rem;
		}
		.about-layout {
			grid-template-columns: 1fr;
			gap: 3rem;
		}
		.about-details {
			flex-direction: column;
			gap: 2rem;
		}
	}
</style>
