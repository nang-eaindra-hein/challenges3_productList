<script lang="ts">
  import Basket from "$lib/components/Basket.svelte";

  import { desserts } from "$lib/data";
  import { onMount } from "svelte";
  import Dessert from "../lib/components/Dessert.svelte";

  let q: any = $state({});

  onMount(() => {
    q = JSON.parse(localStorage.getItem("data") || "{}");
  });

  $effect(() => {
    localStorage.setItem("data", JSON.stringify(q));
  });
</script>

<!--whole page-->
<div class="px-5 sm:px-15 sm:flex sm:justify-between gap-x-4">
  <!--cart-->

  <div class="xl:grid-cols-3 lg:grid-cols-2 sm:gap-5 sm:grid w-full">
    {#each desserts as dessert}
      <Dessert {dessert} bind:q />
    {/each}
  </div>

  <!--Basket-->
  <Basket bind:q />
</div>
