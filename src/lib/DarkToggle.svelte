<script lang="ts">
	import { faMoon, faSun } from '@fortawesome/free-solid-svg-icons';
	import { onMount } from 'svelte';
	import Icon from 'svelte-awesome';

	let theme = 'light';

	function onClickToggle() {
		const newTheme = theme === 'dark' ? 'light' : 'dark';
		localStorage.setItem('theme', newTheme);
		setTheme(newTheme);
		theme = newTheme;
	}

	onMount(() => {
		theme = localStorage.getItem('theme') || 'light';
		setTheme(theme);
	});

	function setTheme(theme: string) {
		if (theme === 'light') document.documentElement.classList.remove('dark');
		else if (theme === 'dark') document.documentElement.classList.add('dark');
	}
</script>

<button
	type="button"
	on:click={onClickToggle}
	aria-pressed={theme === 'dark'}
	aria-label="Toggle color theme"
>
	{#if theme === 'light'}
		<Icon data={faMoon} />
	{:else}
		<Icon data={faSun} />
	{/if}
</button>

<style>
	button {
		display: grid;
		place-items: center;
		width: 2.4rem;
		height: 2.4rem;
		border: 1px solid var(--rule);
		border-radius: 50%;
	}
</style>
