<script lang="ts">
  import Match from "#lib/Match.svelte";
  import Setup from "#lib/Setup.svelte";
  import Wins from "#lib/Wins.svelte";

  type PlayerType = {
    name: string;
    wins: number;
  };

  let gameStarted = $state(false);
  let players = $state<PlayerType[]>([]);

  let teamA = $derived(players.slice(0, 2));
  let teamB = $derived(players.slice(2));

  function beginMatch(names: string[]) {
    players = names.map((name, i) => ({
      name: name.trim(),
      wins: 0,
    }));
    gameStarted = true;
  }

  function getWinner(winners: PlayerType[]) {
    winners.forEach((winner) => winner.wins++);
    players = [players[0], players[2], players[3], players[1]];
  }
</script>

<div>
  <h1>🎾 Julepadel</h1>

  {#if !gameStarted}
    <Setup onstart={beginMatch} />
  {:else}
    <Match {teamA} {teamB} onwin={getWinner} />
    <Wins {players} />
    <button onclick={() => (gameStarted = false)}>Avslutt</button>
  {/if}
</div>
