<template>
  <div class="bg-gray-800 min-h-screen flex items-center justify-center p-4">

    <!-- Main Scale Body --><div class="scale-body">

      <!-- Weighing Platform Area --><div class="weighing-platform"></div>

      <!-- Scale Base with Display and Buttons --><div class="scale-base">

        <!-- Scale Display Area --><div class="scale-display-area">
          <p class="top-label">TOP500 500 x 0.01g</p>
          <div class="digital-screen">
            <div 
              ref="counterDisplayRef"
              class="digital-font counter-value"
              :class="{'digital-active-glow': isPulsing}"
            >
              {{ displayCount }}
            </div>
            <span class="unit-label">oz</span>
            <!-- 's' indicator (always on for this demo) --><span class="stable-indicator">s</span> 
          </div>
        </div>

        <!-- Buttons Area --><div class="buttons-area">
          <button class="scale-button">PCS</button>
          <button class="scale-button">MODE</button>
          <div class="button-group">
            <button class="scale-button">ON/TARE</button>
            <button class="scale-button">HOLD</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';

const count = ref(0);
const isPulsing = ref(false);
const counterDisplayRef = ref(null);

const maxDigits = 6; // Example: 000.00
const displayCount = computed(() => {
    // Format to 2 decimal places, pad with leading zeros
    const num = count.value / 100; // Assuming each press adds 0.01
    let formatted = num.toFixed(2);
    // Pad to 6 total characters, including '.'
    formatted = formatted.padStart(maxDigits, '0');
    return formatted;
});

function updateCounter() {
    count.value++;

    isPulsing.value = true;
    setTimeout(() => {
        isPulsing.value = false;
    }, 100); // Shorter pulse for quick feedback
}

onMounted(() => {
    document.addEventListener('keydown', (event) => {
        if (event.code === 'Space') {
            event.preventDefault(); 
            updateCounter();
        }
    });
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=VT323&display=swap');
body {
    outline: none;
}

/* Base styling for the entire scale */
.scale-body {
    width: 380px; /* Overall width */
    height: 380px; /* Overall height */
    background: linear-gradient(to bottom, #d6d6d6, #b0b0b0); /* Brushed metal effect */
    border-radius: 12px;
    box-shadow: 
        0 8px 16px rgba(0, 0, 0, 0.4), /* Outer shadow for lift */
        inset 0 2px 4px rgba(255, 255, 255, 0.6), /* Top highlight */
        inset 0 -2px 4px rgba(0, 0, 0, 0.2); /* Bottom shadow */
    position: relative;
    padding: 15px; /* Inner padding for the platform */
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: space-between;
    filter: brightness(1.1); /* Slightly brighter overall */
}

/* Weighing Platform */
.weighing-platform {
    width: 90%;
    height: 60%;
    background: linear-gradient(to bottom, #e0e0e0, #c0c0c0); /* Slightly lighter metal */
    border-radius: 8px;
    box-shadow: 
        inset 0 2px 4px rgba(0, 0, 0, 0.2), /* Recessed look */
        inset 0 -2px 4px rgba(255, 255, 255, 0.4); /* Inner highlight */
    margin-bottom: 20px;
}

/* Scale Base for Display and Buttons */
.scale-base {
    width: 100%;
    padding: 0 15px; /* Aligns with outer padding */
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 15px;
}

.scale-display-area {
    width: 95%; /* Slightly narrower than full width */
    height: 70px; /* Fixed height for the screen + label */
    background-color: #333; /* Dark area behind screen */
    border-radius: 5px;
    box-shadow: 
        inset 0 1px 3px rgba(0, 0, 0, 0.6), /* Inner shadow for depth */
        0 1px 0 rgba(255, 255, 255, 0.1); /* Subtle top highlight */
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 5px 0;
    position: relative;
}

.top-label {
    font-size: 0.6rem;
    color: #999;
    font-family: Arial, sans-serif;
    position: absolute;
    top: 2px;
    left: 8px;
    letter-spacing: 0.5px;
}

.digital-screen {
    background-color: #000080; /* Deep blue backlight */
    width: 90%;
    height: 40px;
    border-radius: 3px;
    display: flex;
    align-items: center;
    justify-content: flex-end; /* Align numbers to the right */
    padding: 0 8px;
    position: relative;
    overflow: hidden; /* Ensure numbers don't spill */
    box-shadow: 
        inset 0 0 8px rgba(0, 0, 255, 0.5), /* Blue internal glow */
        0 0 5px rgba(0, 0, 0, 0.3); /* Soft outer shadow */
}

.digital-font {
    font-family: 'VT323', monospace;
    font-size: 2.8rem; /* Large enough to be prominent */
    color: #00FFFF; /* Aqua/Cyan for digital numbers */
    letter-spacing: -2px; /* Tighter letter spacing */
    position: relative;
    z-index: 2; /* Above unit label if they overlap */
    line-height: 1; /* Keep it tight vertically */
}

.digital-active-glow {
    text-shadow: 
        0 0 5px #00FFFF, 
        0 0 10px #00FFFF, 
        0 0 15px #00FFFF;
    transform: scale(1.02); /* Slight pulse on digits */
}

.unit-label {
    font-family: Arial, sans-serif;
    font-size: 0.9rem;
    color: #00FFFF;
    position: absolute;
    right: 8px;
    bottom: 5px; /* Position it like in the image */
    z-index: 1;
}

.stable-indicator {
    font-family: Arial, sans-serif;
    font-size: 0.7rem;
    color: #00FFFF;
    position: absolute;
    left: 8px;
    bottom: 5px;
    z-index: 1;
}

/* Buttons Styling */
.buttons-area {
    width: 95%;
    display: flex;
    flex-wrap: wrap; /* Allows wrapping for the two groups */
    justify-content: space-between;
    gap: 8px; /* Gap between button groups */
}

.scale-button {
    background: linear-gradient(to bottom, #d0d0d0, #909090); /* Metal button gradient */
    border: none;
    border-radius: 5px;
    padding: 6px 10px;
    font-size: 0.7rem;
    font-weight: bold;
    color: #333;
    text-shadow: 0 1px 0 rgba(255, 255, 255, 0.5);
    box-shadow: 
        0 2px 4px rgba(0, 0, 0, 0.3), /* Outer shadow for depth */
        inset 0 1px 1px rgba(255, 255, 255, 0.5); /* Inner highlight */
    cursor: pointer;
    transition: all 0.1s ease;
    min-width: 65px; /* Ensure consistent width for left buttons */
}

.scale-button:hover {
    filter: brightness(1.1);
    box-shadow: 
        0 3px 6px rgba(0, 0, 0, 0.4), 
        inset 0 1px 1px rgba(255, 255, 255, 0.7);
}

.scale-button:active {
    filter: brightness(0.9);
    transform: translateY(1px);
    box-shadow: 
        0 1px 2px rgba(0, 0, 0, 0.4), 
        inset 0 0 3px rgba(0, 0, 0, 0.5);
}

.button-group {
    display: flex;
    flex-direction: column; /* Stack buttons vertically */
    gap: 4px; /* Smaller gap between stacked buttons */
}

/* Adjust button widths for the layout in the image */
.buttons-area > .scale-button { /* PCS and MODE */
    flex-basis: 45%; /* Take up roughly half the width each */
    max-width: 45%;
}

.buttons-area > .button-group { /* ON/TARE and HOLD */
    flex-basis: 45%;
    max-width: 45%;
}
</style>