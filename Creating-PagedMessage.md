# Introduction
I guess, you already setup your bot to work with our library.

Now we will look at how to create your own messages.

PagedMessage inherits from 'Discord.Extended.InteractiveMessage', to allow everyone to create your own classes, that are still compatible with `Discord.Extended.ExtendedService`, but now we will check out how to make simple PagedMessage.

```cs
using Discord;
using Discord.Commands;
using Discord.Extended;

// as in previous article, we have to implement Extended module by adding abstract class to your Command class.
public class Commands : Extended<SocketCommandContext>
{
    // Your functions
}
```

That's absolutely basic fundamental thing you need to do, either interactive messages won't work.

# Adding Pages
In next step we have to add our method.

```cs
using Discord;
using Discord.Commands;
using Discord.Extended;
using System.Threading.Tasks; // we really need it

public class Commands : Extended<SocketCommandContext>
{
    [Command("Test")]
    public async Task Test()
    {
        var pagedMessage = new PagedMessageCreator(); 
        pagedMessage.AddPage("title","content"); // Method 1 of adding switchable content to message.
        pagedMessage.AddPage("content");         // Method 2 --=--
        pagedMessage.AddPage(new EmbedBuilder()) // Method 3 --=--
    }
}
```

If you interested in 'how really it works', im gonna to explain this. If not, just skip to next step.

# Code Backstage
So, `PagedMessageCreator.AddPage()` accepts three forms of adding content.

```c#
pagedMessage.AddPage("title","content");  // Creates new embed and fill Title field with 'title' variable, and add to it
                                          // new field that contains 'content'.

pagedMessage.AddPage("content");          // Also creates new Embed, but Title will be set basing on Pages count.
                                          // Faster option to add multiple pages, when you don't need specified title.

pagedMessage.AddPage(new EmbedBuilder()); // Uses your EmbedBuilder as content, so everything you set in EmbedBuilder,
                                          // our system just use aswell with this difference, your output message will
                                          // be interactive.
```

# Adding multiple pages at once
There is any other option to add multiple pages at once? Of course, we know this pain with multiple lines of CTRL+C CTRL+V code.
Of course it's not the main reason we have implemented it. It's just simpler and allows kind of 'automation' in scripts.

```cs
using Discord;
using Discord.Commands;
using Discord.Extended;
using System.Threading.Tasks;

public class Commands : Extended<SocketCommandContext>
{
    [Command("Test")]
    public async Task Test()
    {
        EmbedBuilder[] someEmbeds = new EmbedBuilder[2] { new EmbedBuilder(), new EmbedBuilder() };

        var pagedMessage = new PagedMessageCreator(); 
        pagedMessage.AddPages(someEmbeds) // Method accepts two forms: Array and List.
    }
}
```

# String array to PagedMessageCreator
For 'string' fans, we don't allow to use string array to pass it into method, because it's can be replaced via multiple EmbedBuilders. For a bit lazy programmers, we have simple code that can do it for you.

```cs
using Discord;
using Discord.Commands;
using Discord.Extended;
using System.Threading.Tasks;

public class Commands : Extended<SocketCommandContext>
{
    [Command("Test")]
    public async Task Test()
    {
        string[] someStringArray = new string[3] { "Yes", "i am", "learning"};

        var pagedMessage = new PagedMessageCreator();
        foreach(string str in someStringArray)
        {
            pagedMessage.AddPage(str); // overload version without title.
        }
    }
}
```
That was simple, right?
