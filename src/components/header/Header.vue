<script setup>
import { ref } from 'vue'
import { useDevicePreview } from '../../composables/useDevicePreview.js'
import { useWishlist } from '../../composables/useWishlist.js'
import { useChromeTheme } from '../../composables/useChromeTheme.js'
import mobileLogo from '../../images/supergroup-dealerships-mobile-logo.webp'
import desktopLogo from '../../images/supergroup-dealerships-desktop-logo.webp'
import showroomMobileIcon from '../../images/supergroup-dealerships-showroom-mobile-icon.svg'
import burgerMenuIcon from '../../images/burger-menu-icon.svg'
import chargingStationIcon from '../../images/supergroup-dealerships-charging-station-icon.svg'

const { activeDevice, setDevice, isLocal } = useDevicePreview()
const { wishlistCount } = useWishlist()
const {
  chromeBg: navBg,
  onTouchStart: onNavTouchStart,
  onTouchEnd: onNavTouchEnd,
  onMouseDown: onNavMouseDown,
  onMouseUp: onNavMouseUp,
} = useChromeTheme()

defineProps({
  sticky: {
    type: Boolean,
    default: true,
  },
  isShowroom: {
    type: Boolean,
    default: false,
  },
  isVehicleDetail: {
    type: Boolean,
    default: false,
  },
})

const mobileMenuOpen = ref(false)

const navItems = [
  { label: 'OUR DEALERS', href: null },
  { label: 'NEW', href: '#showroom?condition=New' },
  { label: 'SHOWROOM', href: '#showroom' },
  { label: 'FLEET', href: null },
  { label: 'SELL', href: null },
  { label: 'FINANCE', href: null },
  { label: 'ABOUT US', href: null },
  { label: 'CAREERS', href: null },
  { label: 'CONTACT US', href: null },
  { label: 'EXPLORE CHARGING STATION', href: null, isChargingStation: true },
]

const deviceModes = [
  { id: 'auto', label: 'Auto' },
  { id: 'desktop', label: 'Desktop' },
  { id: 'tablet', label: 'Tablet' },
  { id: 'mobile', label: 'Mobile' },
]

function closeMenus() {
  mobileMenuOpen.value = false
}
</script>

