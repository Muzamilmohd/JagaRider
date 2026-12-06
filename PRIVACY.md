# Dasar Privasi JagaRide

_Kemas kini terakhir: 6 Disember 2026_ · [English: delete your account](#delete-your-jagaride-account-english)

JagaRide ("app ni") ialah app cuaca dan ride untuk penunggang motosikal di Malaysia. Dokumen ni
menerangkan data yang dikumpul, cara ia digunakan, dan hak anda. Hubungi: **ahmadmuzamilmohd@gmail.com**.

## Ringkasan
- JagaRide menggunakan **ID tanpa nama** (Firebase). Ia **tidak mengumpul nombor telefon**, dan emel hanya jika anda
  sendiri memilih "Sambung akaun Google" dalam Tetapan.
- Rekod ride, Garaj Motor dan tetapan **disimpan dalam telefon anda**. Jika Sandaran Google dihidupkan pada telefon,
  Android menyandarkannya ke akaun Google anda sendiri (lihat "Sandaran data").
- Lokasi dikongsi dengan kumpulan **hanya bila anda tekan "Mula kongsi"**, dan ia **disulitkan hujung-ke-hujung** —
  pelayan tidak boleh membacanya.

## Data yang digunakan

**Lokasi.** Digunakan untuk menyemak hujan di sekeliling anda, merekod ride, dan (hanya bila anda pilih)
berkongsi lokasi live dengan kumpulan ride anda.
- Koordinat titik semakan dihantar ke `api.open-meteo.com` untuk data cuaca.
- Imej radar dimuat turun dari `rainviewer.com`; jubin peta dari `openstreetmap.org`; laluan dan carian
  tempat dari `router.project-osrm.org`, `nominatim.openstreetmap.org` dan `photon.komoot.io`.
- Lokasi di latar belakang ("Benarkan sepanjang masa") digunakan hanya untuk amaran hujan dan auto rekod
  ride, dan hanya jika anda membenarkannya. Anda boleh guna app tanpa kebenaran ini.

**Lokasi yang dikongsi dengan kumpulan.** Bila anda tekan "Mula kongsi", lokasi, nama panggilan dan mesej
pantas anda dihantar ke Firebase Realtime Database (Google) **dalam bentuk disulitkan**. Kunci penyulitan
diperoleh daripada kod kumpulan yang hanya ada pada ahli kumpulan. Pelayan menyimpan teks sulit sahaja.
Perkongsian berhenti secara automatik pada masa yang anda pilih, atau bila anda tekan "Henti".

**Pertandingan kumpulan (pilihan, lalai mati).** Jika anda hidupkan "Sertai" dalam sesebuah kumpulan, ringkasan minggu dan bulan semasa (nama panggilan, jumlah km, laju purata, bilangan ride, lencana yang dibuka, serta nama motor yang anda isi sendiri, dan nombor versi app) dikira dalam telefon dan dihantar ke Firebase **dalam bentuk disulitkan** dengan kunci kumpulan, supaya ahli lain boleh melihat ranking. Lokasi dan laluan ride tidak dihantar. Bila anda matikan "Sertai" atau keluar kumpulan, ringkasan anda dipadam dari kumpulan itu.

**Komuniti JagaRide (pilihan, lalai mati).** Kumpulan tetap untuk ranking terbuka. Kuncinya ada dalam app, jadi ringkasan yang sama (nama panggilan, km, laju purata, bilangan ride, lencana, nama motor, versi app) **tidak disulitkan daripada pengguna app lain** dan boleh dilihat oleh semua yang sertai, termasuk orang yang tak dikenali. Lokasi dan laluan tidak dikongsi. Matikan "Sertai" untuk memadam entri anda.

**Clan Grand Prix (pilihan, bergantung pada "Sertai" Grand Prix; lalai mati).** Bila anda hidupkan Grand Prix, anda diberi satu daripada tiga clan (nombor 0 hingga 2), dipilih sistem supaya seimbang. Clan ditetapkan semula setiap bulan (satu clan bagi setiap bulan, cth. 2026-12). Ke Firebase dihantar: nombor clan, jumlah km bulan semasa dan bulan lepas, ride terjauh bulan itu, nombor clan bulan lepas, kunci bulan (cth. 2026-12) dan masa pelayan. Data ini disimpan sebagai **teks biasa (tidak disulitkan)**, dikaitkan dengan ID tanpa nama pengguna (bukan nama panggilan atau nama motor), dan **boleh dilihat oleh pengguna Grand Prix lain** untuk papan clan. Lokasi dan laluan tidak dikongsi. Matikan Grand Prix untuk memadam angka km anda; clan bulan itu kekal bagi ID itu supaya anda tidak bertukar clan dalam bulan yang sama.

**Keputusan bulanan dan trofi (v3.25).** Selepas sesebulan tamat, app anda (atau pengguna Grand Prix lain) menyimpan keputusan bulan itu sekali di `results/{bulan}` dalam Firebase: ID tanpa nama tiga rider teratas bagi jarak dan ride terjauh, jumlah km setiap clan dan clan pemenang, nilai km tiga rider teratas serta cap masa pelayan. Arkib ini tidak dipadam apabila anda mematikan Grand Prix (arkib bulanan tanpa nama; e-mel kami untuk membuang sesuatu ID). Ini disimpan sebagai **teks biasa (tidak disulitkan)** dan boleh dilihat oleh semua pengguna Grand Prix; ia tidak mengandungi nama panggilan, nama motor, lokasi atau laluan. Trofi yang anda menang disimpan dalam telefon, dan ID trofi (cth. 2026-11:d:1) turut dimasukkan dalam ringkasan lencana yang dihantar ke kumpulan anda: disulitkan dengan kunci kumpulan untuk kumpulan biasa, tetapi dalam Komuniti JagaRide kuncinya ada dalam app sehingga ia boleh dilihat pengguna lain yang sertai.

**Sambung akaun Google (pilihan, v3.27).** Dalam Tetapan anda boleh menyambung akaun Google supaya identiti tanpa nama anda (dan trofi) boleh dipulihkan di telefon baharu. Log masuk dibuat melalui Google (Credential Manager); app menerima token ID dan menghantarnya ke Firebase Authentication, yang memautkan akaun Google itu pada ID tanpa nama sedia ada. Firebase menyimpan **alamat e-mel dan ID akaun Google** anda; e-mel juga disimpan dalam telefon untuk dipaparkan di Tetapan. E-mel tidak dimasukkan dalam data Grand Prix, kumpulan atau papan pendahulu dan tidak dikongsi dengan pengguna lain. Kata laluan Google anda tidak pernah dilihat oleh app. Jika anda tidak menyambungnya, tiada e-mel dikumpul.

**Padam akaun (v3.27).** Dalam Tetapan → Akaun anda boleh memutuskan akaun Google atau memilih "Padam akaun dan data". Ini memadam daripada Firebase: ringkasan Grand Prix (`stats`), penyertaan dan ringkasan kumpulan, lokasi kongsi, mesej pantas anda dan, jika disambung, pengguna Firebase Authentication (termasuk e-mel Google). Tidak boleh dipadam kerana ia direka tulis-sekali dan tanpa nama: nombor clan bagi bulan yang sudah ditetapkan, arkib keputusan bulanan `results/` dan laporan rider. Data dalam telefon (ride, garaj, trofi) kekal sehingga anda padam app. Tanpa app, hantar e-mel kepada pembangun (alamat dalam senarai Play) dengan ID tanpa nama anda untuk permintaan padam.

**Lapor rider.** Anda boleh melaporkan nama atau motor rider lain yang menyinggung. Satu rekod dihantar ke Firebase: ID tanpa nama anda, ID tanpa nama rider yang dilaporkan dan masa pelayan (tiada nama atau teks lain). Laporan hanya disemak oleh pembangun; rider yang dilaporkan kekal dalam ranking sehingga pembangun bertindak. Persetujuan Grand Prix direkod dalam telefon; tanpanya tiada data dihantar ke komuniti.

**Versi app (v3.29).** Sekali sehari app menghantar ke Firebase: ID tanpa nama anda, nombor versi app, sama ada ia build beta, dan masa pelayan. Ia hanya digunakan oleh pembangun untuk mengira berapa telefon menggunakan setiap versi; pengguna lain tidak boleh membacanya. Rekod ini dipadam bersama "Padam akaun dan data".

**Aktiviti fizikal.** Sensor gerakan Google digunakan untuk mengesan bila anda mula menunggang, supaya
auto rekod ride boleh bermula. Tiada data aktiviti dihantar ke mana-mana.

## Data yang TIDAK dikumpul
Tiada nama, emel, nombor telefon, senarai kenalan, atau pengecam pengiklanan. Tiada analitik pihak ketiga.
Tiada iklan. JagaRide tidak menghantar rekod ride, laluan dan Garaj Motor ke pelayan kami; satu-satunya salinan di luar telefon ialah
sandaran Android ke akaun Google anda sendiri (lihat "Sandaran data").

## Perkongsian data
Lokasi kongsi (disulitkan) disimpan di Firebase, dikendalikan oleh Google — lihat
https://firebase.google.com/support/privacy. Permintaan cuaca, peta dan laluan pergi ke penyedia yang
disenaraikan di atas. Tiada data dijual kepada sesiapa.

## Sandaran data
JagaRide menggunakan Sandaran Automatik Android. Jika Sandaran Google dihidupkan pada telefon anda, Android menyimpan
salinan tetapan, rekod ride dan laluan, Garaj Motor (termasuk gambar motor), tempat Rumah/Kerja, serta kumpulan dan
kod jemputan ke dalam sandaran akaun Google yang anda pilih. Salinan ini dikendalikan oleh Google, bukan oleh kami,
dan kami tidak boleh mengakses atau membacanya. Ia tidak dikira dalam storan Google Drive anda. Token log masuk
Firebase, widget dan status trip aktif tidak disandarkan, dan lokasi live tidak disandarkan.
Data dipulihkan bila anda memasang semula app atau menukar telefon dengan akaun Google yang sama. Untuk menukar akaun
sandaran, atau mematikannya: Tetapan telefon → Google → Semua perkhidmatan → Sandaran. Anda juga boleh memadam sandaran
di situ. Maklumat lanjut: https://support.google.com/android/answer/2819582

## Fail export (pindah dari versi GitHub)
Pengguna versi GitHub boleh mengexport data (tetapan, rekod ride dan laluan, Garaj Motor, tempat Rumah/Kerja, kumpulan dan
kod jemputan) ke satu fail yang disulitkan dengan kata laluan pilihan anda, kemudian mengimportnya dalam versi Google Play.
Fail disimpan hanya di tempat yang anda pilih; JagaRide tidak menghantarnya ke mana-mana. Kami tidak boleh memulihkan
kata laluan yang terlupa. Padam fail itu selepas selesai.

## Penyimpanan dan pemadaman
Data dalam telefon dipadam bila anda nyahpasang app atau kosongkan datanya (sandaran Google, jika ada, kekal sehingga
anda memadamnya). Lokasi kongsi di Firebase
dibuang bila anda berhenti berkongsi atau keluar kumpulan. Untuk sebarang pertanyaan atau permintaan
pemadaman, emel **ahmadmuzamilmohd@gmail.com**.

## Kanak-kanak
JagaRide bukan untuk kanak-kanak di bawah 13 tahun.

## Perubahan
Sebarang perubahan pada dasar ini akan dikemas kini di halaman ini dengan tarikh baharu di atas.

## Delete your JagaRide account (English)

**In the app:** open JagaRide → Settings (⚙️) → Account → **Delete account and data** → confirm.

This removes from our server (Firebase): your Grand Prix summary and monthly stats, your group memberships and group
summaries, any shared location, your quick messages, your app-version record and your Firebase account, including
the Google email if you connected one. Rides, garage and trophies stored on your phone stay until you uninstall the app.

Kept because they are anonymous and write-once by design: the clan number already assigned for the current month,
the anonymous monthly results archive, and anonymous rider reports.

**Delete some data, keep the account:** turn off "Join" in a group or Grand Prix to delete your summary and km
stats there; leave a group to delete your entry in it; tap "Stop" sharing to delete your shared location.

**Without the app:** email **ahmadmuzamilmohd@gmail.com** with the subject "Delete JagaRide account" and the
rider name and bike name you use in the app, so we can find your record. We delete the data listed above within 30 days.
