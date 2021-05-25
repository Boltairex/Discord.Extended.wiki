# Introduction

Our library uses native `Discord.EmbedBuilder` to convert it into `Discord.Extended.PagedMessageCreator`. I mean by that, every content uses `EmbedBuilder`, and you can pass to `PagedMessageCreator` an array or list of `EmbedBuilder`. With other configurable options like lifetime, it allows you to fully wrap your messages into something more.

# Constructor Parameters

So `PagedMessageCreator` have two constructors with 4 possibilities of filling it.

```cs
        var pagedMessage1 = new PagedMessageCreator();
        // The basic one, that's have not any author, and anyone
        // can respond on message by clicking emote.

        var pagedMessage2 = new PagedMessageCreator(this.Context.User);
        // Secured option by passing command owner as
        // PagedMessage owner. 

        var pagedMessage3 = new PagedMessageCreator(30);
        // Unsecured option, that accept message lifetime in memory.
        // After '30' seconds the object will be cleared from memory.
        // When you pass '-1' value, the message will be eternal
        // (or until you close your bot).

        var pagedMessage4 = new PagedMessageCreator(30, this.Context.User);
        // Secured option, that accept message lifetime in memory.
        // Mechanism is the same as in pagedMessage2, but also
        // have modified lifetime.

        // The basic lifetime is '60' when you don't change it (pagedMessage1 and pagedMessage2),
        // so after 1 minute the message will be removed from memory,
        // and will stop to react on any click.
```

# Methods

**Modify lifetime**
* public PagedMessageCreator SetLifetime(int seconds)

**Add page**

* public PagedMessageCreator AddPage(string pageName, string pageContent),
* public PagedMessageCreator AddPage(string pageContent),
* public PagedMessageCreator AddPage(EmbedBuilder page)

**Add multiple pages**

* public PagedMessageCreator AddPages(EmbedBuilder[] pages),
* public PagedMessageCreator AddPages(List\<EmbedBuilder> pages)

**Add interactive emote**

* public PagedMessageCreator AddInteractiveIEmote(Emoji emoji, OnAddUp onaddup),
* public PagedMessageCreator AddInteractiveIEmote(Emote emote, OnAddUp onaddup)

**Build message**

* public PagedMessage Build()

# Properties and Fields

* public IUser GetUser,
* public IReadOnlyList\<EmbedBuilder> GetPages,
* public IReadOnlyList\<InteractiveIEmote> GetEmoijs,
* public bool OnlyAuthorCanRespond,
* public int Lifetime { get; private set; }

It will be extended later.