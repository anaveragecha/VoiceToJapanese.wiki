**note: This fork is will no longer be worked on i.e., deprecated. I had forgotten to say this. This fork was made quickly as a quick solution hence the messy code that was added. It is better to use the original repo by 0Xiaohei0 since as of 9/27/2023, there has been a implementation of what this fork essentially does.**

**note: Based on VoiceToJapanese version 1.2.5; This is not perfect and may output some numbers from the response received by the api call.**

**This has only been tested on windows, therefore if you are on linux, I am not too sure if the process will be the same**

## What's new
_beware that these additions are not perfect and it is recommended to always have a copy of the original_

* Added tab to either use openai or custom api to chat.
* Added an indicator in chat to indicate whether you are using openai or custom api.
* Added an option to enter where the custom api is being hosted, for example, oobabooga's api.
* Added option to use english with mrq's ai-voice-cloning repo for tts. (this can be done with just tortoise-tts but you will need to configure the api)

![python_IYh0h6vZTn](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/46e5dbba-7766-4a0c-b36d-420092bc9db0)
![python_73dnfK4jEa](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/d4290357-4fd5-4f2f-9a87-c59792219f51)
### mrq's tts demonstration (turn on volume)
https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/d8d2cab7-9b33-419a-82c0-a2bc7b635ad7

note: The 'Chat using openai' will use the openai api, whereas the 'Chat using api' will use the custom api.

## Installation
**Before you do anything / take anything from this repo to yours, make sure you have a copy of the ORIGINAL from the main 0Xiaohei0 repo, in case any of errors**

There are two ways to install this:
1. Download the .zip in my releases and follow the steps there.
2. Replace the changed files with your local repo's files. (this is only if you already have an installation from either this repo or 0Xiaohei0 or others)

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

## How to use with mrq's gradio api
0. If you have errors, it may be a dependency issue.
1. Follow the installation of mrq's repo if you don't have it. (https://git.ecker.tech/mrq/ai-voice-cloning/wiki/Installation)
2. After installing mrq's repo, launch the webui with `start.bat` (may differ based on your OS)
3. Launch the UI from VoiceToJapanese and head over to settings and:
- Change the PATH of mrq's directory to your mrq's directory

![python_9rf8Rs6eXU](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/b876ddbb-d294-4134-9e50-c2f400660126)

- After changing your settings, i.e., activating the checkmark/checkbox for mrq, restart the ui.

4. Launch oobabooga like mentioned above or use openai.
5. If all steps are correct, you should not see Japanese speakers on your right of the ui in any of the chats when mrq's checkbox is active. The speakers should also be 'random' which is for random voice, the default. If you want to add more voices, refer to the tortoise wiki or mrq's wiki on how to train them.

![python_RzguZyJ6wM](https://github.com/anaveragecha/VoiceToJapanese/assets/126992295/919acd73-d9e7-498a-884f-650a67b4ea46)

note: **Switching voice with mrq inside the UI has not been tested.**

note: **As this is intended to all be ran locally, it will take a lot of VRAM & RAM. 12GB+ VRAM and 32GB+ RAM recommended.**

note: **Local tts speed will vary depending on your PC specs, you can try offloading some of the workload to the cloud and access their api from there, but do note that mrq's api has to be on the local main machine because of how I coded the audio play for it. You can change this in the scripts if you feel the need to load it in the cloud, but you will need to write a way to read and copy the audio file over the cloud to your local machine.**

## Known issues
If you run into the situation that the AI from oobabooga keeps returning numbers as responses, please head over to the oobabooga webui and reload the character in chat settings. 

Also, change the preset in the character settings in oobabooga, I recommend using the Novelai-Best guess preset rather than Llama for this.

Also try to prompt it multiple times with different prompts before and after changing the settings to see if the numbers still gets returned.

If you would like to debug this yourself, the response are in chatbot.py in lines 131-133.

    if response.status_code == 200:
        result = response.json()['results'][0]['history']
        text_response = result['visible'][-1][1]

text_response is what is logged into the chatbox.

## Other
If you wanted to run it with a different api instead of oobabooga, you will have to configure the send_user_input_custom_api function to work with a different api. The included function has only been tested on oobabooga's api.

The function can be located in the chatbot.py