<template>
  <header class="z-50 shrink-0" :class="sticky ? 'sticky top-0' : 'relative'">
    <div
      class="w-full max-w-full overflow-x-auto overflow-y-hidden bg-white"
      :class="activeDevice === 'mobile' ? 'md:rounded-t-[55px]' : ''"
      style="scrollbar-width: none;"
    >
      <iframe
        _ngcontent-c5=""
        class="block h-[22px] border-0"
        :class="activeDevice === 'mobile' ? 'w-[620px]' : 'w-[620px] md:w-full'"
        src="https://irhosted.profiledata.co.za/supergroup/2018_feeds/t02_intraday.htm"
        style="background-color: #ffffff;"
        frameborder="0"
        scrolling="no"
      ></iframe>
    </div>
    <div
      class="mx-auto h-20 border border-white/10 shadow-2xl px-5 flex items-center justify-between gap-4 relative transition-colors duration-200"
      :class="activeDevice === 'mobile' ? '' : 'lg:h-24 md:px-10'"
      :style="{ backgroundColor: navBg }"
      @touchstart.passive="onNavTouchStart"
      @touchend.passive="onNavTouchEnd"
      @mousedown="onNavMouseDown"
      @mouseup="onNavMouseUp"
    >
      <!-- Mobile Menu Button (Left on mobile) -->
      <button
        type="button"
        class="p-2 rounded-full text-neutral-300 hover:text-white hover:bg-white/10 transition-colors cursor-pointer shrink-0"
        :class="activeDevice === 'mobile' ? 'inline-flex' : 'inline-flex md:hidden'"
        aria-label="Toggle menu"
        @click="mobileMenuOpen = !mobileMenuOpen"
      >
        <img
          v-if="!mobileMenuOpen"
          :src="burgerMenuIcon"
          alt=""
          class="w-[27px] h-[20px]"
        />
        <svg
          v-else
          class="w-6 h-6"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
          stroke-width="2"
        >
          <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>

      <!-- Brand Logo (Centered on mobile, Left on desktop) -->
      <a
        href="#"
        class="flex items-center shrink-0"
        :class="
          activeDevice === 'mobile'
            ? 'mx-auto'
            : 'mx-auto md:mx-0'
        "
        aria-label="Supergroup Dealerships Home"
        @click="closeMenus"
      >
        <img
          :src="mobileLogo"
          alt="Supergroup Dealerships"
          class="h-16 w-auto"
          :class="activeDevice === 'mobile' ? 'block' : 'block md:hidden'"
        />
        <img
          :src="desktopLogo"
          alt="Supergroup Dealerships"
          class="h-[61px] lg:h-[74px] w-auto"
          :class="activeDevice === 'mobile' ? 'hidden' : 'hidden md:block'"
        />
      </a>

      <!-- Mobile Showroom / Wishlist Icon(s) (Right on mobile) -->
      <div
        class="items-center gap-1 shrink-0"
        :class="activeDevice === 'mobile' ? 'inline-flex' : 'inline-flex md:hidden'"
      >
        <a
          href="#wishlist"
          aria-label="Wishlist"
          class="relative p-2 rounded-full text-white hover:bg-white/10 transition-colors shrink-0 cursor-pointer inline-flex"
          @click="closeMenus"
        >
          <svg
            class="w-6 h-6"
            :class="wishlistCount > 0 ? 'fill-[#D92D20] stroke-[#D92D20]' : 'fill-none stroke-white'"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M12 21s-6.7-4.35-9.2-8.1C.8 9.9 2.3 5.5 6.4 4.8c2.2-.38 4.2.58 5.6 2.15 1.4-1.57 3.4-2.53 5.6-2.15 4.1.7 5.6 5.1 3.6 8.1C18.7 16.65 12 21 12 21z"
            />
          </svg>
          <span
            v-if="wishlistCount > 0"
            class="absolute -top-0.5 -right-0.5 min-w-[18px] h-[18px] px-1 rounded-full bg-[#D92D20] text-white text-[10px] font-semibold flex items-center justify-center leading-none"
          >
            {{ wishlistCount }}
          </span>
        </a>

        <a
          v-if="!isShowroom"
          href="#showroom"
          class="p-2 rounded-full hover:bg-white/10 transition-colors shrink-0 inline-flex"
          aria-label="Showrooms"
          @click="closeMenus"
        >
          <img :src="showroomMobileIcon" alt="Showrooms" class="w-[27px] h-[24px]" />
        </a>
      </div>

      <!-- Desktop Navigation -->
      <nav
        class="items-center gap-5 xl:gap-6 text-base font-medium tracking-wide uppercase text-neutral-300 overflow-x-auto"
        :class="activeDevice === 'mobile' ? 'hidden' : 'hidden md:flex'"
        style="scrollbar-width: none;"
      >
        <template v-for="item in navItems" :key="item.label">
          <a
            v-if="item.href"
            :href="item.href"
            class="text-neutral-200 hover:text-white transition-colors whitespace-nowrap"
            @click="closeMenus"
          >
            {{ item.label }}
          </a>
          <span
            v-else
            class="group inline-flex items-center gap-2 text-neutral-300 transition-colors select-none whitespace-nowrap"
            :class="item.isChargingStation ? 'cursor-pointer hover:text-white' : 'cursor-default'"
          >
            <span>{{ item.label }}</span>
            <span
              v-if="item.isChargingStation"
              class="inline-flex items-center justify-center shrink-0 transition-[filter] duration-200 group-hover:drop-shadow-[0_0_10px_rgba(121,177,44,0.6)]"
            >
              <span
                aria-hidden="true"
                class="block w-[22px] h-[21px] bg-white transition-colors duration-200 group-hover:bg-[#79B12C]"
                :style="{
                  maskImage: `url(${chargingStationIcon})`,
                  WebkitMaskImage: `url(${chargingStationIcon})`,
                  maskRepeat: 'no-repeat',
                  WebkitMaskRepeat: 'no-repeat',
                  maskSize: 'contain',
                  WebkitMaskSize: 'contain',
                  maskPosition: 'center',
                  WebkitMaskPosition: 'center',
                }"
              ></span>
            </span>
          </span>
        </template>
      </nav>

      <!-- Right Controls: Desktop Wishlist + Showroom Icon + Local Device Switcher -->
      <div
        class="items-center gap-2 shrink-0"
        :class="activeDevice === 'mobile' ? 'hidden' : 'hidden md:flex'"
      >
        <a
          href="#wishlist"
          aria-label="Wishlist"
          class="relative p-2 rounded-full text-white hover:bg-white/10 transition-colors shrink-0 cursor-pointer inline-flex"
          @click="closeMenus"
        >
          <svg
            class="w-6 h-6"
            :class="wishlistCount > 0 ? 'fill-[#D92D20] stroke-[#D92D20]' : 'fill-none stroke-white'"
            stroke-width="2"
            viewBox="0 0 24 24"
          >
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              d="M12 21s-6.7-4.35-9.2-8.1C.8 9.9 2.3 5.5 6.4 4.8c2.2-.38 4.2.58 5.6 2.15 1.4-1.57 3.4-2.53 5.6-2.15 4.1.7 5.6 5.1 3.6 8.1C18.7 16.65 12 21 12 21z"
            />
          </svg>
          <span
            v-if="wishlistCount > 0"
            class="absolute -top-0.5 -right-0.5 min-w-[18px] h-[18px] px-1 rounded-full bg-[#D92D20] text-white text-[10px] font-semibold flex items-center justify-center leading-none"
          >
            {{ wishlistCount }}
          </span>
        </a>

        <a
          v-if="!isShowroom"
          href="#showroom"
          class="p-2 rounded-full hover:bg-white/10 transition-colors shrink-0 inline-flex"
          aria-label="Showrooms"
          @click="closeMenus"
        >
          <img :src="showroomMobileIcon" alt="Showrooms" class="w-[27px] h-[24px]" />
        </a>

        <!-- Local-only Device Preview Switcher -->
        <div
          v-if="isLocal"
          class="hidden lg:flex items-center gap-1 bg-white/10 rounded-full p-1"
          title="Local device preview"
        >
          <button
            v-for="mode in deviceModes"
            :key="mode.id"
            type="button"
            class="px-2.5 py-1 rounded-full text-xs font-medium transition-colors cursor-pointer"
            :class="
              activeDevice === mode.id
                ? 'bg-[#00A5C5] text-white'
                : 'text-neutral-300 hover:text-white'
            "
            @click="setDevice(mode.id)"
          >
            {{ mode.label }}
          </button>
        </div>
      </div>
    </div>

    <!-- Mobile Navigation Drawer (overlays body without pushing content down) -->
    <div
      v-if="mobileMenuOpen"
      class="absolute left-0 right-0 top-full z-50 border-t border-white/10 shadow-2xl p-6 text-neutral-300 space-y-4 max-h-[calc(100vh-110px)] overflow-y-auto transition-colors duration-200"
      :class="activeDevice === 'mobile' ? 'block' : 'block md:hidden'"
      :style="{ backgroundColor: navBg }"
    >
      <nav class="flex flex-col gap-1">
        <template v-for="item in navItems" :key="item.label">
          <a
            v-if="item.href"
            :href="item.href"
            class="block py-2 text-sm font-medium tracking-wide uppercase text-white hover:text-[#2FA6F3] transition-colors"
            @click="closeMenus"
          >
            {{ item.label }}
          </a>
          <span
            v-else
            class="block py-2 text-sm font-medium tracking-wide uppercase text-neutral-400 cursor-default select-none"
          >
            {{ item.label }}
          </span>
        </template>
      </nav>

      <div v-if="isLocal" class="border-t border-white/10 pt-3">
        <div class="text-xs uppercase tracking-wider text-neutral-500 mb-2">Device Preview</div>
        <div class="flex flex-wrap gap-1.5">
          <button
            v-for="mode in deviceModes"
            :key="mode.id"
            type="button"
            class="px-3 py-1 rounded-full text-xs font-medium cursor-pointer"
            :class="
              activeDevice === mode.id
                ? 'bg-[#00A5C5] text-white'
                : 'bg-white/10 text-neutral-300'
            "
            @click="setDevice(mode.id)"
          >
            {{ mode.label }}
          </button>
        </div>
      </div>
    </div>
  </header>
</template>
