## How to use

**Before you either copy or replace the chatbot.py from this repo to yours, make sure you have a copy of the ORIGINAL from the main 0Xiaohei0 repo, in case any of errors**

**Make sure you have oobabooga's webui installed and launched in api mode.**
**Afterwards, run oobabooga in api mode if you haven't already. (make sure you have all the correct launch args to your model)**

Inside the chatbot.py, assuming you have the one from this repo, you will need to change 'Name' in the send_user_input function's request:

`character': 'Name',`

Change the 'Name' to a character you want to talk with. For example, you can use 'Example' and talk to 'Example', which if you installed oobabooga, it should be "Chiharu Yamada."

Run the start.bat from the UI for VoiceToJapanese.

That should be all. You should be able to use the chat without the need for an OPENAI API.

**Note: Based on version VoiceToJapanese 1.2.5; This is not perfect and may output some numbers from the response received by the api call.**