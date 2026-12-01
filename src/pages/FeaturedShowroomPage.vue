<script setup>
import { ref, computed, watch } from 'vue'
import { useDevicePreview } from '../composables/useDevicePreview.js'
import { useStockFeed } from '../composables/useStockFeed.js'
import filterIcon from '../images/filter-icon.svg'
import VehicleCard from '../components/vehicle/VehicleCard.vue'
import SupergroupDivider from '../components/common/SupergroupDivider.vue'

const { activeDevice } = useDevicePreview()
const { stockVehicles, isLoading } = useStockFeed()

const query = ref('')
const selectedMake = ref('')
const selectedModel = ref('')
const selectedCondition = ref('')
const selectedMinPrice = ref('')
const selectedMaxPrice = ref('')
const selectedMinYear = ref('')
const selectedMaxYear = ref('')
const selectedMaxMileage = ref('')
const selectedTransmission = ref('')
const selectedFuel = ref('')
const sortBy = ref('price-asc')

const sortOptions = [
  { value: 'price-asc', label: 'Price - Low to High' },
  { value: 'price-desc', label: 'Price - High to Low' },
  { value: 'mileage-asc', label: 'Mileage - Low to High' },
]

const sortLabel = computed(
  () => sortOptions.find((opt) => opt.value === sortBy.value)?.label ?? 'Price - Low to High',
)

const conditions = ['New', 'Used']
const transmissions = ['Automatic', 'Manual']
const fuelTypes = ['Petrol', 'Diesel', 'Hybrid', 'Electric']

const minPriceOptions = [
  { label: 'R 150,000', value: 150000 },
  { label: 'R 250,000', value: 250000 },
  { label: 'R 350,000', value: 350000 },
  { label: 'R 500,000', value: 500000 },
  { label: 'R 750,000', value: 750000 },
]
const maxPriceOptions = [
  { label: 'R 300,000', value: 300000 },
  { label: 'R 450,000', value: 450000 },
  { label: 'R 600,000', value: 600000 },
  { label: 'R 850,000', value: 850000 },
  { label: 'R 1,200,000+', value: 1200000 },
]
const mileageOptions = [
  { label: 'Up to 10,000 km', value: 10000 },
  { label: 'Up to 25,000 km', value: 25000 },
  { label: 'Up to 50,000 km', value: 50000 },
  { label: 'Up to 100,000 km', value: 100000 },
  { label: 'Up to 150,000 km', value: 150000 },
]

const openSidebarGroups = ref({
  makeModel: true,
  condition: false,
  price: false,
  year: false,
  mileage: false,
  transmission: false,
  fuel: false,
})

function toggleSidebarGroup(key) {
  openSidebarGroups.value[key] = !openSidebarGroups.value[key]
}

const featuredVehicles = computed(() => {
  const scored = [...stockVehicles.value]
    .filter((v) => v.priceValue > 0 && v.images?.length > 0)
    .sort((a, b) => {
      if (b.year !== a.year) return b.year - a.year
      if (a.mileageValue !== b.mileageValue) return a.mileageValue - b.mileageValue
      return (b.images?.length || 0) - (a.images?.length || 0)
    })
    .slice(0, 50)

  return scored.sort((a, b) => a.priceValue - b.priceValue)
})

const modelsByMake = computed(() => {
  const map = {}
  for (const v of featuredVehicles.value) {
    if (!v.make) continue
    if (!map[v.make]) map[v.make] = new Set()
    if (v.model) map[v.make].add(v.model)
  }
  const result = {}
  for (const [make, set] of Object.entries(map)) {
    result[make] = Array.from(set).sort((a, b) => a.localeCompare(b))
  }
  return result
})

const makeCounts = computed(() => {
  const counts = {}
  for (const v of featuredVehicles.value) {
    if (!v.make) continue
    counts[v.make] = (counts[v.make] || 0) + 1
  }
  return counts
})

const makes = computed(() => Object.keys(modelsByMake.value).sort((a, b) => a.localeCompare(b)))
const availableModels = computed(() => (selectedMake.value ? modelsByMake.value[selectedMake.value] || [] : []))
const years = computed(() => {
  const set = new Set(featuredVehicles.value.map((v) => v.year).filter(Boolean))
  return Array.from(set).sort((a, b) => b - a)
})

watch(selectedMake, () => {
  if (!availableModels.value.includes(selectedModel.value)) {
    selectedModel.value = ''
  }
})

