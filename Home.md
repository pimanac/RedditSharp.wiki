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

Important note: Make sure you use .Take(int) when working with pagable content. For example, don't do this:

## working with Posts

###Getting Posts
```csharp

// get the first 10 items out of HOT
var hot = subreddit.Hot.Take(10);

foreach (var post in hot)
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
###Submitting a post

```csharp
var post = subreddit.SubmitPost("My title 1","http://www.example.com");

Debug.WriteLine("Title: " + post.Title);
Debug.WriteLine("Id: " + post.Id);

var self = subreddit.SubmitTextPost("My title 2","This is a text post");

Debug.WriteLine("Title: " + self .Title);
Debug.WriteLine("Id: " + self .Id);
```

