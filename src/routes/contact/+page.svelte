<script lang="ts">
</script>

<section class="page">
	<div class="contact-layout">
		<div class="contact-content">
			<h1 class="page-title">CONTACT</h1>

			<p class="contact-lead">
				Interested in working together? Let's discuss your project.
			</p>

			<div class="contact-info">
				<div class="info-group">
					<h3>EMAIL</h3>
					<a href="mailto:hello@camilatafur.com">hello@camilatafur.com</a>
				</div>

				<div class="info-group">
					<h3>SOCIAL</h3>
					<a href="https://instagram.com" target="_blank" rel="noopener">Instagram</a>
					<a href="https://linkedin.com" target="_blank" rel="noopener">LinkedIn</a>
					<a href="https://behance.net" target="_blank" rel="noopener">Behance</a>
				</div>

				<div class="info-group">
					<h3>LOCATION</h3>
					<p>Colombia</p>
				</div>
			</div>
		</div>

		<div class="contact-form-section">
			<form class="contact-form" on:submit|preventDefault>
				<div class="form-group">
					<label for="name">NAME</label>
					<input type="text" id="name" name="name" required />
				</div>

				<div class="form-group">
					<label for="email">EMAIL</label>
					<input type="email" id="email" name="email" required />
				</div>

				<div class="form-group">
					<label for="subject">SUBJECT</label>
					<input type="text" id="subject" name="subject" />
				</div>

				<div class="form-group">
					<label for="message">MESSAGE</label>
					<textarea id="message" name="message" rows="6" required></textarea>
				</div>

				<button type="submit">SEND MESSAGE</button>
			</form>
		</div>
	</div>
</section>

<style>
	.page {
		min-height: 100vh;
		padding: 8rem 4rem 4rem;
		background-color: #EBECE9;
	}

	.contact-layout {
		display: grid;
		grid-template-columns: 1fr 1fr;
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
		margin-bottom: 2rem;
	}

	.contact-lead {
		font-family: 'Oswald', sans-serif;
		font-weight: 300;
		font-size: clamp(1.1rem, 1.8vw, 1.4rem);
		letter-spacing: 0.02em;
		line-height: 1.6;
		color: #333;
		margin-bottom: 3rem;
	}

	.contact-info {
		display: flex;
		flex-direction: column;
		gap: 2rem;
	}

	.info-group h3 {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: 1.25rem;
		letter-spacing: 0.1em;
		color: #1A1A1A;
		margin-bottom: 0.5rem;
	}

	.info-group a,
	.info-group p {
		font-family: 'Inter', sans-serif;
		font-weight: 300;
		font-size: 0.95rem;
		color: #555;
		text-decoration: none;
		display: block;
		line-height: 1.8;
		transition: color 0.2s;
	}

	.info-group a:hover {
		color: #1A1A1A;
	}

	.contact-form {
		display: flex;
		flex-direction: column;
		gap: 1.5rem;
	}

	.form-group {
		display: flex;
		flex-direction: column;
		gap: 0.5rem;
	}

	.form-group label {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: 0.875rem;
		letter-spacing: 0.15em;
		color: #1A1A1A;
	}

	.form-group input,
	.form-group textarea {
		font-family: 'Inter', sans-serif;
		font-weight: 300;
		font-size: 0.95rem;
		padding: 0.75rem 0;
		border: none;
		border-bottom: 1px solid #ccc;
		background: transparent;
		color: #333;
		outline: none;
		transition: border-color 0.2s;
		resize: none;
	}

	.form-group input:focus,
	.form-group textarea:focus {
		border-bottom-color: #1A1A1A;
	}

	button[type="submit"] {
		font-family: 'Bebas Neue', sans-serif;
		font-weight: 400;
		font-size: 1.25rem;
		letter-spacing: 0.15em;
		padding: 1rem 2.5rem;
		border: 1px solid #1A1A1A;
		background: transparent;
		color: #1A1A1A;
		cursor: pointer;
		transition: background 0.3s, color 0.3s;
		align-self: flex-start;
		margin-top: 0.5rem;
	}

	button[type="submit"]:hover {
		background: #1A1A1A;
		color: #EBECE9;
	}

	@media (max-width: 768px) {
		.page {
			padding: 6rem 1.5rem 2rem;
		}
		.contact-layout {
			grid-template-columns: 1fr;
			gap: 3rem;
		}
	}
</style>
