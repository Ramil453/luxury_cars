<template>
  <footer class="footer">
    <div class="container">
      <div class="footer-wrapper">
        <p class="footer-left-side">LuxureDetails © 2024</p>
        <ul>
          <li>Cookie policy</li>
          <li>Terms of service</li>
          <li>Privacy policy</li>
        </ul>
      </div>
    </div>
  </footer>
</template>

<script>
export default {

}
</script>

<style>
  .footer-wrapper {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-top: 1px solid #555555;
    height: 100px;
  }
  .footer-wrapper ul {
    display: flex;
    gap: 40px;
  }
</style>