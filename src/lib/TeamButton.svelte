<script lang="ts">
  type PlayerType = {
    name: string;
    wins: number;
  };

  interface Props {
    players: PlayerType[];
    onclick: () => void;
  }

  let { players, onclick }: Props = $props();
</script>

<button type="button" {onclick}>
  <span>{players.map((p) => p.name).join(" & ")} vant</span>
</button>

<style>
  button {
    gap: 0.2rem;
    padding: 1rem;
  }
</style>
