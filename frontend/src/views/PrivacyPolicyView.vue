<script setup lang="ts">
import { computed } from 'vue';
import { getActivePinia } from 'pinia';
import TentangPageLayout from '../components/tentang/TentangPageLayout.vue';
import TentangBreadcrumb from '../components/tentang/TentangBreadcrumb.vue';
import TentangHeroPanel from '../components/tentang/TentangHeroPanel.vue';
import TentangNotice from '../components/tentang/TentangNotice.vue';
import TentangFeatureBand from '../components/tentang/TentangFeatureBand.vue';
import { useSettingsStore, DEFAULT_PUBLIC_SETTINGS } from '../stores/settings.store';

/**
 * Seluruh informasi administratif dan kebijakan operasional yang tidak dapat
 * dipastikan dari kode sumber dikumpulkan pada satu konstanta ini agar mudah
 * dilengkapi oleh pengelola sebelum atau sesudah rilis.
 */
const PRIVACY_POLICY_TODOS = {
  effectiveDate: '[TODO: tanggal berlaku efektif]',
  lastUpdatedDate: '[TODO: tanggal terakhir diperbarui]',
  dataController: '[TODO: nama pengendali data]',
  dataProtectionOfficer: '[TODO: nama atau jabatan petugas pelindungan data pribadi]',
  inactiveAccountRetention:
    '[TODO: masa penyimpanan data akun yang dinonaktifkan dan prosedur penghapusan permanen]',
  auditLogRetention: '[TODO: masa penyimpanan catatan aktivitas keamanan (log audit)]',
  serverAccessLogPolicy:
    '[TODO: kebijakan pencatatan dan masa penyimpanan log akses server atau layanan hosting]',
  subjectRightsResponseTime:
    '[TODO: jangka waktu tanggapan atas permohonan pelaksanaan hak subjek data pribadi]',
} as const;

const settingsStore = getActivePinia() ? useSettingsStore() : null;

const institutionName = computed(
  () => settingsStore?.institutionName || DEFAULT_PUBLIC_SETTINGS.institutionName,
);
const contactAddress = computed(
  () => settingsStore?.contactAddress || DEFAULT_PUBLIC_SETTINGS.contactAddress,
);
const contactPhone = '0542 772158';
const contactEmail = 'kelurahanmanggar@gmail.com';

const tocItems = [
  { id: 'data-dikumpulkan', number: '1', label: 'Data yang Dikumpulkan' },
  { id: 'penggunaan-data', number: '2', label: 'Penggunaan Data' },
  { id: 'pihak-ketiga', number: '3', label: 'Pihak Ketiga' },
  { id: 'pihak-melihat-data', number: '4', label: 'Pihak yang Dapat Melihat Data' },
  { id: 'penyimpanan-keamanan', number: '5', label: 'Penyimpanan dan Keamanan' },
  { id: 'hak-pengguna', number: '6', label: 'Hak Pengguna dan Penghapusan Data' },
  { id: 'perubahan-kebijakan', number: '7', label: 'Perubahan Kebijakan' },
  { id: 'kontak', number: '8', label: 'Kontak' },
] as const;

const thirdPartyServices = [
  {
    name: 'Google (Layanan Masuk dengan Akun Google)',
    purpose: 'Autentikasi pengguna yang masuk menggunakan akun Google.',
    dataProcessed: 'Alamat email terverifikasi dan pengenal akun Google.',
  },
  {
    name: 'Cloudflare Turnstile',
    purpose: 'Perlindungan formulir autentikasi dari penyalahgunaan program otomatis (bot).',
    dataProcessed: 'Token pemeriksaan keamanan dan alamat IP perangkat saat formulir dikirimkan.',
  },
  {
    name: 'Resend',
    purpose: 'Pengiriman email kode verifikasi (OTP) saat pendaftaran akun.',
    dataProcessed: 'Alamat email tujuan dan isi pesan verifikasi.',
  },
  {
    name: 'OpenStreetMap',
    purpose: 'Penyediaan gambar peta dasar pada halaman Peta interaktif dan pemilih titik lokasi.',
    dataProcessed:
      'Peramban mengambil gambar peta langsung dari server OpenStreetMap sehingga alamat IP pengunjung terlihat oleh layanan tersebut.',
  },
  {
    name: 'Badan Meteorologi, Klimatologi, dan Geofisika (BMKG)',
    purpose: 'Penyediaan informasi prakiraan cuaca wilayah Kelurahan Manggar pada halaman Beranda.',
    dataProcessed:
      'Diambil berkala oleh server SIDATA dari layanan terbuka BMKG tanpa mengirimkan data pribadi pengunjung.',
  },
] as const;

