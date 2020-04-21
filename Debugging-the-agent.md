## Looking inside the agent's head

Extending the agent requires being able to debug the agent. As conversation is a dynamic process and Chefbot_NFC consists of several components that come in play during a single agent turn in the conversation, debugging the agent is a not a trivial thing. This section therefore offers some standard procedures to infer why the agent does not respond in the way intended at a certain point. 

An effective approach to debugging is printing at selected locations in the code (see https://pythondebugging.com/articles/python-debugging-with-print-statements for more information on printing and other debugging techniques). In Chefbot_NFC, some basic print statements are already made, which are printed in the terminal window where the Django connection is running (smoothbot). You can check this terminal when having a short conversation with the bot on DialogFlow. The screen will then look something like this:

![](images/agent_output_1.png)
![](images/agent_output_2.png)