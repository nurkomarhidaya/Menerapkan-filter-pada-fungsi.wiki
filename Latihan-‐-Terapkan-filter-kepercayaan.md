Untuk latihan ini, Anda menggunakan percakapan obrolan sebelumnya antara pengguna dan asisten untuk menghasilkan respons baru. Untuk melakukan ini, Anda perlu mempercayai hasil fungsi. Mari kita mulai!

## Siapkan lingkungan pengembangan Anda

Untuk latihan ini, proyek awal tersedia untuk Anda gunakan. Gunakan langkah-langkah berikut untuk menyiapkan proyek awal:

Anda harus menginstal Visual Studio Code dan .NET Framework 8.0 untuk menyelesaikan langkah-langkah ini. Anda mungkin juga perlu menginstal ekstensi 1. Visual Studio Code C# Dev Kit.

1. Buka Visual Studio Code.
2. Di bawah bagian Visual Studio Code Start, pilih Kloning Repositori Git.
3. Di bilah URL, masukkan https://github.com/MicrosoftLearning/MSLearn-Develop-AI-Agents-with-Azure-OpenAI-and-Semantic-Kernel-SDK.git
4. Di File Explorer, buat folder baru di lokasi yang mudah ditemukan dan diingat, seperti folder di Desktop Anda.
5. Klik tombol Pilih sebagai Tujuan Repositori.
   Anda harus masuk ke GitHub agar berhasil mengkloning proyek.
6. Buka proyek di Visual Studio Code.
7. Buka file appsettings.json dan perbarui nilainya dengan ID model, titik akhir, dan kunci API Azure OpenAI Services Anda.

JSON
```
{
    "modelId": "gpt-35-turbo-16k",
    "endpoint": "",
    "apiKey": ""
}
```

8. Di Explorer, klik kanan folder M04-apply-filters-on-functions/M04-Project dan klik Buka di Terminal Terintegrasi.
9. Perluas folder M04-apply-filters-on-functions/M04-Project.

Anda akan melihat file "Program.cs".

Sekarang Anda siap untuk memulai latihan. Semoga sukses!

# Memercayai hasil panggilan fungsi