const subjectRights = [
  {
    title: 'Hak atas Informasi, Akses, dan Salinan Data',
    description:
      'Meminta kejelasan tujuan pemrosesan serta akses dan salinan atas data pribadi Anda yang tersimpan di SIDATA.',
  },
  {
    title: 'Hak atas Perbaikan dan Pembaruan Data',
    description:
      'Meminta perbaikan atau pembaruan data pribadi yang tidak akurat; pemilik akun juga dapat memperbarui kata sandi melalui menu profil.',
  },
  {
    title: 'Hak Menarik Kembali Persetujuan dan Mengakhiri Pemrosesan',
    description:
      'Menarik kembali persetujuan pemrosesan data pribadi, termasuk mencabut izin lokasi peta kapan saja melalui pengaturan peramban.',
  },
  {
    title: 'Hak atas Penghapusan Data dan Pengajuan Keberatan',
    description:
      'Meminta penonaktifan akun atau penghapusan data pribadi yang tidak lagi diperlukan, serta mengajukan keberatan sesuai ketentuan UU PDP.',
  },
] as const;
</script>

<template>
  <TentangPageLayout>
    <TentangBreadcrumb label="Kebijakan Privasi" parent-label="Beranda" parent-to="/" />

    <TentangHeroPanel
      title="Kebijakan Privasi"
      subtitle="Penjelasan mengenai pengumpulan, penggunaan, penyimpanan, dan pelindungan data pribadi pada portal Sistem Informasi Data Terpadu Kelurahan (SIDATA)."
    />

    <TentangNotice heading="Komitmen Pelindungan Data Pribadi">
      <p>
        Portal <strong>SIDATA</strong> merupakan portal profil dan informasi statistik terbuka untuk
        <strong>{{ institutionName }}</strong
        >, bukan sistem layanan administrasi kependudukan yang memungut berkas permohonan warga.
        Pengelolaan data pribadi di dalam portal ini merujuk pada
        <strong
          >Undang-Undang Republik Indonesia Nomor 27 Tahun 2022 tentang Pelindungan Data Pribadi (UU
          PDP)</strong
        >.
      </p>
    </TentangNotice>

    <!-- Identitas Pengelola, Tanggal Berlaku & Navigasi Cepat -->
    <section
      class="bg-white px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="identitas-pengelola-title"
    >
      <div class="mx-auto max-w-5xl space-y-8">
        <div>
          <h2 id="identitas-pengelola-title" class="text-brand-navy text-lg font-bold">
            Informasi Dokumen &amp; Identitas Pengelola Data
          </h2>
          <p class="text-text-muted mt-2 text-base">
            Keterangan waktu pemberlakuan kebijakan serta pihak yang bertanggung jawab atas
            pemrosesan data pribadi di portal SIDATA.
          </p>

          <dl
            class="rounded-btn divide-border border-border mt-5 grid grid-cols-1 divide-y border bg-white sm:grid-cols-2 sm:divide-y-0"
          >
            <div class="sm:border-border p-5 sm:border-r sm:border-b">
              <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
                Tanggal Berlaku Efektif
              </dt>
              <dd class="text-brand-navy mt-1 text-base font-semibold">
                {{ PRIVACY_POLICY_TODOS.effectiveDate }}
              </dd>
            </div>
            <div class="sm:border-border p-5 sm:border-b">
              <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
                Terakhir Diperbarui
              </dt>
              <dd class="text-brand-navy mt-1 text-base font-semibold">
                {{ PRIVACY_POLICY_TODOS.lastUpdatedDate }}
              </dd>
            </div>
            <div class="sm:border-border p-5 sm:border-r">
              <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
                Pengendali Data Pribadi
              </dt>
              <dd class="text-brand-navy mt-1 text-base font-semibold">
                {{ PRIVACY_POLICY_TODOS.dataController }}
              </dd>
            </div>
            <div class="p-5">
              <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
                Petugas Pelindungan Data Pribadi
              </dt>
              <dd class="text-brand-navy mt-1 text-base font-semibold">
                {{ PRIVACY_POLICY_TODOS.dataProtectionOfficer }}
              </dd>
            </div>
          </dl>
        </div>

        <!-- Daftar Isi -->
        <nav
          aria-label="Daftar isi kebijakan privasi"
          class="rounded-btn border-border border bg-white p-5"
        >
          <p class="text-brand-navy text-sm font-bold tracking-wide uppercase">
            Ringkasan Bagian Kebijakan
          </p>
          <ol
            class="mt-3 grid grid-cols-1 gap-x-8 gap-y-2 text-sm sm:grid-flow-col sm:grid-cols-2 sm:grid-rows-4"
          >
            <li v-for="item in tocItems" :key="item.id">
              <a
                :href="`#${item.id}`"
                class="text-brand-navy focus-visible:outline-brand-navy inline-flex items-baseline gap-2 rounded-xs py-1 font-medium underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2"
              >
                <span class="shrink-0 font-bold">{{ item.number }}.</span>
                <span>{{ item.label }}</span>
              </a>
            </li>
          </ol>
        </nav>
      </div>
    </section>

    <!-- 1. Data yang Dikumpulkan -->
    <section
      id="data-dikumpulkan"
      class="bg-surface-muted px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-1-title"
    >
      <div class="mx-auto max-w-5xl space-y-6">
        <div>
          <h2 id="section-1-title" class="text-brand-navy text-lg font-bold">
            1. Data yang Dikumpulkan
          </h2>
          <p class="text-brand-navy mt-2 text-base leading-relaxed">
            SIDATA hanya mengumpulkan dan memproses data sesuai dengan cara Anda menggunakan portal
            ini:
          </p>
        </div>

        <div class="grid grid-cols-1 gap-5 md:grid-cols-2">
          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">
              a. Pengunjung Umum (Tanpa Akun) &amp; Fitur Lokasi Peta
            </h3>
            <ul class="text-brand-navy mt-2 list-disc space-y-1.5 pl-5 text-sm leading-relaxed">
              <li>
                <strong>Akses publik tanpa pelacak:</strong> Seluruh halaman publik dapat diakses
                tanpa akun. SIDATA tidak memasang analitik pelacak perilaku maupun pelacak iklan
                pihak ketiga.
              </li>
              <li>
                <strong>Lokasi pengunjung di halaman Peta:</strong> Jika Anda mengaktifkan fitur
                lokasi pada Peta, koordinat perangkat hanya disimpan sementara di memori peramban
                selama sesi tab untuk menghitung jarak dan
                <strong>tidak pernah dikirim ke server SIDATA</strong>.
              </li>
            </ul>
          </div>

          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">
              b. Pengguna Terdaftar (Pengguna, Editor, Administrator)
            </h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Bagi pengguna yang membuat akun atau memiliki akses pengelola, sistem menyimpan:
            </p>
            <ul class="text-brand-navy mt-2 list-disc space-y-1.5 pl-5 text-sm leading-relaxed">
              <li>
                Alamat email, status verifikasi email, serta kata sandi akun (atau pengenal akun
                Google).
              </li>
              <li>
                Peran akses (Pengguna, Editor, atau Administrator), status penggantian kata sandi
                awal, serta waktu pembuatan dan pembaruan akun.
              </li>
              <li>Kode verifikasi sekali pakai (OTP) selama proses aktivasi email.</li>
            </ul>
          </div>

          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">
              c. Cookie, Penyimpanan Peramban, dan Catatan Keamanan
            </h3>
            <ul class="text-brand-navy mt-2 list-disc space-y-1.5 pl-5 text-sm leading-relaxed">
              <li>
                <strong>Cookie &amp; penyimpanan lokal peramban:</strong> Digunakan untuk menjaga
                sesi masuk, keamanan autentikasi/formulir (OAuth &amp; CSRF), serta menyimpan
                preferensi antarmuka pengelola.
              </li>
              <li>
                <strong>Catatan aktivitas keamanan (log audit):</strong> Mencatat waktu, jenis
                aktivitas, alamat email dan peran pelaku, alamat IP, serta informasi peramban saat
                terjadi autentikasi atau perubahan konten.
              </li>
              <li>
                <strong>Log akses server atau layanan hosting:</strong>
                {{ PRIVACY_POLICY_TODOS.serverAccessLogPolicy }}.
              </li>
            </ul>
          </div>

          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">
              d. Data Pejabat, Ketua RT, dan Pengelola Komunitas
            </h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Untuk keterbukaan informasi dan pelayanan warga di {{ institutionName }}, pengelola
              mempublikasikan:
            </p>
            <ul class="text-brand-navy mt-2 list-disc space-y-1.5 pl-5 text-sm leading-relaxed">
              <li>
                Nama, nomor RT, nomor telepon/WhatsApp pelayanan, alamat, dan titik koordinat lokasi
                Ketua RT.
              </li>
              <li>
                Nama pengelola, nomor telepon, alamat, dan titik lokasi Bank Sampah Unit (BSU).
              </li>
              <li>
                Nama dan jabatan perangkat kelurahan (SOTK), serta nama dan afiliasi penulis pada
                halaman Cerita.
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. Penggunaan Data -->
    <section
      id="penggunaan-data"
      class="bg-white px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-2-title"
    >
      <div class="mx-auto max-w-5xl">
        <h2 id="section-2-title" class="text-brand-navy text-lg font-bold">2. Penggunaan Data</h2>
        <p class="text-text-muted mt-2 text-base">
          Data yang dikumpulkan digunakan untuk penyelenggaraan layanan portal SIDATA:
        </p>

        <ul class="mt-5 grid grid-cols-1 gap-4 sm:grid-cols-3">
          <li class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">
              Penyajian Informasi Publik Kelurahan
            </h3>
            <p class="text-brand-navy mt-1.5 text-sm leading-relaxed">
              Menampilkan statistik sektoral, cerita wilayah, publikasi resmi, peta fasilitas, serta
              direktori kontak Ketua RT dan Bank Sampah Unit bagi warga.
            </p>
          </li>
          <li class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">
              Autentikasi dan Pengelolaan Hak Akses
            </h3>
            <p class="text-brand-navy mt-1.5 text-sm leading-relaxed">
              Memverifikasi identitas pengguna, mengelola sesi masuk, serta memastikan hanya Editor
              dan Administrator berwenang yang dapat memperbarui konten.
            </p>
          </li>
          <li class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">Keamanan Sistem dan Audit Aktivitas</h3>
            <p class="text-brand-navy mt-1.5 text-sm leading-relaxed">
              Mencegah akses tanpa izin dan penyalahgunaan otomatis, membatasi laju permintaan
              berlebihan, serta mencatat riwayat perubahan konten.
            </p>
          </li>
        </ul>
      </div>
    </section>

    <!-- 3. Pihak Ketiga -->
    <section
      id="pihak-ketiga"
      class="bg-surface-muted px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-3-title"
    >
      <div class="mx-auto max-w-5xl space-y-5">
        <div>
          <h2 id="section-3-title" class="text-brand-navy text-lg font-bold">3. Pihak Ketiga</h2>
          <p class="text-brand-navy mt-2 text-base leading-relaxed">
            SIDATA tidak menjual atau menyewakan data pribadi kepada pihak mana pun. Untuk fungsi
            teknis tertentu, portal ini terintegrasi dengan layanan berikut:
          </p>
        </div>

        <div class="rounded-btn border-border overflow-x-auto border bg-white">
          <table class="divide-border text-brand-navy min-w-full divide-y text-left text-sm">
            <caption class="sr-only">
              Daftar layanan pihak ketiga yang digunakan oleh portal SIDATA
            </caption>
            <thead class="bg-brand-navy text-xs font-semibold tracking-wider text-white uppercase">
              <tr>
                <th scope="col" class="px-4 py-3.5 sm:px-6">Layanan Pihak Ketiga</th>
                <th scope="col" class="px-4 py-3.5 sm:px-6">Fungsi pada SIDATA</th>
                <th scope="col" class="px-4 py-3.5 sm:px-6">Data yang Diproses</th>
              </tr>
            </thead>
            <tbody class="divide-border divide-y bg-white">
              <tr v-for="service in thirdPartyServices" :key="service.name">
                <th scope="row" class="text-brand-navy px-4 py-4 align-top font-semibold sm:px-6">
                  {{ service.name }}
                </th>
                <td class="text-brand-navy px-4 py-4 align-top leading-relaxed sm:px-6">
                  {{ service.purpose }}
                </td>
                <td class="text-text-muted px-4 py-4 align-top leading-relaxed sm:px-6">
                  {{ service.dataProcessed }}
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="rounded-btn border-brand-navy/20 text-brand-navy border bg-white p-5 text-sm">
          <p class="leading-relaxed">
            <strong>Pemberitahuan pemrosesan lintas negara:</strong> Penyedia layanan di atas
            (Google, Cloudflare, Resend, dan OpenStreetMap) mengoperasikan infrastruktur global
            sehingga dapat memproses data teknis terkait pada server di luar wilayah Negara Kesatuan
            Republik Indonesia sesuai kebijakan privasi masing-masing layanan.
          </p>
        </div>
      </div>
    </section>

    <!-- 4. Pihak yang Dapat Melihat Data -->
    <section
      id="pihak-melihat-data"
      class="bg-white px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-4-title"
    >
      <div class="mx-auto max-w-5xl">
        <h2 id="section-4-title" class="text-brand-navy text-lg font-bold">
          4. Pihak yang Dapat Melihat Data
        </h2>
        <p class="text-text-muted mt-2 text-base">
          Akses terhadap data di dalam SIDATA dibatasi berdasarkan peran pengguna:
        </p>

        <div class="mt-5 grid grid-cols-1 gap-4 sm:grid-cols-3">
          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">Masyarakat Umum (Publik)</h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Hanya dapat melihat konten statistik, cerita, publikasi, serta informasi pejabat
              kelurahan, Ketua RT, dan pengelola BSU yang dipublikasikan (lihat Bagian 1.d).
            </p>
          </div>

          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">Editor Konten</h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Dapat mengelola data statistik dan konten publik serta melihat ringkasan perubahan
              konten terbaru, tanpa akses ke daftar akun pengguna maupun log audit keamanan.
            </p>
          </div>

          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">Administrator</h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Memiliki akses pengelolaan konten, manajemen akun dan peran pengguna, konfigurasi
              sistem, serta peninjauan log audit keamanan.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. Penyimpanan dan Keamanan -->
    <section
      id="penyimpanan-keamanan"
      class="bg-surface-muted px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-5-title"
    >
      <div class="mx-auto max-w-5xl space-y-6">
        <div>
          <h2 id="section-5-title" class="text-brand-navy text-lg font-bold">
            5. Penyimpanan dan Keamanan
          </h2>
          <p class="text-brand-navy mt-2 text-base leading-relaxed">
            Langkah pengamanan teknis dan ketentuan masa penyimpanan data pada SIDATA:
          </p>
        </div>

        <div class="grid grid-cols-1 gap-5 md:grid-cols-2">
          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">Langkah Pengamanan Data</h3>
            <ul class="text-brand-navy mt-2.5 list-disc space-y-2 pl-5 text-sm leading-relaxed">
              <li>
                <strong>Penyandian kata sandi dan OTP:</strong> Disimpan menggunakan penyandian satu
                arah (<em>hash</em>) yang tidak dapat dikembalikan ke teks aslinya, serta tidak
                pernah dicatat di dalam log audit.
              </li>
              <li>
                <strong>Pengamanan sesi dan formulir:</strong> Cookie sesi dilindungi dari pembacaan
                skrip peramban (<em>httpOnly</em>), cookie OAuth disandikan, dan setiap permintaan
                perubahan data dilindungi token anti-CSRF.
              </li>
              <li>
                <strong>Penghapusan metadata foto otomatis:</strong> Metadata bawaan kamera (EXIF,
                termasuk koordinat lokasi foto) dihapus otomatis saat foto diunggah.
              </li>
              <li>
                <strong>Pelindungan catatan keamanan:</strong> Log audit dilindungi dari pengubahan
                isi maupun penghapusan dari dalam aplikasi.
              </li>
            </ul>
          </div>

          <div class="rounded-btn border-border border bg-white p-5">
            <h3 class="text-brand-navy text-base font-bold">Masa Penyimpanan (Retensi) Data</h3>
            <ul class="text-brand-navy mt-2.5 list-disc space-y-2 pl-5 text-sm leading-relaxed">
              <li>
                <strong>Sesi masuk dan kode OTP:</strong> Token akses hanya disimpan di memori
                peramban selama sesi berlangsung, cookie pembaruan sesi berlaku 24 jam, dan kode OTP
                berlaku 15 menit (maksimal 5 percobaan gagal).
              </li>
              <li>
                <strong>Berkas media tidak terpakai:</strong> Unggahan yang batal dipasang atau
                dilepas dari konten publik dihapus melalui pemeliharaan terjadwal setelah masa
                tenggang.
              </li>
              <li>
                <strong>Data akun yang dinonaktifkan:</strong>
                {{ PRIVACY_POLICY_TODOS.inactiveAccountRetention }}.
              </li>
              <li>
                <strong>Catatan aktivitas keamanan (log audit):</strong> Mendukung pembersihan
                berkala per tingkat keparahan (kecuali catatan kritis yang belum ditinjau
                Administrator), mengacu pada {{ PRIVACY_POLICY_TODOS.auditLogRetention }}.
              </li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- 6. Hak Pengguna dan Penghapusan Data -->
    <section
      id="hak-pengguna"
      class="bg-white px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-6-title"
    >
      <div class="mx-auto max-w-5xl space-y-6">
        <div>
          <h2 id="section-6-title" class="text-brand-navy text-lg font-bold">
            6. Hak Pengguna dan Penghapusan Data
          </h2>
          <p class="text-text-muted mt-2 text-base">
            Hak-hak Anda sebagai Subjek Data Pribadi beserta mekanisme pelaksanaannya:
          </p>
        </div>

        <div class="grid grid-cols-1 gap-4 sm:grid-cols-2">
          <div
            v-for="right in subjectRights"
            :key="right.title"
            class="rounded-btn border-border border bg-white p-5"
          >
            <h3 class="text-brand-navy text-base font-bold">{{ right.title }}</h3>
            <p class="text-brand-navy mt-1.5 text-sm leading-relaxed">{{ right.description }}</p>
          </div>
        </div>

        <div class="grid grid-cols-1 gap-5 md:grid-cols-2">
          <div class="rounded-btn border-border bg-surface-muted border p-5">
            <h3 class="text-brand-navy text-base font-bold">
              Mekanisme Penonaktifan &amp; Penghapusan Akun Pengguna
            </h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Permohonan penghapusan akun diproses oleh Administrator melalui
              <strong>penonaktifan akun</strong> (<em>soft-delete</em>) yang langsung mencabut
              seluruh sesi masuk aktif dan menghentikan akses akun untuk menjaga keutuhan riwayat
              pengelolaan data.
            </p>
          </div>

          <div class="rounded-btn border-border bg-surface-muted border p-5">
            <h3 class="text-brand-navy text-base font-bold">
              Mekanisme Koreksi atau Penghapusan bagi Pihak Tanpa Akun
            </h3>
            <p class="text-brand-navy mt-2 text-sm leading-relaxed">
              Ketua RT, pengelola BSU, perangkat kelurahan, atau pihak lain yang datanya tercantum
              pada halaman publik (Bagian 1.d) dapat mengajukan koreksi atau penghapusan melalui
              kontak resmi pada Bagian 8 atau langsung di Kantor {{ institutionName }}. Jangka waktu
              tanggapan mengacu pada: {{ PRIVACY_POLICY_TODOS.subjectRightsResponseTime }}.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. Perubahan Kebijakan -->
    <section
      id="perubahan-kebijakan"
      class="bg-surface-muted px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-7-title"
    >
      <div class="mx-auto max-w-5xl">
        <h2 id="section-7-title" class="text-brand-navy text-lg font-bold">
          7. Perubahan Kebijakan
        </h2>
        <div class="rounded-btn border-border mt-4 border bg-white p-5 sm:p-6">
          <p class="text-brand-navy text-base leading-relaxed">
            Kebijakan Privasi ini dapat diperbarui sewaktu-waktu sesuai perkembangan fitur SIDATA,
            prosedur operasional di lingkungan {{ institutionName }}, atau perubahan peraturan
            perundang-undangan. Setiap pembaruan akan dipublikasikan pada halaman ini beserta
            tanggal perubahannya.
          </p>
        </div>
      </div>
    </section>

    <!-- 8. Kontak -->
    <section
      id="kontak"
      class="bg-white px-4 py-10 sm:px-6 sm:py-12"
      aria-labelledby="section-8-title"
    >
      <div class="mx-auto max-w-5xl">
        <h2 id="section-8-title" class="text-brand-navy text-lg font-bold">8. Kontak</h2>
        <p class="text-text-muted mt-2 text-base">
          Untuk pertanyaan mengenai Kebijakan Privasi ini atau pengajuan permohonan hak Subjek Data
          Pribadi, hubungi Kantor {{ institutionName }} melalui saluran berikut:
        </p>

        <dl
          class="rounded-btn divide-border border-border mt-5 grid grid-cols-1 divide-y border bg-white sm:grid-cols-3 sm:divide-x sm:divide-y-0"
        >
          <div class="p-5">
            <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
              Alamat Kantor
            </dt>
            <dd class="text-brand-navy mt-1 text-sm leading-relaxed">
              <p class="font-semibold">Kantor {{ institutionName }}</p>
              <p class="mt-0.5">{{ contactAddress }}</p>
            </dd>
          </div>
          <div class="p-5">
            <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
              Telepon Layanan
            </dt>
            <dd class="text-brand-navy mt-1 text-base font-semibold">
              <a
                :href="`tel:${contactPhone.replace(/[^0-9+]/g, '')}`"
                class="focus-visible:outline-brand-navy rounded-xs underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2"
              >
                {{ contactPhone }}
              </a>
            </dd>
          </div>
          <div class="p-5">
            <dt class="text-text-muted text-xs font-semibold tracking-wider uppercase">
              Email Kontak
            </dt>
            <dd class="text-brand-navy mt-1 text-base font-semibold">
              <a
                :href="`mailto:${contactEmail}`"
                class="focus-visible:outline-brand-navy rounded-xs break-all underline-offset-4 hover:underline focus-visible:outline-2 focus-visible:outline-offset-2"
              >
                {{ contactEmail }}
              </a>
            </dd>
          </div>
        </dl>
      </div>
    </section>

    <TentangFeatureBand heading="Permohonan Informasi Publik (PPID)">
      <p class="text-brand-navy mt-2 text-base">
        Untuk permohonan data atau dokumen informasi publik berdasarkan UU No. 14 Tahun 2008 tentang
        Keterbukaan Informasi Publik, silakan pelajari panduan alur resmi menuju PPID Pemerintah
        Kota Balikpapan.
      </p>
      <div class="mt-5">
        <RouterLink
          to="/permintaan-data"
          class="rounded-btn bg-brand-navy hover:bg-brand-navy-deep focus-visible:outline-brand-navy inline-flex min-h-[44px] items-center justify-center gap-2 px-5 py-2.5 text-base font-medium text-white transition-colors focus-visible:outline-2 focus-visible:outline-offset-2"
        >
          <span>Lihat Panduan Permintaan Data</span>
          <span aria-hidden="true">&rarr;</span>
        </RouterLink>
      </div>
    </TentangFeatureBand>
  </TentangPageLayout>
</template>
