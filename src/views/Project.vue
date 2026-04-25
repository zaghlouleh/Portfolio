<template>
  <v-container class="py-15" fluid>
    <v-row justify="center" class="px-md-10 px-4">
      <v-col lg="12" class="text-center mb-10">
        <v-chip
          color="rgba(137, 116, 214, 0.15)"
          text-color="#8974d6"
          class="mb-4 font-weight-bold"
          small
          label
        >
          <v-icon left small>mdi-briefcase</v-icon>
          My Projects
        </v-chip>
        <h2 class="section-title">Featured Projects</h2>
        <p class="section-subtitle">Check out some of my recent work</p>
      </v-col>
      <v-col lg="4" md="6" cols="12" v-for="(project, index) in projects" :key="index">
        <v-card class="project-card mx-auto" max-width="380">
          <div class="image-wrapper">
            <v-img
              height="250"
              :src="project.image"
              class="project-image"
            ></v-img>
            <div class="overlay">
              <v-btn
                fab
                dark
                small
                color="#8974d6"
                class="view-btn"
                @click="viewProject(project)"
              >
                <v-icon>mdi-eye</v-icon>
              </v-btn>
            </div>
          </div>

          <v-card-title class="project-title">{{ project.title }}</v-card-title>

          <v-card-text>
            <p class="project-desc">{{ project.description }}</p>
            <div class="tech-tags">
              <v-chip
                v-for="(tag, tagIndex) in project.tags"
                :key="tagIndex"
                x-small
                class="mr-2 mb-2"
                :color="tag.color"
                text-color="white"
                label
              >
                {{ tag.name }}
              </v-chip>
            </div>
          </v-card-text>

          <v-divider class="mx-4"></v-divider>
          <v-card-actions class="px-4 py-3">
            <v-btn color="#8974d6" rounded small text>
              <v-icon left small>mdi-arrow-right</v-icon>
              View Details
            </v-btn>
            <v-spacer />
            <v-rating :value="project.rating" color="amber" dense half-increments readonly size="16"></v-rating>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
export default {
  name:'Project',
  data() {
    return {
      projects: [
        {
          title: "Web Development",
          description: "Modern, responsive web applications built with Vue.js, Vuetify, and the latest web technologies for optimal performance.",
          image: "./../assets/343321-PALLTJ-688.jpg",
          rating: 4.5,
          tags: [
            { name: "Vue.js", color: "#42b883" },
            { name: "Vuetify", color: "#1867c0" },
            { name: "JavaScript", color: "#f7df1e" }
          ]
        },
        {
          title: "Mobile App Design",
          description: "Cross-platform mobile applications with intuitive UI/UX design for both iOS and Android platforms.",
          image: "./../assets/465636-PFZWE7-931.jpg",
          rating: 4.8,
          tags: [
            { name: "React Native", color: "#61dafb" },
            { name: "Flutter", color: "#02569b" },
            { name: "UI/UX", color: "#ff4081" }
          ]
        },
        {
          title: "Electronics Projects",
          description: "Custom electronic circuits, IoT devices, and embedded systems programming for innovative solutions.",
          image: "./../assets/445868-PF86WI-402.jpg",
          rating: 4.3,
          tags: [
            { name: "Arduino", color: "#00979d" },
            { name: "IoT", color: "#ff6f00" },
            { name: "C++", color: "#00599c" }
          ]
        }
      ]
    };
  },
  methods: {
    viewProject(project) {
      console.log('Viewing project:', project.title);
    }
  }
};
</script>

<style scoped>
.section-title {
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 800;
  font-family: 'Poppins', sans-serif;
  color: #2c3e50;
}

.section-subtitle {
  font-size: 1.1rem;
  color: #5a6c7d;
  font-family: 'Poppins', sans-serif;
  margin-top: 8px;
}

.project-card {
  border-radius: 20px;
  overflow: hidden;
  transition: all 0.4s ease;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
}

.project-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 60px rgba(137, 116, 214, 0.2);
}

.image-wrapper {
  position: relative;
  overflow: hidden;
}

.project-image {
  transition: transform 0.5s ease;
}

.project-card:hover .project-image {
  transform: scale(1.1);
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(137, 116, 214, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.project-card:hover .overlay {
  opacity: 1;
}

.view-btn {
  transform: scale(0);
  transition: transform 0.4s ease;
}

.project-card:hover .view-btn {
  transform: scale(1);
}

.project-title {
  font-weight: 700;
  font-size: 1.3rem;
  color: #2c3e50;
  font-family: 'Poppins', sans-serif;
  padding-top: 20px;
}

.project-desc {
  color: #5a6c7d;
  line-height: 1.7;
  font-family: 'Poppins', sans-serif;
}

.tech-tags {
  margin-top: 12px;
}
</style>

