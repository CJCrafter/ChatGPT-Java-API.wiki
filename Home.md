Java Examples: https://github.com/CJCrafter/ChatGPT-Java-API/wiki/Java  
Kotlin Examples: https://github.com/CJCrafter/ChatGPT-Java-API/wiki/Kotlin  

Have a question? [Open a discussion](https://github.com/CJCrafter/ChatGPT-Java-API/discussions/new?category=q-a).

## Organizations
Part of an organization? You can specify in the `OpenAI` constructor. This is `null` by
default, which uses your accounts [default organization](https://help.openai.com/en/articles/4936844-how-can-i-change-my-default-organization).

```java
OpenAI openai = new OpenAI(token, "your organization here")
```

## Proxies
Need to use a proxy? You can change the okhttp client in the `OpenAI` constructor.  
This can be used to customize timeouts and other properties.

Check out the [okhttp docs](https://square.github.io/okhttp/3.x/okhttp/okhttp3/OkHttpClient.Builder.html)
for more information. 

```java
OkHttpClient client = OkHttpClient.Builder().proxy(/* missing */).build();
OpenAI openai = new OpenAI(token, null, client);
```

## Azure
Prefer to use an Azure endpoint? Use the [`AzureOpenAI` class](https://github.com/CJCrafter/ChatGPT-Java-API/blob/master/src/main/kotlin/com/cjcrafter/openai/AzureOpenAI.kt)!  
`AzureOpenAI extends OpenAI`, which means you can easily replace your `OpenAI` instance with `AzureOpenAI`