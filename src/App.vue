<template>
  <v-app>
    <v-app-bar
      app
      color="white"
      light
      elevation="4"
      elevate-on-scroll
      class="px-md-10 px-4"
      height="70"
    >
      <v-toolbar-title class="animation" data-text="Portfolio">Portfolio</v-toolbar-title>
      <v-spacer />
      
      <!-- Desktop Navigation -->
      <v-list class="d-none d-md-flex align-center" flat>
        <v-list-item class="px-1">
          <v-btn
            v-for="item in menuItems"
            :key="item.route"
            text
            :class="['nav-btn', { 'active-nav': $route.name === item.route }]"
            @click="$router.push({ name: item.route })"
            class="mx-1 text-capitalize font-weight-medium"
          >
            {{ item.label }}
          </v-btn>
        </v-list-item>
        <v-btn outlined color="#8974d6" class="ml-4 rounded-lg" elevation="2">
          <v-icon left small>mdi-rocket-launch</v-icon>
          Hire Me
        </v-btn>
      </v-list>

      <!-- Mobile Menu Button -->
      <v-app-bar-nav-icon
        class="d-md-none"
        @click="drawer = !drawer"
      ></v-app-bar-nav-icon>
    </v-app-bar>

    <!-- Mobile Navigation Drawer -->
    <v-navigation-drawer
      v-model="drawer"
      app
      temporary
      right
      width="280"
      class="mobile-drawer"
    >
      <v-list class="pt-10">
        <v-list-item class="justify-center mb-6">
          <span class="animation" data-text="portfolio" style="font-size: 28px;">Portfolio</span>
        </v-list-item>
        <v-divider class="mb-4"></v-divider>
        <v-list-item
          v-for="item in menuItems"
          :key="item.route"
          @click="navigateTo(item.route)"
          :class="['mobile-nav-item', { 'active-mobile': $route.name === item.route }]"
          class="my-2 mx-4 rounded-lg"
        >
          <v-list-item-icon>
            <v-icon :color="$route.name === item.route ? '#8974d6' : 'grey'">{{ item.icon }}</v-icon>
          </v-list-item-icon>
          <v-list-item-title
            :class="{ 'primary--text': $route.name === item.route }"
            class="font-weight-medium"
          >
            {{ item.label }}
          </v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-main class="main-content">
      <router-view></router-view>
    </v-main>
  </v-app>
</template>

<script>
export default {
  name: "App",

  data: () => ({
    drawer: false,
    menuItems: [
      { label: "Home", route: "Home", icon: "mdi-home" },
      { label: "About", route: "About", icon: "mdi-account" },
      { label: "Projects", route: "Project", icon: "mdi-briefcase" },
      { label: "Portfolio", route: "Portfolio", icon: "mdi-folder-image" },
      { label: "Gallery", route: "Gallery", icon: "mdi-image-multiple" },
      { label: "Contact", route: "Contact", icon: "mdi-email" },
    ],
  }),

  methods: {
    navigateTo(route) {
      this.$router.push({ name: route });
      this.drawer = false;
    },
  },
};
</script>

<style scoped>
@import url("https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap");

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.main-content {
  background: linear-gradient(135deg, #f5f7fa 0%, #e4e8ec 100%);
  min-height: 100vh;
}

/* Logo Animation */
.animation {
  font-size: 28px;
  font-family: 'Poppins', sans-serif;
  font-weight: 800;
  color: rgb(95, 129, 240);
  position: relative;
  -webkit-text-stroke: 1px rgb(255, 255, 255);
  letter-spacing: -1px;
}

.animation::before {
  content: attr(data-text);
  position: absolute;
  top: 0;
  left: 0;
  width: 0%;
  height: 100%;
  color: #8974d6;
  -webkit-text-stroke: 0vw black;
  border-right: 3px solid #8974d6;
  overflow: hidden;
  animation: textReveal 4s linear infinite;
}

@keyframes textReveal {
  0% { width: 0; }
  50% { width: 100%; }
  100% { width: 0; }
}

/* Navigation Buttons */
.nav-btn {
  position: relative;
  overflow: hidden;
  transition: all 0.3s ease;
}

.nav-btn::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 50%;
  width: 0;
  height: 2px;
  background: #8974d6;
  transition: all 0.3s ease;
  transform: translateX(-50%);
}

.nav-btn:hover::after {
  width: 80%;
}

.nav-btn:hover {
  color: #8974d6 !important;
  background: rgba(137, 116, 214, 0.08) !important;
}

.active-nav {
  color: #8974d6 !important;
  background: rgba(137, 116, 214, 0.1) !important;
}

.active-nav::after {
  width: 80%;
}

/* Mobile Drawer */
.mobile-drawer {
  background: linear-gradient(180deg, #ffffff 0%, #f8f9fc 100%) !important;
}

.mobile-nav-item {
  transition: all 0.3s ease;
}

.mobile-nav-item:hover {
  background: rgba(137, 116, 214, 0.1) !important;
}

.active-mobile {
  background: rgba(137, 116, 214, 0.15) !important;
  border-left: 3px solid #8974d6;
}

/* Scrollbar Styling */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: #8974d6;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #6b5bbd;
}
</style>
