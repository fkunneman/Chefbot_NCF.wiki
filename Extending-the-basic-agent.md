# Extending the basic agent

This section features a tutorial on how to add components to the basic dialog agent. As several components of the agent are interlinked, it is important to have a general understanding of how the agent operates. This tutorial starts with an explanation of information states and conversational activity patterns; two frameworks that are central to the agents. Second, an example is given of the steps that are undertaken to add the possibility to switch between recipes.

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

For more information on dialog moves and information states, you are advised to check the following papers:

Cooper, R., & Larsson, S. (1999). Dialogue moves and information states. In Proceedings of the third international workshop on computational semantics.

Larsson, S. (2000). From manual text to instructional dialogue: an information state approach. Poesio and Traum, 203-206.

Traum, D. R., & Larsson, S. (2003). The information state approach to dialogue management. In Current and new directions in discourse and dialogue (pp. 325-353). Springer, Dordrecht.

### Conversational activity patterns

Conversational activity patterns are a way to streamline the design of a dialog agent. In theory, conversations may take any direction, but luckily for conversation design there are common patterns that are often followed in a conversation. For example, when someone is asked a question, what commonly follows is an answer and subsequently this answer might be accepted or not. Such patterns may be reported as follows (U is 'user', A is 'agent'):

1 U: INQUIRY  
2 A: ANSWER  
3 U: SEQUENCE CLOSER  
  
1 U: At what temperature should my oven be set, again?  
2 A: At 220 degrees celcius.  
3 U: Right, thanks!  

Of course, the agent might not know the answer, in which case the agent should inform that it could not give an answer. Also, the agent might need more information to answer the question, and asks a question in return. These different patterns could be documented in the way described above, with the abstract pattern and one or more examples. They may be based on intuition, theory or actual conversations that the agent conducted. 

For more information on conversational activities, you may read the following papers:

Moore, R. J. (2018). A natural conversation framework for conversational UX design. In Studies in Conversational UX Design (pp. 181-204). Springer, Cham.

Moore, R. J., & Arar, R. (2019). Conversational UX Design: A Practitioner's Guide to the Natural Conversation Framework. Morgan & Claypool.

### Practical application of information states and dialog patterns

The information state and moves that are available to the agent will need to be extended to enable novel conversational patterns. The update strategy of Chefbot_NFC is to check for each move that it knows whether its preconditions match the current information state. It is thus important to think of the proper preconditions and effects of a novel move to be added. The most basic precondition is whether the user has performed a certain conversational move in its last utterance (this move is modelled as intent in Google Dialog Flow). For example, if a user confirms that a step has been successfully conducted, the preconditions for the InstructStep move are fulfilled. In addition to user moves as a pre-condition, agent moves might be connected together. For example, the InstructStep move could also follow the 'ConfirmRecipe' move: after the agent has confirmed that it will instruct a requested recipe, it will directly start with the first step in the current configuration. 

When extending the agent, you will typically start by thinking of common conversational activity patterns, which brings forward the agent moves that need to be added and how they should be modelled. The patterns will show which user or agent moves will precede the given moves, which will be the preconditions of the move. 

## Example: switching between recipes

### 1) Sketching conversational patterns
 
As a first step towards implementing the possibility to switch between recipes, we will think about the conversational patterns by which this may be done. The most basic one is the following:

1 U: REQUEST RECIPE SWITCH   
2 A: GRANT  
3 A: CONFIRM RECIPE  

1 U: Could you walk me through the recipe on pancakes?  
2 A: Sure I can!  
3 A: Pancakes it is. To start check if you have all the ingredients...  

Of course, switching to another recipe is rather a big change in the conversation. The agent should hence be certain that the user really intents to make the switch. The following pattern might therefore be more fitting:

1 U: REQUEST RECIPE SWITCH  
2 A: PARAPHRASE REQUEST  
3 U: CONFIRM  

1 U: Could you walk me through the recipe on tomato soup instead?  
2 A: So you would like to quit the current recipe and start with the tomato soup with vermicelli recipe?  
3 U: Yes, please!  

This pattern could also end with a disconfirm:

1 U: REQUEST RECIPE SWITCH  
2 A: PARAPHRASE REQUEST  
3 U: CONFIRM  

1 U: Hey, this recipe reminds me of this tomato soup recipe!  
2 A: So you would like to quit the current recipe and start with the tomato soup with vermicelli recipe?  
3 U: No, please continue with the current recipe.  

