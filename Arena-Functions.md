# Arena-Functions  
## updateEdge :
 gets a CL_Pokemon and a directed weighted graph and returns on which edge the pokemon is on.  
## isFree :
 Returns true if there is an agent that isn't chasing any pokemons at the moment.  
## SetPokeCatch :
Gets an agent and sets him the closest pokemon to him from the once that arent being chased yet and saving the shortest path towards that pokemon.  
## DealWithEaten :
Gets an agent and check if the pokemon his chasing has been eaten already if so it clears the agent so he'll be free to chase other pokemons.  
## SetCrntPath :
 sets the shortest path between an agent to a pokemon src then adding the dest of the edge of the pokemon so it will pass on his edge.  
## MoveHead :
 removes the first node on the List.  
## HasPoke :
 returns true if there are still Pokemons that aren't being chased.