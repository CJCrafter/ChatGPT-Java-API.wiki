## Contents
This wiki page contains API examples using **Java**.

* [Getting Started](#Getting-Started)
* [Chat Completion](#Chat-Completion)

## Getting Started
1. Use [dotenv-kotlin](https://github.com/cdimascio/dotenv-kotlin#install) to keep your OpenAI keys secret. 
    1. Create a file in your root directory called `.env`
    2. Add a line: `OPENAI_TOKEN=sk-YOURTOKENHERE`
    3. Need a TOKEN? [Sign up](https://openai.com/)
2. Install ChatGPT-Java-API using [Maven/Gralde/Kotlin](https://github.com/CJCrafter/ChatGPT-Java-API/releases)
3. In an organization? Be sure to specify in the [`OpenAI()` constructor](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai/-open-a-i/index.html)
4. Need a proxy? Use the [okhttp client builder](https://javadoc.io/doc/com.squareup.okhttp3/okhttp/3.14.9/okhttp3/OkHttpClient.Builder.html#proxy-java.net.Proxy-) in the [`OpenAI()` constructor](https://openai.cjcrafter.com/-chat-g-p-t--java--a-p-i/com.cjcrafter.openai/-open-a-i/index.html)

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
        ChatRequest request = new ChatRequest("gpt-3.5-turbo", messages);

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