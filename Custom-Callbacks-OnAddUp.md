# Introduction
As you can see, we use `Discord.Extended.OnAddUp(ref pagedMessage)` to adding new functions. Why?

Because that allows you to add your own functions, that gonna make very different things. You don't need to know how to use Delegate, but it's very useful thing to learn. So when we want to 'ping' us after clicking on emote, everything we have to do is:
```cs
using Discord;
using Discord.Commands;
using Discord.Extended;
using System;
using System.Threading.Tasks;

public class Commands : Extended<SocketCommandContext>
{
    [Command("test")]
    public async Task Test()
    {
        var pagedMessage = new PagedMessageCreator(Context.User)  // For now it's important to add us as owners 
                                                                  // (only author can respond on it in that case).
           .AddPage("1/3", "First page.")
           .AddPage("2/3", "Second page.")
           .AddPage("3/3", "Third page.")
           .AddInteractiveIEmote(new Emoji("🆗"), PingMeOnClick); // You don't even have to add brackets, cause it
                                                                  // conveys reference of PagedMessage.

        await SendPagedMessage(pagedMessage.Build());
    }

    public void PingMeOnClick(ref PagedMessage message)
    {
         // In next release, we will add a information about user who clicked the message. Of course you also can give us an ideas of new features.
         message.Owner.SendMessageAsync("You just clicked me, right?").GetAwaiter().GetResult();
         // The 'GetAwaiter()' and 'GetResult()' methods are optionally. They force thread to wait for result, when function is not asynchronous.
         // Either we just use 'await' behind the method.
    }
}
```
Result:

![Result](https://cdn.discordapp.com/attachments/826176993551974401/846773426106531930/unknown.png)

![Result](https://cdn.discordapp.com/attachments/846772310497034300/846772436606910524/unknown.png)

By the way, if you need ASCII codes of emojis, we prefer to use [EmojiPedia.](https://emojipedia.org/)

# Difference between Emoji and Emote

Emoji is just an ASCII code for displayed icon, that is shared between all social media like facebook, twitter and twitch. Discord use twitter emotes. Icons between social media can be different, but text-id's are the same.

Emote is Discord internal ID for Emote, that can be custom added by servers. In brief: You can add Emote on your server and use it in your bot anywhere across all servers (i tested it and i was suprised it works). It looks like bots have instant Nitro privileges. 

**tl;dr version:**
Emoji is global ID for all social media, Emote is internal ID across Discord, that is called "Custom Emotes" - added on servers.