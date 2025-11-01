<script>
  import Basket from "$lib/components/Basket.svelte";

  import { desserts } from "$lib/data";
  import Dessert from "../lib/components/Dessert.svelte";
</script>

<!--whole page-->
<div class="px-8 lg:px-15 lg:flex lg:grid-cols-2">
  <!--cart-->

  <div class=" font-Sans lg:grid lg:grid-cols-3">
    {#each desserts as dessert}
      <Dessert {dessert} />
    {/each}
  </div>

  <!--Basket-->
  <Basket />
</div>
