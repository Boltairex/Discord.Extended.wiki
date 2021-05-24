# Introduction
As you can see, we use `Discord.Extended.OnAddUp(ref pagedMessage)` to adding new functions. Why?

Because that allows you to add your own functions, that gonna make very different things. So when we want to 'ping' us after clicking on emote, everything we have to do is:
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
        var pagedMessage = new PagedMessageCreator(Context.User) // for now it's important to add us as owners 
                                                                 // (only author can respond on it in that case)
           .AddPage("1/3", "First page.")
           .AddPage("2/3", "Second page.")
           .AddPage("3/3", "Third page.")
           .AddInteractiveIEmote(new Emoji("◀️"), PagedEvents.PreviousPage)
           .AddInteractiveIEmote(new Emoji("▶️"), PagedEvents.NextPage)

        await SendPagedMessage(pagedMessage);
    }

    public void PingMeOnClick(ref PagedMessage message)
    {
         // in next release, we will add a information about user who clicked the message.
         message.Owner.SendMessageAsync("You just clicked me, right?").GetAwaiter().GetResult();
    }
}