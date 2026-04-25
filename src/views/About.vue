<template>
  <v-container class="py-15 about-container" fluid>
    <v-row align="center" justify="center" class="px-md-10 px-4">
      <v-col lg="5" md="6" cols="12" class="my-10">
        <div class="image-wrapper">
          <img width="100%" src="./../assets/1636857540712.jpg" alt="About Me" class="about-image" />
          <div class="experience-badge">
            <div class="exp-number">5+</div>
            <div class="exp-text">Years of<br/>Experience</div>
          </div>
        </div>
      </v-col>
      <v-col lg="7" md="6" cols="12" class="my-10">
        <v-chip
          color="rgba(137, 116, 214, 0.15)"
          text-color="#8974d6"
          class="mb-4 font-weight-bold"
          small
          label
        >
          <v-icon left small>mdi-information</v-icon>
          About Me
        </v-chip>
        <h2 class="about-title mb-6">About Me</h2>
        <p class="about-description mb-8">
          Student at the Faculty of Science, Department of Physics, studying Communications Technology and Mechanical Engineering. I have skills in different fields in Electronics and Programming.
        </p>

        <v-row class="skills-section">
          <v-col cols="12" md="6" v-for="(skill, index) in skills" :key="index">
            <div class="skill-card">
              <div class="skill-icon-wrapper" :style="{ backgroundColor: skill.bgColor }">
                <v-icon :color="skill.iconColor" size="28">{{ skill.icon }}</v-icon>
              </div>
              <div class="skill-info">
                <div class="skill-name">{{ skill.name }}</div>
                <div class="skill-desc">{{ skill.description }}</div>
              </div>
            </div>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
export default {
  name: "About",
  data() {
    return {
      skills: [
        {
          name: "Sciences",
          description: "Advanced skills in Physics, Mathematics, and Electronics",
          icon: "mdi-atom",
          iconColor: "#8974d6",
          bgColor: "rgba(137, 116, 214, 0.15)"
        },
        {
          name: "Web Development",
          description: "Intermediate level in Web Programming",
          icon: "mdi-web",
          iconColor: "#4CAF50",
          bgColor: "rgba(76, 175, 80, 0.15)"
        },
        {
          name: "Mobile Development",
          description: "Beginner in Mobile Application Programming",
          icon: "mdi-cellphone",
          iconColor: "#FF9800",
          bgColor: "rgba(255, 152, 0, 0.15)"
        },
        {
          name: "Communication",
          description: "Studying Communications Technology",
          icon: "mdi-antenna",
          iconColor: "#2196F3",
          bgColor: "rgba(33, 150, 243, 0.15)"
        }
      ]
    };
  }
};
</script>

<style scoped>
.about-container {
  min-height: calc(100vh - 70px);
  display: flex;
  align-items: center;
}

.image-wrapper {
  position: relative;
  animation: slideRight 1s ease-out;
}

.about-image {
  border-radius: 20px;
  box-shadow: 0 20px 60px rgba(137, 116, 214, 0.2);
}

.experience-badge {
  position: absolute;
  bottom: -20px;
  right: -10px;
  background: linear-gradient(135deg, #8974d6 0%, #6b5bbd 100%);
  color: white;
  padding: 20px 25px;
  border-radius: 15px;
  text-align: center;
  box-shadow: 0 10px 30px rgba(137, 116, 214, 0.3);
  animation: float 3s ease-in-out infinite;
}

.exp-number {
  font-size: 2.5rem;
  font-weight: 800;
  line-height: 1;
}

.exp-text {
  font-size: 0.85rem;
  font-weight: 500;
  margin-top: 4px;
}

.about-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 800;
  font-family: 'Poppins', sans-serif;
  color: #2c3e50;
  animation: slideUp 1s ease-out;
}

.about-description {
  font-size: 1.1rem;
  font-family: 'Poppins', sans-serif;
  color: #5a6c7d;
  line-height: 1.8;
  animation: slideUp 1.2s ease-out;
}

.skills-section {
  animation: slideUp 1.5s ease-out;
}

.skill-card {
  display: flex;
  align-items: center;
  padding: 20px;
  background: white;
  border-radius: 16px;
  margin-bottom: 16px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.06);
  transition: all 0.3s ease;
}

.skill-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.skill-icon-wrapper {
  width: 56px;
  height: 56px;
  border-radius: 14px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-right: 16px;
  flex-shrink: 0;
}

.skill-name {
  font-weight: 700;
  font-size: 1.1rem;
  color: #2c3e50;
  margin-bottom: 4px;
}

.skill-desc {
  font-size: 0.9rem;
  color: #5a6c7d;
  line-height: 1.4;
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

@keyframes slideRight {
  from {
    opacity: 0;
    transform: translateX(-30px);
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
  .about-container {
    min-height: auto;
    padding-top: 40px !important;
  }
  
  .experience-badge {
    right: 10px;
    bottom: -15px;
    padding: 15px 20px;
  }
  
  .exp-number {
    font-size: 2rem;
  }
}
</style>

