<template>
	<section class="services-section">
		<div class="container">
			<div class="service-columns">
				<div
					v-motion
					:initial="{ opacity: 0, x: -200 }"
					:visible="{ opacity: 1, x: 0, transition: { duration: 1200 } }"
					class="column"
				>
					<h3 class="column-title">We will take good care of your car</h3>
					<img src="/service.png" alt="car image" class="service-img" />
				</div>
				<span class="line"></span>
				<div
					v-motion
					:initial="{ opacity: 0, x: 200 }"
					:visible="{ opacity: 1, x: 0, transition: { duration: 1200 } }"
					class="column"
				>
					<div class="service">
						<div class="service-header">
							<img src="/si1.png" alt="service icon" class="service-icon" />
							<h4 class="service-title">Precise work</h4>
						</div>
						<p class="service-description">
							We uphold the highest standards of professionalism when servicing
							your vehicles.
						</p>
					</div>
					<div class="service">
						<div class="service-header">
							<img src="/si2.png" alt="service icon" class="service-icon" />
							<h4 class="service-title">Premium Products and Services</h4>
						</div>
						<p class="service-description">
							Ensure your car's longevity with a periodic exterior protection
							treatment.
						</p>
					</div>
					<div class="service">
						<div class="service-header">
							<img src="/si3.png" alt="service icon" class="service-icon" />
							<h4 class="service-title">High-Level Security and Privacy</h4>
						</div>
						<p class="service-description">
							We understand the importance of privacy and security for their our
							clientele.
						</p>
					</div>
				</div>
			</div>
		</div>
	</section>
</template>

<script>
export default {}
</script>

<style>
.services-section {
	margin-bottom: 10%;
}

.service-columns {
	display: flex;
}

.column {
	width: 50%;
}

.line {
	display: block !important;
	margin: 0 5%;
	height: 550px;
	width: 1px;
	background: rgba(255, 255, 255, 0.25);
}

.column:nth-last-child(1) {
	display: flex;
	flex-direction: column;
	justify-content: center;
}

.column-title {
	font-size: 3.5vw;
	font-weight: 500;
	width: 80%;
}

.service-img {
	width: 100%;
}

.column:nth-child(2) {
	/* padding-left: 5%; */
	display: flex;
	flex-direction: column;
	justify-content: center;
}

.service {
	display: flex;
	flex-direction: column;
	justify-content: center;
	gap: 30px;
	width: 100%;
	border-bottom: 1px solid rgba(255, 255, 255, 0.25);
	margin-bottom: 7%;
	padding-bottom: 7%;
}

.service:nth-last-child(1) {
	border: none;
}

.service-header {
	display: flex;
	align-items: center;
	gap: 16px;
}

.service-icon {
	width: 25px;
	height: 25px;
}

.service-title {
	font-size: 1.7vw;
	font-weight: 500;
}

.service-description {
	font-size: 16px;
	font-weight: 400;
	width: 80%;
}
</style>
