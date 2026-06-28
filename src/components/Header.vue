<template>
	<div class="container">
		<header class="header">
			<div class="header-wrapper">
				<h1 class="logo-name">LuxureDetails</h1>
			</div>
			<div class="header-wrapper">
				<ul>
					<router-link to="/#services" class="header-li">Services</router-link>
					<router-link to="/#pricing" class="header-li">Pricing</router-link>
					<router-link to="/#about" class="header-li">About</router-link>
					<router-link to="/#contact" class="header-li">Contact</router-link>
				</ul>
			</div>
			<div class="header-wrapper">
				<button class="header-btn">Get a quote</button>
			</div>
		</header>
	</div>
</template>

<script>
export default {}
</script>

<style>
header {
	height: 80px;
	display: flex;
	align-items: center;
	margin-bottom: 7%;
	animation-name: topToBottom;
	animation-duration: 1.5s;
  animation-iteration-count: inherit;

}

.header-wrapper ul {
	display: flex;
}

.header-li {
	margin-right: 5%;
  cursor: pointer;
  font-size: 1.2vw;
  font-weight: 400;
}

.header-li:hover {
	color: #a2a2a2
}

.header-wrapper {
  width: 33%;
  display: flex;
  justify-content: center;
}

.logo-name {
  font-size: 1.5vw;
  font-weight: 500;
}

.header-btn {
   font-size: 16px;
   width: 140px;
   height: 48px;
   border: 1px solid #fff;
   background: transparent;
   border-radius: 8px;
   color: #fff;
	 cursor: pointer;
}



@keyframes topToBottom {
	from {
		transform: translateY(-60px);
	}
	
	to {
		transform: translateY(0);
	}
}



@media(max-width: 1400px) {
  .logo-name {
    font-size: 20px;
  }
  li {
    font-size: 16px;
  }
}

</style>
