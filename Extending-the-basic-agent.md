# Extending the basic agent

This section features a tutorial on how to add components to the basic dialog agent. As several components of the agent are interlinked, it is important to have a general understanding of how the agent operates. This tutorial starts with a short explanation of information states and dialog patterns; two frameworks that are central to the agents. Second, an example is given of the steps that are undertaken to add the possibility to switch between recipes.

## The agent framework

### Information state approach

Information state is an approach to dialog management, particularly intended to make the dialog management dynamic (e.g.: reusable across different domains and contexts). It roughly consists of the following elements:

* the information state - the information that describes the relevant aspects of the current point in a conversation, such as the conversation history and current conversational aims of the agent
* dialog moves - particular moves in a conversation, with their own types of utterances, preconditions and effects to the information states 
* update rules - rules that govern the updating of the information state, looking at the current information state and dialog moves that were performed
* update strategy - for deciding which rule(s) to apply at a given point. 

An information state can consist of different elements. For Chefbot_NCF, the information state has the following components:

* a private information state - the private beliefs of the agent, divided in the following elements:
  * agenda: the action that the agent wishes to perform next 
  * plan: a list of dialog actions that the agent wishes to carry out (for example, the steps of a recipe to instruct)
  * plan-wide: a more detailed list of dialog actions, with possible side-branches (like specifying the quantity of a recipe step)
* a shared information state - the information that both participants in the conversation have access to, divided in these elements:
  * beliefs - shared beliefs about the status of the conversation, such as the recipe that is being instructed and the steps in the recipe that have already been performed
  * qud - abbreviations of 'question under discussion', hence a place to record whether there are any questions that need to be answered before proceding to the next item in the plan
  * activity - placeholder consisting of the current conversational activity, like instruction, Q&A or chit chatter
  * conversation - all the utterances per speaker that make up the conversation history
  * moves - all the moves that have been performed per speaker in the current conversation
  * entities - all the entities that have been mentioned by the speaker
  * context - the active context of the conversation 
  * suggestions - the active suggestions for a subsequent user utterance
  * ls - the last speaker in the conversation

For extending the agent, it is important to understand that it may require specifying novel moves with their own preconditions and effects that link to the elements in the information state. The update strategy of Chefbot_NFC is to check for each move that it knows whether its preconditions match the current information state. The most basic precondition is the occurrance of a move of the user (an intent as modelled in Google Dialog Flow): if a user confirms that a step has been successfully conducted, the preconditions for the InstructStep move are fulfilled. In addition to user moves as a pre-condition, agent moves might also be connected together. For example, the InstructStep move could also follow the 'ConfirmRecipe' move: after the agent has confirmed that it will instruct a requested recipe, it will directly start with the first step in the current configuration. 

For more information on dialog moves and information states, you are advised to check the following papers:

Cooper, R., & Larsson, S. (1999). Dialogue moves and information states. In Proceedings of the third international workshop on computational semantics.

Larsson, S. (2000). From manual text to instructional dialogue: an information state approach. Poesio and Traum, 203-206.

Traum, D. R., & Larsson, S. (2003). The information state approach to dialogue management. In Current and new directions in discourse and dialogue (pp. 325-353). Springer, Dordrecht.

## Dialog patterns


   



 