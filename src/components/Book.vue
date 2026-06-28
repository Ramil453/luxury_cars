<template>
	<section class="book-section">
		<div class="container">
			<div class="book-background">
				<div class="book-wrapper">
					<h2
						v-motion
						:initial="{ opacity: 0 }"
						:visible="{ opacity: 1, transition: { duration: 1200 } }"
						class="book-title"
					>
						Book your luxury car detailing today
					</h2>
					<p
						v-motion
						:initial="{ opacity: 0 }"
						:visible="{ opacity: 1, transition: { duration: 1500 } }"
						class="book-description"
					>
						Click the link bellow. Fill out the details and we’ll get back to
						you in less than 24 hours.
					</p>
				</div>
			</div>
		</div>
	</section>
</template>

<script>
export default {}
</script>

<style>
.book-section {
	margin-bottom: 10%;
}

.book-background {
	background-image: url('/bgi.png');
	background-position: center;
	background-size: cover;
	background-repeat: no-repeat;
	width: 100%;
	padding: 15% 0;
	border-radius: 16px;
}

.book-wrapper {
	padding-left: 60px;
	width: 35%;
}

.book-title {
	font-size: 3.5vw;
	font-weight: 500;
	line-height: 54px;
	margin-bottom: 40px;
}

.book-description {
	font-size: 16px;
	font-weight: 400;
	width: 70%;
	color: #cccccc;
}
</style>
