<script lang="ts">
  import Match from "#lib/Match.svelte";
  import MatchHistory from "#lib/MatchHistory.svelte";
  import Setup from "#lib/Setup.svelte";
  import Wins from "#lib/Wins.svelte";

  type PlayerType = {
    name: string;
    wins: number;
  };

  type MatchHistoryType = {
    winners: string[];
    losers: string[];
  };

  let gameStarted = $state(false);
  let players = $state<PlayerType[]>([]);
  let matchResults = $state<MatchHistoryType[]>([]);

  let teamA = $derived(players.slice(0, 2));
  let teamB = $derived(players.slice(2));

  function beginMatch(names: string[]) {
    players = names.map((name) => ({
      name: name.trim(),
      wins: 0,
    }));
    gameStarted = true;
  }

  function getWinner(winners: PlayerType[]) {
    winners.forEach((winner) => winner.wins++);

    const losers = players
      .filter((p) => !winners.includes(p))
      .map((p) => p.name);

    matchResults = [
      { winners: winners.map((w) => w.name), losers: losers },
      ...matchResults,
    ];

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
    <MatchHistory {matchResults} />
    <button onclick={() => (gameStarted = false)}>Avslutt</button>
  {/if}
</div>
