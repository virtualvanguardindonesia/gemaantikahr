<template>
  <div class="h-screen bg-gray-50 p-3 flex flex-col">
    <header class="text-center mb-3 flex-shrink-0">
      <h1 class="text-2xl font-extrabold text-indigo-700">Mega Icon Ranker 🚀</h1>
      <p class="text-gray-600 text-xs mt-1">Drag and drop icons to create your rank list (1-10).</p>
    </header>

    ---
    
    <div class="flex-grow flex gap-3 min-h-0">

      <section id="ranking-slots" 
          class="w-3/5 bg-white p-2 rounded-xl shadow-lg border border-gray-100 flex flex-col min-h-full"
      >
        <h2 class="text-base font-semibold mb-2 text-gray-800 border-b pb-1 flex-shrink-0">
          Rank List
        </h2>
        
        <div class="flex flex-col justify-between flex-grow space-y-1">
          <div
            v-for="n in 10"
            :key="n"
            :data-rank-slot="n"
            ref="dropZoneRefs"
            @dragover.prevent
            @drop="handleDrop($event, n)"
            @dragenter="handleDragEnter"
            @dragleave="handleDragLeave"
            class="
              ranking-slot
              px-1 py-1
              rounded-md
              border-2
              border-dashed
              transition-colors
              duration-100
              flex
              items-center
              justify-between
              min-h-[2.75rem] /* Reduced min-height for smaller icons */
              flex-grow
            "
            :class="[
              getRankColorClass(n), 
              {
                'border-gray-300': rankedIcons[n]?.length === 0,
                'border-green-500 scale-[1.005]': isDragOverSlot(n),
                'border-opacity-50': rankedIcons[n]?.length === 0
              }
            ]"
          >
            <span 
              class="text-xl font-bold mr-1 flex-shrink-0" 
              :class="getRankTextColor(n)"
            >
              #{{ n }}
            </span>

            <div v-if="rankedIcons[n]?.length > 0" class="flex flex-wrap gap-1 justify-end">
              <div
                v-for="icon in rankedIcons[n]"
                :key="icon.id"
                class="
                  icon-item
                  w-10 h-10 /* DECREASED SIZE: 1/3 of w-28 h-28 */
                  rounded-full
                  shadow-md
                  ring-1
                  ring-indigo-300
                  relative
                  overflow-hidden
                  group
                "
              >
                <img :src="iconImageUrl" :alt="icon.name" class="w-full h-full object-cover">
                <button
                  @click="removeIcon(n, icon.id)"
                  class="
                    absolute inset-0
                    bg-black bg-opacity-40
                    text-white text-lg
                    flex items-center justify-center
                    opacity-0 group-hover:opacity-100
                    transition-opacity duration-100
                    focus:outline-none focus:ring-2 focus:ring-red-500
                  "
                  aria-label="Remove icon from rank"
                >
                  <i class="ri-close-line"></i>
                </button>
              </div>
            </div>
            <div v-else class="text-xs italic" :class="getRankTextColor(n, true)">
              Drop icon(s) here
            </div>
          </div>
        </div>
      </section>

      <section id="available-icons" class="w-2/5 bg-white p-3 rounded-xl shadow-lg border border-gray-100 flex flex-col min-h-full">
        <h2 class="text-base font-semibold mb-2 text-gray-800 border-b pb-1 flex-shrink-0">
          Unranked Icons
        </h2>
        <div class="flex flex-wrap gap-2 justify-center content-start flex-grow overflow-y-hidden">
          <div
            v-for="icon in availableIcons"
            :key="icon.id"
            :data-icon-id="icon.id"
            ref="draggableIconRefs"
            class="
              icon-item
              cursor-grab
              active:cursor-grabbing
              w-28 h-28 /* Source Size (Large) */
              bg-indigo-50
              hover:bg-indigo-100
              p-1
              rounded-full
              shadow-sm
              transition-all
              duration-150
              ease-in-out
              transform
              hover:scale-110
              relative
              overflow-hidden
            "
            :class="{ 'opacity-50 pointer-events-none': isRanked(icon.id) }"
          >
            <img :src="iconImageUrl" :alt="icon.name" class="w-full h-full object-cover">
          </div>
        </div>
      </section>

    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';

// --- CONFIG ---
const iconImageUrl = "https://production.s3.nevaobjects.id/evenin/organizers/1763028975_IMG_1159.PNG";

