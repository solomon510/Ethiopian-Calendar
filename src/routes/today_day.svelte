<script>
	let todayDay = $state(
		new Date().toLocaleDateString('en-ET-u-ca-ethiopic', {
    day: 'numeric',
    weekday: 'long',
    month: 'long',
    year: 'numeric'
	}).replace(/\s*ERA\d+\s*/, '')
	);
</script>

<div><p>{todayDay}</p></div>

<style>
	* {
		padding: 0;
		margin: 0;
		box-sizing: border-box;
		font-family: sans-serif;
	}
	div {
		padding: 1em .5em;
		background-color: rgb(12, 171, 219);
		position: sticky;
		top:0;
		width: 100%;
		border-radius:12px 12px 0 0;
	}
	p {
		color: #fff;
		font-size: 1.2em;
	}
</style>