const filteredFeaturedVehicles = computed(() => {
  const q = query.value.trim().toLowerCase()
  const list = featuredVehicles.value.filter((v) => {
    if (selectedMake.value && v.make !== selectedMake.value) return false
    if (selectedModel.value && v.model !== selectedModel.value) return false
    if (selectedMinYear.value && v.year < Number(selectedMinYear.value)) return false
    if (selectedMaxYear.value && v.year > Number(selectedMaxYear.value)) return false
    if (selectedMinPrice.value && v.priceValue < Number(selectedMinPrice.value)) return false
    if (selectedMaxPrice.value && v.priceValue > Number(selectedMaxPrice.value)) return false
    if (selectedMaxMileage.value && v.mileageValue > Number(selectedMaxMileage.value)) return false
    if (selectedCondition.value && v.condition !== selectedCondition.value) return false
    if (selectedTransmission.value && v.transmission !== selectedTransmission.value) return false
    if (selectedFuel.value && v.fuelType !== selectedFuel.value) return false
    if (q && !`${v.name} ${v.trim} ${v.fuelType} ${v.bodyType}`.toLowerCase().includes(q)) return false
    return true
  })

  if (sortBy.value === 'price-asc') {
    return [...list].sort((a, b) => a.priceValue - b.priceValue)
  }
  if (sortBy.value === 'price-desc') {
    return [...list].sort((a, b) => b.priceValue - a.priceValue)
  }
  if (sortBy.value === 'mileage-asc') {
    return [...list].sort((a, b) => a.mileageValue - b.mileageValue)
  }
  return list
})

const activeFilterCount = computed(() => {
  return [
    query.value.trim(),
    selectedMake.value,
    selectedModel.value,
    selectedCondition.value,
    selectedMinPrice.value,
    selectedMaxPrice.value,
    selectedMinYear.value,
    selectedMaxYear.value,
    selectedMaxMileage.value,
    selectedTransmission.value,
    selectedFuel.value,
  ].filter(Boolean).length
})

const resultsSectionRef = ref(null)

function applySidebarFilters() {
  resultsSectionRef.value?.scrollIntoView({ behavior: 'smooth', block: 'start' })
}

