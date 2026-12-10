<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { useDevicePreview } from '../../composables/useDevicePreview.js'
import CrossfadeVideo from './CrossfadeVideo.vue'
import mobileHeroVideo from '../../images/supergroup-dealerships-mobile-hero-banner-background.mp4'
import desktopHeroVideo from '../../images/supergroup-dealerships-desktop-hero-banner-background.mp4'
import supergroupSymbol from '../../images/supergroup-dealerships-logo-blue-white.webp'

const emit = defineEmits(['sequence-ready'])

const { activeDevice } = useDevicePreview()
const videoReady = ref(false)
let fallbackTimer = null

function markReady() {
  if (videoReady.value) return
  videoReady.value = true
  emit('sequence-ready')
}

function handleVideoReady() {
  markReady()
  if (fallbackTimer) {
    window.clearTimeout(fallbackTimer)
    fallbackTimer = null
  }
}

onMounted(() => {
  // Safety fallback in case video takes too long or autoplay is blocked
  fallbackTimer = window.setTimeout(() => {
    markReady()
  }, 1500)
})

onUnmounted(() => {
  if (fallbackTimer) {
    window.clearTimeout(fallbackTimer)
  }
})
</script>

<template>
  <section
    class="!mt-0 hero-fade-in w-full px-0 !mb-0"
    :class="{ 'hero-sequence-ready': videoReady }"
  >
    <div
      class="relative overflow-hidden bg-[#000A31] text-white flex flex-col items-center justify-start text-center rounded-none"
      :class="
        activeDevice === 'mobile'
          ? 'px-6 pt-12 pb-[506px]'
          : 'px-6 pt-12 pb-[506px] md:min-h-[740px] md:px-14 md:pt-[86px] md:pb-44'
      "
    >
      <!-- Mobile Background Video (Crossfade Loop) -->
      <CrossfadeVideo
        :src="mobileHeroVideo"
        :class="activeDevice === 'mobile' ? 'block' : 'block md:hidden'"
        @ready="handleVideoReady"
      />

      <!-- Desktop Background Video (Crossfade Loop) -->
      <CrossfadeVideo
        :src="desktopHeroVideo"
        :class="activeDevice === 'mobile' ? 'hidden' : 'hidden md:block'"
        @ready="handleVideoReady"
      />

      <!-- Subtle top dark scrim for text legibility -->
      <div
        class="pointer-events-none absolute inset-x-0 top-0 z-[2] h-56 bg-gradient-to-b from-[#000A31]/70 to-transparent"
      ></div>

      <!-- Bottom white fade into page -->
      <div
        class="pointer-events-none absolute inset-x-0 bottom-0 z-[2] h-32 md:h-48"
        style="
          background: linear-gradient(
            to top,
            #ffffff 0%,
            #ffffff 18%,
            rgba(255, 255, 255, 0.72) 55%,
            transparent 100%
          );
        "
      ></div>

      <!-- Intro Tagline: "Your Journey" fades in from bottom, "Starts Here" reveals, then fades out -->
      <div
        aria-hidden="true"
        class="pointer-events-none absolute inset-0 z-30 flex items-center justify-center px-5 hero-intro-overlay"
        :class="activeDevice === 'mobile' ? 'pb-[408px]' : 'pb-[408px] md:pb-8'"
      >
        <p
          class="font-poppins font-semibold text-center text-white select-none drop-shadow-[0_4px_24px_rgba(0,10,49,0.55)]"
          :class="
            activeDevice === 'mobile'
              ? 'text-[22px] leading-snug'
              : 'text-[22px] leading-snug sm:text-[38px] md:text-[56px] md:leading-[1.15]'
          "
        >
          <span class="inline-block hero-journey-in">Your Journey</span>
          <span
            class="inline-block hero-starts-in"
            :class="activeDevice === 'mobile' ? 'ml-1.5' : 'ml-1.5 md:ml-3.5'"
          >
            Starts Here
          </span>
        </p>
      </div>

      <!-- Background Supergroup Symbol (fades in after intro, then settles statically at 40% opacity) -->
      <div
        aria-hidden="true"
        class="pointer-events-none absolute inset-x-0 top-4 z-[5] flex items-center justify-center hero-symbol-intro"
        :class="activeDevice === 'mobile' ? '' : 'md:top-[42px]'"
      >
        <img
          :src="supergroupSymbol"
          alt=""
          class="h-32 w-auto object-contain"
          :class="activeDevice === 'mobile' ? '' : 'md:h-52'"
        />
      </div>

      <!-- Hero Copy (fades in from small to big) -->
      <div class="relative z-10 flex flex-col items-center hero-copy-reveal">
        <div class="inline-flex flex-col items-end">
          <div class="relative inline-block">
            <h1
              class="relative z-10 font-poppins font-semibold bg-clip-text text-transparent select-none pb-2 text-[56px] leading-[54px]"
              :class="
                activeDevice === 'mobile'
                  ? ''
                  : 'md:text-[92px] md:leading-[96px] md:pb-2'
              "
              style="
                background-image: linear-gradient(180deg, #ffffff 0%, rgba(255, 255, 255, 0.88) 48%, rgba(255, 255, 255, 0.25) 100%);
              "
            >
              supergroup
            </h1>

            <!-- Sunflare shine on top-right of the letter "p" in "supergroup" -->
            <div
              aria-hidden="true"
              class="pointer-events-none absolute top-[12px] -right-[1px] z-20 w-0 h-0 flex items-center justify-center"
              :class="activeDevice === 'mobile' ? '' : 'md:top-[22px] md:-right-[2px]'"
            >
              <div class="w-24 h-24 shrink-0 flex items-center justify-center sunflare-shine">
              <!-- Outer atmospheric halo -->
              <span
                class="absolute inset-0 rounded-full"
                style="
                  background: radial-gradient(
                    circle,
                    rgba(255, 255, 255, 0.9) 0%,
                    rgba(165, 226, 255, 0.55) 24%,
                    rgba(47, 166, 243, 0.22) 48%,
                    transparent 72%
                  );
                  filter: blur(3px);
                "
              ></span>
              <!-- Horizontal anamorphic flare streak -->
              <span
                class="absolute w-28 h-[2px]"
                style="
                  background: linear-gradient(90deg, transparent 0%, rgba(255, 255, 255, 0.95) 50%, transparent 100%);
                  filter: blur(0.5px);
                "
              ></span>
              <!-- Vertical flare ray -->
              <span
                class="absolute h-16 w-[1.5px]"
                style="
                  background: linear-gradient(180deg, transparent 0%, rgba(255, 255, 255, 0.85) 50%, transparent 100%);
                  filter: blur(0.5px);
                "
              ></span>
              <!-- Diagonal flare ray -->
              <span
                class="absolute w-14 h-[1px] rotate-45"
                style="
                  background: linear-gradient(90deg, transparent 0%, rgba(255, 255, 255, 0.75) 50%, transparent 100%);
                "
              ></span>
              <!-- Bright sunflare core -->
              <span
                class="relative w-2 h-2 rounded-full bg-white/80"
                style="box-shadow: 0 0 10px 3px rgba(255, 255, 255, 0.65), 0 0 20px 6px rgba(125, 211, 252, 0.45);"
              ></span>
              </div>
            </div>
          </div>

          <p
            class="font-poppins font-light -mt-1 text-[24px] leading-[1.2] text-white"
            :class="
              activeDevice === 'mobile'
                ? ''
                : 'md:text-[36px] md:leading-[1.15] md:-mt-2'
            "
          >
            dealerships
          </p>
        </div>
      </div>

      <!-- Desktop Search & Filter Slot (50px below Hero Copy) -->
      <div
        v-if="$slots.default"
        class="relative z-20 w-full mt-[50px] hero-filter-reveal"
        :class="activeDevice === 'mobile' ? 'hidden' : 'hidden md:block'"
      >
        <slot />
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero-welcome-mobile {
  font-family: var(--font-guester);
  font-size: 20px;
  line-height: 1.2;
}

@media (min-width: 768px) {
  .hero-welcome-mobile.md\:font-poppins {
    font-family: var(--font-poppins), 'Poppins', sans-serif;
    font-size: 36px;
    line-height: 1.2;
  }
}

.hero-fade-in {
  animation: heroFadeIn 0.6s ease-out both;
}

.hero-journey-in,
.hero-starts-in,
.hero-symbol-intro,
.hero-copy-reveal,
.hero-filter-reveal,
.sunflare-shine {
  opacity: 0;
}

.hero-sequence-ready .hero-intro-overlay {
  animation: heroIntroOut 0.7s cubic-bezier(0.4, 0, 0.2, 1) 2.3s forwards;
}

.hero-sequence-ready .hero-journey-in {
  animation: journeyFadeUp 1s cubic-bezier(0.16, 1, 0.3, 1) 0.15s both;
}

.hero-sequence-ready .hero-starts-in {
  animation: startsHereReveal 0.95s cubic-bezier(0.16, 1, 0.3, 1) 0.75s both;
}

.hero-sequence-ready .hero-symbol-intro {
  animation: symbolIntro 1.6s cubic-bezier(0.16, 1, 0.3, 1) 2.7s both;
}

.hero-sequence-ready .hero-copy-reveal {
  animation: heroCopyReveal 0.9s cubic-bezier(0.16, 1, 0.3, 1) 3.6s both;
}

.hero-sequence-ready .hero-filter-reveal {
  animation: heroFilterReveal 0.8s cubic-bezier(0.16, 1, 0.3, 1) 3.85s both;
}

.hero-sequence-ready .sunflare-shine {
  animation:
    sunflareAppear 0.9s ease-out 4.25s both,
    sunflarePulse 3.6s ease-in-out 5.15s infinite;
}

@keyframes journeyFadeUp {
  from {
    opacity: 0;
    transform: translateY(18px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes startsHereReveal {
  from {
    opacity: 0;
    transform: translateY(8px);
    filter: blur(4px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
    filter: blur(0);
  }
}

@keyframes heroIntroOut {
  from {
    opacity: 1;
    transform: translateY(0);
  }
  to {
    opacity: 0;
    transform: translateY(-6px);
    visibility: hidden;
  }
}

@keyframes heroFilterReveal {
  from {
    opacity: 0;
    transform: translateY(12px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes heroFadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes symbolIntro {
  0% {
    opacity: 0;
    transform: scale(0.85);
  }
  30% {
    opacity: 1;
    transform: scale(1);
  }
  65% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0.4;
    transform: scale(1);
  }
}

@keyframes heroCopyReveal {
  from {
    opacity: 0;
    transform: scale(0.82);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes sunflareAppear {
  from {
    opacity: 0;
    transform: scale(0.5);
  }
  to {
    opacity: 0.7;
    transform: scale(1);
  }
}

@keyframes sunflarePulse {
  0%,
  100% {
    opacity: 0.4;
    transform: scale(0.95) rotate(0deg);
  }
  50% {
    opacity: 0.7;
    transform: scale(1.06) rotate(6deg);
  }
}
</style>
