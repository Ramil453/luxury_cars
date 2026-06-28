<template>
	<section class="main-banner">
		<div class="container">
			<h2 class="banner-title">Luxury car detailing</h2>
			<div class="description-wrapper">
				<p class="banner-description">
					Experience the prestige of a professionally detailed car, radiating
					elegance and refinement at every turn.
				</p>
			</div>
		</div>
		<img src="/main-banner.png" alt="" width="100%" class="main-banner-img" />
	</section>
</template>

<script>
export default {}
</script>

<style>
.banner-title {
	text-align: center;
	font-size: 7vw;
	font-weight: 500;
	margin-bottom: 5%;
	animation-name: opacity;
	animation-duration: 2s;
	animation-iteration-count: inherit;
}

.description-wrapper {
	display: flex;
	justify-content: center;
}

.banner-description {
	text-align: center;
	margin-bottom: 7%;
	width: 45%;
	font-weight: 400;
	font-size: 1.5vw;
	animation-name: opacity;
	animation-duration: 2s;
	animation-iteration-count: inherit;
}

.main-banner-img {
	animation-name: rightToLeft;
	animation-duration: 1.5s;
	animation-iteration-count: inherit;
}

@keyframes opacity {
	from {
		opacity: 0;
	}
	to {
		opacity: 1;
	}
}

@keyframes rightToLeft {
	from {
		transform: translateX(300px);
	}
	to {
		transform: translateX(0);
	}
}
</style>
