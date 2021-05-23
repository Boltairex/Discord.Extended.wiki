
First you need to work is to install Discord.Extended from NuGet.

After instalation you need to add new singleton to your ServiceCollection, called ExtendedService. It provides for library a connection between your bot and prepared by us functions and tools.

Here is an example:

```cs
using Discord.Commands;
using Discord.WebSocket;
using System;
using System.Reflection;
using Microsoft.Extensions.DependencyInjection;

    public class CommandHandler
    {
        public CommandService service { get; private set; }
        public DiscordSocketClient client { get; private set; }
        public IServiceProvider provider { get; private set; }

        public CommandHandler()
        {
            CommandServiceConfig conf = new CommandServiceConfig()
            {
                // it's recommended to use Asynchronous RunMode for multi-tasking, eventually use RunMode.Async 
                // on specified methods as Header.
                // [RunMode = RunMode.Async]
                DefaultRunMode = RunMode.Async, 
            };

            provider = new ServiceCollection()
                .AddSingleton(Program.Client)
                .AddSingleton<ExtendedService>()
                .BuildServiceProvider();

            service = new CommandService(Conf);
            service.AddModulesAsync(Assembly.GetEntryAssembly(), provider).GetAwaiter();
            //...
        }
    }
```
That's all, now Discord.Extended is configured to work with your bot.

Now in command module, where you will use this library, you need to inherit from Extended class. Of course, at the start of the file you need to add `using Discord.Extended;`.

Example:
```cs
using Discord;
using Discord.Commands;
using Discord.Extended;

public class Commands : Extended<SocketCommandContext>
{
    // Your functions goes here ofc.
}
```

If you do this, you are ready to use special functions that this library allows.

Note: If you will not inherit from Extended, you will be not allowed to use features from Discord.Extended

Note: You can inherit from Extended in multiple modules. One inheritance will not cover whole project.
