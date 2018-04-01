The best way to get familiar with The Open Racing Car Simulator (TORCS<sup>1</sup>) is to spend hours playing the game! It's a lot of fun, I can guarantee from first-hand experience. :)     

### General information

Jokes aside<sup>2</sup>, for all training purposes, here are a few things we'll be needing:
- The 'Quick Race'. The 'Practice' mode allows training of the single agent along (without any other cars), whereas Quick Race allows you to choose as many 'traffic' cars as you'd want. 
- Select among the various choices of tracks available. As mentioned in the README, use [chenyi's code](http://deepdriving.cs.princeton.edu/) for some nice tracks (I recommend 'chenyi CG speedways'). 
- The `scr` cars are the ones you can control from external scripts (e.g. python). The other available cars are all champions of various editions of [the annual simulated racing championships](https://cs.adelaide.edu.au/~optlog/SCR2015/). 
     * For making another instance of the same type of learning agent, simply start run the same python file with another port number. 
     * For making different learning agents, make clones of the `playgame.py` file and change how the action `a_t` is determined - heuristically, with an actor network, etc.
     * You can change the heuristic behavior of the other cars by editing the `torcs-x.x.x/src/drivers/<name>/<name>.cpp` files. In particular, look for `desired_speed` and `keepLR` variables for the driving speed of the car and its lane. 
- Once you choose the track and car(s), your choices get saved in a configuration file. This means that if you close TORCS now and re-open it, it'll retain your last-chosen settings. You'll soon realize why this is a boon for training.     
     

### Adding more cars

- By default, the [scr-patch](https://pdfs.semanticscholar.org/9b1d/e5d93854d9dc364a4bc6a462193ccc3ea895.pdf) comes with 10 scr cars that can be controlled with an external agent.
- To add more trainable agents (i.e. more than 10), simply make as many clones of the 'scr' cars:
    + Navigate to `torcs-x.x.x/src/drivers/scr_server/`.
    + Copy-paste one of the folders named 0-9.
    + Assign a new index to the car in the corresponding Makefile.    
    + Re-make TORCS with the following set of commands. 
- The number of trainable agents are limited by the number of available ports, which could be in 100s (starting from 3001).
- To add more 'traffic' cars, copy-paste any one of the `chenyi_AI` folders and modify the behavior of that car in the corresponding `.cpp` file. Re-make TORCS.  

### Re-making TORCS

Whenever any changes are made to the source code of TORCS (not restricted to the addition of new cars and modification in their behaviors), TORCS needs to rebuilt using the following sequence of commands:
```
make -j4    
sudo make install -j4    
sudo make datainstall -j4    
```

For more details, refer to [the official TORCS documentation](http://www.berniw.org/tutorials/robot/tutorial.html), and [the official SCR-manual](https://pdfs.semanticscholar.org/9b1d/e5d93854d9dc364a4bc6a462193ccc3ea895.pdf).    

<br/>
<sub> 
1 Nifty name, huh. <br/>
2 Actually, I was serious about the playing. That's how I did it. But sure, if you want spoon-feeding and are okay with missing out on all the fun... 
</sub>