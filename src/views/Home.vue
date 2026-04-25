<template>
  <v-container class="pt-10 pb-15 home-container" fluid>
    <v-row align="center" justify="center" class="px-md-10 px-4">
      <v-col lg="6" md="6" cols="12" class="my-10 text-center text-md-left">
        <v-chip
          color="rgba(137, 116, 214, 0.15)"
          text-color="#8974d6"
          class="mb-4 font-weight-bold"
          small
          label
        >
          <v-icon left small>mdi-star</v-icon>
          Welcome to My Portfolio
        </v-chip>
        <h2 class="intro-text mb-6">Welcome to My Portfolio</h2>
        <p class="description mb-8">
          Remember that failure is not the opposite of success — it is a part of success. Don't be afraid to fail.
        </p>
        <div class="d-flex flex-wrap justify-center justify-md-start gap-3">
          <v-btn
            color="#8974d6"
            class="white--text rounded-lg px-6"
            elevation="3"
            large
            @click="$router.push({ name: 'Project' })"
          >
            <v-icon left>mdi-rocket</v-icon>
            Get Started
          </v-btn>
          <v-btn
            outlined
            color="#8974d6"
            class="rounded-lg px-6"
            large
            @click="playVideo"
          >
            <v-icon left>mdi-play-circle</v-icon>
            Watch Video
          </v-btn>
        </div>
        <v-row class="mt-10 stats-row" justify="center" justify-md="start">
          <v-col cols="4" md="3" class="text-center text-md-left">
            <div class="stat-number">50+</div>
            <div class="stat-label">Projects</div>
          </v-col>
          <v-col cols="4" md="3" class="text-center text-md-left">
            <div class="stat-number">20+</div>
            <div class="stat-label">Clients</div>
          </v-col>
          <v-col cols="4" md="3" class="text-center text-md-left">
            <div class="stat-number">5+</div>
            <div class="stat-label">Years Exp.</div>
          </v-col>
        </v-row>
      </v-col>
      <v-col lg="6" md="6" cols="12" class="my-10">
        <div class="image-container">
          <img width="100%" src="./../assets/4412009.jpg" alt="Portfolio Hero" class="hero-image" />
          <div class="floating-card card-1">
            <v-icon color="#8974d6" large>mdi-code-tags</v-icon>
            <span class="ml-2 font-weight-bold">Clean Code</span>
          </div>
          <div class="floating-card card-2">
            <v-icon color="#4CAF50" large>mdi-check-circle</v-icon>
            <span class="ml-2 font-weight-bold">Verified</span>
          </div>
          </div>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
export default {
  name: "Home",
  methods: {
    playVideo() {
      window.open('https://www.youtube.com', '_blank');
    }
  }
};
</script>

<style scoped>
.home-container {
  min-height: calc(100vh - 70px);
  display: flex;
  align-items: center;
}

.intro-text {
  font-size: clamp(2rem, 5vw, 3.5rem);
  font-weight: 800;
  font-family: 'Poppins', sans-serif;
  color: #2c3e50;
  line-height: 1.2;
  animation: slideUp 1s ease-out;
}

.description {
  font-size: 1.1rem;
  font-family: 'Poppins', sans-serif;
  color: #5a6c7d;
  line-height: 1.8;
  max-width: 500px;
  animation: slideUp 1.2s ease-out;
}

.image-container {
  position: relative;
  animation: slideLeft 1.5s ease-out;
}

.hero-image {
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(137, 116, 214, 0.2);
  transition: transform 0.5s ease;
}

.hero-image:hover {
  transform: scale(1.02);
}

.floating-card {
  position: absolute;
  background: white;
  padding: 12px 20px;
  border-radius: 12px;
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.1);
  display: flex;
  align-items: center;
  animation: float 3s ease-in-out infinite;
}

.card-1 {
  top: 10%;
  left: -20px;
  animation-delay: 0s;
}

.card-2 {
  bottom: 15%;
  right: -10px;
  animation-delay: 1.5s;
}

.stats-row {
  animation: slideUp 1.5s ease-out;
}

.stat-number {
  font-size: 2rem;
  font-weight: 800;
  color: #8974d6;
  font-family: 'Poppins', sans-serif;
}

.stat-label {
  font-size: 0.9rem;
  color: #5a6c7d;
  font-weight: 500;
}

@keyframes slideUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideLeft {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes float {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

@media (max-width: 960px) {
  .home-container {
    min-height: auto;
    padding-top: 40px !important;
  }
  
  .card-1, .card-2 {
    display: none;
  }
}
</style>
