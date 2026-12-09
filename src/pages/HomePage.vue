<script setup>
import { ref } from 'vue'
import { useDevicePreview } from '../composables/useDevicePreview.js'
import HeroBanner from '../components/banner/HeroBanner.vue'
import MobileSearch from '../components/search/MobileSearch.vue'
import BrandLogos from '../components/brand-logos/BrandLogos.vue'
import SupergroupDivider from '../components/common/SupergroupDivider.vue'
import CarouselImage from '../components/carousel/CarouselImage.vue'
import CustomerReviews from '../components/reviews/CustomerReviews.vue'
import FooterCTA from '../components/cta/FooterCTA.vue'

const { activeDevice } = useDevicePreview()
const heroSequenceReady = ref(false)
</script>

<template>
  <div
    :class="{
      'mobile-intro-active': activeDevice === 'mobile',
      'mobile-sequence-ready': heroSequenceReady,
    }"
  >
    <!-- 1. HeroBanner -->
    <HeroBanner @sequence-ready="heroSequenceReady = true">
      <MobileSearch embedded />
    </HeroBanner>

    <!-- Mobile Search & Filter (fades in after hero logo on mobile) -->
    <div class="mobile-filter-reveal">
      <MobileSearch />
    </div>

    <!-- Brand Logos & Divider (fade in after mobile filter on mobile) -->
    <div class="mobile-brands-reveal">
      <BrandLogos />
      <SupergroupDivider />
    </div>

    <!-- Raising The Standard In Customer Satisfaction -->
    <CarouselImage />

    <!-- Customer Reviews -->
    <CustomerReviews />

    <!-- Divider -->
    <SupergroupDivider />

    <!-- Browse Showroom CTA -->
    <FooterCTA />
  </div>
</template>

<style scoped>
/* Mobile-only staggered intro after hero logo */
.mobile-intro-active .mobile-filter-reveal,
.mobile-intro-active .mobile-brands-reveal {
  opacity: 0;
}

.mobile-intro-active.mobile-sequence-ready .mobile-filter-reveal {
  animation: mobileIntroFadeUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) 3.85s both;
}

.mobile-intro-active.mobile-sequence-ready .mobile-brands-reveal {
  animation: mobileIntroFadeUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) 4.35s both;
}

@media (max-width: 767px) {
  .mobile-filter-reveal,
  .mobile-brands-reveal {
    opacity: 0;
  }

  .mobile-sequence-ready .mobile-filter-reveal {
    animation: mobileIntroFadeUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) 3.85s both;
  }

  .mobile-sequence-ready .mobile-brands-reveal {
    animation: mobileIntroFadeUp 0.8s cubic-bezier(0.16, 1, 0.3, 1) 4.35s both;
  }
}

@keyframes mobileIntroFadeUp {
  from {
    opacity: 0;
    transform: translateY(14px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
