<script lang="ts">
  interface Props {
    onstart: (players: string[]) => void;
  }

  let { onstart }: Props = $props();

  let players = $state<string[]>(Array(4).fill(""));
</script>

{#each players as _, i}
  <input bind:value={players[i]} placeholder="Spiller {i + 1}" />
{/each}

<button type="button" onclick={() => onstart(players)}>Start</button>

<style>
  label {
    display: grid;
    gap: 0.3rem;
    text-align: left;
  }
</style>
