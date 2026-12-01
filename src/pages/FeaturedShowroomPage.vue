<script setup>
import { computed } from 'vue'
import { useDevicePreview } from '../composables/useDevicePreview.js'
import { useStockFeed } from '../composables/useStockFeed.js'
import VehicleCard from '../components/vehicle/VehicleCard.vue'
import SupergroupDivider from '../components/common/SupergroupDivider.vue'

const { activeDevice } = useDevicePreview()
const { stockVehicles, isLoading } = useStockFeed()

const featuredVehicles = computed(() => {
  const scored = [...stockVehicles.value]
    .filter((v) => v.priceValue > 0 && v.images?.length > 0)
    .sort((a, b) => {
      // Prioritize newest year, lowest mileage, and rich photo galleries
      if (b.year !== a.year) return b.year - a.year
      if (a.mileageValue !== b.mileageValue) return a.mileageValue - b.mileageValue
      return (b.images?.length || 0) - (a.images?.length || 0)
    })
    .slice(0, 50)

  // Present the 50 selected vehicles from lowest to highest price
  return scored.sort((a, b) => a.priceValue - b.priceValue)
})
</script>

<template>
  <div
    class="mx-auto max-w-[1600px] pt-6 pb-12 space-y-0"
    :class="activeDevice === 'mobile' ? 'px-[10px]' : 'px-[10px] md:px-10'"
  >
    <!-- Featured Showroom Header -->
    <section
      class="!my-0 mx-auto text-center"
      :class="activeDevice === 'mobile' ? 'max-w-md pt-2 pb-2' : 'max-w-md md:max-w-[1000px] md:pt-8 md:pb-2'"
    >
      <div class="inline-flex items-center gap-2 rounded-full bg-[#E5EFF8] px-4 py-1.5 text-xs font-semibold text-[#0072BC] mb-3">
        <span>Supergroup Hand-Picked Selection</span>
      </div>
      <h1
        class="font-poppins font-medium text-[#0072BC] mb-2 text-[32px] leading-tight"
        :class="activeDevice === 'mobile' ? '' : 'md:text-[48px] md:leading-[64px]'"
      >
        Featured Showroom
      </h1>
      <p
        class="text-base md:text-lg text-neutral-700 leading-relaxed mb-6"
        style="color: #404040;"
      >
        Explore <strong class="font-semibold text-neutral-900">{{ featuredVehicles.length }}</strong> of the best quality vehicles selected by Supergroup Dealerships
      </p>

      <div class="flex items-center justify-center gap-3 flex-wrap">
        <a
          href="#showroom"
          class="inline-flex items-center justify-center rounded-full py-2.5 px-6 text-xs md:text-sm font-medium text-white bg-gradient-to-r from-[#0072BC] to-[#2FA6F3] shadow-sm hover:opacity-95 transition-opacity"
        >
          Browse Full Showroom
        </a>
      </div>
    </section>

    <SupergroupDivider class="!px-0 !py-[40px]" />

    <!-- Featured 50 Vehicle Grid -->
    <section
      class="!my-0 !pt-0 mx-auto"
      :class="activeDevice === 'mobile' ? 'max-w-md space-y-5' : 'max-w-md md:max-w-none space-y-5'"
    >
      <div class="flex items-center justify-between gap-2 text-xs text-neutral-700 px-1">
        <div class="inline-flex items-center gap-2">
          <span>Showing</span>
          <span class="font-medium text-[#0072BC]">
            {{ featuredVehicles.length }} Featured Vehicles
          </span>
          <span
            v-if="isLoading"
            class="inline-flex items-center gap-1.5 text-[11px] text-neutral-500"
          >
            <span class="w-2 h-2 rounded-full bg-[#2FA6F3] animate-pulse"></span>
            Loading live stock...
          </span>
        </div>
      </div>

      <div
        :class="
          activeDevice === 'mobile'
            ? 'space-y-5'
            : 'grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6 items-start'
        "
      >
        <VehicleCard
          v-for="vehicle in featuredVehicles"
          :key="vehicle.id"
          :vehicle="vehicle"
        />
      </div>
    </section>
  </div>
</template>
