# Welcome to the SignalRSwaggerGen wiki!

Nuget link: https://www.nuget.org/packages/SignalRSwaggerGen/

This package can be used to generate Swagger documentation for SignalR hubs.

### USAGE

Let's look at how we can use this package to enable Swagger documentation for our SignalR hubs.

First we decorate our hubs with attributes from **SignalRSwaggerGen.Attributes** namespace:

    [SignalRHub(path: "/hubs/SomeHub")]
    public class SomeHub : Hub
    {
        [SignalRMethod(name: "nameOfTheMethodCalledOnTheClientSide", operationType: OperationType.Put)] 
        public async Task SomeMethod([SignalRArg] int arg1, [SignalRArg] object arg2, CancellationToken cancellationToken = default)
        {
            if (Clients == null) return;
            await Clients.All.SendAsync("nameOfTheMethodCalledOnTheClientSide", arg1, arg2, cancellationToken);
        }
    }

Note that if we do not specify values for attribute params, default values from **SignalRSwaggerGen.Constants** class will be picked

Second and last we add **SignalRSwaggerGen.SignalRSwaggerGen** class as document filter for Swagger generator:

    services.AddSwaggerGen(options =>
    {
        options.SwaggerDoc("v1", new OpenApiInfo { Title = "Some API v1", Version = "v1" });
        options.DocumentFilter<SignalRSwaggerGen.SignalRSwaggerGen>(new List<Assembly> { typeof(SomeHub).Assembly, typeof(SomeHubFromAnotherAssembly).Assembly });
    });

Also it's worth mentioning that there are some placeholders defined in **SignalRSwaggerGen.Constants** class which are automatically replaced during documentation generation. **Constants.HubNamePlaceholder** in "_path_" parameter of **SignalRHub** attribute will be replaced with the name of the class holding this attribute. **Constants.MethodNamePlaceholder** in "_name_" parameter of **SignalRMethod** attribute will be replaced with the name of the method holding this attribute.

Aditionally we can dinamically map hubs to their paths using constants from **SignalRSwaggerGen.Constants** class like this:

    app.UseEndpoints(x =>
    {
        x.MapHub<SomeHub>(typeof(SomeHub).GetCustomAttribute<SignalRHubAttribute>().Path.Replace(Constants.HubNamePlaceholder, typeof(SomeHub).Name));
    });

Hope this tutorial and package helped you. Good luck! :)