# Adding SignalR

* Add a Hubs folder
* Add a SignalR hub - e.g. ChatHub
* Add SignalR service and endpoint for ChatHub


## Server Side

### Add ChatHub

``` csharp
using Microsoft.AspNetCore.SignalR;
using System.Threading.Tasks;

namespace VueSignalR.Hubs
{
    public class ChatHub : Hub
    {
        public async Task Broadcast(string name, string message)
        {
            await Clients.All.SendAsync("newMessage", name, message);
        }
    }
}
```

``` csharp
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSignalR();

            services.AddSpaStaticFiles(configuration =>
            {
                configuration.RootPath = "ClientApp/dist";
            });
        }
```

``` csharp
           app.UseEndpoints(endpoints =>
            {
                endpoints.MapHub<ChatHub>("/chat");

                if (env.IsDevelopment())
                {
                    endpoints.MapToVueCliProxy(. . .);
                }
            });
```

### Start the project

## Client Side

``` powershell
npm install @microsoft/signalr
```