// --- RANKING COLOR LOGIC ---
function getRankColorClass(n) {
  const classes = {
    1: 'bg-green-500 border-green-700',
    2: 'bg-green-400 border-green-600',
    3: 'bg-yellow-400 border-yellow-600',
    4: 'bg-yellow-300 border-yellow-500',
    5: 'bg-orange-300 border-orange-500',
    6: 'bg-orange-200 border-orange-400',
    7: 'bg-gray-300 border-gray-500',
    8: 'bg-gray-400 border-gray-600',
    9: 'bg-gray-600 border-gray-800',
    10: 'bg-black border-gray-900',
  };
  return `${classes[n]} shadow-md`;
}

function getRankTextColor(n, isPlaceholder = false) {
  if (n >= 4 && n <= 8) {
    return isPlaceholder ? 'text-gray-700' : 'text-gray-900';
  }
  return isPlaceholder ? 'text-gray-200' : 'text-white';
}

// --- MOCK ICONS DATA ---
const availableIcons = ref(Array.from({ length: 10 }, (_, i) => ({ 
  id: i + 1, 
  name: `Icon ${i + 1}` 
})));

// --- STATE MANAGEMENT ---
const rankedIcons = ref(
  Array.from({ length: 10 }, (_, i) => i + 1).reduce((acc, rank) => {
    acc[rank] = []; 
    return acc;
  }, {})
);

const currentlyDraggingIconId = ref(null);
const currentlyDragOverSlot = ref(null);

// --- REFS ---
const draggableIconRefs = ref([]);
const dropZoneRefs = ref([]);

// --- COMPUTED PROPERTIES ---
const isRanked = computed(() => (iconId) => {
  return Object.values(rankedIcons.value).flat().some(icon => icon.id === iconId);
});

const isDragOverSlot = computed(() => (rank) => {
  return currentlyDragOverSlot.value === rank;
});

// --- DRAG HANDLERS (Manual implementation for browser native D&D) ---

onMounted(() => {
  // Attach native drag events
  draggableIconRefs.value.forEach(el => {
    el.setAttribute('draggable', true);
    el.addEventListener('dragstart', handleDragStart);
    el.addEventListener('dragend', handleDragEnd);
  });
  
  // Include RemixIcon for the close button
  const link = document.createElement('link');
  link.href = 'https://cdn.jsdelivr.net/npm/remixicon@4.2.0/fonts/remixicon.css';
  link.rel = 'stylesheet';
  document.head.appendChild(link);
});

function handleDragStart(event) {
  const iconId = parseInt(event.currentTarget.dataset.iconId);
  currentlyDraggingIconId.value = iconId;
  event.dataTransfer.setData('text/plain', iconId); 
  event.dataTransfer.effectAllowed = 'move';
}

function handleDragEnd() {
  currentlyDraggingIconId.value = null;
}

function handleDrop(event, rank) {
  handleDragLeave(); 
  
  const draggedIdStr = event.dataTransfer.getData('text/plain');
  const draggedIconId = parseInt(draggedIdStr);

  if (!draggedIconId) return;

  const iconToRank = availableIcons.value.find(icon => icon.id === draggedIconId);
  
  if (!iconToRank || isRanked.value(draggedIconId)) {
    return;
  }

  const newRankedIcons = { ...rankedIcons.value };
  
  if (!newRankedIcons[rank]) {
    newRankedIcons[rank] = [];
  }
  
  newRankedIcons[rank].push(iconToRank);
  
  rankedIcons.value = newRankedIcons;
}

function handleDragEnter(event) {
  const rank = parseInt(event.currentTarget.dataset.rankSlot);
  currentlyDragOverSlot.value = rank;
}

function handleDragLeave() {
  currentlyDragOverSlot.value = null;
}

function removeIcon(rank, iconIdToRemove) {
  const newRankedIcons = { ...rankedIcons.value };
  
  newRankedIcons[rank] = newRankedIcons[rank].filter(icon => icon.id !== iconIdToRemove);
  
  rankedIcons.value = newRankedIcons;
}
</script>

<style scoped>
/* Scoped styles */
.h-screen {
  height: 100vh;
}
.ranking-slot {
  transition: all 0.1s ease-in-out;
  border-width: 3px !important;
}
.icon-item {
  user-select: none;
  -webkit-user-select: none;
  touch-action: none;
}
</style>