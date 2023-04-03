## Contents
This wiki page contains API examples using **Java**.

* [Getting Started](#Getting-Started)
* [Completion](#Completions)
* [Streaming Completion](#Streaming-Completions)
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
API to respond to a message in the console. 
```java
import com.cjcrafter.openai.OpenAI;
import com.cjcrafter.openai.completions.CompletionRequest;
import com.cjcrafter.openai.exception.OpenAIError;
import io.github.cdimascio.dotenv.Dotenv;

import java.util.Scanner;

public class SimpleCompletionExample {

    public static void main(String[] args) throws OpenAIError {
        Scanner scanner = new Scanner(System.in);

        // Prompt the user to enter the input
        System.out.println("Enter completion: ");
        String input = scanner.nextLine();

        // Create a CompletionRequest with the given input, model, and token limit
        CompletionRequest request = CompletionRequest.builder()
                .model("davinci")
                .prompt(input)
                .maxTokens(128)
                .build();

        // Load the API key from the .env file in the root directory
        String key = Dotenv.load().get("OPENAI_TOKEN");
        OpenAI openai = new OpenAI(key);

        // Generate and print the response
        System.out.println("Generating Response...");
        System.out.println(openai.createCompletion(request).get(0).getText());
    }
}

```

## Streaming Completions
Do you know how in the OpenAI playground, the tokens are printed to you **AS** they are generated instead of all at once? That is what this option is for.  
Here is a simple example:
```java
import com.cjcrafter.openai.OpenAI;
import com.cjcrafter.openai.completions.CompletionRequest;
import com.cjcrafter.openai.exception.OpenAIError;
import io.github.cdimascio.dotenv.Dotenv;

import java.util.Scanner;

public class SimpleStreamCompletionExample {

    public static void main(String[] args) throws OpenAIError {
        Scanner scanner = new Scanner(System.in);

        // Prompt the user to enter the input
        System.out.println("Enter completion: ");
        String input = scanner.nextLine();

        // Create a CompletionRequest with the given input, model, and token limit
        CompletionRequest request = CompletionRequest.builder()
                .model("davinci")
                .prompt(input)
                .maxTokens(128)
                .build();

        // Load the API key from the .env file in the root directory
        String key = Dotenv.load().get("OPENAI_TOKEN");
        OpenAI openai = new OpenAI(key);

        // Generate and print the response using streamCompletion
        System.out.println("Generating Response...");
        openai.streamCompletion(request, response -> System.out.print(response.get(0).getText()));
    }
}

```

## Chat Completion
Here is a complete example that uses the [ChatCompletion](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai.chat/index.html)
API to respond to messages in the console. 
```java
    public static void main(String[] args) throws IOException {
        Scanner scan = new Scanner(System.in);

        // This is the prompt the bot will refer to for every message.
        ChatMessage prompt = ChatMessage.toSystemMessage("Respond to the user's message in the least helpful way possible");
        
        // Use a mutable (modifiable) list! Always! You should be reusing the
        // ChatRequest variable, so for a conversation to continue
        // you need to be able to modify the list. 
        List<ChatMessage> messages = new ArrayList<>(List.of(prompt));
        
        // ChatRequest is the request we send to OpenAI API. You can modify the
        // model, temperature, maxTokens, etc. This should be saved, so you can
        // reuse it for a conversation.
        ChatRequest request = ChatRequest.builder()
                .model("gpt-3.5-turbo")
                .messages(messages).build();

        // Loads the API key from the .env file in the root directory.
        String key = Dotenv.load().get("OPENAI_TOKEN");
        OpenAI openai = new OpenAI(key);

        // The conversation lasts until the user quits the program
        while (true) {
            
            // Prompt the user to enter a response
            System.out.println("Enter text below:\n\n");
            String input = scan.nextLine();
            
            // Add the newest user message to the conversation
            messages.add(ChatMessage.toUserMessage(input));
            
            // Use the OpenAI API to generate a response to the current
            // conversation. Print the resulting message.
            ChatResponse response = openai.createChatCompletion(request);
            System.out.println("\n" + response.get(0).getMessage().getContent());

            // Save the generated message to the conversational memory. It is
            // crucial to save this message, otherwise future requests will be
            // confused that there was no response.
            messages.add(response.get(0).getMessage());
        }
    }
```

## Streaming Chat Completion
Do you know how in ChatGPT, the tokens are printed to you **AS** they are generated instead of all at once? That is what this option is for.  
Here is a simple example:
```java
    public static void main(String[] args) {
        Scanner scan = new Scanner(System.in);

        // Prepare the ChatRequest
        ChatMessage prompt = ChatMessage.toSystemMessage("Be as unhelpful as possible");
        List<ChatMessage> messages = new ArrayList<>(List.of(prompt));
        ChatRequest request = ChatRequest.builder()
                .model("gpt-3.5-turbo")
                .messages(messages).build();

        // Load TOKEN from .env file
        String key = Dotenv.load().get("OPENAI_TOKEN");
        OpenAI openai = new OpenAI(key);

        // Ask the user for input
        System.out.println("Enter text below:\n\n");
        String input = scan.nextLine();

        // Stream the response. Print out each 'delta' (new tokens)
        messages.add(new ChatMessage(ChatUser.USER, input));
        openai.streamChatCompletion(request, message -> {
            System.out.print(message.get(0).getDelta());

            // Once the message is complete, we should save the message to our
            // conversation (In case you want to generate more responses).
            if (message.get(0).getFinishReason() != null)
                messages.add(message.get(0).getMessage());
        });
    }
```