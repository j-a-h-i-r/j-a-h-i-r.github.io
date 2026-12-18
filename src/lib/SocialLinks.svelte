<script lang="ts">
	import Icon from 'svelte-awesome';
	import { faGithub, faLinkedin, faStackOverflow } from '@fortawesome/free-brands-svg-icons';
	import { faEnvelope } from '@fortawesome/free-solid-svg-icons';
</script>

<nav aria-label="Contact and profiles">
	<a href="https://github.com/j-a-h-i-r"><Icon data={faGithub} />GitHub</a>
	<a href="https://linkedin.com/in/jahir-ewubd"><Icon data={faLinkedin} />LinkedIn</a>
	<a href="mailto:jahir.ewubd@gmail.com"><Icon data={faEnvelope} />Email</a>
	<a href="https://stackoverflow.com/users/4546980/jahir">
		<Icon data={faStackOverflow} />Stack Overflow
	</a>
</nav>

<style>
	nav {
		display: flex;
		flex-wrap: wrap;
		gap: 0.5rem 1.25rem;
		margin-top: 1rem;
		font-size: 0.9375rem;
		font-weight: 500;
	}
	a {
		display: flex;
		align-items: center;
		gap: 0.45rem;
	}
	@media (max-width: 480px) {
		nav {
			display: grid;
			grid-template-columns: repeat(2, max-content);
		}
	}
</style>