function resetFilters() {
  query.value = ''
  selectedMake.value = ''
  selectedModel.value = ''
  selectedCondition.value = ''
  selectedMinPrice.value = ''
  selectedMaxPrice.value = ''
  selectedMinYear.value = ''
  selectedMaxYear.value = ''
  selectedMaxMileage.value = ''
  selectedTransmission.value = ''
  selectedFuel.value = ''
  sortBy.value = 'price-asc'
}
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

    <!-- Featured Stock Results with Left Search & Filter Sidebar -->
    <section
      ref="resultsSectionRef"
      class="!my-0 !pt-0 mx-auto"
      :class="
        activeDevice === 'mobile'
          ? 'max-w-md space-y-5'
          : 'max-w-md md:max-w-none lg:grid lg:grid-cols-[276px_1fr] lg:gap-8 lg:items-start'
      "
    >
      <!-- Left Search & Filter Sidebar -->
      <aside
        class="rounded-[24px] border border-[#2FA6F3]/60 bg-white p-5 shadow-[0_8px_28px_rgba(0,114,188,0.08)]"
        :class="activeDevice === 'mobile' ? '' : 'lg:sticky lg:top-[132px]'"
      >
        <div class="flex items-center justify-between pb-3 border-b border-neutral-100">
          <div class="inline-flex items-center gap-2 text-sm font-semibold text-[#004A87]">
            <img :src="filterIcon" alt="" class="w-4 h-3" />
            <span>Filters</span>
            <span
              v-if="activeFilterCount > 0"
              class="inline-flex items-center justify-center min-w-[20px] h-5 px-1.5 rounded-full bg-[#0072BC] text-[10px] font-semibold text-white"
            >
              {{ activeFilterCount }}
            </span>
          </div>
          <button
            type="button"
            class="text-xs font-medium text-[#0072BC] hover:underline cursor-pointer"
            @click="resetFilters"
          >
            Clear All
          </button>
        </div>

        <!-- Search Input inside Filter Sidebar -->
        <div class="py-3 border-b border-neutral-100">
          <input
            v-model="query"
            type="search"
            placeholder="Search featured stock..."
            aria-label="Search featured vehicles"
            class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-3 py-2 text-xs text-neutral-800 placeholder:text-neutral-500 focus:outline-none focus:border-[#0072BC]"
          />
        </div>

        <div class="divide-y divide-neutral-100">
          <!-- Make & Model -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('makeModel')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Make &amp; Model</span>
                <span v-if="selectedMake || selectedModel" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.makeModel }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.makeModel" class="mt-3 space-y-2">
              <select
                v-model="selectedMake"
                aria-label="Filter by Make"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-3 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC]"
              >
                <option value="">All Makes</option>
                <option v-for="make in makes" :key="make" :value="make">
                  {{ make }} ({{ makeCounts[make] || 0 }})
                </option>
              </select>
              <select
                v-model="selectedModel"
                aria-label="Filter by Model"
                :disabled="!selectedMake"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-3 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC] disabled:opacity-60 disabled:cursor-not-allowed"
              >
                <option value="">{{ selectedMake ? 'All Models' : 'Select make first' }}</option>
                <option v-for="model in availableModels" :key="model" :value="model">{{ model }}</option>
              </select>
            </div>
          </div>

          <!-- Vehicle Type -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('condition')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Vehicle Type</span>
                <span v-if="selectedCondition" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.condition }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.condition" class="mt-3 flex flex-wrap gap-1.5">
              <button
                v-for="cond in conditions"
                :key="cond"
                type="button"
                class="rounded-full px-3 py-1 text-xs font-medium border transition-colors cursor-pointer"
                :class="
                  selectedCondition === cond
                    ? 'bg-[#0072BC] border-[#0072BC] text-white'
                    : 'bg-white border-neutral-200 text-neutral-700 hover:border-[#0072BC]'
                "
                @click="selectedCondition = selectedCondition === cond ? '' : cond"
              >
                {{ cond }}
              </button>
            </div>
          </div>

          <!-- Price Range -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('price')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Price Range</span>
                <span v-if="selectedMinPrice || selectedMaxPrice" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.price }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.price" class="mt-3 grid grid-cols-2 gap-2">
              <select
                v-model="selectedMinPrice"
                aria-label="Sidebar Min Price"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-2.5 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC]"
              >
                <option value="">Min</option>
                <option v-for="p in minPriceOptions" :key="p.value" :value="p.value">{{ p.label }}</option>
              </select>
              <select
                v-model="selectedMaxPrice"
                aria-label="Sidebar Max Price"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-2.5 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC]"
              >
                <option value="">Max</option>
                <option v-for="p in maxPriceOptions" :key="p.value" :value="p.value">{{ p.label }}</option>
              </select>
            </div>
          </div>

          <!-- Year Range -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('year')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Year Range</span>
                <span v-if="selectedMinYear || selectedMaxYear" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.year }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.year" class="mt-3 grid grid-cols-2 gap-2">
              <select
                v-model="selectedMinYear"
                aria-label="Sidebar Min Year"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-2.5 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC]"
              >
                <option value="">From</option>
                <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
              </select>
              <select
                v-model="selectedMaxYear"
                aria-label="Sidebar Max Year"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-2.5 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC]"
              >
                <option value="">To</option>
                <option v-for="y in years" :key="y" :value="y">{{ y }}</option>
              </select>
            </div>
          </div>

          <!-- Mileage (km) -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('mileage')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Mileage (km)</span>
                <span v-if="selectedMaxMileage" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.mileage }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.mileage" class="mt-3">
              <select
                v-model="selectedMaxMileage"
                aria-label="Sidebar Mileage"
                class="w-full rounded-xl border border-neutral-200 bg-neutral-50/70 px-3 py-2 text-xs text-neutral-800 focus:outline-none focus:border-[#0072BC]"
              >
                <option value="">Any Mileage</option>
                <option v-for="m in mileageOptions" :key="m.value" :value="m.value">{{ m.label }}</option>
              </select>
            </div>
          </div>

          <!-- Transmission -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('transmission')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Transmission</span>
                <span v-if="selectedTransmission" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.transmission }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.transmission" class="mt-3 flex flex-wrap gap-1.5">
              <button
                v-for="trans in transmissions"
                :key="trans"
                type="button"
                class="rounded-full px-3 py-1 text-xs font-medium border transition-colors cursor-pointer"
                :class="
                  selectedTransmission === trans
                    ? 'bg-[#0072BC] border-[#0072BC] text-white'
                    : 'bg-white border-neutral-200 text-neutral-700 hover:border-[#0072BC]'
                "
                @click="selectedTransmission = selectedTransmission === trans ? '' : trans"
              >
                {{ trans }}
              </button>
            </div>
          </div>

          <!-- Fuel Type -->
          <div class="py-3">
            <button
              type="button"
              class="w-full flex items-center justify-between text-xs font-medium text-[#004A87] cursor-pointer"
              @click="toggleSidebarGroup('fuel')"
            >
              <span class="inline-flex items-center gap-1.5">
                <span>Fuel Type</span>
                <span v-if="selectedFuel" class="w-1.5 h-1.5 rounded-full bg-[#2FA6F3]"></span>
              </span>
              <svg
                class="w-4 h-4 text-[#0072BC] transition-transform duration-200"
                :class="{ 'rotate-180': openSidebarGroups.fuel }"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
            </button>
            <div v-if="openSidebarGroups.fuel" class="mt-3 flex flex-wrap gap-1.5">
              <button
                v-for="fuel in fuelTypes"
                :key="fuel"
                type="button"
                class="rounded-full px-3 py-1 text-xs font-medium border transition-colors cursor-pointer"
                :class="
                  selectedFuel === fuel
                    ? 'bg-[#0072BC] border-[#0072BC] text-white'
                    : 'bg-white border-neutral-200 text-neutral-700 hover:border-[#0072BC]'
                "
                @click="selectedFuel = selectedFuel === fuel ? '' : fuel"
              >
                {{ fuel }}
              </button>
            </div>
          </div>
        </div>

        <button
          type="button"
          class="mt-4 w-full rounded-full py-2.5 px-4 text-xs font-semibold text-white bg-gradient-to-r from-[#0072BC] to-[#2FA6F3] shadow-sm hover:opacity-95 transition-opacity cursor-pointer"
          @click="applySidebarFilters"
        >
          Apply Filters
        </button>
      </aside>

      <!-- Results Column -->
      <div class="min-w-0 space-y-5">
        <div class="flex items-center justify-between gap-2 text-xs text-neutral-700 px-1 whitespace-nowrap">
          <div class="inline-flex items-center gap-2">
            <span>Showing</span>
            <span class="font-medium text-[#0072BC]">
              {{ filteredFeaturedVehicles.length }} of {{ featuredVehicles.length }} Featured Vehicles
            </span>
            <span
              v-if="isLoading"
              class="inline-flex items-center gap-1.5 text-[11px] text-neutral-500"
            >
              <span class="w-2 h-2 rounded-full bg-[#2FA6F3] animate-pulse"></span>
              Loading live stock...
            </span>
          </div>

          <label class="ml-auto inline-flex items-center justify-end gap-1.5 cursor-pointer shrink-0 text-right">
            <span class="font-medium text-[#0072BC]">Sort by:</span>
            <div class="relative inline-flex items-center gap-1">
              <span class="text-xs text-neutral-800">{{ sortLabel }}</span>
              <svg
                class="pointer-events-none w-3.5 h-3.5 text-[#0072BC] shrink-0"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 9l6 6 6-6" />
              </svg>
              <select
                v-model="sortBy"
                aria-label="Sort featured vehicles"
                class="absolute inset-0 w-full h-full opacity-0 cursor-pointer"
              >
                <option v-for="option in sortOptions" :key="option.value" :value="option.value">
                  {{ option.label }}
                </option>
              </select>
            </div>
          </label>
        </div>

        <div
          v-if="filteredFeaturedVehicles.length > 0"
          :class="
            activeDevice === 'mobile'
              ? 'space-y-5'
              : 'grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-6 items-start'
          "
        >
          <VehicleCard
            v-for="vehicle in filteredFeaturedVehicles"
            :key="vehicle.id"
            :vehicle="vehicle"
          />
        </div>

        <div
          v-else
          class="rounded-[24px] border border-neutral-200 bg-neutral-50 p-10 text-center space-y-3"
        >
          <p class="text-sm font-semibold text-neutral-800">No featured vehicles match your filters</p>
          <button
            type="button"
            class="inline-flex items-center justify-center rounded-full py-2 px-5 text-xs font-medium text-white bg-gradient-to-r from-[#0072BC] to-[#2FA6F3] cursor-pointer"
            @click="resetFilters"
          >
            Reset Filters
          </button>
        </div>
      </div>
    </section>
  </div>
</template>