These patterns could be extended with several more. For example, another pattern would occur when the user wants to hear about another recipe, but does not know which options there are, or at least does not mention a particular recipe. Patterns should therefore be worked out where the agent asks the user to specify the preferred recipe, and then the user might ask the agent to give some options. For now, to keep things simple, we will stick to the three patterns. 

### 2) Implementing user intents and agent moves

After sketching the conversational patterns, we have a general image of the user and agent moves that need to be implemented:

* REQUEST RECIPE SWITCH (USER)
* CONFIRM PARAPHRASE REQUEST (USER)
* GRANT RECIPE SWITCH (AGENT)
* PARAPHRASE REQUEST (AGENT)

We have two user intents and two agent moves that need to be added to the system. Let's start with the user intents. These intents need to be implemented in Google Dialogflow. We will add two intents to the agent in Dialogflow, by training it with several examples. Name these intents in a way that makes sense and make sure the examples reflect the diversity in which such intents might be uttered by the user. Also, mark the recipe names in the examples that you give as entities, so that Google will store which recipe the user wants to switch to. The context of this intent is that the agent is explaining a certain recipe. The user should be able to switch at any point in time; it may be right at the beginning when the user comes back at his/her decision, or (s)he may be may be checking out the recipe and find that it is too difficult or not particularly useful. You could leave the context field open, or set it to 'recept_stappen'. For more information on adding and training an intent in DialogFlow, check https://cloud.google.com/dialogflow/docs/intents-training-phrases.

Adding an agent move requires editing multiple locations:
- The move set
- The information state tracker
- The Natural Language Generation
- The response file

We will start with the move set (currently part of the core/infostate_tracker.py file). Each move is modelled as a class, and has the same components:

* a name (by convention written in lowercase and without spaces)
* prior moves - the moves (user intents or agent moves) that could precede the current move
* context - the context that is casted along with the move; this will help Google Dialogflow to better recognize intents. Make sure the context you give here is added to the user intents that likely follow this agent move
* suggestions - the suggested user moves that might follow this agent move; again this links to what will be displayed in Google Dialogflow
* preconditions - the conditions according to which this move should be performed by the agent. The most basic precondition is that one of the possible prior moves has been conducted, but this may be appended with other conditions. For example, an agent may only explain the quantity of a recipe step, if it actually has knowledge of this quantity. 
* effects - the effects that the move will have on the information state. Each move will always have the effect that 

The set of move classes are stored in the 'core/standard_moves.py' file. Each move class inherits the properties of a more generic Move class, and is initialized with the first four components mentioned above (name, prior moves, context and suggestions). Start by copying any of the existing move classes in this file, and past at the bottom of the file. 

We will start with composing the 'grant recipe switch' move. Use the same naming convention as for the other classes (e.g.: 'GrantRecipeSwitch'), and give the name in lowercasing in the __init__ function ('grant_recipe_switch'). The next field is a list with the possible prior moves. As we can see in our conversation patterns, we expect that the granting of a recipe switch could directly follow a user request to switch recipes, or a user confirmation that (s)he is certain about switching the recipe. If you want to be on the safe side, you could leave out the user request to switch recipes altogether. Give the name(s) of the intent(s), which you added in a former step of this example, as possible prior moves. We will leave the context and suggestions empty for now (empty lists).

The next function to edit is 'preconditions_met', which should return True if the preconditions of this function are met and False otherwise. By default this function will check whether any of the given prior moves occured. In the case of the grant recipe switch move, we want to add one additional precondition: the requested recipe should actually be known. You might have noticed that the preconditions_met function comes with two arguments: 'infostate' and 'knowledge'. The 'infostate' argument holds the current information state, while the 'knowledge' argument contains all the recipes that the agent knows (e.g.: the contents of the 'example_data/agent_recipes.json' file). This information could be used to check for preconditions that relate to the past or recent conversation (infostate) or to the know recipes (knowledge). In order to check whether the requested recipe is known, we can check infostate for the particular recipe that was requested, and knowledge for the availability of this recipe. 

