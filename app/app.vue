<template>
  <div class="font-sans antialiased bg-[#FDFDFD] text-[#0A4A3B] min-h-screen flex items-center justify-center">

    <div v-if="!showMainPage" 
     class="max-w-md mx-auto w-full h-screen flex flex-col justify-between items-center text-center py-8 relative px-4 bg-[url('https://production.s3.nevaobjects.id/evenin/organizers/1763184225_Copy%20of%20Abu-abu%20Biru%20Floral%20Watercolor%20Undangan%20Pernikahan%20%283%29.png')] bg-cover bg-center bg-no-repeat" 
     id="mobile-container">
           
      <div class="flex-grow flex flex-col justify-center items-center relative z-20 w-full" id="main-content">
        <p class="text-sm text-[#0A4A3B] mb-6 uppercase tracking-wide animate-fade-in-up delay-100">The Wedding Of</p>
        
        <h1 class="font-serif text-5xl text-[#3f6582] tracking-wide animate-fade-in-up delay-300">Puspawan <br> & <br> Gemantari</h1>
      
        <div class="flex flex-col gap-4 items-center mt-8 animate-fade-in-up delay-500">
          <p class="text-sm text-[#0A4A3B] animate-fade-in-up delay-900">Dear</p>
          <p class="text-xl text-[#0A4A3B] font-medium max-w-[80%] animate-fade-in-up delay-900">
            {{ guestName }}
          </p>
          <p class="text-xs text-[#0A4A3B] opacity-70 mb-6 px-4 italic animate-fade-in-up delay-900">
            Merupakan suatu kehormatan dan kebahagiaan bagi kami atas kehadiran Anda.
          </p>
          <button @click="openInvitation" class="bg-[#3f6582] text-white font-medium py-3 px-10 rounded-full shadow-lg hover:bg-opacity-90 transition-all duration-300 transform hover:scale-105 hover:shadow-xl mb-8 animate-fade-in-up delay-900">
            Buka Undangan
          </button>
        </div>

      </div>
    </div>

    <div v-if="showMainPage" class="max-w-md mx-auto w-full min-h-screen bg-[#FDFDFD] text-[#0A4A3B] shadow-xl relative animate-fade-in" id="main-invitation-container">
      

      <header class="text-center py-10 px-6" style="background-image: url('https://production.s3.nevaobjects.id/evenin/organizers/1763185563_Copy%20of%20Abu-abu%20Biru%20Floral%20Watercolor%20Undangan%20Pernikahan%20%284%29.png'); background-size: cover; background-position: center; background-repeat: no-repeat;">

            <div class="flex justify-center gap-4 sm:gap-6 text-[#0A4A3B] mb-8">
              <div class="text-center">
                <div class="font-sans text-4xl font-medium">{{ days }}</div>
                <div class="font-sans text-xs uppercase tracking-widest">Hari</div>
              </div>
              <div class="text-center">
                <div class="font-sans text-4xl font-medium">{{ hours }}</div>
                <div class="font-sans text-xs uppercase tracking-widest">Jam</div>
              </div>
              <div class="text-center">
                <div class="font-sans text-4xl font-medium">{{ minutes }}</div>
                <div class="font-sans text-xs uppercase tracking-widest">Menit</div>
              </div>
              <div class="text-center">
                <div class="font-sans text-4xl font-medium">{{ seconds }}</div>
                <div class="font-sans text-xs uppercase tracking-widest">Detik</div>
              </div>
            </div>

            <div class="flex flex-col gap-4 items-center">
                <h1 class="font-serif text-3xl text-[#0A4A3B] my-2">Puspawan & Gemantari</h1>
                <img src="https://production.s3.nevaobjects.id/evenin/organizers/1763221275_WhatsApp%20Image%202025-11-15%20at%2022.37.55.jpeg" 
                  alt="White Roses" 
                  class="w-full h-64 object-cover rounded-lg shadow-md mb-8">

              <p class="font-serif text-3xl mb-4 text-[#0A4A3B]" dir="rtl">
                  بِسْمِ اللّٰهِ الرَّحْمٰنِ الرَّحِيْمِ
              </p>

              <p class="font-sans text-xs leading-relaxed text-[#0A4A3B]">
                Maha suci Allah yang telah menciptakan mahluk-Nya 
                berpasang-pasangan. Sesungguhnya hati ini telah terhimpun dalam cinta dan bertemu dalam taat kepada Mu. Eratkanlah ikatannya, berkahilah jalannya dan penuhilah hati ini dengan dengan cahaya Mu.
                <br>
                <br>
                Tanpa mengurangi rasa hormat, kami bermaksud mengundang bapak/ibu/saudara/i sekaligus mengharapkan doa dan restu dalam acara pernikahan kami:
              </p>
            </div>
      </header>

        <div class="relative z-10" style="background-image: url('https://production.s3.nevaobjects.id/evenin/organizers/1763185563_Copy%20of%20Abu-abu%20Biru%20Floral%20Watercolor%20Undangan%20Pernikahan%20%284%29.png'); background-size: cover; background-position: center; background-repeat: no-repeat;">
          
          <section class="mb-10 px-6 relative overflow-hidden pt-6">
            <div class="grid grid-cols-5 gap-4">
              <div class="flex flex-col gap-8 col-span-3">
                <div class="text-left space-y-1 text-xs font-sans text-[#0A4A3B] leading-relaxed">
                  <h3 class="font-serif text-4xl text-[#0A4A3B]">Gemantari</h3>
                  <p class="font-semibold">Baiq Maylinda Gemantari</p>
                  <hr class="border-t border-[#0A4A3B]/30 my-2 w-2/3">
                  <p>Putri Ke-2 dari 3 bersaudara
                    <br>
                    Bpk. Lalu Wirama & Ibu Bq Ida Alpianti
                    <br>
                    <br>
                    Pringgabaya, Lombok Timur
                    </p>
                </div>
                <div class="text-left space-y-1 text-xs font-sans text-[#0A4A3B] leading-relaxed">
                  <h3 class="font-serif text-4xl text-[#0A4A3B]">Puspawan</h3>
                  <p class="font-semibold">Puspawan Hariadi</p>
                  <hr class="border-t border-[#0A4A3B]/30 my-2 w-2/3">
                  <p>Putra Ke-3 dari 4 bersaudara
                    <br>
                      Bpk. Hasparyadi & Ibu Heri Kurniati
                      <br>
                      <br>
                      Sakra, Lombok Timur
                    </p>
                </div>
                
              </div>
              <div class="col-span-2">
                <img src="https://production.s3.nevaobjects.id/evenin/organizers/1763186281_Copy%20of%20Abu-abu%20Biru%20Floral%20Watercolor%20Undangan%20Pernikahan%20%286%29.png" 
                  alt="White Roses" 
                  class="h-full rounded-lg object-cover">
              </div>
            </div>            
            <div class="flex flex-col gap-2 mt-12">
              <p class="font-sans text-xs leading-relaxed text-[#0A4A3B] text-center">
                "Dan di antara tanda-tanda (kebesaran)-Nya ialah Dia menciptakan pasangan-pasangan untukmu dari jenismu sendiri, agar kamu cenderung dan merasa tenteram kepadanya, dan Dia menjadikan di antaramu rasa kasih dan sayang."
              </p>
              <p class="text-lg text-center">QS. Ar-rum : 21</p>
            </div>
          </section>
          <section class="mb-10 px-6 text-center">
            <h2 class="font-serif text-2xl text-center text-[#3f6582] mb-10">Save The Date</h2>

            <div class="flex items-center gap-4 mb-8">
              <div class="w-1/2">
                <div class="w-full h-48 rounded-tr-[100px] rounded-br-[100px] overflow-hidden shadow-lg">
                  <img src="https://production.s3.nevaobjects.id/evenin/organizers/1763187077_Copy%20of%20Abu-abu%20Biru%20Floral%20Watercolor%20Undangan%20Pernikahan%20%287%29.png" alt="Akad Nikah" class="w-full h-full object-cover">
                </div>
              </div>
              <div class="w-1/2 text-left pl-4 font-sans">
                <h3 class="font-serif text-4xl text-[#3f6582] mb-3">Akad</h3>
                <div class="flex items-center text-center gap-3 text-sm text-[#0A4A3B]">
                  <span class="text-xs">Ahad</span>
                  <span class="border-l border-r border-[#0A4A3B]/30 px-3 font-semibold text-base leading-tight">23<br>Nov</span>
                  <span class="text-xs">2025</span>
                </div>
                <p class="text-xs mt-2 text-[#0A4A3B]/80">08.00 - 09.00 WITA</p>
              </div>
            </div>

            <div class="flex items-center gap-4 mb-12">
              <div class="w-1/2 text-right pr-4 font-sans">
                <h3 class="font-serif text-4xl text-[#3f6582] mb-3">Resepsi</h3>
                <div class="flex items-center justify-end text-center gap-3 text-sm text-[#0A4A3B]">
                  <span class="text-xs">Ahad</span>
                  <span class="border-l border-r border-[#0A4A3B]/30 px-3 font-semibold text-base leading-tight">23<br>Nov</span>
                  <span class="text-xs">2025</span>
                </div>
                <p class="text-xs mt-2 text-[#0A4A3B]/80">11.00 - 13.00 WITA</p>
              </div>
              <div class="w-1/2">
                <div class="w-full h-48 rounded-tl-[100px] rounded-bl-[100px] overflow-hidden shadow-lg">
                  <img src="https://production.s3.nevaobjects.id/evenin/organizers/1763187089_Copy%20of%20Abu-abu%20Biru%20Floral%20Watercolor%20Undangan%20Pernikahan%20%288%29.png" alt="Resepsi" class="w-full h-full object-cover">
                </div>
              </div>
            </div>

            <div class="mb-8">
              <h4 class="font-sans font-semibold text-sm text-[#0A4A3B]">Bertempat di Kantor Camat Sakra</h4>
              <p class="font-sans text-xs leading-relaxed max-w-xs mx-auto text-[#0A4A3B]/80">
                Jalan. Soekarno-Hatta Segeleng Sakra, Lombok Timur, Nusa Tenggara Barat
              </p>
            </div>

            <div class="flex flex-col gap-3 max-w-xs mx-auto">
              <a href="https://maps.app.goo.gl/4Qv4YF8tLMjkJ4ss9" target="_blank" class="inline-block bg-[#3f6582] text-white font-sans font-semibold py-2 px-8 rounded-full shadow-md transition-transform hover:scale-105 text-sm">
                Buka Google Maps
              </a>
            </div>
          </section>
          <section class="mb-10 px-6">
            <h2 class="font-serif text-2xl text-center text-[#3f6582] mb-6">Buku Tamu & RSVP</h2>
            <form @submit.prevent="submitGuestbook" class="space-y-4 font-sans text-sm">
              
              <div>
                <label class="block text-sm font-medium mb-2">Konfirmasi Kehadiran</label>
                <div class="grid grid-cols-2 gap-2">
                  <button 
                    type="button" 
                    @click="guestbook.attendance = 'Hadir'"
                    :class="[
                      'py-2 rounded-lg font-semibold transition-all',
                      guestbook.attendance === 'Hadir' ? 'bg-[#3f6582] text-white shadow-md' : 'bg-gray-200 text-gray-700'
                    ]">
                    Hadir
                  </button>
                  <button 
                    type="button" 
                    @click="guestbook.attendance = 'Tidak Hadir'"
                    :class="[
                      'py-2 rounded-lg font-semibold transition-all',
                      guestbook.attendance === 'Tidak Hadir' ? 'bg-[#3f6582] text-white shadow-md' : 'bg-gray-200 text-gray-700'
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
                  class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-[#3f6582] focus:ring-[#3f6582] p-3 bg-gray-100" 
                  placeholder="Nama Anda"
                  disabled>
              </div>

              <div>
                <label for="guestMessage" class="block text-sm font-medium">Tulis Ucapan Anda</label>
                <textarea 
                  v-model="guestbook.message" 
                  id="guestMessage" 
                  rows="4" 
                  class="mt-1 block w-full rounded-md border-gray-300 shadow-sm focus:border-[#3f6582] focus:ring-[#3f6582] p-3" 
                  placeholder="Tulis ucapan & doa restu..."></textarea>
              </div>

              <button 
                type="submit" 
                :disabled="isLoading || isSubmitted"
                :class="[
                  'w-full font-semibold py-3 px-8 rounded-full shadow-md transition-all duration-300',
                  isSubmitted ? 'bg-green-600 text-white' : 'bg-[#3f6582] text-white hover:scale-105',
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

          <section class="mb-10 px-6">
            <h2 class="font-serif text-2xl text-center text-[#3f6582] mb-6">Amplop Digital</h2>
            <div class="space-y-3 text-sm">
              <div class="flex items-center gap-4 p-4 bg-white/50 rounded-lg border border-gray-200">
                <div class="w-16 h-8 bg-white flex items-center justify-center font-bold rounded">Mandiri</div>
                <div>
                  <p class="font-semibold">1610011178808</p>
                  <p class="text-xs">Baiq Maylinda Gemantari</p>
                </div>
              </div>
            </div>
          </section>

          <footer class="text-center mt-12 mb-8 px-6">
            <p class="text-xs italic mb-4">
              Merupakan suatu kehormatan dan kebahagiaan bagi kami apabila Anda berkenan hadir untuk memberikan doa restu.
            </p>
            <p class="text-sm font-semibold">Terima Kasih,</p>
            <h3 class="font-serif text-4xl text-[#3f6582] mt-2">Puspawan  &  Gemantari</h3> 
          </footer>

        </div>
    </div>

  </div>
</template>

<script setup lang="ts">
// === Impor onMounted & onUnmounted untuk countdown ===
import { computed, ref, onMounted, onUnmounted } from 'vue'
const route = useRoute()

// === SET PAGE HEAD (TITLE & FAVICON) ===
useHead({
  title: 'The Wedding of Puspawan & Gemantari', 
  link: [
    { 
      rel: 'icon', 
      type: 'image/png', 
      href: 'https://production.s3.nevaobjects.id/wedding/d99920a1-8a9f-4a79-97a7-f52197bd55c0.png' 
    }
  ]
})
// ======================================

// === LOGIKA COUNTDOWN ===
const days = ref('00')
const hours = ref('00')
const minutes = ref('00')
const seconds = ref('00')
let timerInterval: any = null // Untuk menyimpan ID interval

const calculateCountdown = () => {
  // Target: 23 November 2025 @ 08:00 WITA (UTC+8)
  const targetDate = new Date('2025-11-23T08:00:00+08:00').getTime()
  const now = new Date().getTime()
  const distance = targetDate - now

  if (distance < 0) {
    // Jika waktu sudah lewat
    days.value = '00'
    hours.value = '00'
    minutes.value = '00'
    seconds.value = '00'
    if (timerInterval) clearInterval(timerInterval) // Hentikan interval
    return
  }

  // Kalkulasi waktu
  const d = Math.floor(distance / (1000 * 60 * 60 * 24))
  const h = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
  const m = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60))
  const s = Math.floor((distance % (1000 * 60)) / 1000)

  // Update refs dengan format "00"
  days.value = d.toString().padStart(2, '0')
  hours.value = h.toString().padStart(2, '0')
  minutes.value = m.toString().padStart(2, '0')
  seconds.value = s.toString().padStart(2, '0')
}

