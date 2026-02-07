<script>
	let days = ['Mon', 'Tue', 'Wed', 'Thur', 'Fri', 'Sat', 'Sun'];
	let { m, y } = $props();
	let d = $state(
		new Date()
			.toLocaleDateString('en-ET-u-ca-ethiopic', {
				day: 'numeric'
			})
			.replace(/\s*ERA\d+\s*/, '')
	);
	let mon = $state(
		new Date()
			.toLocaleDateString('en-ET-u-ca-ethiopic', {
				month: 'numeric'
			})
			.replace(/\s*ERA\d+\s*/, '')
	);
	let yr = $state(
		new Date()
			.toLocaleDateString('en-ET-u-ca-ethiopic', {
				year: 'numeric'
			})
			.replace(/\s*ERA\d+\s*/, '')
	);
	let wongelawi = $derived.by(() => {
		let ameteAlem = 5500 + Number(y);
		let remainder = ameteAlem % 4;
		return remainder === 3 ? 1 : -1;
	});

	let tinteOn = $derived.by(() => {
		let ameteAlem = 5500 + Number(y);
		let meteneRabit = Math.floor(ameteAlem / 4);
		let tinteKemer = (ameteAlem + meteneRabit) % 7;
		let tinteOn = tinteKemer - 1;
		if (tinteOn === -1) return 6;
		else return tinteOn;
	});

	let mebacha = $derived.by(() => {
		return (tinteOn + Number(m) * 2 + 1) % 7;
	});

	let d_no = $derived.by(() => {
		let dy = Array(35).fill('');
		let k = mebacha - 2;
		if (k === -2) k = 5;
		else if (k === -1) k = 6;

		if (m == 13 && wongelawi === 1) {
			for (let j = 0; j < 6; j++) {
				dy[k + j] = j + 1;
			}
		} else if (m === 13 && wongelawi === -1) {
			for (let j = 0; j < 5; j++) {
				dy[k + j] = j + 1;
			}
		} else {
			for (let j = 0; j < 30; j++) {
				dy[k + j] = j + 1;
			}
		}
		return dy;
	});
</script>

<div class="days-container">
	<div class="week-day-names">
		{#each days as day}
			<div class="d-name">{day}</div>
		{/each}
	</div>
	<div class="days-no-container">
		{#each d_no as _, i}
			<div
				class="d-no {m == 1 && _ == 1 ? 'enkutatash' : ''} {m == 1 && _ == 17 ? 'demera' : ''} {m ==
					4 && _ == 29
					? 'gena'
					: ''} {m == 5 && _ == 11 ? 'timket' : ''} {m == mon && _ == d && y == yr ? 'today' : ''}"
			>
				{_}
			</div>
		{/each}
	</div>
</div>

<style>
	* {
		box-sizing: border-box;
		margin: 0;
		padding: 0;
		font-family: sans-serif;
	}
	.days-container {
		display: flex;
		flex-direction: column;
		padding: 0 0.6em 0.7em;
		width: 100%;
		border-bottom: 1px solid #686161;
	}
	.week-day-names {
		display: grid;
		grid-template-columns: repeat(7, 1fr);
		background-color: #0e2f49;
		border-block: 1px solid rgb(91, 89, 89);
		width: 100%;
	}
	.d-name {
		font-size: 1.1em;
		display: flex;
		align-items: center;
		justify-content: center;
		padding: 0.5em 0.9em;
		color: #fff;
	}
	.days-no-container {
		display: grid;
		grid-template-columns: repeat(7, 1fr);
	}
	.d-no {
		display: flex;
		align-items: center;
		justify-content: center;
		font-size: 1.3em;
		color: #fff;
		padding: 0.9em;
	}
	.enkutatash {
		border-bottom: 5.5px solid green;
	}
	.demera {
		border-bottom: 5.5px solid rgb(109, 54, 236);
	}
	.gena {
		border-bottom: 5.5px solid rgb(243, 119, 47);
	}
	.timket {
		border-bottom: 5.5px solid rgb(109, 54, 236);
	}
	.today {
		background-color: rgb(47, 187, 234);
	}
</style>