The ISU class in infostate_tracker.py has a function, called 'update', that takes care of updating the information state after each move. You are advised to check this function, or print the information state in your screen after each move, for finding the location of each information unit. In this case we are interested in the entities, which represent the recipe name. After each move they are appended to 'infostate['shared']['entities']'. Hence, we should collect the last entities in this list:
```
recipe_name_user = infostate['shared']['entities'][-1][0]
```
We assume that the user has mentioned one entity in its utterance with the name of a recipe. We should match this to the known entities. As can be seen in the recipe file ('example_data/agent_recipes.json'), all recipe's are stored as keys to the key 'Recipe'. We can hence collect all recipe names in the following way:
```
recipe_names_available = list(knowledge['Recipe'].keys())
```
Now, a simple ```if recipe_name_user in recipe_names_available:``` will do. 

The final function of the move to edit is 'effects', in which you will indicate what the effects of casting this move will be. Again, these relate to the information state and knowledge of the agent. By default the move is added to the conversation history of the information state. We will leave it to that. A big change that will need to be made after this move, is that the agent changes its conversation plan to the new recipe. We can leave this change to the ConfirmRecipe move which has already been implemented: the agent could indicate a change to a new recipe and directly confirm this this new recipe will be instructed (along with the update of the conversation plan). The only thing we need to then, is adding the new 'grant_recipe_switch' move to the prior_moves of the ConfirmRecipe class.

The second agent move, Paraphrase request, can be implemented in the same way as the GrantRecipeSwitch move. Think of the move(s) that could precede it and if it should have additional effects.  

### 3) Formulating the agent response

Now that the moves are set in place, we need to add some text for the agent to say when these moves are chosen by the dialog agent. The text that does not directly relate to a recipe can be specified in the following file: 'example_data/agent_responses.json'. The file has the following convention:

* Moves are given as direct keys 
* Different utterances can be linked to different contexts with several keys
  * For example, the text that is uttered by the agent when introducing a new recipe step is different from regular cased (key 'regular', always used as the default) when it is the fist step (key 'first') and the last step (key 'last').
* Utterances are specified in a list, in order to incorporate some variation.
* Variables are given between square brackets ('[' and ']', see for example '[recipe]'); they will be replaced by the active value of the variable in the conversation. 

So, for the 'ParaphraseRequest' move we could add a new entry into this file with the key 'Paraphrase request' and within this entry enter a key 'regular', containing a list that stores a number of ways in which the paraphrase request is worded:
```
'Paraphrase request' : {
  'regular': 
    [
      'Okee, dus je wilt de [recipe] laten voor wat het is en in plaats daarvan beginnen met een nieuw recept?',
      'Begrijp ik goed dat je liever over een ander recept hoort?
    ]
}
``` 
Do the same thing for the other move, and make sure that the utterances are consistent in terms of communication style of the agent. This is one of the domains, along with sketching conversational patterns, where the design part of constructing an agent really comes forward. 

### 4) Composing the agent response

After having formulated agent responses, the last step is to properly link the moves with these responses. This is done in the NLG class (file 'core/natural_language_generator.py'). Separate functions can be made for linking moves to utterances. You can add a function 'grant_recipe_switch' and 'paraphrase_request' to integrate the two new moves. The functions will simply point to the right location in the response file, and add the selected utterance to the complete response. The following line suffices for the function to select the grant_recipe_switch utterance:
```
self.response.append(random.choice(self.responses['Grant recipe switch']['regular']))
```
The 'self.responses' object is the loaded json file that you edited in the previous part. Note that the utterance is randomly selected from the list. Not a very elaborate way to warrant variation, but we will leave that for later enhancements. 

The only thing left to do is making sure that this function is called when the move is selected. This can be done in the initialization of the NLG class, by adding the function to the dictionary called 'move_responses'. The key is the lowercased name of the move. 

When you incorporated a variable like '[recipe]' in the utterances, the function 'formulate_response' will replace this variable with the name of the recipe that is being instructed. After formulating the response, this function will return it to the dialog manager to be shared with the user and then empties the response to wait for a new response to be formulated. 

### 5) Testing the added functionality

That's it: your agent should now be able to cope with the most basic conversational patterns of switching to another recipe. Adding such a pattern is quite laborious, but it is a worthwhile investment: once the pattern is added and is working properly, it will cope with each recipe and might even be used in another instructional context. For now, an important final step is to test whether these patterns are properly enabled by the agent, by conversing with your agent in dialog flow. More information on testing new functionality can be found in the document 'debugging the agent' (to be added).  