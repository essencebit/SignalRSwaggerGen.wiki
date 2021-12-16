# Welcome to the SignalRSwaggerGen wiki!

Nuget link: https://www.nuget.org/packages/SignalRSwaggerGen/

This package can be used to generate Swagger documentation for SignalR hubs.

### USAGE

Let's look at how we can use this package to enable Swagger documentation for our SignalR hubs.

First we decorate our hubs with attributes from **SignalRSwaggerGen.Attributes** namespace:

    // simple hub example using attributes to explicitly configure the hub, its methods and their arg
    [SignalRHub(path: "/hubs/SomeHub")]
    public class SomeHub : Hub
    {
        [SignalRMethod(name: "nameOfTheMethodCalledOnTheClientSide", operationType: OperationType.Put)] 
        public async Task SomeMethod([SignalRArg] int arg1, [SignalRArg] object arg2, CancellationToken cancellationToken = default)
        {
            await Clients.All.SendAsync("nameOfTheMethodCalledOnTheClientSide", arg1, arg2, cancellationToken);
        }

        [SignalRMethod(name: "nameOfOtherMethodCalledOnTheClientSide", operationType: OperationType.Put)] 
        public async Task SomeOtherMethod([SignalRArg] int arg1, [SignalRArg] object arg2, CancellationToken cancellationToken = default)
        {
            await Clients.All.SendAsync("nameOfOtherMethodCalledOnTheClientSide", arg1, arg2, cancellationToken);
        }
    }

    // or as an alternative we can use AutoDiscover option on the hub in order to configure it automatically
    [SignalRHub(autoDiscover: AutoDiscover.MethodsAndArgs)]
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

    // strongly typed hub example using AutoDiscover option
    public class SomeSomeStronglyTypedHub : Hub<ISomeStronglyTypedHub>
    {
        public async Task SomeMethod(int arg1, object arg2)
        {
            await Clients.All.SomeMethod(arg1, arg2);
        }
    }
    
    [SignalRHub(autoDiscover: AutoDiscover.MethodsAndArgs)]
    public interface ISomeStronglyTypedHub
    {
        Task SomeMethod(int arg1, object arg2);
    }

Second and last, we add **SignalRSwaggerGen.SignalRSwaggerGen** class as document filter for Swagger generator:

    services.AddSwaggerGen(options =>
    {
        options.SwaggerDoc("v1", new OpenApiInfo { Title = "Some API v1", Version = "v1" });
        options.DocumentFilter<SignalRSwaggerGen.SignalRSwaggerGen>(new List<Assembly> { typeof(SomeHub).Assembly, typeof(SomeHubFromAnotherAssembly).Assembly });
    });

Note that for some attribute params, if we do not specify values for them, default values from **SignalRSwaggerGen.Constants** class will be picked automatically. Also it's worth mentioning once more the **AutoDiscover** option available for _SignalRHub_ attribute and _SignalRMethod_ attribute, which can be used if you're `lazy` and do not want to explicitly decorate all the methods and their args with attributes in order to make them appear in the Swagger doc. As for hiding stuff, you can use _SignalRHidden_ attribute and the methods and args marked with this attribute will not be displayed in Swagger doc. Moreove, there are some placeholders defined in **SignalRSwaggerGen.Constants** class which are automatically replaced during documentation generation. **Constants.HubNamePlaceholder** in "_path_" parameter of _SignalRHub_ attribute will be replaced with the name of the class holding this attribute. **Constants.MethodNamePlaceholder** in "_name_" parameter of _SignalRMethod_ attribute will be replaced with the name of the method holding this attribute.

Hope this tutorial and package helps you. Good luck! :)