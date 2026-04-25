<template>
  <div>
    <v-container class="py-15 contact-container" fluid>
      <v-row justify="center" class="px-md-10 px-4">
        <v-col lg="12" class="text-center mb-10">
          <v-chip
            color="rgba(137, 116, 214, 0.15)"
            text-color="#8974d6"
            class="mb-4 font-weight-bold"
            small
            label
          >
            <v-icon left small>mdi-email</v-icon>
            Contact Me
          </v-chip>
          <h2 class="section-title">Get In Touch</h2>
          <p class="section-subtitle">Let's work together on your next project</p>
        </v-col>

        <!-- Contact Info Cards -->
        <v-col lg="12" class="mb-10">
          <v-row>
            <v-col md="4" cols="12" v-for="(contact, index) in contactInfoCards" :key="index">
              <v-card class="contact-info-card text-center pa-6" elevation="0">
                <div class="contact-icon-wrapper" :style="{ backgroundColor: contact.bgColor }">
                  <v-icon :color="contact.iconColor" size="32">{{ contact.icon }}</v-icon>
                </div>
                <h3 class="contact-info-title mt-4">{{ contact.title }}</h3>
                <p class="contact-info-text">{{ contact.info }}</p>
              </v-card>
            </v-col>
          </v-row>
        </v-col>

        <v-col lg="6" md="6" cols="12">
          <v-card class="map-card" elevation="0">
            <iframe 
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3355097.257983065!2d36.75841517463909!3d34.79431270844634!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x1518e6dc413cc6a7%3A0x877546f4882af620!2sSyria!5e0!3m2!1sen!2s!4v1637087898409!5m2!1sen!2s" 
              width="100%" 
              height="100%" 
              style="border:0; min-height: 450px; border-radius: 16px;" 
              allowfullscreen="" 
              loading="lazy"
            ></iframe>
          </v-card>
        </v-col>

        <v-col lg="6" md="6" cols="12">
          <v-card class="form-card pa-6" elevation="0">
            <h3 class="form-title mb-6">Send Me a Message</h3>
            <v-form ref="form" @submit.prevent="sendMessage">
              <v-text-field
                v-model="contactInfo.name"
                :counter="10"
                label="Your Name"
                color="#8974d6"
                outlined
                rounded
                prepend-inner-icon="mdi-account"
                class="mb-4"
                required
              ></v-text-field>

              <v-text-field
                v-model="contactInfo.email"
                label="Your Email"
                required
                color="#8974d6"
                outlined
                rounded
                prepend-inner-icon="mdi-email"
                class="mb-4"
              ></v-text-field>

              <v-textarea 
                color="#8974d6" 
                label="Your Message" 
                v-model="contactInfo.message"
                outlined
                rounded
                prepend-inner-icon="mdi-message-text"
                rows="4"
                class="mb-4"
              ></v-textarea>

              <v-btn 
                color="#8974d6" 
                class="white--text rounded-lg px-8 py-6"
                elevation="3"
                large
                block
                type="submit"
              >
                <v-icon left>mdi-send</v-icon>
                Send Message
              </v-btn>
            </v-form>
          </v-card>
        </v-col>
      </v-row>
    </v-container>

    <!-- Footer -->
    <v-footer padless class="footer-section">
      <v-col lg="12" class="pa-0">
        <v-row justify="center" class="py-10 px-md-10 px-4">
          <v-col lg="4" md="6" cols="12" class="text-center">
            <div class="footer-logo">Portfolio</div>
            <v-card-text class="pt-4 pb-2">
              <v-btn
                v-for="icon in icons"
                :key="icon.icon"
                class="mx-2 social-btn"
                icon
                :href="icon.link"
                target="_blank"
              >
                <v-icon size="22px" color="white">
                  {{ icon.icon }}
                </v-icon>
              </v-btn>
            </v-card-text>
            <p class="footer-desc">
              Ghaith Zaghlouleh is a student at the College of Physics and College of Communication Technology, and a Web Developer.
            </p>
            <v-form class="mt-4 subscribe-form">
              <v-text-field 
                color="white" 
                label="Subscribe to Newsletter" 
                outlined 
                dense
                dark
                class="subscribe-input"
              />
              <v-btn rounded color="white" class="primary--text mt-2" block>
                <v-icon left small>mdi-bell</v-icon>
                Subscribe
              </v-btn>
            </v-form>
          </v-col>
        </v-row>
        <v-divider dark></v-divider>
        <div class="copyright-bar py-4 px-md-10 px-4">
          <v-row align="center">
            <v-col cols="12" md="6" class="text-center text-md-left">
              <span class="copyright-text">
                © {{ new Date().getFullYear() }} Portfolio. All rights reserved.
              </span>
            </v-col>
            <v-col cols="12" md="6" class="text-center text-md-right">
              <span class="designer-text">
                Designed by <strong>Ghaith Zaghlouleh</strong>
              </span>
            </v-col>
          </v-row>
        </div>
      </v-col>
    </v-footer>
  </div>
