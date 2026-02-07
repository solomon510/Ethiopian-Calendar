<script>
	let m = $state(
		new Date()
			.toLocaleDateString('en-ET-u-ca-ethiopic', {
				month: 'numeric'
			})
			.replace(/\s*ERA\d+\s*/, '')
	);
	let y = $state(
		new Date()
			.toLocaleDateString('en-ET-u-ca-ethiopic', {
				year: 'numeric'
			})
			.replace(/\s*ERA\d+\s*/, '')
	);
	// state var for storing month and year from user
	let i_month = $state();
	let i_year = $state();
	// state var for storing html element
	let container = $state();
	let { tag = $bindable(), mon = $bindable(), year = $bindable() } = $props();
	// send month and year value to the parent
	// setting mon and year prop to default m and y from the js to parent
	mon = m;
	year = y;

	function removeCustomPageByCross() {
		i_month = '';
		i_year = '';
		container.classList.toggle('invisible');
	}
	function acceptMonthYear() {
		if (
			isNaN(Number(i_month)) ||
			isNaN(Number(i_year)) ||
			Number(i_year) <= 0 ||
			Number(i_month) <= 0 ||
			Number(i_month) > 13
		) {
			alert('invalid input');
		} else {
			mon = i_month;
			year = i_year;
			i_month = '';
			i_year = '';
			container.classList.toggle('invisible');
		}
	}
	$effect(() => {
		if (container) tag = container; // seting the tag prop to html element and sending to the parent
	});
</script>

<div bind:this={container} class="container invisible">
	<button class="cross" onclick={removeCustomPageByCross}>&#10005</button>
	<div class="custom-container">
		<div class="input-container">
			<input
				class="i-month"
				placeholder="MM"
				type="text"
				inputmode="numeric"
				bind:value={i_month}
			/>
			<input
				class="i-year"
				placeholder="YYYY"
				type="text"
				inputmode="numeric"
				bind:value={i_year}
			/>
		</div>
		<div class="btn-container">
			<button onclick={acceptMonthYear}>Enter</button>
		</div>
	</div>
</div>

<style>
	.container {
		background-color: #101010;
		backdrop-filter: blur(30px);
		position: absolute;
		top: 0;
		bottom: 0;
		left: 0;
		right: 0;
		display: flex;
		flex-direction: column;
		padding: 0.6em;
		border-radius: 10px;
	}
	.cross {
		color: rgb(238, 227, 227);
		position: absolute;
		right: 0.4em;
		top: 0.4em;
		font-size: 2em;
		cursor: pointer;
		border: none;
		outline: none;
		background-color: transparent;
	}
	.input-container {
		display: flex;
		align-items: center;
		justify-content: center;
		flex-wrap: wrap;
		gap: 10px;
	}
	input {
		border: 1px solid #e0dada;
		outline: none;
		background-color: transparent;
		font-size: 1.2em;
		padding: 0.6em 0.7em;
		color: #fff;
		border-radius: 10px;
		width: 30%;
	}
	input:focus {
		border: 1px solid rgb(12, 171, 219);
	}
	.i-month {
		width: 90px;
	}
	.i-year {
		width: 120px;
	}
	.custom-container {
		background-color: rgba(255, 255, 255, 0.065);
		padding: 5em;
		border-radius: 20px;
		display: flex;
		flex-direction: column;
		width: 70%;
		margin: 6em auto 0;
	}
	.btn-container {
		margin-top: 1.5em;
		width: 230px;
		align-self: center;
		display: flex;
		align-items: center;
	}
	button {
		border: 1px solid rgb(12, 171, 219);
		outline: none;
		background-color: rgb(12, 171, 219);
		color: #fff;
		font-size: 1.4em;
		padding: 10px 20px;
		border-radius: 10px;
		cursor: pointer;
		flex-grow: 1;
	}
	.invisible {
		display: none;
	}
</style>
