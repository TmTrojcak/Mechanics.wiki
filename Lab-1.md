## Background-
A foul shot in Basketball is when a player gets an opportunity to make a 1-point unguarded shot on the net. To set up the shot a player sets their feet right behind the 15 foot free throw line and finally makes the shot. However, our scenario is slightly different as the backboard is non-existent so we need to have the right combination of shooting angle and shooting velocity.

## Procedure-
To take our data initially we went to a court and shot free throws until we were able to get the ball to swish into the hoop. 

Videos of Free Throws:

https://github.com/user-attachments/assets/17400516-8a34-444f-b121-c732ca55d81b

https://github.com/user-attachments/assets/0748fb92-a4df-44aa-94aa-b627fe07fcb7

We then used the Vernier Video Analysis and tracked the trajectory of the ball as it left the shooter's hands, traveled through the air, and landed in the hoop. The Vernier Video Analysis program allowed us to turn the tracked trajectory into a .csv data file which we then used to analyze in python.

## Data and Graphs-
Using the .csv file we could analyze the data within a Google colab notebook.

https://colab.research.google.com/drive/1ZofK59JL_JMlOzgDZyarQzhZ8i9jAGrz?usp=sharing

## Model Calculation-
To model our Foul Shot we could use Monte Carlo which allowed us to generate a large number of combinations of both initial velocity as well as angles for that initial velocity. We were then able to plot the results, marking successful shots as green and failed shots as red.

https://colab.research.google.com/drive/1eOIIG4qSBzrEoB0hlHJbyLts9RpC_3mv?usp=sharing

## Discussion-
After analyzing our shot and the measurements of the court we were able to create a graph of the ball's trajectory as well as plot the location of the hoop.

<img width="567" height="432" alt="image" src="https://github.com/user-attachments/assets/86a949cd-09e3-4dd6-b293-5124909987fb" />

We were then able to model the shot using Monte Carlo, generating a large amount of random combinations of both initial velocity as well as angles for that initial velocity, red representing the missed shots and green representing the successful shots.

<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/4fc456bb-9d1a-49d0-8a7d-747493963e60" />

<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/074a9763-7b47-42e3-a615-bcac469f476d" />