</template>

<script>
export default {
  name: "Contact",
  data(){
    return{
      contactInfo: {},
      contactInfoCards: [
        {
          title: "Email",
          info: "ghaith@example.com",
          icon: "mdi-email",
          iconColor: "#8974d6",
          bgColor: "rgba(137, 116, 214, 0.15)"
        },
        {
          title: "Phone",
          info: "+963 123 456 789",
          icon: "mdi-phone",
          iconColor: "#4CAF50",
          bgColor: "rgba(76, 175, 80, 0.15)"
        },
        {
          title: "Location",
          info: "Syria",
          icon: "mdi-map-marker",
          iconColor: "#FF5722",
          bgColor: "rgba(255, 87, 34, 0.15)"
        }
      ],
      icons: [
        { icon: "mdi-facebook", link: "https://facebook.com" },
        { icon: "mdi-twitter", link: "https://twitter.com" },
        { icon: "mdi-linkedin", link: "https://linkedin.com" },
        { icon: "mdi-instagram", link: "https://instagram.com" }
      ],
    }
  },
  methods: {
    sendMessage() {
      console.log('Sending message:', this.contactInfo);
      this.$refs.form.reset();
    }
  }
};
</script>

<style scoped>
.contact-container {
  min-height: calc(100vh - 70px);
}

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

.contact-info-card {
  border-radius: 20px;
  background: white;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.06);
  transition: all 0.4s ease;
}

.contact-info-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 16px 50px rgba(137, 116, 214, 0.15);
}

.contact-icon-wrapper {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.contact-info-title {
  font-weight: 700;
  font-size: 1.2rem;
  color: #2c3e50;
  font-family: 'Poppins', sans-serif;
}

.contact-info-text {
  color: #5a6c7d;
  font-size: 0.95rem;
  margin-top: 4px;
}

.map-card {
  border-radius: 20px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
  height: 100%;
}

.form-card {
  border-radius: 20px;
  background: white;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
  height: 100%;
}

.form-title {
  font-weight: 700;
  font-size: 1.5rem;
  color: #2c3e50;
  font-family: 'Poppins', sans-serif;
}

.footer-section {
  background: linear-gradient(135deg, #8974d6 0%, #6b5bbd 100%);
  color: white;
}

.footer-logo {
  font-size: 2rem;
  font-weight: 800;
  font-family: 'Poppins', sans-serif;
  color: white;
}

.social-btn {
  background: rgba(255, 255, 255, 0.15);
  transition: all 0.3s ease;
}

.social-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-3px);
}

.footer-desc {
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.95rem;
  line-height: 1.7;
  margin-top: 8px;
}

.subscribe-form {
  max-width: 300px;
  margin: 0 auto;
}

.subscribe-input >>> .v-label {
  color: rgba(255, 255, 255, 0.7) !important;
}

.copyright-bar {
  background: rgba(0, 0, 0, 0.15);
}

.copyright-text, .designer-text {
  color: rgba(255, 255, 255, 0.8);
  font-size: 0.9rem;
}

@media (max-width: 960px) {
  .contact-container {
    min-height: auto;
  }
}
</style>

