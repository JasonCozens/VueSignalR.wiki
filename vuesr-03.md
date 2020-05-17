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

### hub-connections.d.ts

``` typescript
import Vue from 'vue'
import { HubConnection } from '@microsoft/signalr';

### hub-connections.d.ts

declare module 'vue/types/vue' {

  interface VueConstructor {
    $chatHubConnection: HubConnection;
  }
}
```

### signalr-options.ts

``` typescript
export default class SignalROptions {
  public hubUrl!: string;

  constructor(hubUrl: string) {
    this.hubUrl = hubUrl;
  }
}
```