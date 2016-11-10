Application usage in Admin mode :  
  
**Open Tournaments** :  
![Open Tournaments](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_MainWindow.jpg) 

From the Open Tournaments menu it is possible on the left side to see all current Open Tournament, the name of the tournament is displayed, and the number of players currently registered out of the total possible to complete all the teams.
Note that it is possible to exceed the max number of players, the additional players will be considered as "bench player" and will be available to swap with any player, if needed.  
It is possible to see all the players currently known by the App, those that have a check box checked are registered to the currently selected tournament.  
It is possible to filter the list of player by name to find more easily a specific player.  
It is possible to start a Tournament, this will update all players soloQueue level, and then create balanced team, once this is done you will be able to access the tournament in the Started Tournament tab.  
It is possible to Create a new Tournament and get knowledge of a new Player too.  

Create player :  
![Create Player](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_CreatePlayer.jpg)

This menu allow to register a new Player.  
There are several restriction when creating a Player, the Mail should respect basic mail structure (namely, contain a '@' and a '.') and the Pseudo MUST be a currently used League of Legends Pseudo, the application will the first time use this pseudo to generate all League of Legends related data, and will then use the SummonerID, but if the Pseudo is incorrectly entered on creation, the Player won't be created.  
In order to have the best result from the team balancing, you should register every player with their main account (the account on which they have the best SoloQueue rating).  

Create Tournament :  
![Create Tournament](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_CreateTournament.jpg)  
This menu allow to create a new Tournament.  
The number of Team represent the maximum number of team that will be created for the tournament, all exceeding players will be considered as "bench player".  
Note that there is no minimum number of team, but at least 8 completes teams are required to enable the Tournament Code feature.  
It is possible to decide if the Tournament should have a loser bracket, if not then there will only be a third place match.  

**Started Tournaments** :  
![Started Tournaments](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_StartedTournament.jpg)  

This menu allow to see all currently ongoing Tournaments.  
It is possible to select a specific Tournament on the left side, it is then possible to see all the Teams and their composition, and all the "bench players" (Players registered for the tournament, but that were either not enough to create a new Team, or the max number of Team had been reached).  

Swaping Players :  
![Swap Player](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_SwapPlayer1.jpg)  

It is possible to swap any players, between team or from/to the bench.  
To do that, select a player that wish to swap, and click the swap player button. A visual clue will indicate you what player is being selected for a swap. You can then select the second player, and click the swap button again, both player will swap place.

See bracket :  
![Tournament Bracket](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_TournamentBracket.jpg)  

Is is possible to access a visual display of the tournament brackets.
When clicking on an available match location, new information will appear on the right side and allow the admin to select a winner of the match and possible score result. After confirmation the bracket will automatically update, and if required make a new match clickable.  
A team in RED lost its last match, while a team in GREEN won its last match.  
Once all the result have been entered, if a loser bracker was present a new button will allow the admin to merge the winner and loser bracket for the final match, please note that once the merging is done, it will not be possible to change any previous result.

![Tournament Bracket Final](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_TournamentBracketFinal.jpg)  

Once the tournament has a winner, the winning team matchs color will change to golden
It is then advised to close the Bracket, and use the Archive tournament button.  


**Archived Tournaments** :  
![Archived Tournament](https://github.com/Belterius/SoloTournamentCreator/blob/master/SoloTournamentCreatorTests/WikiImage/STC_ArchivedTournament.jpg)  

Once a tournament has been archived, even an admin cannot change the results, but it is still possible to see the teams, teams composition and tournament brackets.  
A golden color will allow to easily find the team that won the tournament.