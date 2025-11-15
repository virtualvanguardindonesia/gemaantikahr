<template>
  <div class="font-sans antialiased bg-[#FDFDFD] text-[#0A4A3B] min-h-screen flex items-center justify-center">

    <div v-if="!showMainPage" class="max-w-md mx-auto w-full h-screen flex flex-col justify-between items-center text-center py-8 relative px-4" id="mobile-container">

      <img src="https://production.s3.nevaobjects.id/bbe/assets/0ad69b43-dc61-4b88-b413-bee911b0e540.png" 
           alt="Wedding Floral Top" 
           class="h-[400px] object-cover opacity-80 absolute top-0 left-0 z-10 animate-fade-in" 
           id="top-left-ornament">

           B48F4C
           3f6582
      <img src="https://production.s3.nevaobjects.id/bbe/assets/43b33c56-ab37-486c-9428-8b4767bfb7ae.png" 
           alt="Bottom Center Ornament" 
           class="w-[200px] object-cover opacity-80 absolute bottom-0 left-1/2 -translate-x-1/2 z-10 animate-fade-in delay-300" 
           id="bottom-center-ornament">
           
      <div class="flex-grow flex flex-col justify-center items-center relative z-20" id="main-content">
        <p class="text-sm text-[#0A4A3B] mb-2 uppercase tracking-wide animate-fade-in-up delay-100">The Wedding of</p>
        
        <h1 class="font-serif text-5xl text-[#B48F4C] mb-3 tracking-wide animate-fade-in-up delay-300">Nurindah</h1>
        <span class="font-serif text-4xl text-[#B48F4C] mb-3 animate-fade-in-up delay-500">&</span>
        <h1 class="font-serif text-5xl text-[#B48F4C] mb-6 tracking-wide animate-fade-in-up delay-700">Indrawan</h1>
                
        <p class="text-sm text-[#0A4A3B] mb-1 animate-fade-in-up delay-900">Kepada Yth. Bapak/Ibu/Saudara/i</p>
        <p class="text-xl text-[#0A4A3B] font-medium mb-2 max-w-[80%] animate-fade-in-up delay-900">
          {{ guestName }}
        </p>
        
        <p class="text-xs text-[#0A4A3B] opacity-70 mb-6 px-4 italic animate-fade-in-up delay-900">
          Merupakan suatu kehormatan dan kebahagiaan bagi kami atas kehadiran Anda.
        </p>

        <button @click="openInvitation" class="bg-[#B48F4C] text-white font-medium py-3 px-10 rounded-full shadow-lg hover:bg-opacity-90 transition-all duration-300 transform hover:scale-105 hover:shadow-xl mb-8 animate-fade-in-up delay-900">
          Buka Undangan
        </button>
      </div>

      <div class="flex flex-row gap-2 justify-center w-full px-4 relative z-20 mb-4 animate-fade-in-up delay-900">
        <img src="https://images.unsplash.com/photo-1545232979-8bf68ee9b1af?auto=format&fit=crop&q=80&w=400" 
             alt="Wedding Detail 1" 
             class="w-1/2 h-24 object-cover rounded-lg shadow-lg">
        <img src="https://images.unsplash.com/photo-1511091734515-e50d46c37240?auto=format&fit=crop&q=80&w=400" 
             alt="Wedding Detail 2" 
             class="w-1/2 h-24 object-cover rounded-lg shadow-lg">
      </div>
    </div>

    <div v-if="showMainPage" class="max-w-md mx-auto w-full min-h-screen bg-[#FDFDFD] text-[#0A4A3B] shadow-xl relative animate-fade-in" id="main-invitation-container">
      
      <header class="relative text-center py-10 overflow-hidden">
        <img src="https://production.s3.nevaobjects.id/bbe/assets/0ad69b43-dc61-4b88-b413-bee911b0e540.png" 
             alt="Top Ornament" 
             class="absolute top-0 left-1/2 -translate-x-1/2 w-full h-full object-cover opacity-20 z-0 scale-150">
        <div class="relative z-10 px-6">
          <p class="font-sans text-sm uppercase tracking-wide">The Wedding of</p>
          <h1 class="font-serif text-5xl text-[#0A4A3B] my-3">Nurindah Amalia</h1>
          <span class="font-serif text-4xl text-[#0A4A3B]">&</span>
          <h1 class="font-serif text-5xl text-[#0A4A3B] my-3">Indrawan Hariadi</h1>
          <p class="font-sans text-lg mt-4">Sabtu, 14 Februari 2026</p>
          <p class="font-sans text-xs italic leading-relaxed mt-6">
            Tanpa mengurangi rasa hormat, kami mengundang Bapak/Ibu/Saudara/i untuk hadir di acara pernikahan kami.
          </p>
        </div>
      </header>
      
      <div class="relative z-10">
        
        <section class="mb-10 px-6">
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-6">Kedua Mempelai</h2>
          <div class="grid grid-cols-2 gap-4 text-center text-xs">
            <div>
              <h3 class="font-serif text-xl text-[#0A4A3B]">Nurindah Amalia</h3>
              <p class="mt-2 text-[10px]">Putri Kedua dari:</p>
              <p class="font-semibold">Bapak H. Rahmat Hidayat</p>
              <p class="font-semibold">& Ibu Hj. Nuning Indahsari</p>
            </div>
            <div>
              <h3 class="font-serif text-xl text-[#0A4A3B]">Indrawan Hariadi</h3>
              <p class="mt-2 text-[10px]">Putra Pertama dari:</p>
              <p class="font-semibold">Bapak Prof. Dr. Wardhana S.E., M.Si.</p>
              <p class="font-semibold">& Ibu Dr. Elina Wijayanti</p>
            </div>
          </div>
        </section>

        <section class="mb-10 px-6">
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-6">Detail Acara</h2>
          <div class="grid grid-cols-2 gap-4 text-center text-xs">
            <div class="bg-white/50 border border-[#B48F4C]/30 p-4 rounded-lg">
              <svg class="w-8 h-8 mx-auto text-[#B48F4C]" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
              <h3 class="font-serif text-lg text-[#0A4A3B] mt-2">Akad Nikah</h3>
              <p class="mt-2">Pukul: 09.00 - 10.00 WIB</p>
              <p class="font-semibold">Masjid Agung Sunda Kelapa, Jakarta</p>
            </div>
            <div class="bg-white/50 border border-[#B48F4C]/30 p-4 rounded-lg">
              <svg class="w-8 h-8 mx-auto text-[#B48F4C]" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
              <h3 class="font-serif text-lg text-[#0A4A3B] mt-2">Resepsi</h3>
              <p class="mt-2">18.30 - 20.30 WIB</p>
              <p class="font-semibold">Grand Ballroom, Hotel Mulia, Jakarta</p>
            </div>
          </div>
        </section>

        <section class="mb-10 text-center px-6">
          <h2 class="font-serif text-2xl text-[#B48F4C] mb-6">Location Map</h2>
          
          <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1105.2279767362697!2d116.46194721967014!3d-8.683543943010479!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dcc4d019fc3f4ed%3A0x66e98be8246a1547!2sCAMAT%20SAKRA!5e1!3m2!1sen!2sid!4v1761983590477!5m2!1sen!2sid" 
                  class="w-full h-48 rounded-lg mb-4" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade">
          </iframe>

          <a href="https://maps.google.com" target="_blank" class="inline-block bg-[#B48F4C] text-white font-sans font-semibold py-3 px-8 rounded-full shadow-md transition-transform hover:scale-105">
            Buka Google Maps
          </a>
        </section>

        <section class="mb-10 px-6">
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-6">Buku Tamu & RSVP</h2>
          <form @submit.prevent="submitGuestbook" class="space-y-4 font-sans text-sm">
            
            <div>
              <label class="block text-sm font-medium mb-2">Konfirmasi Kehadiran</label>
              <div class="grid grid-cols-2 gap-2">
                <button 
                  type="button" 
                  @click="guestbook.attendance = 'Hadir'"
                  :class="[
                    'py-2 rounded-lg font-semibold transition-all',
                    guestbook.attendance === 'Hadir' ? 'bg-[#B48F4C] text-white shadow-md' : 'bg-gray-200 text-gray-700'
                  ]">
                  Hadir
                </button>
                <button 
                  type="button" 
                  @click="guestbook.attendance = 'Tidak Hadir'"
                  :class="[
                    'py-2 rounded-lg font-semibold transition-all',
                    guestbook.attendance === 'Tidak Hadir' ? 'bg-[#B48F4C] text-white shadow-md' : 'bg-gray-200 text-gray-700'
                  ]">
                  Tidak Hadir
                </button>
              </div>
            </div>

            <div>
              <label for="guestName" class="block text-sm font-medium">Nama Anda</label>
              <input 
                v-model="guestbook.name" 
                type="text" 
                id="guestName" 
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-[#B48F4C] focus:ring-[#B48F4C] p-3 bg-gray-100" 
                placeholder="Nama Anda"
                disabled>
            </div>

            <div>
              <label for="guestMessage" class="block text-sm font-medium">Tulis Ucapan Anda</label>
              <textarea 
                v-model="guestbook.message" 
                id="guestMessage" 
                rows="4" 
                class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-[#B48F4C] focus:ring-[#B48F4C] p-3" 
                placeholder="Tulis ucapan & doa restu..."></textarea>
            </div>

            <button 
              type="submit" 
              :disabled="isLoading || isSubmitted"
              :class="[
                'w-full font-semibold py-3 px-8 rounded-full shadow-md transition-all duration-300',
                isSubmitted ? 'bg-green-600 text-white' : 'bg-[#B48F4C] text-white hover:scale-105',
                isLoading ? 'opacity-70' : ''
              ]">
              
              <span v-if="isLoading" class="flex items-center justify-center">
                <svg class="animate-spin -ml-1 mr-3 h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                </svg>
                Mengirim...
              </span>
              <span v-else-if="isSubmitted">
                Pesan Terkirim!
              </span>
              <span v-else>
                Kirim Ucapan
              </span>
            </button>
          </form>
        </section>

        <section class="mb-10 px-6 hidden">
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-6">Amplop Digital</h2>
          <div class="space-y-3 text-sm">
            <div class="flex items-center gap-4 p-4 bg-white/50 rounded-lg border border-gray-200">
              <div class="w-16 h-8 bg-white flex items-center justify-center font-bold rounded">BCA</div>
              <div>
                <p class="font-semibold">No Rek: 123-456-7890</p>
                <p class="text-xs">(a/n Indrawan Hariadi)</p>
              </div>
            </div>
            <div class="flex items-center gap-4 p-4 bg-white/50 rounded-lg border border-gray-200">
              <div class="w-16 h-8 bg-white flex items-center justify-center font-bold rounded">GoPay</div>
              <div>
                <p class="font-semibold">No: 0812-3456-7890</p>
                <p class="text-xs">(a/n Nurindah Amalia)</p>
              </div>
            </div>
          </div>
        </section>

        <footer class="text-center mt-12 mb-8 px-6">
          <p class="text-xs italic mb-4">
            Merupakan suatu kehormatan dan kebahagiaan bagi kami apabila Anda berkenan hadir untuk memberikan doa restu.
          </p>
          <p class="text-sm font-semibold">Terima Kasih,</p>
          <h3 class="font-serif text-4xl text-[#B48F4C] mt-2">Nurindah & Indrawan</h3>
        </footer>

      </div>
    </div>

  </div>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
const route = useRoute()

// === SET PAGE HEAD (TITLE & FAVICON) ===
useHead({
  title: 'The Wedding of Nurindah & Indrawan', // <-- ADDED THIS LINE
  link: [
    { 
      rel: 'icon', 
      type: 'image/png', 
      href: 'https://production.s3.nevaobjects.id/bbe/assets/43b33c56-ab37-486c-9428-8b4767bfb7ae.png' 
    }
  ]
})
// ======================================

// === STATE HALAMAN ===
const showMainPage = ref(false)
const isLoading = ref(false)
const isSubmitted = ref(false)

// === STATE DATA ===
const guestName = computed(() => {
  const toParam = route.query.to
  const name = Array.isArray(toParam) ? toParam[0] : toParam
  return name || 'Tamu Undangan'
});

const guestbook = ref({
  name: '', // Akan diisi saat 'openInvitation'
  message: '',
  attendance: 'Hadir' // Default state 'Hadir'
})

// === FUNGSI-FUNGSI ===
const openInvitation = () => {
  // Mengisi nama tamu ke form RSVP saat undangan dibuka
  guestbook.value.name = guestName.value
  showMainPage.value = true
};

// Fungsi submit yang disimulasikan
const submitGuestbook = async () => {
  if (!guestbook.value.message) {
    alert('Harap isi ucapan Anda.')
    return
  }

  // 1. Mulai Loading
  isLoading.value = true

  // 2. Simulasi pengiriman data (2 detik)
  await new Promise(resolve => setTimeout(resolve, 2000))

  // 3. Selesai Loading & Tampilkan Sukses
  isLoading.value = false
  isSubmitted.value = true

  console.log("Data Terkirim:", guestbook.value)

  // 4. Reset tombol setelah 2 detik
  setTimeout(() => {
    isSubmitted.value = false
    guestbook.value.message = ''
    guestbook.value.attendance = 'Hadir'
    // Nama tetap terisi
  }, 2000)
}
</script>

<style lang="css">
@import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&family=Montserrat:wght@300;400;500&display=swap');

.font-serif {
  font-family: 'Dancing Script', cursive;
}
.font-sans {
  font-family: 'Montserrat', sans-serif;
}

html, body, #__nuxt {
  height: 100%;
  margin: 0;
  padding: 0; 
}

html {
  background-image: url('https://production.s3.nevaobjects.id/bbe/assets/0ad69b43-dc61-4b88-b413-bee911b0e540.png');
  background-repeat: no-repeat;
  background-position: top center;
  background-size: contain; 
  background-color: #FDFDFD; 
  overflow-y: auto;
  overflow-x: hidden;
}

#__nuxt {
  display: flex;
  justify-content: center;
  align-items: flex-start; 
}

.max-w-md {
  margin-top: 0; 
  margin-bottom: 0;
  background-color: transparent; 
}

/* ========================================== */
/* KODE ANIMASI                               */
/* ========================================== */

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.animate-fade-in-up {
  opacity: 0;
  animation: fadeInUp 0.8s ease-out forwards;
}

.animate-fade-in {
  opacity: 0;
  animation: fadeIn 1.2s ease-out forwards;
}

.delay-100 { animation-delay: 100ms; }
.delay-300 { animation-delay: 300ms; }
.delay-500 { animation-delay: 500ms; }
.delay-700 { animation-delay: 700ms; }
.delay-900 { animation-delay: 900ms; }
</style>