<script lang="ts">
  type PlayerType = {
    name: string;
    wins: number;
  };

  interface Props {
    players: PlayerType[];
  }

  let { players }: Props = $props();
</script>

<h2>Antall seiere:</h2>
{#each players as player}
  <p>{player.name}: {player.wins}</p>
{/each}
