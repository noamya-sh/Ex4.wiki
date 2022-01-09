
### **Project map:**
<br>
The repository folder contains all the algorithms and executable files.<br> The client class is located in the `client_python` folder and the tests in the Test folder.<br>

### **The project**:<br>
In this project we design a "Pokemon game" where given a weighted graph, a group of "agents" must be placed on it so that they can "catch" as much "Pokemon" as possible. The Pokemon are placed at the (directed) edges of the graph, therefore, the agent must take (also known to walk) the appropriate edge to "catch" the Pokemon.
The game is run in the form of a client and server. The server keeps the data and updates it all the time, and the client receives information from the server and sends commands back to the server (such as where to send the agent and when to move it).<br><br>
To run the program, we created several classes, some secondary and some central - the secondary classes are `Pokemon`, `Agent` designed to create Pokemon or Agent what json object the server gives, and `edge_pok` class which we use to know How many Pokemon values ​​are at a certain end and have we already assigned him an agent.

The main classes are `Controller` and `PokemonGame`, where `Controller` is the main calculation of the agents' locations and their next step as well as giving the command when to move them. The role of the `PokemonGame` class is to draw the graph with the Pokemon and agents and to simulate the movement of the agents, the capture of the Pokemon and their reappearance in another location.
The structure of the project is done according to **MVC** so that the `PokemonGame` department draws the game according to data it receives from the `Controller`, and only the `Controller` has access to send and receive data from the server.