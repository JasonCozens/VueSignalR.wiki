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

### chat-hub-connection.ts

``` typescript
import _Vue from 'vue';
import { HubConnection, HubConnectionBuilder } from '@microsoft/signalr';
import SignalROptions from './signalr-options';

export default class ChatHubConnection {
  static install(Vue: typeof _Vue, options: SignalROptions): void {
    console.log('Installing SignalRConnection.');
    console.log(options);

    Vue.$chatHubConnection = new HubConnectionBuilder()
      .withUrl(options.hubUrl)
      .build();
  }
}
```

### main.ts

``` typescript
import Vue from 'vue';
import App from './App.vue';
import ChatHubConnection from './plugin/chat-hub-connection';
import SignalROptions from './plugin/signalr-options';

Vue.config.productionTip = false;

Vue.use(ChatHubConnection, new SignalROptions('/chat'));

new Vue({
  render: (h) => h(App),
}).$mount('#app');
```

### App.Vue

``` typescript
<script>
. . .
export default class App extends Vue {
  public chatHubConnection = Vue.$chatHubConnection;
}
</script>
```

Start the App and check the connection in the Vue debugger.

## Start the  Hub Connection

``` typescript
export default class ChatHubConnection {
  static install(Vue: typeof _Vue, options: SignalROptions): void {
    console.log('Installing SignalRConnection.');
    console.log(options);

    Vue.$chatHubConnection = new HubConnectionBuilder()
      .withUrl(options.hubUrl)
      .build();

    function start() {
      let startedPromise: Promise<void> = Vue.$chatHubConnection.start()
        .catch(err => {
          console.error('Failed to connect with hub', err);
          return new Promise((resolve, reject) => setTimeout(() => start().then(resolve).catch(reject), 5000))
        })
      return startedPromise;
    }
    Vue.$chatHubConnection.onclose(() => {
      if (!manuallyClosed) start();
    })

    // Start everything
    let manuallyClosed = false;
    start();
  }
}
```