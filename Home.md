Welcome to the RedditSharp wiki!


##Examples

Creating a reddit instance

```csharp
    var webAgent = new BotWebAgent("BotUsername", "BotPass", "ClientID", "ClientSecret", "RedirectUri");
    var reddit = new Reddit(webAgent);
```

Getting a subreddit

```csharp
    var subreddit = reddit.GetSubreddit("/r/example");
    Debug.WriteLine("Name: " + subreddit.Name);
    Debug.WriteLine("Description: " + subreddit.Description);
    Debug.WriteLine("")
    Debug.WriteLine("");
    Debug.WriteLine("***Moderators***")
  
    foreach (var mod in subreddit.Moderators)
    {
        Debug.WriteLine(mod.Name);
    }
```



Moderator tools

    
