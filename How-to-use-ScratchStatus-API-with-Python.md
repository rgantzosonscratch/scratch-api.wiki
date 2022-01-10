# How to use ScratchStatus API with Python
It's actually quite easy to use the ScratchStatus API with Python, and this tutorial will walk you through it. Here's how:
We want to start by getting the information from the API webpage. Let's use api.scratchstatus.org/rgantzos/project/ as an example.

```
import requests
```

Now, that code will prepare us to send requests for the API. Next, we need to actually send the request. We're going to get the API data and put it into a variable called "theproject".

```
theproject = requests.get("https://api.scratchstatus.org/rgantzos/project").text
```

Now we've collected the information and placed it into the "theproject" variable.

That's it! All the information is now in your variable. You can use something like "print(theproject)" to properly see the information that has been collected!