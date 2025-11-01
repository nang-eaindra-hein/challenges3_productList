<script>
  let { dessert } = $props();
  let item = $state(0);
</script>

<div class="p-5">
  <!--image-->
  <div class="pb-5 relative">
    <img
      src={dessert.display}
      alt={dessert.alt}
      class="rounded aspect-square shrink-0 w-70 h-60"
    />
    <!--addcart btn-->
    <button
      onclick={() => item++}
      class="border cursor-pointer hover:opacity-80 rounded-4xl py-2 px-4 border-rose-900 flex justify-center absolute top-55 left-16 bg-white"
    >
      <img src="/images/icon-add-to-cart.svg" alt="cart " class="w-5 h-5" />
      <div class="px-2">Add to Cart</div>
    </button>
  </div>

  <!--describion-->
  <div class="pb-1">
    <div class="text-md text-stone-400">{dessert.name}</div>
    <div class=" text-lg">{dessert.title}</div>
    <div class="text-red-500 font-semibold">{dessert.price}</div>
  </div>
</div>
