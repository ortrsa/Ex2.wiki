## Ex2 
# Init :
sets the arena for the given level by loading the graph getting the game pokemons and update there edges and adding the agents at the src of the high valued pokemons .  
# MoveAgents :
This is the main course of the game we updating the agents and pokemons we have in the game and moving the agents towards their destination . 
we also check who has been eaten (from the pokemons) and by that we know who we can set new pokemons to catch (from the agents).  
# NextNode :
returns the key of the next node the wanted agent needs to continue to get to his pokemon the fastest he can.  
# Run : 
Runs the thread and by that runs the game. 