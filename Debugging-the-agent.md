## Looking inside the agent's head

Extending the agent requires being able to debug the agent. As conversation is a dynamic process and Chefbot_NCF consists of several components that come in play during a single agent turn in the conversation, debugging the agent is a not a trivial thing. This section therefore offers some standard procedures to infer why the agent does not respond in the way intended at a certain point. Before reading this, it is good to know of the [basics](https://github.com/fkunneman/Chefbot_NCF/wiki) of the agent and how to [extend](https://github.com/fkunneman/Chefbot_NCF/wiki/Extending-the-basic-agent) it. 

An effective approach to debugging is printing at selected locations in the code (see https://pythondebugging.com/articles/python-debugging-with-print-statements for more information on printing and other debugging techniques). In Chefbot_NFC, some basic print statements are already made, which are printed in the terminal window where the Django connection is running (smoothbot). You can check this terminal when having a short conversation with the bot on DialogFlow. The screen will then look something like this:

<img src="images/agent_output_1.png" width="70%" height="70%" title="Agent output 1">
<img src="images/agent_output_2.png" width="70%" height="70%" title="Agent output 2">

To give context to the images: 
* the lines starting with a date and a GET post relate to a user utterance in DialogFlow, after which the application sends (its interpretation of) this utterance to Chefbot_NCF. 
* The lines that are printed next are the moves that the agent knows. For each move it checks whether its preconditions are met, and if so adds it to its moves to be applied. 
* When a move complies, its effects are directly carried out. The move that is picked is given in the line starting with 'effects after'. The effects are printed in the form of the information state status. Here you can check for the conversation plan and past conversation at that point.
* The agent keeps looking for moves until none are possible. In this case, a second move, 'instruct step', is found to be fitting the current situation. 
* No further moves are found, and the selected moves are sent to the NLG component. In the final line, the agent prints these moves, along with the index of the recipe step. 

This basic information may already be useful to debug the agent. In the next session we will consider some additional checks that can be done.

## Checklist for debugging

In the following we will consider the scenario in which the agent gives the wrong response or no response at all, which are the most common mistakes. A number of possible reasons for the error are given, along with ways to check for them:

* A first option is to check whether DialogFlow has recognized the right intent or entity. This can be checked by clicking on the DIAGNOSTIC INFO button to the lower right of the dashboard screen (see image below). The field related to 'action' gives the intent and 'paramaters' gives the entities (see second picture). 

<img src="images/df_1.png" width="25%" height="25%" title="dialogflow 1"> <img src="images/df_2.png" width="50%" height="50%" title="dialogflow 2">

* A second check is to see whether the right move is selected. This can be checked from the prints that are done to the terminal window by default (see [the section above](#Looking-inside-the-agent's-head)
