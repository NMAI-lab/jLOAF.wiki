EDIT REQUIRED FOR train(Reasoning(CaseBase))

This is a simple example that could help the user understand the steps they must go through in order to set an agent of any domain in our framework, and test it or run it.
First, let’s start with a brief explanation of the agent’s behavior: The agent simply takes an integer x as an input and returns an integer x+1 as an output.
To set this agent up, one must follow these steps:

1-	Create an Agent Class that extends the Agent class in our frame work. This will force you to create a constructor in you agent class, so you can call the super constructor in it. 
 ![](https://github.com/sachag678/JLOAF/blob/master/agent.png)
Figure 1.

As you can see in Figure 1 above, you do not have to worry about what to pass to the super constructor, just pass them null for now.

2-	Override two of the super class methods, one is the run method, the second is the train method.

 ![](https://github.com/sachag678/JLOAF/blob/master/methods.png)
Figure 2.

As you can see in figure 2, the run method takes an Input as an argument and returns an action. This is the method that will be used by your agent to predict the actions of you agent after you have trained it; but how do we train it you might ask? Well the answer lies in the train method.

The train method takes a reasoner r as an argument and does not return anything.
The “Reasoning” object represents the reasoning your agent is going to use to predict actions once it receives a new input. The Reasoner takes a casebase, which holds cases from previous experiments of your Agent. To know more about the reasoning class and the different reasoners the jloaf framework supports, you can go to [Reasoning](https://github.com/sachag678/JLOAF/wiki/UML:-REASONING).

Now After finishing the agent class, you are almost done! The only thing that you have left is the create your case base, and that is an easy task for the most part of it. To create a caseBase you have two options:

1-	Parse a log file with all the previous experiments of your agent into a case base

2-	Create the case base manually.

In both cases, one must have some idea about the structure of the Casebase, Case, Input, and Action classes in our framework. To obtain that knowledge, we strongly recommend that you visit: [inputs](https://github.com/sachag678/JLOAF/wiki/UML:-INPUT) and [actions](https://github.com/sachag678/JLOAF/wiki/UML:-ACTION)
Now that you have an idea about the structure of the casebase in jloaf, let us start talking about the second option. To create a casebase manually, these are the steps one shall follow:

1-	Create an instance of the casebase class. The caseBase will originally be empty.

2-	Create inputs that are compatible with the domain of their agent (atomic, complex).

3-	Create Actions that are compatible with the domain of their agent (Atomic, Complex).

4-	For each input and action pair class the createThenAdd method of you casebase instance, and pass it those input and action pair.

After Adding all the inputs and the actions that you must add, your casebase would be complete, and you would be able to start your testing right away. Here’s an example from our sample agent that shows how to manually create your case base, and train your agent with it.
 ![](https://github.com/sachag678/JLOAF/blob/master/createion.png)
Figure 3.

As you can see, in our sample agent, only Atomic inputs were used, given the simplicity of our domain’s inputs. We started by creating Features for our inputs, since each atomic input must have a feature. Then we created The Actions that correspond to our inputs, and then we called the createThenAdd method passing it pairs of inputs and Actions. Notice here two things that we haven’t mentioned before, atomicStrategy and stateStrategy. The atomicStrategy is an instance of the AtomicSimilarityMetricStrategy, this is the strategy that is used by the agent’s reasoner to compare Atomic inputs with each other and you must pass it upon creating new atomic inputs.There is a wide selection of those strategies supported by our frame work.

The stateStrategy is an instance of the StateBaseSimilarity class, again it is also the strategy used by the agent’s reasoner to compare runs with each other and you must pass it to the createThenAdd method. For more information about the Strategies supported by our framework visit [strategies](https://github.com/sachag678/JLOAF/wiki/UML:-SIMILARITY) 

The last line of the figure above, shows how you are supposed to pass your newly created casebase to a Reasoner then pass that reasoner to the agent. After the previous steps are done, all you have to do is to test/run your agent. For more information about that matter, please visit: [How to Run](https://github.com/sachag678/JLOAF/wiki/jLOAF:-How-to-run-it)




