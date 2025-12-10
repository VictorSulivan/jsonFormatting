<script lang="ts">
  // Props ici
  export const propName: string = '';
  
  // Functions / events
  const handleClick = () => {
    // logique
  };
</script>

<!-- Template HTML -->
<button on:click={handleClick} class="p-2 bg-blue-500 text-white rounded">
  <slot />
</button>

<style>
  /* Styles spécifiques si besoin */
</style>
