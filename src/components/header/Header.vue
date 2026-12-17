<script setup>
import { ref } from 'vue'
import { useDevicePreview } from '../../composables/useDevicePreview.js'
import { useWishlist } from '../../composables/useWishlist.js'
import { useChromeTheme } from '../../composables/useChromeTheme.js'
import mobileLogo from '../../images/supergroup-dealerships-mobile-logo.webp'
import desktopLogo from '../../images/supergroup-dealerships-desktop-logo.webp'
import showroomMobileIcon from '../../images/supergroup-dealerships-showroom-mobile-icon.svg'
import burgerMenuIcon from '../../images/burger-menu-icon.svg'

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
  // { label: 'EXPLORE CHARGING STATION', href: null, isChargingStation: true },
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
            <svg
              v-if="false && item.isChargingStation"
              aria-hidden="true"
              class="w-[22px] h-[21px] shrink-0 text-white transition-all duration-200 group-hover:text-[#79B12C] group-hover:drop-shadow-[0_0_10px_rgba(121,177,44,0.6)]"
              viewBox="0 0 25 24"
              fill="currentColor"
              xmlns="http://www.w3.org/2000/svg"
            >
              <path
                d="M21.9705 6.03581L21.9809 3.69765C21.9826 3.35971 22.2958 3.08695 22.5692 3.03377C22.8427 2.98059 23.4042 3.08867 23.4129 3.49609L23.463 5.90458C23.958 6.29999 24.6121 5.61896 24.9894 6.58647C24.9894 7.25978 25.0231 7.9717 24.9703 8.66388C24.8544 10.1718 23.8239 11.3649 22.4126 11.84L22.3642 17.8784C22.3503 19.5518 21.1043 20.8642 19.4794 21.0194C17.4157 21.2167 15.7847 19.6368 15.9257 17.5919C15.988 16.687 15.5078 15.8851 14.4565 15.7933L14.4539 21.8214C14.8943 22.1139 15.1799 22.4998 15.1444 22.9767C15.1176 23.3361 14.8191 23.9983 14.2999 23.9983L0.87447 24C0.383865 24 0.071505 23.3721 0.0135323 23.0342C-0.0738594 22.5247 0.272246 22.0521 0.756794 21.8154L0.821689 2.63236C0.82688 1.20425 2.30042 0.024874 3.60611 0.0214431L11.5986 0C13.1396 0.145813 14.4037 1.37922 14.4107 2.99861L14.4557 13.4963C16.7867 13.5735 18.3839 15.5085 18.172 17.7558C18.1235 18.2695 18.5959 18.6847 19.0095 18.7439C19.4785 18.8108 20.066 18.4986 20.0669 17.9273L20.0781 11.8606C18.9394 11.4738 17.9254 10.5457 17.6052 9.39552C17.3655 8.53179 17.2626 7.27437 17.5187 6.38834C17.5948 6.1233 18.0032 6.03924 18.2325 6.02895L18.9317 5.99893L18.9585 3.62989C18.9628 3.24048 19.4742 2.99518 19.7493 3.01147C20.1127 3.03292 20.4623 3.30824 20.4692 3.74568L20.5064 6.01866L21.9696 6.03581H21.9705ZM6.54281 12.5434L10.735 8.94264C10.9557 8.75308 11.1356 8.56009 11.1296 8.29935C11.1244 8.08406 10.9626 7.68093 10.7099 7.67492L8.61945 7.62346L9.5747 4.60427C9.65603 4.34781 9.64998 4.11965 9.46221 3.93095C9.34194 3.81001 8.95171 3.74311 8.80375 3.87005L4.49733 7.57028C4.28447 7.75383 4.0846 7.9614 4.05518 8.20585C4.03182 8.39884 4.21352 8.85858 4.44109 8.86545L6.53416 8.92892L5.52094 12.214C5.46729 12.3873 5.74417 12.6643 5.89819 12.7175C6.06951 12.7775 6.3438 12.7149 6.54368 12.5434H6.54281Z"
              />
            </svg>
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
