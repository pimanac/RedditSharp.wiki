Welcome to the RedditSharp wiki!


#Examples

###Creating a reddit instance

```csharp
var webAgent = new BotWebAgent("BotUsername", "BotPass", "ClientID", "ClientSecret", "RedirectUri");
var reddit = new Reddit(webAgent);
```

###Getting a subreddit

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

subreddit.Subscribe();

```


## working with Posts

###Getting Posts
```csharp

// get the first 10 items out of HOT
foreach (var post in subreddit.Hot.Take(10))
{
    Debug.WriteLine("Author " + post.Author);
    Debug.WriteLine("Domain" + post.Domain);
    Debug.WriteLine("Url" + post.ShortLink);

    if (post.Title == "What is my karma?")
    {
        var comment = post.Comment(string.Format("You have {0} link karma!", post.Author.LinkKarma));
    }
}

```

**Important note:** Make sure you use .Take(int) when working with pagable content. For example, don't do this:

```csharp
var all = reddit.RSlashAll;
foreach (var post in all) // BAD
{
    // This will cause you to page through everything that has ever been posted on Reddit
}
```

Better:
```csharp
var all = reddit.RSlashAll;
foreach (var post in all.Take(100)) // BETTER
{
    // This will cause you to only page through the first 100 items on r/all
}
```

###Submitting a post

```csharp
var post = subreddit.SubmitPost("My title 1","http://www.example.com");

Debug.WriteLine("Title: " + post.Title);
Debug.WriteLine("Id: " + post.Id);

var self = subreddit.SubmitTextPost("My title 2","This is a text post");

Debug.WriteLine("Title: " + self .Title);
Debug.WriteLine("Id: " + self .Id);
```

## Moderator tools

### working with the modqueue
```csharp
var max = 1000;
var queue = subreddit.ModQueue.Take(max).ToList();

// moderating comments
var comments = queue.Select(x => x.Kind == "t1").ToList();
foreach (var comment in comments)
{
    if (comment.Body.Contains("foo"))
    {
        comment.Remove();
        var reply = comment.Reply("bar");
        reply.Distinguish(DistinguishType.Moderator);
    }    
}

// moderating posts
var posts = queue.Select(x => x.Kind == "t3").ToList();
foreach (var post in posts)
{
    switch (post.Domain)
    {
        case "reddit.com":
            post.Remove();
            var reply = post.Comment("No x-posts");
            reply.Distinguish(DistinguishType.Moderator);
            break;
        case "example.com":
            post.Approve();
            post.SetFlair("Flair Text","flair-css-class");
            break;
        case "example2.com":
            if (post.Author.IsModerator)
                post.Approve();
            else
                post.Remove();
            break;
         default:
            post.Approve();
    }
}


```