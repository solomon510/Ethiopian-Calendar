<script>
	let { tag } = $props();
	function showCustomPage() {
		 tag.classList.toggle('invisible');
	}
</script>

<button onclick={showCustomPage}> Select Month </button>

<style>
	button {
		/* width: 100%; */
		border: 1px solid rgb(12, 171, 219);
		outline: none;
		background-color: rgb(12, 171, 219);
		color: #fff;
		font-size: 1.4em;
		padding: 15px 20px;
		border-radius: 10px;
		cursor: pointer;
		position: sticky;
		top: 90vh;
	}
</style>
