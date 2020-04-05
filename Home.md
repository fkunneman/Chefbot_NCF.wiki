# Chefbot

Welcome to the Chefbot_NCF wiki!

Chefbot is a project to create a conversational cooking assistant agent.

## Outline

The basic architecture of most conversational systems consists of a dialog management core, a Natural Language Understanding (NLU) part for interpreting the user's utterances and a Natural Language Generation (NLG) part for formulating the intended response to the user utterance. Optionally, this may be appended with modules for decoding and synthesizing speech, gestures and other non-verbal types of communication. Chefbot_NCF is intended for modelling the dialog mangement and NLG. It should be connected to a dialog application that takes care of the NLU part, and possibly the other modules at the periphery of the architecture.

In its current form, the system is designed for the application of a cooking assistent, in connection with Google Dialogflow. Dialogflow takes care of the NLU, including the recognition of the users intent, as well as Automatic Speech Recognition and Speech Synthesis. This information is communicated through the use of webhooks.

Chefbot_NCF features the following components (in the 'core' directory):

* infostate_tracker.py - *for keeping track of and updating the information state, and for selecting the next conversation moves of the agent*
* natural_language_generator.py - *for selecting the proper agent responses based on the selected conversational moves*
* dialog_manager.py - *for connecting the agent to Google Dialogflow, parsing incoming messages and posting the agent's response*

The utterances of the agent can be written in two files: 

* a file with the standard responses
* a file with the recipes, each recipe consisting of steps and clarifications of steps

Examples of such files are given in the 'example_data' folder. These files are by default used by the dialogue agent. When writing your own content, it is important to use the exact same dictionary keys.

## References

Larsson, S., & Traum, D. R. (2000). Information state and dialogue management in the TRINDI dialogue move engine toolkit. Natural language engineering, 6(3-4), 323-340.

Moore, R. J., & Arar, R. (2019). Conversational UX Design: A Practitioner's Guide to the Natural Conversation Framework. Morgan & Claypool.





