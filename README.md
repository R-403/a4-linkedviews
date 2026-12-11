For this project, I created an interactive visualization that explores the relationship between hero pick rates, win rates, and ban rates in Marvel Rivals.
The data was collected from the official Marvel Rivals hero list between November 13 and December 8, 2026. 
The purpose of this visualization is to help players understand wether the most popular heroes are also the most successful heroes.
Users can also compare statistics between PC and console.
Another thing is that you can compare by quickplay and competitive stats 

Scatterplot: shows the relationship between each hero's pick rate and win rate.
In competitive, the size of each dot also represents ban rates.

Line chart: Compares each hero's win rate across the four dropdown combinations of what platform and what game mode

Bar chart: shows the average win rate of each 3 roles: Vanguard, Duelist, and Strategist.

Technical Achievements:
- Brushing and linking: click and drragging over an area of the scatterplot to select multiple heroes. Graphs update based on selected heroes
- Interactive filtering between pc, console, comp, and quickplay and also filter the heroes by roles
- Multiple views of graphs sharing the same choices of filters and updated in real time
- hovering over a hero highlights that hero in both the scatterplot and line chart making it easier to see stats
- I made it so that the js file calculates average win rate of each role on the current selection
- users can also reset their filter selections

Design achievements:
- colors: gray to represent any of the heroes by default, blue to show the selected heroes, lighter gray for unselected heroes.
- in comp mode, larger dots represents heroes with higher ban rates, allowing users to compare the 3 stats within one scatterplot
- consistent layout 
- i got a dashed line representing a 50% win rate so users can see if heroes are below or above the cutoff
- consistent colors, fonts, and formatting
- clear labeled buttons so its pretty intuitive to change filters



Remember Daredevil is the best hero 
