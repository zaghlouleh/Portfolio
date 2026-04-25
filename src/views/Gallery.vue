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
          <v-icon left small>mdi-image-multiple</v-icon>
          Gallery
        </v-chip>
        <h2 class="section-title">My Gallery</h2>
        <p class="section-subtitle">A collection of my best work and moments</p>
      </v-col>

      <v-col
        v-for="(image, index) in images"
        :key="index"
        cols="12"
        sm="6"
        md="4"
        lg="4"
        class="gallery-item"
      >
        <div class="gallery-card" @click="openImage(image)">
          <v-img
            :src="image.src"
            :lazy-src="image.src"
            aspect-ratio="1.2"
            class="gallery-image"
          >
            <template v-slot:placeholder>
              <v-row class="fill-height ma-0" align="center" justify="center">
                <v-progress-circular indeterminate color="#8974d6"></v-progress-circular>
              </v-row>
            </template>
          </v-img>
          <div class="gallery-overlay">
            <div class="gallery-content">
              <v-icon color="white" size="40">mdi-magnify-plus</v-icon>
              <span class="gallery-title">{{ image.title }}</span>
            </div>
          </div>
        </div>
      </v-col>
    </v-row>

    <!-- Lightbox Dialog -->
    <v-dialog v-model="dialog" max-width="900px">
      <v-card class="lightbox-card">
        <v-img :src="selectedImage.src" max-height="80vh" contain></v-img>
        <v-card-title class="lightbox-title">{{ selectedImage.title }}</v-card-title>
        <v-btn icon class="close-btn" @click="dialog = false">
          <v-icon>mdi-close</v-icon>
        </v-btn>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script>
export default {
  name: "Gallery",
  data() {
    return {
      dialog: false,
      selectedImage: {},
      images: [
        { src: "./../assets/5811400.jpg", title: "Project Showcase 1" },
        { src: "./../assets/20944157.jpg", title: "Project Showcase 2" },
        { src: "./../assets/5815402.jpg", title: "Project Showcase 3" },
        { src: "./../assets/4411631.jpg", title: "Project Showcase 4" },
        { src: "./../assets/4402130.jpg", title: "Project Showcase 5" },
        { src: "./../assets/1636857540712.jpg", title: "About Me" },
      ],
    };
  },
  methods: {
    openImage(image) {
      this.selectedImage = image;
      this.dialog = true;
    },
  },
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

.gallery-item {
  padding: 8px;
}

.gallery-card {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
  cursor: pointer;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.1);
  transition: all 0.4s ease;
}

.gallery-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 50px rgba(137, 116, 214, 0.2);
}

.gallery-image {
  transition: transform 0.6s ease;
}

.gallery-card:hover .gallery-image {
  transform: scale(1.1);
}

.gallery-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(135deg, rgba(137, 116, 214, 0.9) 0%, rgba(107, 91, 189, 0.9) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.4s ease;
}

.gallery-card:hover .gallery-overlay {
  opacity: 1;
}

.gallery-content {
  text-align: center;
  transform: scale(0.8);
  transition: transform 0.4s ease;
}

.gallery-card:hover .gallery-content {
  transform: scale(1);
}

.gallery-title {
  display: block;
  color: white;
  font-weight: 600;
  font-size: 1.1rem;
  margin-top: 12px;
  font-family: 'Poppins', sans-serif;
}

.lightbox-card {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
}

.lightbox-title {
  background: linear-gradient(135deg, #8974d6 0%, #6b5bbd 100%);
  color: white;
  font-family: 'Poppins', sans-serif;
  font-weight: 600;
}

.close-btn {
  position: absolute;
  top: 8px;
  right: 8px;
  background: rgba(255, 255, 255, 0.9) !important;
}
</style>

