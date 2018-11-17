# Welcome to the RG42-tank-na-autoputu wiki!  
University project for Computer Graphics course.  
Done in C with addition of GL/glut.h library.  
University of Mathematics, Belgrade, Serbia.  
Aleksandar Dimitrijevic 509/2017

## Week 1 report: 
### Setting stage:  
    Road 
    Main object(Tank-Cube as base)
    Goal objects(Cars-cube as base)
    Camera was set on how it will be during whole project most likely, unless small changes.
    Generic colors, just to have visual of everything.  
    Mostly worked on project basics, but more is to come during week 2.  
### Plan for next week:  
    During next week, plan is to continue building up on basics.
    To implement car movement, tank movement. To try to make it to be more realistic.  
    Random car spawn points on beginning of road(most likely couple of spots), 
    speed of car movement(on keyboard command).    
    To fix code and organize it better.  
    Adding light would be another goal for this week.  
    Fix colors so they are not so generic.  

### State of game during week 1:
Week 1: https://imgur.com/8EutRJ0  

## Week 2 report: 
### This week work:
    During week 2 a lot code fixing was done.  
    Had to reorganize code into structures that will reflect each thing in game as specific object.
    So had to reorganize a lot functions to reflect those structs.
    Added endless road and constant car spawn.
    Added car-tank collision and counter. For now its just printing counter at end of game.
    Changed colors a bit, still not happy with it, but need to do proper lightning.
    Fixed car spots, fixed tank spots, adjusted camera to follow tank instead fixated.
    Cars and tank are moving. Right now, its hard to notice that tank is moving, because no side objects.
### Plan for next week:  
    Didn't do lights yet, so next week light should be a goal.
    Possibly more fixes in code organization.
    Fix some of TODO comments.
    Try to make collision effects.
    Try to show that tank is actually moving - side objects, shadows will help.
    Delta movement of cars/tank to make it seem more real than what it is now. 
    I want pixel by pixel movement instead of "teleport" from spot to spot.
    Try to add text on screen with how many cars were crushed.
### State of game during week 2:
Week 2: [GIF state of game](https://cdn.discordapp.com/attachments/227123734966697984/513369813834399755/crushem.gif)

