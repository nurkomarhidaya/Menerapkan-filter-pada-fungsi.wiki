Filter di Semantic Kernel memberdayakan pengembang untuk mengelola dan mengamankan eksekusi fungsi dengan memungkinkan kontrol dan visibilitas yang terperinci. Mereka berperan penting dalam membangun solusi AI yang bertanggung jawab yang memenuhi standar perusahaan. Filter memvalidasi tindakan seperti izin pengguna atau memodifikasi interaksi dengan model AI untuk memastikan kepatuhan dan keandalan.

# Jenis filter

Kernel Semantik menawarkan tiga jenis filter untuk meningkatkan kontrol dan penyesuaian: Filter Pemanggilan Fungsi untuk mengelola eksekusi fungsi, Filter Render Prompt untuk memodifikasi perintah sebelum pengiriman, dan Filter Pemanggilan Fungsi Otomatis untuk mengarahkan alur kerja multi-langkah. Setiap jenis filter memenuhi kebutuhan tertentu, memungkinkan pengembang membangun solusi AI yang aman dan mudah beradaptasi.

# Filter Pemanggilan Fungsi

Filter ini berjalan setiap kali fungsi dijalankan, baik itu berasal dari prompt atau diimplementasikan di C#. Kemampuannya meliputi:

* Mengakses metadata tentang fungsi dan argumennya.
* Mencatat atau memvalidasi tindakan sebelum dan sesudah eksekusi.
* Mengganti hasil atau mencoba kembali operasi menggunakan model AI alternatif.

Berikut adalah contoh filter pemanggilan fungsi yang mencatat fungsi plugin yang dipanggil:

C#
```
public sealed class LoggingFilter(ILogger logger) : IFunctionInvocationFilter
{
    public async Task OnFunctionInvocationAsync(FunctionInvocationContext context, Func<FunctionInvocationContext, Task> next)
    {
        logger.LogInformation("Invoking: {PluginName}.{FunctionName}", context.Function.PluginName, context.Function.Name);

        await next(context);

        logger.LogInformation("Executed: {PluginName}.{FunctionName}", context.Function.PluginName, context.Function.Name);
    }
}
```

# Prompt Render Filter

Dipicu selama rendering perintah, filter ini memberikan kontrol atas bagaimana perintah diformat dan dikirimkan ke AI. Ini ideal untuk tugas-tugas seperti memodifikasi perintah untuk informasi sensitif (misalnya, redaksi PII) atau mengaktifkan caching semantik.

Berikut adalah contoh filter render prompt:

C#
```
public class SafePromptFilter : IPromptRenderFilter
{
    public async Task OnPromptRenderAsync(PromptRenderContext context, Func<PromptRenderContext, Task> next)
    {
        await next(context);

        // Modify prompt before submission
        context.RenderedPrompt = "Safe and sanitized prompt.";
    }
}
```

# Filter Pemanggilan Fungsi Otomatis

Filter ini hanya dipanggil selama proses pemanggilan fungsi otomatis. Itu dapat menyesuaikan atau bahkan mengakhiri alur kerja berdasarkan hasil perantara.

Berikut adalah contoh filter pemanggilan fungsi yang mengakhiri proses pemanggilan fungsi:

C#
```
public sealed class EarlyTerminationFilter : IAutoFunctionInvocationFilter
{
    public async Task OnAutoFunctionInvocationAsync(AutoFunctionInvocationContext context, Func<AutoFunctionInvocationContext, Task> next)
    {
        await next(context);

        var result = context.Result.GetValue<string>();
        if (result == "desired result")
        {
            context.Terminate = true;
        }
    }
}
```

# Mengintegrasikan filter fungsi

Untuk mengintegrasikan salah satu filter fungsi, Anda dapat menggunakan metode berikut:

* Injeksi Ketergantungan:

Tambahkan fungsi ke layanan KernelBuilder:

C#
```
builder.Services.AddSingleton<IFunctionInvocationFilter, LoggingFilter>();
```

* Properti Kernel:

Tambahkan fungsi ke daftar kernel:FunctionInvocationFilters

C#
```
kernel.FunctionInvocationFilters.Add(new LoggingFilter(logger));
```

Selalu panggil delegasi di filter fungsi Anda untuk mengizinkan filter berikutnya atau operasi utama dijalankan. Melewati langkah ini akan memblokir operasi.next

Dengan mengintegrasikan filter ini dengan cermat, Anda dapat meningkatkan fungsionalitas dan keamanan implementasi Kernel Semantik Anda, selaras dengan praktik terbaik untuk pengembangan AI yang bertanggung jawab.







