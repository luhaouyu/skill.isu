FLASHING GSI ROM

Prerequisite:
- Unlocked Bootloader
- Vbmeta.img
- Downloaded GSI rom (a64-bgn/bvn)

BGN breakdown

b - if you have a/b partition
g - means gapps is included, if "v" it means vanilla rom (no gapps)
n - no root access, install root if necessary

- Backup your files and accounts if necessary
- Proper knowledge with what you're doing

#GSI Installation
Step 1: Reboot to Fastboot Mode with the Command
adb reboot fastboot

Step 2 Disable Verity & Verification:
For Mediatek: fastboot flash --disable-verity --disable-verification vbmeta vbmeta.img
For Unisoc: fastboot flash --disable-verity vbmeta vbmeta.img

Step 3: Copy and Paste the Following Code: 

Note: Adjust your active slot A or B
To Check:
fastboot getvar current-slot
A: Active Slot A
B: Active Slot B

#Detect Fastboot First
fastboot devices
#Delete System Partition
fastboot delete-logical-partition system_a
fastboot delete-logical-partition system_b
fastboot delete-logical-partition system_a-ccow
fastboot delete-logical-partition system_b-cow

#Create System Partition
fastboot create-logical-partition system_a 0
fastboot create-logical-partition system_b 0
fastboot create-logical-partition system_a-cow 0
fastboot create-logical-partition system_b-cow 0

# Delete Tr Partition
fastboot delete-logical-partition tr_carrier
fastboot delete-logical-partition tr_company
fastboot delete-logical-partition tr_mi
fastboot delete-logical-partition tr_preload
fastboot delete-logical-partition tr_product
fastboot delete-logical-partition tr_region
fastboot delete-logical-partition tr_theme

#Flash GSI
fastboot delete-logical-partition system_ext_a
fastboot delete-logical-partition system_ext_b
fastboot delete-logical-partition system_ext_a-cow
fastboot delete-logical-partition system_ext_b-cow
fastboot delete-logical-partition product_a
fastboot delete-logical-partition product_b
fastboot delete-logical-partition product_a-cow
fastboot delete-logical-partition product_b-cow

Step 4 Now you can install GSI by typing this
fastboot flash system_a [ Location of your GSI .img file ]
fastboot flash system_b [ Location of your GSI .img file ]

Step 5 Fastboot Reboot Recovery
In Recovery Wipe Data/Factory Reset For Stock Recovery

For Custom Recovery
Select Option Wipe
Select Option Advanced Wipe
Select Cache, Dalvik/ART, Data And Swipe For Execute
Reboot Recovery Again
Select Option Wipe
Select Format Data, Type Yes And Reboot System

Indonesian:
MEMASANG ROM GSI

Persyaratan:

- Bootloader tidak terkunci
- Vbmeta.img
- ROM GSI (a64-bgn/bvn) yang sudah diunduh

Penjelasan BGN

b - jika Anda memiliki partisi a/b
g - berarti GApps disertakan, jika "v" berarti ROM vanilla (tanpa GApps)
n - tidak ada akses root, instal root jika perlu

- Cadangkan file dan akun Anda jika perlu
- Pengetahuan yang memadai tentang apa yang Anda lakukan

#Pemasangan GSI
Langkah 1: Reboot ke Mode Fastboot dengan Perintah
adb reboot fastboot

Langkah 2 Disable Verity & Verification:
Untuk Mediatek: fastboot flash --disable-verity --disable-verification vbmeta vbmeta.img
Untuk Unisoc: fastboot flash --disable-verity vbmeta vbmeta.img

Langkah 3: Salin dan Tempel Kode Berikut: 

Catatan: Sesuaikan slot aktif Anda A atau B
Untuk Memeriksa:
fastboot getvar current-slot
A: Slot Aktif A
B: Slot Aktif B

#Deteksi Fastboot Terlebih Dahulu
fastboot devices

#Hapus Partisi Sistem
fastboot delete-logical-partition system_a
fastboot delete-logical-partition system_b
fastboot delete-logical-partition system_a-ccow
fastboot delete-logical-partition system_b-cow

#Buat Partisi Sistem
fastboot create-logical-partition system_a 0
fastboot create-logical-partition system_b 0
fastboot create-logical-partition system_a-cow 0
fastboot create-logical-partition system_b-cow 0

# Hapus Partisi Tr
fastboot delete-logical-partition tr_carrier
fastboot delete-logical-partition tr_company
fastboot delete-logical-partition tr_mi
fastboot delete-logical-partition tr_preload
fastboot delete-logical-partition tr_product
fastboot delete-logical-partition tr_region
fastboot delete-logical-partition tr_theme

#Flash GSI
fastboot delete-logical-partition system_ext_a
fastboot delete-logical-partition system_ext_b
fastboot delete-logical-partition system_ext_a-cow
fastboot delete-logical-partition system_ext_b-cow
fastboot delete-logical-partition product_a
fastboot delete-logical-partition product_b
fastboot delete-logical-partition product_a-cow
fastboot delete-logical-partition product_b-cow

Langkah 4 Sekarang Anda dapat menginstal GSI dengan mengetikkan ini
fastboot flash system_a [ Lokasi file GSI .img Anda ]
fastboot flash system_b [ Lokasi file GSI .img Anda ]

Langkah 5 Fastboot Reboot Recovery
Di Recovery, pilih Wipe Data/Factory Reset untuk Stock Recovery

Untuk Custom Recovery, pilih Opsi Wipe
Pilih Opsi Advanced Wipe
Pilih Cache, Dalvik/ART, Data, lalu geser untuk menjalankannya
Reboot Recovery lagi
Pilih Opsi Wipe
Pilih Format Data, ketik Yes, lalu reboot sistem
