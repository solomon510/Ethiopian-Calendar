<script>
	let days = ['Mon', 'Tue', 'Wed', 'Thur', 'Fri', 'Sat', 'Sun'];
	let month = $state('');
	let year = $state('');
	let visible = $state(false);
	let monthName = {
		'1': 'Meskerem',
		'2': 'Tikimt',
		'3': 'Hidar',
		'4': 'Tahsas',
		'5': 'Tir',
		'6': 'Yekatit',
		'7': 'Megabit',
		'8': 'Miyaziya',
		'9': 'Ginbot',
		'10': 'Sene',
		'11': 'Hamle',
		'12': 'Nehase',
		'13': 'Puagme'
	};
	let m = $state();
	let y = $state();
	let no=$state([]);

	function getWengelawi(year) {
		let ameteAlem = 5500 + year;
		let wongelawi = ameteAlem % 4;
		if (wongelawi === 3) return 1;
		else return -1;
	}
	function getTinteOn(year) {
		let ameteAlem = 5500 + year;
		let meteneRabit = parseInt(ameteAlem / 4);
		let tinteKemer = (ameteAlem + meteneRabit) % 7;
		let tinteOn = tinteKemer - 1;
		if (tinteOn === -1) return 6;
		else return tinteOn;
	}

	function getMebacha(month, tinteOn) {
		return (tinteOn + month * 2 + 1) % 7;
	}

	function createDate(mebacha, wongelawi, month) {
		for (let i = 0; i < 36; i++) {
			no.push("");
		}

		let k = mebacha - 2;
		if (k === -2) k = 5;
		else if (k === -1) k = 6;

		if (month === 13 && wongelawi === 1) {
			for (let j = 0; j < 6; j++) {
				no[k + j] = j + 1;
			}
		} else if (month === 13 && wongelawi === -1) {
			for (let j = 0; j < 5; j++) {
				no[k + j]= j + 1;
			}
		} else {
			for (let j = 0; j < 30; j++) {
				no[k + j]= j + 1;
			}
		}
	}
</script>

<div class="user-input">
	<h1 class="calendar">Ethiopian Calendar</h1>
	<input
		type="text"
		name="month"
		id="month"
		placeholder="month in no..."
		inputmode="numeric"
		bind:value={month}
	/>
	<input
		type="text"
		name="year"
		id="year"
		placeholder="year..."
		inputmode="numeric"
		bind:value={year}
	/>
	<button
		type="submit"
		onclick={() => {
			if (isNaN(month) || isNaN(year) || month < 1 || month > 13) {
				alert('Invalid input');
			} else {
				if (month && year) {
					visible = true;
					m = monthName[month];
					y = year;

					let wongelawi = getWengelawi(year);
					let tinteOn = getTinteOn(year);
					let mebacha = getMebacha(month, tinteOn);
					createDate(mebacha, wongelawi,month);
				} else {
					alert('Invalid input');
				}
			}
			month = '';
			year = '';
		}}>Enter</button
	>
</div>

<h1 class="month-title" id={visible ? 'visible' : 'invisible'}>{m + ' ' + y}</h1>
<div class="day-no" id={visible ? 'visible' : 'invisible'}>
	{#each days as day}
		<div class="day">{day}</div>
	{/each}

	{#each no as _, i}
		<div class="no" >{_}</div>
	{/each}
</div>

<style>
	.calendar {
		color: rgb(27, 124, 227);
		font-size: 1.5rem;
		margin-bottom: 43px;
	}

	input {
		border: 1.3px solid lightblue;
		outline: none;
		font-size: 1.1rem;
		padding: 10px 0;
		border-radius: 10px;
		text-align: center;
		margin-bottom: 45px;
		cursor: pointer;
	}

	input:focus {
		outline: 1px solid hsla(201, 100%, 50%, 0.5);
	}

	button {
		background: rgb(82, 245, 82);
		border: none;
		outline: none;
		padding: 10px 30px;
		font-size: 1.2rem;
		border-radius: 12px;
		color: #fff;
		margin-inline: 8px;
		cursor: pointer;
		box-shadow: 1px 2px 4px rgba(0, 0, 0, 0.15);
	}

	button:hover {
		background: rgb(110, 244, 110);
	}

	button:active {
		scale: 1.02;
	}

	#invisible,
	#not-visible {
		display: none;
	}

	.month-title {
		font-size: 1.4rem;
		text-align: center;
		margin-bottom: 25px;
	}

	.day-no {
		display: flex;
		align-items: center;
		width: 102%;
		flex-wrap: wrap;
	}

	.day {
		width: 83px;
		font-size: 1.2rem;
		text-align: center;
		color: grey;
		padding: 14px;
		border-block: 0.5px solid rgb(210, 207, 207);
		margin-bottom: 15px;
		background-color: #d5dae4;
	}

	.no {
		width: 83px;
		padding: 18px;
		text-align: center;
		color: #081157;
	}
</style>
