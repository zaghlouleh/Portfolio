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
          <v-icon left small>mdi-folder-image</v-icon>
          Portfolio
        </v-chip>
        <h2 class="section-title">My Portfolio</h2>
        <p class="section-subtitle">Browse my work by category</p>
      </v-col>

      <!-- Filter Chips -->
      <v-col lg="12" class="text-center mb-8">
        <div class="filter-container">
          <v-btn
            v-for="filter in filters"
            :key="filter.value"
            @click="activePortfolio = filter.value"
            :color="activePortfolio === filter.value ? '#8974d6' : ''"
            :outlined="activePortfolio !== filter.value"
            :dark="activePortfolio === filter.value"
            class="mx-2 rounded-lg filter-btn"
            elevation="0"
          >
            <v-icon left small>{{ filter.icon }}</v-icon>
            {{ filter.label }}
          </v-btn>
        </div>
      </v-col>

      <!-- Web Apps -->
      <v-col lg="12" v-if="activePortfolio === 'webapp'">
        <v-row>
          <v-col lg="3" md="4" sm="6" cols="12" v-for="(web, webindex) in webApps" :key="webindex">
            <v-card class="portfolio-card" elevation="0">
              <div class="portfolio-image-wrapper">
                <v-img
                  :src="web.image"
                  class="portfolio-image"
                  height="220px"
                ></v-img>
                <div class="portfolio-overlay">
                  <div class="overlay-content">
                    <h3 class="portfolio-card-title">{{ web.title }}</h3>
                    <v-btn
                      small
                      rounded
                      color="white"
                      class="mt-2 primary--text"
                      @click="viewItem(web)"
                    >
                      View Project
                    </v-btn>
                  </div>
                </div>
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-col>

      <!-- Project Electronic -->
      <v-col lg="12" v-if="activePortfolio === 'projectelectronic'">
        <v-row>
          <v-col lg="3" md="4" sm="6" cols="12" v-for="(projectelectronic, projectelectronicindex) in projectElectronic" :key="projectelectronicindex">
            <v-card class="portfolio-card" elevation="0">
              <div class="portfolio-image-wrapper">
                <v-img
                  :src="projectelectronic.image"
                  class="portfolio-image"
                  height="220px"
                ></v-img>
                <div class="portfolio-overlay">
                  <div class="overlay-content">
                    <h3 class="portfolio-card-title">{{ projectelectronic.title }}</h3>
                    <v-btn
                      small
                      rounded
                      color="white"
                      class="mt-2 primary--text"
                      @click="viewItem(projectelectronic)"
                    >
                      View Project
                    </v-btn>
                  </div>
                </div>
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-col>

      <!-- Mobile Apps -->
      <v-col lg="12" v-if="activePortfolio === 'mobileapp'">
        <v-row>
          <v-col lg="3" md="4" sm="6" cols="12" v-for="(mobile, mobileindex) in mobileApps" :key="mobileindex">
            <v-card class="portfolio-card" elevation="0">
              <div class="portfolio-image-wrapper">
                <v-img
                  :src="mobile.image"
                  class="portfolio-image"
                  height="220px"
                ></v-img>
                <div class="portfolio-overlay">
                  <div class="overlay-content">
                    <h3 class="portfolio-card-title">{{ mobile.title }}</h3>
                    <v-btn
                      small
                      rounded
                      color="white"
                      class="mt-2 primary--text"
                      @click="viewItem(mobile)"
                    >
                      View Project
                    </v-btn>
                  </div>
                </div>
              </div>
            </v-card>
          </v-col>
        </v-row>
      </v-col>
    </v-row>
  </v-container>
</template>

<script>
export default {
  name: "Portfolio",
  data() {
    return {
      activePortfolio: "webapp",
      filters: [
        { label: "Web Apps", value: "webapp", icon: "mdi-web" },
        { label: "Project Electronic", value: "projectelectronic", icon: "mdi-chip" },
        { label: "Mobile Apps", value: "mobileapp", icon: "mdi-cellphone" },
      ],
      webApps: [
        { title: "Web App 1", image: "./../assets/845.jpg" },
        { title: "Web App 2", image: "./../assets/2063918.jpg" },
        { title: "Web App 3", image: "./../assets/2175196.jpg" },
        { title: "Web App 4", image: "./../assets/2175197.jpg" },
        { title: "Web App 5", image: "./../assets/4428861.jpg" },
        { title: "Web App 6", image: "./../assets/4466528.jpg" },
        { title: "Web App 7", image: "./../assets/4478838.jpg" },
        { title: "Web App 8", image: "./../assets/4849154.jpg" },
      ],
      mobileApps: [
        { title: "Mobile App 1", image: "./../assets/5811400.jpg" },
        { title: "Mobile App 2", image: "./../assets/5815402.jpg" },
        { title: "Mobile App 3", image: "./../assets/5817157.jpg" },
        { title: "Mobile App 4", image: "./../assets/5760501.jpg" },
        { title: "Mobile App 5", image: "./../assets/20944157.jpg" },
      ],
      projectElectronic: [
        { title: "Project Electronic 1", image: "./../assets/2650401.jpg" },
        { title: "Project Electronic 2", image: "./../assets/4402130.jpg" },
        { title: "Project Electronic 3", image: "./../assets/4411631.jpg" },
        { title: "Project Electronic 4", image: "./../assets/20945894.jpg" },
        { title: "Project Electronic 5", image: "./../assets/845.jpg" },
        { title: "Project Electronic 6", image: "./../assets/2063918.jpg" },
        { title: "Project Electronic 7", image: "./../assets/2175196.jpg" },
        { title: "Project Electronic 8", image: "./../assets/2175197.jpg" },
      ],
    };
  },
  methods: {
    viewItem(item) {
      console.log('Viewing:', item.title);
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

.filter-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 8px;
}

.filter-btn {
  text-transform: capitalize;
  font-weight: 600;
  letter-spacing: 0;
}

.portfolio-card {
  border-radius: 16px;
  overflow: hidden;
  transition: all 0.4s ease;
}

.portfolio-image-wrapper {
  position: relative;
  overflow: hidden;
  border-radius: 16px;
}

.portfolio-image {
  transition: transform 0.6s ease;
}

.portfolio-card:hover .portfolio-image {
  transform: scale(1.1);
}

.portfolio-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(to top, rgba(137, 116, 214, 0.95) 0%, rgba(137, 116, 214, 0.7) 50%, transparent 100%);
  display: flex;
  align-items: flex-end;
  justify-content: center;
  padding-bottom: 20px;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.portfolio-card:hover .portfolio-overlay {
  opacity: 1;
}

.overlay-content {
  text-align: center;
  transform: translateY(20px);
  transition: transform 0.4s ease;
}

.portfolio-card:hover .overlay-content {
  transform: translateY(0);
}

.portfolio-card-title {
  color: white;
  font-weight: 700;
  font-size: 1.2rem;
  font-family: 'Poppins', sans-serif;
}
</style>

