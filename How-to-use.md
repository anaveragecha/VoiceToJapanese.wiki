Make sure you have oobabooga's webui installed and launched in api mode.

Inside the chatbot.py, assuming you have the one from this repo, you will need to change 'Name' in the send_user_input function's request:

`character': 'Name',`

Change the 'Name' to a character you want to talk with. For example, you can use 'Example' and talk to 'Example', which if you installed oobabooga, it should be "Chiharu Yamada."

Afterwards, run oobabooga in api mode if you haven't already. (make sure you have all the correct launch args to your model)

Run the start.bat from the UI for VoiceToJapanese.

That should be all.