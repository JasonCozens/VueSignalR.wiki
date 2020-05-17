# Integrating Vue and ASP.NET Core

Why do we wan to integrate Vue with ASP.NET Core? We could develop the ASP.NET Core site, that is going to use SignalR in the next example, and Vue separately. The problem with this is that we then have to manage CORS issues. By serving everything from the same host we avoid CORS simplifying things and hopefully making things a  bit more secure.

## Create an ASP.NET Solution

* Create an Empty ASP.NET Core Web Application
* Add a Vue project to ASP.NET project. - vue create client-app
* Add VueCliMiddleware package - using nuget package manager
* Edit Startup.cs

### Add a Vue project to ASP.NET project. - ```vue create client-app```

Go into the VueSignalR project directory.

``` powershell
PS . . .\VueSignalR\examples\vuesr-02\VueSignalR> vue create client-app

PS . . .\VueSignalR\examples\vuesr-02\VueSignalR> Move-Item client-app ClientApp
```

The project directory should be as follows:

``` powershell
PS . . .\VueSignalR\examples\vuesr-02> Get-ChildItem .\VueSignalR\


    Directory: . . .\VueSignalR\examples\vuesr-02\VueSignalR


Mode                LastWriteTime         Length Name
----                -------------         ------ ----
d-----       15/05/2020     19:33                ClientApp
d-----       15/05/2020     19:07                Properties
-a----       15/05/2020     19:07            718 Program.cs
-a----       17/05/2020     12:17           1870 Startup.cs
-a----       17/05/2020     12:17            250 VueSignalR.csproj
```

### Edit Startup.cs

``` csharp
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddSpaStaticFiles(configuration =>
            {
                configuration.RootPath = "ClientApp/dist";
            });
        }
```

*Explain what this does.*

``` csharp
        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseRouting();

            app.UseStaticFiles();
            app.UseSpaStaticFiles();

            app.UseEndpoints(endpoints =>
            {
                if (env.IsDevelopment())
                {
                    endpoints.MapToVueCliProxy(
                        "{*path}",
                        new SpaOptions { SourcePath = "ClientApp" },
                        npmScript: "serve",
                        regex: "Compiled successfully");
                }
            });

            app.UseSpa(spa =>
            {
                spa.Options.SourcePath = "ClientApp";
            });
        }
```

*Explain how all of this works.^

### Start the Visual Studio Project

You are now in a position to run your project from visual studio. Doing this will start the Vue application with the same host as the Visual Studio application.

NOTE: You might need to run this using http rather than https.