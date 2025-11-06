<script lang="ts">
  let { dessert, q = $bindable() } = $props();

  function handleClick(dessert: any) {
    q[dessert.id] = 1;
  }

  function handlePlus(dessert: any) {
    q[dessert.id]++;
  }
  function handleMinus(dessert: any) {
    q[dessert.id]--;
    /* if (q[dessert.id] == 0) {
      delete q[dessert.id];
    }*/
  }
  q == q[dessert.id];
</script>

<div class="lg:p-5">
  <!--addcart btn-->
  <div class="relative">
    <!--image-->

    <img
      src={dessert.display}
      alt={dessert.alt}
      class="rounded-xl aspect-square shrink-0 w-full h-60 object-cover
      {q[dessert.id] > 0 ? 'border-2 border-orange-500' : ''}"
    />
    {#if !q[dessert.id]}
      <!--add to cart btn-->
      <button
        onclick={() => handleClick(dessert)}
        class="hover:text-orange-700 px-4 py-2 bg-white border border-orange-500 absolute top-full left-1/2 -translate-y-1/2 -translate-x-1/2 rounded-full cursor-pointer flex items-center"
      >
        <img
          src="/images/icon-add-to-cart.svg"
          alt="cart"
          class="w-4 h-4 shrink-0"
        />
        <span>Add to Cart</span>
      </button>
    {:else}
      <div
        class="bg-orange-700 absolute top-full left-1/2 -translate-y-1/2 -translate-x-1/2 rounded-4xl cursor-pointer px-5 py-2 items-center flex justify-between gap-5
        "
      >
        <button
          onclick={() => handleMinus(dessert)}
          class="hover:bg-gray-400 focus:ring-2 border p-1 rounded-full border-white cursor-pointer"
          ><img
            src="/images/icon-decrement-quantity.svg"
            alt="minus"
            class="w-2 h-2"
          />
        </button>

        <div class="text-white text-sm">{q[dessert.id]}</div>

        <button
          onclick={() => handlePlus(dessert)}
          class=" hover:bg-gray-400 focus:ring-2 border p-1 border-white rounded-full cursor-pointer"
          ><img
            src="/images/icon-increment-quantity.svg"
            alt="plus"
            class="w-2 h-2"
          /></button
        >
      </div>
    {/if}
  </div>

  <!--describion-->
  <div class="pb-1 mt-5">
    <div class="text-md text-stone-400">{dessert.name}</div>
    <div class=" text-lg font-semibold">{dessert.title}</div>
    <div class="text-red-500 font-semibold">${dessert.price.toFixed(2)}</div>
  </div>
</div>
