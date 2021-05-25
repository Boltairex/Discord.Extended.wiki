# Introduction
I guess, you already setup your bot to work with our library.

Now we will look at how to create your own messages.

PagedMessage inherits from `Discord.Extended.InteractiveMessage`, to allow everyone to create your own classes, that are still compatible with `Discord.Extended.ExtendedService`, but now we will check out how to make simple PagedMessage.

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
        pagedMessage.AddPage("title","content");  // Method 1 of adding switchable content to message.
        pagedMessage.AddPage("content");          // Method 2 --=--
        pagedMessage.AddPage(new EmbedBuilder()); // Method 3 --=--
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
        pagedMessage.AddPages(someEmbeds); // Method accepts two forms: Array and List.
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

# Adding interactivity
In fact the most important thing we have to do.

For interactivity we using a delegate, called `Discord.Extended.OnAddUp`. It uses as argument `Discord.Extended.PagedMessage` reference, so basically it have all informations about your message. You can use it for your own Callbacks, but it's a little more complicated. Let's back to adding basic interactivity.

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
        var pagedMessage = new PagedMessageCreator()
           .AddPage("1/3", "I am first page.")
           .AddPage("2/3", "I am second page.")
           .AddPage("3/3", "I am third page.")
           // Implementation of emoji reaction system
           .AddInteractiveIEmote(new Emoji("◀️"), PagedEvents.PreviousPage)
           .AddInteractiveIEmote(new Emoji("▶️"), PagedEvents.NextPage);
    }
}
```

Woah, so much new code appeared. Don't worry, it's a little tricky way to write it all. Every method in `PagedMessageCreator` it returns itself, so you can use it in the same way as EmbedBuilder.

`AddIntereactiveIEmote(emote/emoji, action)` method accepts as first argument interface, called `IEmote`. Second argument it's a delegate i mentioned a little before (Discord.Extended.OnAddUp). Passed actions in code are built-in prefabs, and they look like this:

```cs
public static class PagedEvents
{
    public static void PreviousPage(ref PagedMessage message) => message.PreviousPage();
    public static void NextPage(ref PagedMessage message) => message.NextPage();
    public static void FirstPage(ref PagedMessage message) => message.SetPage(0);
    public static void LastPage(ref PagedMessage message) => message.SetPage(message.Pages.Length - 1);
}
```

As you can see, our message have earlier prepared functions for "NextPage", "PreviousPage", "FirstPage" and "LastPage". It is so basic that we just need it everywhere.

With all this code we have a method, that can switch it's content via clicking in emotes. You don't have to worry about optimizing ratelimit, because our library has 'Pending Changes System', and it will change message after a while with last operation done. Just try to spam emote in message and watch.

# Sending PagedMessage

Last step in our tutorial. We use custom asynchronous method to send message to current channel, called `SendPagedMessage(pagedMessage)`. As argument of course it accept `PagedMessage` object. In fact, everytime we use `PagedMessageCreator`, and it's a little difference.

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
        var pagedMessage = new PagedMessageCreator()
           .AddPage("1/3", "I am first page.")
           .AddPage("2/3", "I am second page.")
           .AddPage("3/3", "I am third page.")
           .AddInteractiveIEmote(new Emoji("◀️"), PagedEvents.PreviousPage)
           .AddInteractiveIEmote(new Emoji("▶️"), PagedEvents.NextPage);

        await SendPagedMessage(pagedMessage.Build()); // so just use method 'pagedMessage.Build()`.
    }
}
```

In fact that's all you need to know to create the most basic `PagedMessage`. It may be confusing, because im tried to explain every detail how it works and why it works, so word count in article compared to code lines is very inadequate.

If you want to learn more about it, just check another articles in our wiki, our just ask us on [Discord.](https://discord.gg/m6dyqugthp)
We hope you will stay with our library for longer.