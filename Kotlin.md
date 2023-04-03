## Contents
This wiki page contains API examples using **Kotlin**.

* [Getting Started](#Getting-Started)
* [Completions](#Completions)
* [Streaming Completions](#Streaming-Completions)
* [Chat Completion](#Chat-Completion)
* [Streaming Chat Completion](#Streaming-Chat-Completion)

## Getting Started
1. Use [dotenv-kotlin](https://github.com/cdimascio/dotenv-kotlin#install) to keep your OpenAI keys secret. 
    1. Create a file in your root directory called `.env`
    2. Add a line: `OPENAI_TOKEN=sk-YOURTOKENHERE`
    3. Need a TOKEN? [Sign up](https://openai.com/)
2. Install ChatGPT-Java-API using [Maven/Gralde/Kotlin](https://github.com/CJCrafter/ChatGPT-Java-API/releases)
3. In an organization? Be sure to specify in the [`OpenAI()` constructor](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai/-open-a-i/index.html)
4. Need a proxy? Use the [okhttp client builder](https://javadoc.io/doc/com.squareup.okhttp3/okhttp/3.14.9/okhttp3/OkHttpClient.Builder.html#proxy-java.net.Proxy-) in the [`OpenAI()` constructor](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai/-open-a-i/index.html)

## Completions
Here is a complete example that uses the [Completions](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai.completions/index.html)
API to respond to messages in the console.
```kotlin
import com.cjcrafter.openai.OpenAI
import com.cjcrafter.openai.completions.CompletionRequest
import io.github.cdimascio.dotenv.dotenv
import java.util.*

fun main() {
    val scanner = Scanner(System.`in`)
    
    // Prompt the user for input
    println("Enter completion: ")
    val input = scanner.nextLine()

    // Create a CompletionRequest with the user's input and desired settings
    val request = CompletionRequest.builder()
        .model("davinci")
        .prompt(input)
        .maxTokens(128)
        .build()

    // Load the API key from the .env file in the root directory
    val key = dotenv()["OPENAI_TOKEN"]

    // Create an instance of OpenAI with the API key
    val openai = OpenAI(key)

    // Generate the response using createCompletion and print it
    println("Generating Response")
    val response = openai.createCompletion(request)
    println(response[0].text)
}

```

## Streaming Completions
Do you know how in the OpenAI playground, the tokens are printed to you **AS** they are generated instead of all at once? That is what this option is for.  
Here is a simple example:
```kotlin
import com.cjcrafter.openai.OpenAI
import com.cjcrafter.openai.completions.CompletionRequest
import io.github.cdimascio.dotenv.dotenv
import java.util.*

fun main() {
    val scanner = Scanner(System.`in`)

    // Prompt the user for input
    println("Enter completion: ")
    val input = scanner.nextLine()

    // Create a CompletionRequest with the user's input and desired settings
    val request = CompletionRequest.builder()
        .model("davinci")
        .prompt(input)
        .maxTokens(128)
        .build()

    // Load the API key from the .env file in the root directory
    val key = dotenv()["OPENAI_TOKEN"]

    // Create an instance of OpenAI with the API key
    val openai = OpenAI(key)

    // Generate the response using streamCompletion and print it
    println("Generating Response")
    openai.streamCompletion(request) { 
        print(it[0].text)
    }
}

```

## Chat Completion
Here is a complete example that uses the [ChatCompletion](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai.chat/index.html)
API to respond to messages in the console. 
```kotlin
fun main(args: Array<String>) {
    val scan = Scanner(System.`in`)

    // This is the prompt the bot will refer to for every message.
    val prompt = "Be as unhelpful as possible"
    
    // Use a mutable (modifiable) list! Always! You should be reusing the
    // ChatRequest variable, so for a conversation to continue you
    // need to be able to modify the list. 
    val messages = mutableListOf(prompt.toSystemMessage())

    // ChatRequest is the request we send to OpenAI API. You can modify the
    // model, temperature, maxTokens, etc. This should be saved, so you can
    // reuse it for a conversation.
    val request = ChatRequest(model="gpt-3.5-turbo", messages=messages)

    // Loads the API key from the .env file in the root directory.
    val key = dotenv()["OPENAI_TOKEN"]
    val openai = OpenAI(key)

    // The conversation lasts until the user quits the program
    while (true) {

        // Prompt the user to enter a response
        println("Enter text below:\n")
        val input = scan.nextLine()

        // Add the newest user message to the conversation
        messages.add(input.toUserMessage())

        // Use the OpenAI API to generate a response to the current
        // conversation. Print the resulting message.
        val response = openai.createChatCompletion(request)
        println("\n${response[0].message.content}\n")

        // Save the generated message to the conversational memory. It is
        // crucial to save this message, otherwise future requests will be
        // confused that there was no response.
        messages.add(response[0].message)
    }
}
```

## Streaming Chat Completion
Do you know how in ChatGPT, the tokens are printed to you **AS** they are generated instead of all at once? That is what this option is for.  
Here is a simple example:
```kotlin
fun main(args: Array<String>) {
    val scan = Scanner(System.`in`)

    // Prepare the ChatRequest
    val prompt = "Be as unhelpful as possible"
    val messages = mutableListOf(prompt.toSystemMessage())
    val request = ChatRequest(model="gpt-3.5-turbo", messages=messages)

    // Loads the API key from the .env file in the root directory.
    val key = dotenv()["OPENAI_TOKEN"]
    val openai = OpenAI(key)

    // Ask the user for input
    println("Enter text below:\n")
    val input = scan.nextLine()

    // Generate a response, and print it to the user.
    messages.add(input.toUserMessage())
    openai.streamChatCompletionKotlin(request) {
        print(choices[0].delta)

        // Once the message is complete, we should save the message to our
        // conversation (In case you want to generate more responses).
        if (choices[0].finishReason != null)
            messages.add(choices[0].message)
    }
}
```