The best way to get familiar with The Open Racing Car Simulator (TORCS<sup>1</sup>) is to spend hours playing the game! It's a lot of fun, I can guarantee from first-hand experience. :)     

Jokes aside<sup>2</sup>, for all training purposes, here are a few things we'll be needing:
- The 'Quick Race'. The 'Practice' mode allows training of the single agent along (without any other cars), whereas Quick Race allows you to choose as many 'traffic' cars as you'd want. 
- Select among the various choices of tracks available. As mentioned in the README, use [chenyi's code](http://deepdriving.cs.princeton.edu/) for some nice tracks. 
- The `scr` cars are the ones you can control from external scripts (e.g. python). The other available cars are all champions of various editions of [the annual simulated racing championships](https://cs.adelaide.edu.au/~optlog/SCR2015/). 
     * You can change the heuristic behavior of these cars by editing the `torcs-x.x.x/src/drivers/<name>/<name>.cpp` files. In particular, look for `desired_speed` and `keepLR` variables for the driving speed of the car and its lane.
- Once you choose the track and car(s), your choices get saved in a configuration file. This means that if you close TORCS now and re-open it, it'll retain your last-chosen settings. You'll soon realize why this is a boon for training.     
     

For more details, refer to [the official TORCS documentation](http://www.berniw.org/tutorials/robot/tutorial.html), and [the official SCR-manual](https://pdfs.semanticscholar.org/9b1d/e5d93854d9dc364a4bc6a462193ccc3ea895.pdf).    

<br/>
<sub> 1 Nifty name, huh. </sub><br/>
<sub> 2 Actually, I was serious about the playing. That's how I did it. But sure, if you want spoon-feeding and are okay with missing out on all the fun... </sub>