// === BARU: FUNGSI UNTUK PAGE VISIBILITY ===
const handleVisibilityChange = () => {
  // Jika objek audio belum dibuat, jangan lakukan apa-apa
  if (!audioPlayer.value) {
    return
  }

  // Jika tab disembunyikan, pause musik
  if (document.visibilityState === 'hidden') {
    audioPlayer.value.pause()
  } 
  // Jika tab terlihat kembali DAN halaman utama sudah terbuka
  else if (document.visibilityState === 'visible' && showMainPage.value) {
    audioPlayer.value.play()
  }
}
// ======================================

// Menjalankan countdown saat komponen di-mount
onMounted(() => {
  calculateCountdown() // Jalankan sekali saat load
  timerInterval = setInterval(calculateCountdown, 1000) // Ulangi setiap detik

  // --- BARU: Tambahkan event listener untuk visibility ---
  document.addEventListener('visibilitychange', handleVisibilityChange)
})

// Membersihkan interval saat komponen di-unmount
onUnmounted(() => {
  if (timerInterval) clearInterval(timerInterval)

  // --- BARU: Hapus event listener & hentikan audio ---
  document.removeEventListener('visibilitychange', handleVisibilityChange)
  
  // Hentikan juga musik dan bersihkan saat komponen hancur
  if (audioPlayer.value) {
    audioPlayer.value.pause()
    audioPlayer.value = null
  }
})
// =========================

// === STATE HALAMAN ===
const showMainPage = ref(false)
const isLoading = ref(false)
const isSubmitted = ref(false)

// === STATE UNTUK AUDIO PLAYER ===
const audioPlayer = ref<HTMLAudioElement | null>(null)
const audioUrl = 'https://production.s3.nevaobjects.id/wedding/57284713-d276-4acb-847d-e397fe6945bb.mp3'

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

  // --- Logika Audio ---
  try {
    if (!audioPlayer.value) {
      // Buat instance audio HANYA SEKALI saat pertama kali diklik
      audioPlayer.value = new Audio(audioUrl)
      audioPlayer.value.loop = true // Agar musik berulang
    }
    
    // Putar musik
    audioPlayer.value.play()
  } catch (e) {
    console.error("Gagal memutar audio:", e)
  }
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
/* Import font asli (tanpa Oswald) */
@import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&family=Montserrat:wght@300;400;500&display=swap');

.font-serif {
  font-family: 'Dancing Script', cursive;
}
.font-sans {
  font-family: 'Montserrat', sans-serif;
}
/* .font-display (Oswald) dihapus */


html, body, #__nuxt {
  height: 100%;
  margin: 0;
  padding: 0; 
}

html {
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