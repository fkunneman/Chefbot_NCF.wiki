# Extending the basic agent

This section features a tutorial on how to add components to the basic dialog agent. As several components of the agent are interlinked, it is important to have a general understanding of how the agent operates. This tutorial starts with a short explanation of information states and dialog patterns; two frameworks that are central to the agents. Second, an example is given of the steps that are undertaken to add the possibility to switch between recipes.

## The agent framework

### Information state approach

Information state is an approach to dialog management, particularly intended to make the dialog management dynamic (e.g.: reusable across different domains and contexts). It consists of the following elements:

* the information state - the information that describes the relevant aspects of the current point in a conversation, such as the conversation history and current conversational aims of the agent
* dialog moves - particular moves in a conversation, with their own types of utterances, preconditions and effects to the information states 
* update rules - rules that govern the updating of the information state, looking at the current information state and dialog moves that were performed
* update strategy - for deciding which rule(s) to apply at a given point. 

An information state can consist of different elements. For Chefbot_NCF, the information state has the following components:

* a private information state - the information that is private to the agent:
  - 


* update strategy - 



 