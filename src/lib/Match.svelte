<script lang="ts">
  import TeamButton from "./TeamButton.svelte";

  type PlayerType = {
    name: string;
    wins: number;
  };

  interface Props {
    teamA: PlayerType[];
    teamB: PlayerType[];
    onwin: (winners: PlayerType[]) => void;
  }

  let { teamA, teamB, onwin }: Props = $props();
</script>

<div class="teams">
  <span>Trykk på vinnerlaget.</span>
  <TeamButton players={teamA} onclick={() => onwin(teamA)} />
  <span>vs</span>
  <TeamButton players={teamB} onclick={() => onwin(teamB)} />
</div>

<style>
  .teams {
    display: grid;
    gap: 0.5rem;
  }
</style>
