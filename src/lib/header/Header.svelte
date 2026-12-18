<script lang="ts">
	import DarkToggle from '$lib/DarkToggle.svelte';
</script>

<header id="top">
	<nav aria-label="On this page">
		<a href="#experience">Experience</a>
		<a href="#projects">Projects</a>
		<a href="#about">About</a>
	</nav>
	<DarkToggle />
</header>

<style>
	header,
	nav {
		display: flex;
		align-items: center;
		gap: 1.5rem;
	}
	header {
		justify-content: flex-end;
		padding: 1.5rem 0;
	}
	nav {
		font-size: 0.9375rem;
		font-weight: 500;
	}
	@media (max-width: 720px) {
		header {
			padding: 1rem 0;
			flex-wrap: wrap;
			gap: 0.75rem;
		}
		nav {
			gap: 0.75rem;
			font-size: 0.875rem;
		}
	}
</style>
