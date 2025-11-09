<template>
  <div class="font-sans antialiased bg-[#FDFDFD] text-[#0A4A3B] min-h-screen flex items-center justify-center">

    <div v-if="!showMainPage" class="max-w-md mx-auto w-full h-screen flex flex-col justify-between items-center text-center py-8 relative px-4" id="mobile-container">

      <img src="https://production.s3.nevaobjects.id/bbe/assets/0ad69b43-dc61-4b88-b413-bee911b0e540.png" 
           alt="Wedding Floral Top" 
           class="h-[400px] object-cover opacity-80 absolute top-0 left-0 z-10 animate-fade-in" 
           id="top-left-ornament">

      <img src="https://production.s3.nevaobjects.id/bbe/assets/43b33c56-ab37-486c-9428-8b4767bfb7ae.png" 
           alt="Bottom Center Ornament" 
           class="w-[200px] object-cover opacity-80 absolute bottom-0 left-1/2 -translate-x-1/2 z-10 animate-fade-in delay-300" 
           id="bottom-center-ornament">
           
      <div class="flex-grow flex flex-col justify-center items-center relative z-20" id="main-content">
        <p class="text-sm text-[#0A4A3B] mb-2 uppercase tracking-wide animate-fade-in-up delay-100">The Wedding of</p>
        
        <h1 class="font-serif text-5xl text-[#B48F4C] mb-3 tracking-wide animate-fade-in-up delay-300">Puspawan</h1>
        <span class="font-serif text-4xl text-[#B48F4C] mb-3 animate-fade-in-up delay-500">&</span>
        <h1 class="font-serif text-5xl text-[#B48F4C] mb-6 tracking-wide animate-fade-in-up delay-700">Gemantari</h1>
                 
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
      
      
      <img src="https://production.s3.nevaobjects.id/bbe/assets/0ad69b43-dc61-4b88-b413-bee911b0e540.png" 
           alt="Wedding Floral Top Right" 
           class="h-[300px] object-cover opacity-50 absolute top-0 right-0 z-0 rotate-90" 
           id="top-right-ornament">

      <header class="text-center py-10 px-6">

            <div class="flex justify-center gap-4 sm:gap-6 text-[#0A4A3B] mb-8">
              <div class="text-center">
                <div class="font-sans text-4xl font-medium">{{ days }}</div>
                <div class="font-sans text-xs uppercase tracking-widest">Days</div>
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

            <div class="">
              <h1 class="font-serif text-5xl text-[#0A4A3B] my-2">Puspawan</h1>
              <span class="font-serif text-4xl text-[#0A4A3B]">&</span>
              <h1 class="font-serif text-5xl text-[#0A4A3B] my-2">Gemantari</h1>
            </div>

            <div class="relative max-w-xs mx-auto h-[420px] mb-8">
                
                <div class="absolute top-10 left-0 w-60 h-[300px] rounded-t-[120px] overflow-hidden z-20 shadow-lg">
                    <img src="https://devel.s3.nevaobjects.id/wedding/67f8513a-13df-44f3-8748-90aad5862d8e.JPG" 
                         alt="Tari & Awan" 
                         class="w-full h-full object-cover">
                </div>

                <div class="absolute bottom-0 right-0 w-36 h-[150px] rounded-t-[70px] overflow-hidden z-30 shadow-lg border-4 border-[#FDFDFD]">
                     <img src="https://devel.s3.nevaobjects.id/wedding/35abfcbb-1fa7-4074-97ce-0e46035c534b.JPG" 
                          alt="Wedding Bouquet" 
                          class="w-full h-full object-cover">
                </div>
            </div>

            <div class="mt-10 text-[#0A4A3B]">
              <p class="font-serif text-3xl mb-3" dir="rtl">
                وَخَلَقْنَاكُمْ أَزْوَاجًا
              </p>
              <p class="font-sans text-sm italic">
                "and we created you in pairs"
              </p>
              <p class="font-sans text-sm mt-1">
                (Quran 78:8)
              </p>
            </div>
      </header>
      <section class="mb-10 px-6 text-center">
          

            <img src="https://production.s3.nevaobjects.id/wedding/84e0d3ee-30da-488c-bad2-e3515900966d.JPG" 
                 alt="White Roses" 
                 class="w-full h-64 object-cover rounded-lg shadow-md mb-8">

            <p class="font-serif text-3xl mb-4 text-[#0A4A3B]" dir="rtl">
                بِسْمِ اللَّهِ الرَّحْمَٰنِ الرَّحِيمِ
            </p>

            <p class="font-sans text-sm leading-relaxed text-[#0A4A3B]">
              Maha suci Allah yang telah menciptakan mahluk-Nya berpasang-pasangan dan sungguh besar rahmat dan karunia yang diberikan Allah kepada kita semua. Kami mengundang bapak/ibu/saudara/i sekaligus mengharapkan doa restu dari bapak/ibu/saudara/i dalam acara pernikahan:
            </p>
        </section>
      <div class="relative z-10">
        
        <section class="mb-10 px-6 relative overflow-hidden">
          
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-10 relative z-10">Kedua Mempelai</h2>
          
          <div class="space-y-12 relative z-10">
            
            <div class="flex items-center justify-center gap-4">
              <div class="w-1/2 text-left space-y-1 text-xs font-sans text-[#0A4A3B] leading-relaxed">
                <h3 class="font-serif text-4xl text-[#0A4A3B] mb-2">Tari</h3>
                <p class="font-semibold">Baiq Maylinda Gemantari</p>
                <hr class="border-t border-[#0A4A3B]/30 my-2 w-2/3">
                <p>Putri Ke-2 dari 3 bersaudara</p>
                <p class="font-semibold">Bpk. Lalu Wirama &</p>
                <p class="font-semibold">Ibu Bq Ida Alpianti</p>
                <p class="text-xs mt-2 text-[#0A4A3B]/80">Pringgabaya, Lombok Timur</p>
              </div>
              <div class="w-1/2 flex justify-center">
                <div class="w-36 h-52 rounded-[50%] overflow-hidden shadow-lg">
                  <img src="https://devel.s3.nevaobjects.id/wedding/abce20dd-46ee-4eb2-bd16-92000e26fcbe.jpeg" alt="Tari" class="w-full h-full object-cover">
                </div>
              </div>
            </div>

            <img src="https://production.s3.nevaobjects.id/bbe/assets/0ad69b43-dc61-4b88-b413-bee911b0e540.png" 
                 alt="Ornament Separator" 
                 class="w-48 h-auto object-contain opacity-60 absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 rotate-180 z-0">

            <div class="flex items-center justify-center gap-4">
              <div class="w-1/2 flex justify-center">
                <div class="w-36 h-52 rounded-[50%] overflow-hidden shadow-lg">
                  <img src="https://devel.s3.nevaobjects.id/wedding/ec93787b-1857-469a-b7d9-23804e43ddc2.jpeg" alt="Awan" class="w-full h-full object-cover">
                </div>
              </div>
              <div class="w-1/2 text-right space-y-1 text-xs font-sans text-[#0A4A3B] leading-relaxed">
                <h3 class="font-serif text-4xl text-[#0A4A3B] mb-2">Awan</h3>
                <p class="font-semibold">Puspawan Hariadi</p>
                <hr class="border-t border-[#0A4A3B]/30 my-2 w-full ml-auto">
                <p>Putra Ke-3 dari 4 bersaudara</p>
                <p class="font-semibold">Bpk. Hasparyadi &</p>
                <p class="font-semibold">Ibu Heri Kurniati</p>
                <p class="text-xs mt-2 text-[#0A4A3B]/80">Sakra, Lombok Timur</p>
              </div>
            </div>

          </div>
        </section>
        <section class="mb-10 px-6 text-center">
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-10">Save The Date</h2>

          <div class="flex items-center gap-4 mb-8">
            <div class="w-1/2">
              <div class="w-full h-48 rounded-tr-[100px] rounded-br-[100px] overflow-hidden shadow-lg">
                 <img src="https://production.s3.nevaobjects.id/wedding/77f22932-3b04-43a0-a45a-cd6a30cd77cd.JPG" alt="Akad Nikah" class="w-full h-full object-cover">
              </div>
            </div>
            <div class="w-1/2 text-left pl-4 font-sans">
              <h3 class="font-serif text-4xl text-[#B48F4C] mb-3">Akad</h3>
              <div class="flex items-center text-center gap-3 text-sm text-[#0A4A3B]">
                <span class="text-xs">Minggu</span>
                <span class="border-l border-r border-[#0A4A3B]/30 px-3 font-semibold text-base leading-tight">23<br>Nov</span>
                <span class="text-xs">2025</span>
              </div>
              <p class="text-xs mt-2 text-[#0A4A3B]/80">08.00 - 09.00 WITA</p>
            </div>
          </div>

          <div class="flex items-center gap-4 mb-12">
            <div class="w-1/2 text-right pr-4 font-sans">
              <h3 class="font-serif text-4xl text-[#B48F4C] mb-3">Resepsi</h3>
              <div class="flex items-center justify-end text-center gap-3 text-sm text-[#0A4A3B]">
                <span class="text-xs">Minggu</span>
                <span class="border-l border-r border-[#0A4A3B]/30 px-3 font-semibold text-base leading-tight">23<br>Nov</span>
                <span class="text-xs">2025</span>
              </div>
              <p class="text-xs mt-2 text-[#0A4A3B]/80">11.00 - 13.00 WITA</p>
            </div>
            <div class="w-1/2">
              <div class="w-full h-48 rounded-tl-[100px] rounded-bl-[100px] overflow-hidden shadow-lg">
                 <img src="https://production.s3.nevaobjects.id/wedding/30927d4d-c4a8-49b5-9029-886f52c087dd.JPG" alt="Resepsi" class="w-full h-full object-cover">
              </div>
            </div>
          </div>

          <div class="mb-8">
            <h4 class="font-sans font-semibold text-sm mb-2 text-[#0A4A3B]">Bertempat di Kantor Camat Sakra</h4>
            <p class="font-sans text-xs leading-relaxed max-w-xs mx-auto text-[#0A4A3B]/80">
              Kabupaten Lombok timur
            </p>
          </div>

          <div class="flex flex-col gap-3 max-w-xs mx-auto">
            <a href="https://maps.app.goo.gl/4Qv4YF8tLMjkJ4ss9" target="_blank" class="inline-block bg-white text-[#B48F4C] border border-[#B48F4C] font-sans font-semibold py-3 px-8 rounded-full shadow-md transition-transform hover:scale-105">
              Buka Google Maps
            </a>
             <button type="button" class="inline-block bg-[#B48F4C] text-white font-sans font-semibold py-3 px-8 rounded-full shadow-md transition-transform hover:scale-105">
               Save The Date
             </button>
          </div>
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

        <section class="mb-10 px-6">
          <h2 class="font-serif text-2xl text-center text-[#B48F4C] mb-6">Amplop Digital</h2>
          <div class="space-y-3 text-sm">
            <div class="flex items-center gap-4 p-4 bg-white/50 rounded-lg border border-gray-200">
              <div class="w-16 h-8 bg-white flex items-center justify-center font-bold rounded">Mandiri</div>
              <div>
                <p class="font-semibold">No Rek: 1610011178808</p>
                <p class="text-xs">(a/n Baiq Maylinda Gemantari)</p>
              </div>
            </div>
            <div class="flex items-center gap-4 p-4 bg-white/50 rounded-lg border border-gray-200">
              <div class="w-16 h-8 bg-white flex items-center justify-center font-bold rounded">BRI</div>
              <div>
                <p class="font-semibold">No: 015701048596509</p>
                <p class="text-xs">(a/n Baiq Maylinda Gemantari)</p>
              </div>
            </div>
          </div>
        </section>

        <footer class="text-center mt-12 mb-8 px-6">
          <p class="text-xs italic mb-4">
            Merupakan suatu kehormatan dan kebahagiaan bagi kami apabila Anda berkenan hadir untuk memberikan doa restu.
          </p>
          <p class="text-sm font-semibold">Terima Kasih,</p>
          <h3 class="font-serif text-4xl text-[#B48F4C] mt-2">Tari & Awan</h3> 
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