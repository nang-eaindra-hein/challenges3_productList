<script lang="ts">
  import { desserts } from "$lib/data";

  let { q = $bindable() } = $props();

  /*total order*/
  const orderTotal = $derived(
    desserts.reduce(
      (sum, item) =>
        sum + (q[item.id] !== undefined ? q[item.id] : 0) * item.price,
      0
    )
  );

  let orderPop = $state(false);

  function startNew() {
    localStorage.clear();
    orderPop = false;
    q = {};
  }
</script>

<div class="lg:relative">
  <div
    class="sm:sticky sm:top-10 bg-gray-50 min-h-60 lg:min-w-90 rounded-xl sm:min-w-60 lg:min-h-60"
  >
    <div class="text-red-700 font-bold text-2xl p-5">Your Cart</div>
    <!--icon and text of empty order-->
    <div class="relative">
      {#if Object.values(q).filter((keys) => keys != 0).length}
        <!--order-->
        {#each desserts as dessert}
          {#if q[dessert.id]}
            <div
              class="p-5 border-b border-stone-300 flex justify-between items-start"
            >
              <!--product name-->
              <div class="text-semibold text-md w-full font-semibold">
                {dessert.title}

                <!--product quantity,price,total-->
                <div class="flex text-sm gap-3 pt-2">
                  <div class="text-red-700">{q[dessert.id]}x</div>
                  <div class="text-stone-400">
                    @ ${dessert.price.toFixed(2)}
                  </div>
                  <div class="text-stone-600">
                    ${(dessert.price * q[dessert.id]).toFixed(2)}
                  </div>
                </div>
              </div>
              <!--close btn-->
              <button
                onclick={() => delete q[dessert.id]}
                class="cursor-pointer hover:border-gray-400 hover:border-2 focus:ring-2 p-0.5 justify-center items-center flex border text-gray-400 rounded-full"
                ><img
                  src="/images/icon-remove-item.svg"
                  alt="close btn"
                  class="w-3 h-3"
                /></button
              >
            </div>
          {/if}
        {/each}
        <!--order total-->
        <div class="justify-between flex p-5">
          <div class="text-stone-500">Order Total</div>
          <div class="font-bold text-xl">${orderTotal.toFixed(2)}</div>
        </div>
        <!--carbon-->
        <div
          class="justify-center flex py-2 px-2 mx-5 lg:px-5 rounded-2xl bg-gray-200"
        >
          <img
            src="/images/icon-carbon-neutral.svg"
            alt="carbon neutron"
            class="w-6 h-6"
          />
          <div class="flex text-sm">
            <div>This is a</div>
            <div class="font-semibold mx-1">carbon-neutral</div>
            <div class="">delivery</div>
          </div>
        </div>
        <!--confirm order-->

        <div class="p-5">
          <button
            onclick={() => (orderPop = true)}
            class="bg-orange-700 w-full text-white text-center cursor-pointer py-3 rounded-3xl"
            >Confirm Order</button
          >
        </div>

        {#if orderPop}
          <div class="w-screen h-screen fixed inset-0 z-10">
            <div
              class="w-full h-full bg-black opacity-70 fixed inset-0 lg:absolute z-20"
            ></div>
            <div
              class="z-50 absolute sm:top-[50%] sm:left-[50%] sm:-translate-y-1/2 sm:max-h-120 sm:rounded-2xl sm:-translate-x-1/2 lg:top-[50%] lg:left-[50%] lg:-translate-y-1/2 lg:max-w-100 lg:-translate-x-1/2 top-20 h-[90vh] inset-0 bg-white p-5 rounded-t-3xl"
            >
              <!--above-->
              <div class="w-full h-full overflow-y-auto sm:p-5">
                <!--btn -->
                <img
                  src="/images/icon-order-confirmed.svg"
                  alt="done"
                  class="w-10 h-10"
                />
                <div class="font-bold text-5xl py-4 sm:text-3xl lg:text-3xl">
                  Order Confirmed
                </div>
                <div class="text-md text-stone-400 pb-5">
                  We hope you enjoy your food!
                </div>

                <!--order list-->
                <div class="bg-gray-50 h-fit">
                  {#each desserts as dessert}
                    {#if q[dessert.id]}
                      <div
                        class="p-3 border-b border-stone-200 grid grid-cols-3"
                      >
                        <!--product img-->
                        <div class="flex justify-between rounded-xl">
                          <img
                            src={dessert.display}
                            alt="product img"
                            class="aspect-square p-3 lg:w-20 lg:h-20"
                          />

                          <!--product name-->
                          <div
                            class="text-semibold text-md p-3 min-w-35 sm:min-w-45"
                          >
                            {dessert.title}

                            <!--product quantity,price-->
                            <div class="flex text-sm gap-3 pt-2">
                              <div class="text-red-700">{q[dessert.id]}x</div>
                              <div class="text-stone-400">
                                @${dessert.price.toFixed(2)}
                              </div>
                            </div>
                          </div>

                          <div class="text-stone-600 pt-3">
                            ${(dessert.price * q[dessert.id]).toFixed(2)}
                          </div>
                        </div>
                      </div>
                    {/if}
                  {/each}
                  <!--order total-->
                  <div class="justify-between flex p-5">
                    <div class="text-stone-500">Order Total</div>
                    <div class="font-bold text-xl">
                      ${orderTotal.toFixed(2)}
                    </div>
                  </div>
                </div>
                <!--start new order-->

                <button
                  onclick={startNew}
                  class=" bg-orange-700 justify-center items-center flex w-full rounded-3xl text-white cursor-pointer px-5 py-3"
                  >Start New Order
                </button>
              </div>
            </div>
          </div>
        {/if}
      {:else}
        <!--icon-->
        <div class="flex justify-center">
          <img
            src="images/illustration-empty-cart.svg"
            alt="empty order icon"
            class="w-15 h-15"
          />
        </div>
        <!--text-->
        <div class="text-violet-300 font-bold text-xs flex justify-center">
          Your added items will appear here
        </div>
      {/if}
    </div>
  </div>
</div>
