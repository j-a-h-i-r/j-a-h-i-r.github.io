<script lang="ts">
	import Header from '$lib/header/Header.svelte';
	import SocialLinks from '$lib/SocialLinks.svelte';
	import Projects from '$lib/Projects.svelte';
</script>

<svelte:head>
	<title>Jahirul Islam — Software Engineer</title>
	<link rel="canonical" href="https://jahir.me/" />
	<meta
		name="description"
		content="I’m Jahir, a founding engineer at ForgentAI. I previously worked at AWS and now build daam.deals, a price tracker for Bangladesh, on the side."
	/>
</svelte:head>

<Header />

<div class="intro">
	<div>
		<h1>Hi, I’m Jahir<span>.</span></h1>
		<p>
			I’m a founding engineer at <a href="https://www.forgent.ai/">ForgentAI</a>, building AI
			tools for public procurement. On the side, I’m working on
			<a href="#projects">daam.deals</a>.
		</p>
		<SocialLinks />
	</div>
	<img class="portrait" src="/profile_image.jpg" alt="Jahirul Islam" width="808" height="808" />
</div>

<section id="experience">
	<div class="section-title">
		<h2>Experience</h2>
		<a href="https://drive.google.com/file/d/1_UHfuioKZfgKf51ew7gJVJhjpufC3vid/view?usp=sharing"
			>View résumé <span aria-hidden="true">↗</span></a
		>
	</div>
	<ol>
		<li>
			<h3><a href="https://www.forgent.ai/">ForgentAI</a> <span>Founding Engineer</span></h3>
			<p>I build tools that help teams find public tenders and put together their bids.</p>
		</li>
		<li>
			<h3>Amazon Web Services <span>Software Engineer</span></h3>
			<p>I worked on large-scale log processing at&nbsp;AWS.</p>
		</li>
		<li>
			<h3>Earlier work</h3>
			<p>I built retail and ERP software, from database schemas to web interfaces.</p>
		</li>
	</ol>
</section>

<section id="projects">
	<h2>Projects</h2>
	<Projects />
</section>

<section id="about">
	<h2>About me</h2>
	<p>
		I’m from Dhaka, Bangladesh. I studied computer science and engineering at East West
		University and have been building software professionally since 2019.
	</p>
	<p>
		I got a $10 gift card for filling out a survey about Thymeleaf. I spent about $3 of it on
		<a href="https://blog.jahir.me/1-buying-domain/">my&nbsp;first&nbsp;domain</a>. You’re on it
		now.
	</p>
</section>

<img class="skyline" src="/dhaka.svg" alt="" width="960" height="112" />

<style>
	.intro {
		display: grid;
		grid-template-columns: 1fr 24%;
		align-items: center;
		gap: 8%;
		padding: 3.5rem 0;
	}
	h1 {
		font-size: clamp(2.75rem, 8vw, 3.75rem);
		line-height: 1.06;
		letter-spacing: -0.025em;
		margin-bottom: 1rem;
	}
	h1 span {
		color: var(--accent);
	}
	.intro p {
		font-size: 1.125rem;
	}
	.portrait {
		width: 100%;
		aspect-ratio: 1;
		object-fit: cover;
		border-radius: 6px;
		filter: grayscale(85%);
	}
	.skyline {
		opacity: 0.65;
		width: 100%;
		margin-bottom: 2rem;
	}
	:global(.dark) .skyline {
		filter: invert(1) hue-rotate(180deg);
	}
	section {
		padding: 2.5rem 0;
		border-top: 1px solid var(--rule);
	}
	h2,
	.section-title {
		margin-bottom: 1rem;
	}
	.section-title {
		display: flex;
		align-items: center;
		justify-content: space-between;
		gap: 1rem;
	}
	.section-title h2 {
		margin: 0;
	}
	.section-title a {
		font-size: 0.9375rem;
		font-weight: 500;
	}
	.section-title span {
		color: var(--accent);
		margin-left: 0.2em;
		font-size: 1.2em;
	}
	li {
		--heading-height: 1.75rem;
		position: relative;
		padding-left: 1.75rem;
	}
	li:not(:last-child) {
		padding-bottom: 1.25rem;
	}
	li:not(:last-child):before,
	li:after {
		content: '';
		position: absolute;
		top: calc(var(--heading-height) / 2);
	}
	li:before {
		left: 5px;
		height: 100%;
		border-left: 1px solid var(--rule);
	}
	li:after {
		left: 0;
		transform: translateY(-50%);
		width: 11px;
		height: 11px;
		background: var(--paper);
		border: 2px solid var(--muted);
		border-radius: 50%;
	}
	li:first-child:after {
		background: var(--accent);
		border-color: var(--accent);
	}
	h3 {
		display: flex;
		align-items: center;
		line-height: var(--heading-height);
		font-weight: 650;
		font-size: 1.18rem;
	}
	h3 span {
		color: var(--muted);
		font-weight: 400;
		font-size: 0.9375rem;
		white-space: nowrap;
	}
	h3 span:before {
		content: '·';
		margin: 0 0.5rem;
	}
	li p {
		margin-top: 0.25rem;
	}
	#about p,
	#projects :global(p) {
		max-width: 43rem;
	}
	@media (max-width: 720px) {
		.intro {
			display: flex;
			flex-direction: column-reverse;
			align-items: flex-start;
			gap: 1.25rem;
		}
		.portrait {
			width: 6rem;
		}
		.intro p {
			font-size: inherit;
		}
		.intro,
		section {
			padding: 2rem 0;
		}
		h3,
		h3 span {
			display: block;
		}
		h3 span:before {
			content: none;
		}
	}
</style>
