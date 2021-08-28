# The-game-of-life wiki!
Welcome to the The-game-of-life wiki! there are a lot of things you can customize. Here you will see how to customize them

### Window
To increase or decrease the window size just change the `WIDTH, HEIGHT = 1020, 560` but if you are changing the WIDTH and HEIGHT of the window it should be divisible by the `SELL_SLOT_SIZE = 20`, You can change the cell slot size as you wish 

### Color cutomization
There is a lot of customization you can do here and fewer side effects. Note that every color customization is done by RGB. You can change the colors of the cells by change these lines of code `alive = purple, dead = black` you can change which color the dead and alive cells need to be. Change the color of the lines drawn by changing the color reference here `pygame.draw.line(win, black, (CELL_SLOT_SIZE*i, 0), (CELL_SLOT_SIZE*i, HEIGHT), 2)` and the other one below, you need to change both of them. Change the background color by change this line of code `win.fill(black)`

### Backend 
There are a lot of side effects for the customization in the backend. To change how fast or slow the generation is going you can change this line of code `fps = 60` although you probably knew it . You can change the probability of the cell being alive by changing this line of code `chance = 2`. A cool thing I found is that if you make `chance = 50` in some generation two train like structures form and if they collide it sets like a show and spread around