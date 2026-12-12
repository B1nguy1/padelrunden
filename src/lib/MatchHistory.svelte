<script lang="ts">
  type MatchResultType = {
    winners: string[];
    losers: string[];
  };

  interface Props {
    matchResults: MatchResultType[];
  }

  let { matchResults }: Props = $props();
</script>

<div>
  {#if matchResults && matchResults.length > 0}
    <p>Padelkamper:</p>
    {#each matchResults as matchResult}
      <p>{matchResult.winners} vant over {matchResult.losers}</p>
    {/each}
  {/if}
</div>
