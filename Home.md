**note: Based on VoiceToJapanese version 1.2.5; This is not perfect and may output some numbers from the response received by the api call.**

**This has only been tested on windows, therefore if you are on linux, I am not too sure if the process will be the same**

## What's new

* Added tab to either use openai or custom api to chat.
* Added an indicator in chat to indicate whether you are using openai or custom api.
* Added an option to enter where the custom api is being hosted, for example, oobabooga's api.

![python_IYh0h6vZTn](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/46e5dbba-7766-4a0c-b36d-420092bc9db0)
![python_73dnfK4jEa](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/d4290357-4fd5-4f2f-9a87-c59792219f51)

note: The 'Chat using openai' will use the openai api, whereas the 'Chat using api' will use the custom api.

## Installation
**Before you do anything / take anything from this repo to yours, make sure you have a copy of the ORIGINAL from the main 0Xiaohei0 repo, in case any of errors**

There are two ways to install this:
1. Download the .zip in my releases and follow the steps there.
2. Replace the 4 changed files with your local repo. (this is only if you already have an installation from either this repo or 0Xiaohei0 or others)

## How to use

**Make sure you have oobabooga's webui installed and launched in api mode.**
**Afterwards, run oobabooga in api mode if you haven't already. (make sure you have all the correct launch args to your model)**

Inside the chatbot.py, assuming you have the one from this repo, you will need to change 'Name' in the send_user_input_custom_api function's request:

`character': 'Name',`

Change the 'Name' to a character you want to talk with. For example, you can use 'Example' and talk to 'Example', which if you installed oobabooga, it should be "Chiharu Yamada."

Run the start.bat from the UI for VoiceToJapanese.

That should be all. You should be able to use the chat without the need for an OPENAI API.

This is how the running process should go:
1. Run oobabooga in api mode
2. Run start.bat for UI for VoiceToJapanese
3. Use the 'Chat using api'
4. If there is no response, wait a few seconds or a minute or two, depends on your model in oobabooga
5. Ai should speak back afterwards, and also with TTS

**Should you encounter an error that prevents you from chatting with oobabooga's api, check chatbot.py to see if you have:
set a valid character, and that you are running your api locally on the localhost.**

**If you aren't hosting it locally, you can easily configure it to where the api is hosting if you have it hosted elsewhere by changing the link in the settings tab.**

![python_pNm2kAoIYd](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/6aa46c7d-1f89-40a2-8f3f-1fe4f781e5d8)

## Known issues
If you run into the situation that the AI from oobabooga keeps returning numbers as responses, please head over to the oobabooga webui and reload the character in chat settings. 

Also, change the preset in the character settings in oobabooga, I recommend using the Novelai-Best guess preset rather than Llama for this.

Also try to prompt it multiple times with different prompts before and after changing the settings to see if the numbers still gets returned.

If you would like to debug this yourself, the response are in chatbot.py in lines 131-133.

`    if response.status_code == 200:`

        result = response.json()['results'][0]['history']

        text_response = result['visible'][-1][1]`

text_response is what is logged into the chatbox.

## Other
If you wanted to run it with a different api instead of oobabooga, you will have to configure the send_user_input_custom_api function to work with a different api. The included function has only been tested on oobabooga's api.

The function can be located in the chatbot.py