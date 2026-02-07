<script>
	import angleLeft from '../lib/assets/angle-left.png';
	import angleRight from '../lib/assets/angle-right.png';
	let monthName = {
		'1': 'Meskerem',
		'2': 'Tikimt',
		'3': 'Hidar',
		'4': 'Tahsas',
		'5': 'Ter',
		'6': 'Yekatit',
		'7': 'Megabit',
		'8': 'Miyaziya',
		'9': 'Ginbot',
		'10': 'Sene',
		'11': 'Hamle',
		'12': 'Nehase',
		'13': 'Puagme'
	};

	let { m = $bindable(), y = $bindable() } = $props();
	let monthYear = $derived(monthName[m] + ' ' + y);
	
</script>

<div >
	<button
		class="ls"
		onclick={() => {
			if (m == 1) {
				y = Number(y) - 1;
				m= 13;
			} else {
				m = Number(m) - 1;
			}
		}}><img src={angleLeft} alt="angle-left" /></button
	>
	<p>{monthYear}</p>
	<button
		class="gr"
		onclick={() => {
			if (m == 13) {
				y = Number(y) + 1;
				m = 1;
			} else {
				m = Number(m) + 1;
			}
		}}
	>
		<img src={angleRight} alt="angle-right" /></button
	>
</div>

<style>
	* {
		padding: 0;
		margin: 0;
		box-sizing: border-box;
		font-family: sans-serif;
	}
	div {
		display: flex;
		align-items: center;
		justify-content: space-between;
		padding: 0.8em 0.5em;
		font-size: 1.5rem;
		position: sticky;
		top: 56px;
		/* background-color: rgba(83, 76, 76, 0.6); */
		width: 100%;
	
	}
	button {
		width: 50px;
		background-color: transparent;
		border: none;
		outline: none;
		cursor: pointer;
	}
	p {
		color: #fff;
		font-size: 1.1em;
	}
	button img {
		width: 100%;
	}

</style>
