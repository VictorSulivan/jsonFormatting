<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import '../app.css';
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<header class="p-4 bg-gray-100">
  <h1 class="text-xl font-bold">Mon projet JSON</h1>
</header>

<main class="p-4">
	<slot />
</main>

<footer class="p-4 bg-gray-100 text-center text-sm">
  © 2025 JSON Tools
</footer>
