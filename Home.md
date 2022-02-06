# Welcome to the SignalRSwaggerGen wiki!

Nuget link: https://www.nuget.org/packages/SignalRSwaggerGen/

This package can be used to generate Swagger documentation for SignalR hubs.

### USAGE

Let's look at the most simple example of how we can use this package to enable Swagger documentation for our SignalR hubs.

First we decorate our hubs with attributes from **SignalRSwaggerGen.Attributes** namespace:

_Simple hub_

    [SignalRHub]
    public class SomeHub : Hub
    {
        public async Task SomeMethod(int arg1, object arg2, [SignalRHidden] CancellationToken cancellationToken = default)
        {
            await Clients.All.SendAsync(nameof(SomeMethod), arg1, arg2, cancellationToken);
        }

        public async Task SomeOtherMethod(int arg1, object arg2, [SignalRHidden] CancellationToken cancellationToken = default)
        {
            await Clients.All.SendAsync(nameof(SomeOtherMethod), arg1, arg2, cancellationToken);
        }
    }

_Strongly typed hub_

    [SignalRHub]
    public interface ISomeStronglyTypedHub
    {
        Task SomeMethod(int arg1, object arg2);
    }
    
    public class SomeSomeStronglyTypedHub : Hub<ISomeStronglyTypedHub>
    {
        public async Task SomeMethod(int arg1, object arg2)
        {
            await Clients.All.SomeMethod(arg1, arg2);
        }
    }

Second and last, we add **SignalRSwaggerGen** to Swagger generator:

    services.AddSwaggerGen(options =>
    {
        options.SwaggerDoc("v1", new OpenApiInfo { Title = "Some API v1", Version = "v1" });
        // some other configs
        options.AddSignalRSwaggerGen();
    });

That's it!

For more complex scenarios, please check the XML documentation of the API.

Hope this tutorial and package helps you. Good luck! :)