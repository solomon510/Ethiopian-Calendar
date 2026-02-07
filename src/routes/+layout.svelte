<script>
	import TodayDay from './today_day.svelte';
	import Month from './month.svelte';
	import Days from './days.svelte';
	import Cta from './cta.svelte';
	import CustomMonth from './custom_month.svelte';

	// data from custom_month component
	let customTag = $state();
	let m = $state();
	let y = $state();

	// let className = $derived('m' + m.month);

	function what() {
		customTag.classList.toggle('invisible');
	}
</script>

<div class="container">
	<TodayDay />
	<div>
		<Month bind:m bind:y />
		<Days {m} {y} />
	</div>
	<Cta tag={customTag} />
	<CustomMonth bind:tag={customTag} bind:mon={m} bind:year={y} />
</div>

<style>
	* {
		margin: 0;
		padding: 0;
		box-sizing: border-box;
		font-family: sans-serif;
	}
	.container {
		position: relative;
		background-color: rgba(255,255,255,.01);
		backdrop-filter: blur(30px);
		max-width: 660px;
		display: flex;
		flex-direction: column;
		flex-wrap: wrap;
		height: 100vh;
		margin: 0 auto;
		box-shadow:
			1px 1px 2px rgba(0, 0, 0, 0.1),
			-1px 1px 2px rgba(0, 0, 0, 0.1);
		border-radius: 12px;
		border: 1px solid transparent;
	}

	.image-container {
		background-position: center;
		background-size: cover;
		background-repeat: no-repeat;
	}
	.m1 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/1.png');
	}
	.m2 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/2.png');
	}
	.m3 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/3.png');
	}
	.m4 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/4.png');
	}
	.m5 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/5.png');
	}
	.m6 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/6.png');
	}
	.m7 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/7.png');
	}
	.m8 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/8.png');
	}
	.m9 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/9.png');
	}
	.m10 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/10.png');
	}
	.m11 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.4), rgba(0, 0, 0, 0.4)), url('/11.png');
	}
	.m12 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('/12.png');
	}
	.m13 {
		background-image:
			linear-gradient(to top, rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url('/13.png');
	}
</style>
