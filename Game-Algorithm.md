# Game Algorithm

This part is divided into 3 parts.

1. Locate agent
1. Finding the next Pokemon
1. Minority in calls to serve.

### 1. Locate agent
In start of every game we locate the agents so that the agents will be near to the most valued Pokemons

### 2. Finding the next Pokemon
after the agent catch the first pokemon we search for the nearest pokemon.
If there is a pokemon  that a little further we check if the ratio of the value and the distance is better the the same ratio of the second pokemon.
If the ratio is better the agent will go and catch the new pokemon.

### 3. Minority in calls to serve.
asked for in this task except for server calls, the requirement was less than 10 server calls per second.

Call to server is called in move code

The problem was that on the one hand we had to save and on the other hand "eating" Pokemon is done only if there was a call to serve close enough to Pokemon.

Suffice it to resolve the conflict described we used the thread and told him to sleep until he reached the next vertex and only then he would call the server again.
And in case the agent is about to feed the algorithm will calculate the time that is supposed to take feeding and sleep up to the location of the Pokemon and thus we will not miss the eating.
