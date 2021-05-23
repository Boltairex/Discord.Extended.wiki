
First you need to work is to install Discord.Extended from NuGet.

After instalation you need add new singleton to your ServiceCollection called ExtendedService, It provides for library a connection between your bot and prepared functions..

Here is example:

```cs
provider = new ServiceCollection()
                     .AddSingleton(Client)
                     .AddSingleton<ExtendedService>()
                     .BuildServiceProvider();
```

Then, in command module where you will use this library you need inherit from Extended class. Of course, at the start of file you need to add `using Discord.Extended;`.

Example:
```cs
using Discord;
using Discord.Commands;
using Discord.Extended;

public class Commands : Extended<SocketCommandContext>
{
}
```

If you do this, you are ready to use special functions that this library allows.

Note: If you will not inherit from Extended, you will be not allowed to use features from Discord.Extended

Note: You can inherit from Extended in multiple modules. One inheritance will not cover whole project.
