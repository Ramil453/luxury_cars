<template>
	<section class="details-info" id="services">
		<div class="container">
			<div class="details-section-header">
				<p class="details-section-name">Luxury car detailing</p>
				<div class="details-info-wrapper">
					<h2 class="details-section-title">Love in Every Detail</h2>
					<p class="details-section-description">
						Immerse yourself in luxury with our bespoke detailing packages
						tailored to your car's unique needs.
					</p>
				</div>
			</div>
			<div class="details-info-cards">
				<InfoCard
					v-motion
					:initial="{ opacity: 0, y: 100 }"
					:visible="{ opacity: 1, y: 0, transition: { duration: 800 } }"
					image="/i1.png"
					title="Entry level detail"
					description="Treat your luxury car to a thorough hand wash and wax application."
				/>
				<InfoCard
					v-motion
					:initial="{ opacity: 0, y: 100 }"
					:visible="{ opacity: 1, y: 0, transition: { duration: 1000 } }"
					image="/i2.png"
					title="Maintenance detail"
					description="Ensure your car's longevity with a periodic exterior protection treatment."
				/>
				<InfoCard
					v-motion
					:initial="{ opacity: 0, y: 100 }"
					:visible="{ opacity: 1, y: 0, transition: { duration: 1200 } }"
					image="/i3.png"
					title="Full detail"
					description="Pamper your vehicle with a complete treatment, leaving no detail overlooked."
				/>
			</div>
		</div>
	</section>
</template>

<script setup>
import InfoCard from './InfoCard.vue'
</script>

<style>
.details-info {
	margin-bottom: 10%;
}

.details-section-header {
	margin-bottom: 7%;
}

.details-section-name {
	font-size: 1.5vw;
	color: #999999;
	font-weight: 400;
	border-bottom: 1px solid #999999;
	padding-bottom: 30px;
	margin-bottom: 30px;
}

.details-info-wrapper {
	display: flex;
	justify-content: space-between;
}

.details-section-title {
	font-size: 3vw;
	font-weight: 400;
}

.details-section-description {
	width: 50%;
	font-size: 1.5vw;
	line-height: 30px;
	color: #999999;
}

.details-info-cards {
	display: flex;
	gap: 40px;
}
</style>
