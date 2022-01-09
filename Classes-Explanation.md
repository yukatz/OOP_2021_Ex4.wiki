### [Agent:](https://github.com/yukatz/OOP_2021_Ex4/blob/3c137bcf70c1a27de44629fa72e66782d7a2cd97/Agent.py)

This class is used to crate an Agent object the agent have the following fields:

 - path_to_Pokemon:list of nodes to go to catch a Pokemon

 - pos:the Position of the agent at the moment

 - speed:the agent speed update when catch Pokemon

 - dest: next node to go to

 - src: last node the agent was placed on

 - value:  the collective amount of Pokémons values the agent has benn collect so far

 - id: agent number

### [Pokemon:](https://github.com/yukatz/OOP_2021_Ex4/blob/fa327755a635855715079cbe9bf6b3870c987c3c/Pokemon.py)

This class is used to crate an Pokemon object the Pokemon have the following fields:

 - alocte_agent: the agent id that assign to collect this Pokemon

 - value: how many points the Pokemon worth

 - node_src: the src node of the edge the Pokemon lying on

 - node_dest: the dest node of the edge the Pokemon lying on

 - pos:the Position of the Pokemon (used to find the edge the Pokemon lying on)

 - type: for pokemon lying on edge (src,dest) if src < dest => type > 0 else dest < src => type

### [Controller:](https://github.com/yukatz/OOP_2021_Ex4/blob/fa327755a635855715079cbe9bf6b3870c987c3c/Game_Controller.py)

This class is used to crate a Controller object that do all the algorithmic work and the connection to the server
Controller have the following fields:

 - client: use to communicate with the server

 - graph: nxDIgraph

 - Pokémons: list of Pokémons

 - agents = list of agents

 - info: info form the server

 - this class use the following methods:

 - allocate_agents: use to allocate agents to Pokémons

 - update_agents: receives the agents list and client load the agents new values from the client and update the agents in
the agents list accordingly

 - chose_next_edge: receives the agents list and client send message to server using client.choose_next_edge with each
agent next edge

 - start_agents_pos: receives pokemons_list and client find out how many agents are in this stage and then locate them on
the Pokémons src node

### [PokemonGame:](https://github.com/yukatz/OOP_2021_Ex4/blob/fa327755a635855715079cbe9bf6b3870c987c3c/Game_run.py)

This class is used to draw the game this class gets all the information from the Controller and

use it to draw the changes in the game in real time.

**We use this class to run the game**

---------

