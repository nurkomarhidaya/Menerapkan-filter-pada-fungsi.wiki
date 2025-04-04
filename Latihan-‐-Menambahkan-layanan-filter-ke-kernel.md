Dalam latihan ini, Anda menambahkan fungsi filter yang akan meminta persetujuan pengguna sebelum mengizinkan agen memesan penerbangan atas nama mereka. Mari kita mulai!

1. Buka Program.cs di folder M04-Project.
2. Buat file baru bernama PermissionFilter.cs.
3. Masukkan kode berikut dalam file baru:

C#
```
#pragma warning disable SKEXP0001 
using Microsoft.SemanticKernel;

public class PermissionFilter : IFunctionInvocationFilter
{
    public async Task OnFunctionInvocationAsync(FunctionInvocationContext context, Func<FunctionInvocationContext, Task> next)
    {

    }
}
```

Dalam versi 1.30.0 dari Semantic Kernel SDK, filter fungsi dapat berubah dan memerlukan penekanan peringatan.

Dalam kode ini, Anda mengimplementasikan antarmuka. Metode ini selalu dipanggil setiap kali fungsi dipanggil dari agen AI.IFunctionInvocationFilterOnFunctionInvocationAsync

4. Tambahkan kode berikut untuk mendeteksi saat fungsi dipanggil:book_flight

C#
```
if (context.Function.PluginName == "FlightBooking" && context.Function.Name == "book_flight")
{

}

await next(context);
```

Kode ini menggunakan untuk menentukan plugin dan fungsi mana yang dipanggil.FunctionInvocationContext

5. Tambahkan logika berikut untuk meminta izin pengguna untuk memesan penerbangan:

C#
```
if (context.Function.PluginName == "FlightBooking" && context.Function.Name == "book_flight")
{
    Console.WriteLine("System Message: The agent requires an approval to complete this operation. Do you approve (Y/N)");
    Console.Write("User: ");
    string shouldProceed = Console.ReadLine()!;

    if (shouldProceed != "Y")
    {
        context.Result = new FunctionResult(context.Result, "The operation was not approved by the user");
        return;
    }
}

await next(context);
```

6. Arahkan ke file Program.cs.

7. Tambahkan filter izin ke kernel Anda menggunakan kode berikut:

C#
```
// Build the kernel
Kernel kernel = builder.Build();
kernel.FunctionInvocationFilters.Add(new PermissionFilter());
```

8. Ganti panggilan fungsi dengan kode berikut untuk memperbarui alur:await SyncPreviousChat();

C#
```
AddUserMessage("Find me a flight to Tokyo on the 19");
await GetReply();
GetInput();
await GetReply();
```

9. Masuk ke terminal untuk menguji filter baru Anda.dotnet run

Coba tolak permintaan persetujuan. Anda akan melihat respons yang mirip dengan output berikut:

Hasil
```
User: Find me a flight to Tokyo on the 19
Assistant: I found a flight to Tokyo on the 19th of January. The flight is with Air Japan and the price is $1200.
User: Y
System Message: The agent requires an approval to complete this operation. Do you approve (Y/N)
User: N
Assistant: I'm sorry, but I am unable to book the flight for you.
```






