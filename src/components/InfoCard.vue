<template>
  <div class="info-card">
    <img :src="image" alt="Card image" class="card-img">
    <h3 class="card-title">{{ title }}</h3>
    <p class="card-description">{{ description }}</p>
  </div>
</template>

<script>
export default {
  name: 'InfoCard',
  props: {
    image: {
      type: String,
      required: true
    },
    title: {
      type: String,
      required: true
    },
    description: {
      type: String,
      default: ''
    }
  }
}
</script>

<style>

.info-card {
  position: relative;
  display: inline-block;
}

.info-card::after,
.info-card::before {
  content: '';
  position: absolute;
  width: 100%;
  height: 2px;
  background: linear-gradient(to right, #3c3c3c, #d7d7d7);
  bottom: -5px;
  left: 0;
  transform: scaleX(0);
  transform-origin: right;
  transition: transform 0.4s ease-out;
}

.info-card::before {
  top: -5px;
  transform-origin: left;
}

.info-card:hover::after,
.info-card:hover::before {
  transform: scaleX(1);
}

.card-img {
  width: 100%;
  margin-bottom: 30px;
}

.card-title {
  font-size: 1.5vw;
  font-weight: 500;
  margin-bottom: 20px;
}

.card-description {
  font-size: 16px;
  font-weight: 400;
  color: #999999;
}

</style>