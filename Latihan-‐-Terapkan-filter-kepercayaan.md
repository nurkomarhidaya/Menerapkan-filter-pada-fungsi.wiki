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

Dalam tugas ini, Anda mendaftarkan plugin yang membaca percakapan sebelumnya antara pengguna dan asisten.

1. Di file Program.cs, navigasikan ke metode.SyncPreviousChat
2. Tambahkan ke kernel dengan kode berikut:PreviousChatPlugin

C#
```
async Task SyncPreviousChat() {
    kernel.Plugins.AddFromType<PreviousChatPlugin>("PreviousChatPlugin");
}
```

3. Buat prompt obrolan dan konfigurasi templat prompt dengan kode berikut:

C#
```
async Task SyncPreviousChat() {
    kernel.Plugins.AddFromType<PreviousChatPlugin>("PreviousChatPlugin");

    var chatPrompt = @"{{PreviousChatPlugin.get_previous_conversation}}";
    var promptConfig = new PromptTemplateConfig(chatPrompt)
    {

    };
}
```

4. Tambahkan kode berikut untuk memercayai semua konten dalam templat perintah:

C#
```
var promptConfig = new PromptTemplateConfig(chatPrompt)
{
    AllowDangerouslySetContent = true
};
```

5. Terakhir, tambahkan kode untuk membuat dan memanggil fungsi dari templat perintah:

C#
```
async Task SyncPreviousChat() {
    kernel.Plugins.AddFromType<PreviousChatPlugin>("PreviousChatPlugin");

    var chatPrompt = @"{{PreviousChatPlugin.get_previous_conversation}}";
    var promptConfig = new PromptTemplateConfig(chatPrompt)
    {
        AllowDangerouslySetContent = true
    };

    var function = KernelFunctionFactory.CreateFromPrompt(promptConfig);
    var result = await kernel.InvokeAsync(function, []);
    Console.WriteLine(result);
}
```

6. Enter untuk menjalankan kode.dotnet run

Anda harus melihat beberapa rekomendasi destinasi untuk perjalanan ulang tahun romantis.

7. Anda dapat mencoba memodifikasi templat prompt untuk melihat perbedaannya, misalnya:

C#
```
var chatPrompt = @"
    <message role='user'>I need some destination recommendations for a company event. Our budget is $21,000</message>
    {{PreviousChatPlugin.get_previous_conversation}}
    ";

var promptConfig = new PromptTemplateConfig(chatPrompt);
```

Jika Anda menjalankan fungsi yang diperbarui, Anda harus mengabaikan percakapan sebelumnya dan sebagai gantinya menyarankan rekomendasi acara perusahaan.


Sekarang Anda berhasil berlatih menerapkan pengaturan kepercayaan ke templat prompt Anda. Kerja bagus! Anda dapat menghapus panggilan fungsi untuk mempersiapkan latihan berikutnya.SyncPreviousChat











