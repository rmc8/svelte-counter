<script lang="ts">
	let cnt = $state(0);

	function increment() {
		cnt++;
	}

	function decrement() {
		if (cnt > 0) {
			cnt--;
		}
	}

	function reset() {
		cnt = 0;
	}
</script>

<div id="counter">
	<p class="text-4xl font-bold text-center p-4">{cnt}</p>
	<div class="flex gap-4 p-4" id="buttons">
		<button class="rounded-md bg-blue-500 px-4 py-2 text-white" onclick={increment}>+</button>
		<button class="rounded-md bg-red-500 px-4 py-2 text-white" onclick={reset}>Reset</button>
		<button class="rounded-md bg-green-500 px-4 py-2 text-white" onclick={decrement}>-</button>
	</div>
</div>
