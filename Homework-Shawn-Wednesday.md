### Guidelines
A big part of learning at ITP is learning from each other. So share your work and in exchange you'll get to see everyone else's!

1. Do the assignment.
2. Contribute a question.
3. Post documentation in the form of a blog post.  Ideally something visual, some written thoughts, and code.  If you are struggling with your sketch and can't get things to work, you should feel free to put your energy into writing about what didn't work (and vent any frustrations!).

## Week 5

###  Read / Watch
* Next week we'll be covering the p5.js DOM library.  If you want to get a head start take a look at
   * [Videos 7.1-7.16](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6bI1SlcCRfLH79HZrFAtBvX)
   * p5.dom section of Chapter 13 in Getting Started with P5.js
   * [Tutorial: Beyond the Canvas in P5](https://github.com/processing/p5.js/wiki/Beyond-the-canvas)

### Do
2. Design a sketch in an object-oriented fashion. Follow these steps and see how far you get (even just doing the first couple steps is ok!)
   1. Write a class with a constructor function and generate one single object.
   2. Put one or more functions in the class function and call them on the object.
   3. Try making two objects without an array.  Can you make them different?
   4. Duplicate the object using an array and make as many as you like!

In the end the goal is to have code in `draw()` that only makes calls to objects.  Something like:

```javascript
function draw() {
  background(0);

  // A single object
  apple.chop();
  // Another object
  orange.peel();

  // Calling a function on all of the objects in an array
  for (var i = 0; i < grapes.length; i++) {
    grapes[i].pluck();
  }
}
```
### Example Code and Quiz
  * [Code from videos](https://github.com/CodingRainbow/Rainbow-Code/tree/master/p5.js)
  * [Learning Processing in p5.js](https://github.com/shiffman/LearningProcessing-p5.js): Chapters 8-9
  * examples (in editor)
      * [Two Gravity Ball Objects](http://alpha.editor.p5js.org/icm/sketches/BkyUQp1nb)
      * [A Snake Following the Mouse](http://alpha.editor.p5js.org/projects/Sy1ECGcA)
      * [Two Snake Objects](http://alpha.editor.p5js.org/icm/sketches/rksXXT1n-)
      * [Interactive Stripes](http://alpha.editor.p5js.org/icm/sketches/B1ja76khW)
      * [MousePressed Adding New Gravity Ball Objects](http://alpha.editor.p5js.org/icm/sketches/r1ExV6J3-)
      * [MousePressed Adding New Images](http://alpha.editor.p5js.org/icm/sketches/SJzKEak3W)
      * [An Array of Buttons](http://alpha.editor.p5js.org/icm/sketches/BkaTNak3Z)
      * [Checking Objects Intersection](http://alpha.editor.p5js.org/icm/sketches/S1BbBT13b)
  * [Optional quiz to test your knowledge](https://itpnyu.github.io/ICM-Quizzes/week5-objects-arrays/)

#### Homework Links
* Shawn Van Every -- [blog post](url to blog), [Objective Circles and Rectangles](http://alpha.editor.p5js.org/shawn/sketches/BkMV65Mhb) -- any other comments
* Carrie Wang -- [blog post](http://carriesijiawang.com/pulsing-circles/), [Pulsing Circles](http://alpha.editor.p5js.org/re7l/sketches/S1qh8k9h-)
* Jenna Xu -- [blog post](http://www.xujenna.com/itp_blog/2017/10/11/icm-w5-hw/), [Pencil Tool](http://alpha.editor.p5js.org/xujenna/sketches/SJPmKMihZ)
* James Huang -- [blog post](http://www.jhjameshuang.com/blog/icm/reversi/), [Reversi](http://alpha.editor.p5js.org/pondjames007/sketches/Bk3HHfO3b)
* Lu Wang --[blog](http://wangluapplication.wixsite.com/iticm/single-post/2017/10/11/The-universe), [universe](http://alpha.editor.p5js.org/techlu/sketches/rJMF8sonb)
* Huiyi Chen -- [blog post](), [brickbreaker](http://alpha.editor.p5js.org/Huiyi/sketches/SJPPsF5nW),[another brickbreaker](https://alpha.editor.p5js.org/Huiyi/sketches/BkF012Kn-)-- Couldn't figure out how to collision detect the bricks :(
* Alan Peng -- [Emoji Machine](http://alpha.editor.p5js.org/boysonhudson/sketches/BJDxTgjhb)
* Heng Tang -- [Not Quite Finished](http://alpha.editor.p5js.org/Normandanny/sketches/rywha1shb)
* Michael Fuller -- https://alpha.editor.p5js.org/mfuller/sketches/ByIdoco3b
* Itay -- Unfinished Sketch (https://alpha.editor.p5js.org/ItayNiv/sketches/By7bEpin-)
* Arnav -- [some experiments](https://arnavwaghblog.wordpress.com/2017/10/11/icm_week-5_objectsarrays/)

## Week 4

1. The idea this week is to explore re-organizing your code.  It is 100% legitimate to turn in a version of a previous assignment where nothing changes for the end user, but the code has been restructured.  You may, however, choose to try a new experiment from scratch. Aim to keep `setup()` and `draw()` as clean as possible, and do everything (all calculations, drawing, etc.) in functions that you create yourself. Possibilities (choose one or more):
     - Break code out of `setup()` and `draw()` into functions.
     - Use a function to draw a complex design ([like this](https://alpha.editor.p5js.org/projects/rylf4S5K6)) multiple times with different arguments.
     - Write a function to that returns the result of a mathematical operation that you need to do several times in your code.  

2. [An optional quiz](https://itpnyu.github.io/ICM-Quizzes/week4-functions) to test your knowledge if you like.

2. READ / WATCH 
   - [The Coming Software Apocalypse](https://www.theatlantic.com/amp/article/540393/)
   - [Videos 5.1-5.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) cover functions. 

3. Examples
  - p5.js editor
    - [bouncing ball with functions example](https://alpha.editor.p5js.org/projects/H1Oq4qta)
    - [dice no functions example](https://alpha.editor.p5js.org/projects/ryx70m5tT)
    - [dice w/ functions example](https://alpha.editor.p5js.org/projects/S1R44qtT)
    - [robots from Getting Started](https://alpha.editor.p5js.org/projects/rylf4S5K6)
    - [implementing distance function example](https://alpha.editor.p5js.org/projects/HJgR7UcKa)
    - [recursion](https://alpha.editor.p5js.org/projects/Hyevi8ct6)
    - [bouncing ball object class](COMING SOON)
    - [examples from Getting Started with p5.js](https://github.com/lmccart/gswp5.js-code/tree/master/09_Functions)
    - [Learning Processing examples ported to p5.js](https://github.com/shiffman/LearningProcessing-p5.js/tree/master/chp07_functions)

#### Questions ([example questions](Example-Questions))
* Heng Tang -- Are there any basic rules to determine the efficiency of a program? Say there are two blocks of code (different structures) that do the identical task, how can we tell which runs faster? 
* Carrie -- Why can't I share fullscreen?

#### Homework Links
* Shawn Van Every -- [blog post](url to blog), [Fun Stuff](http://alpha.editor.p5js.org/shawn/sketches/ryDzLPFjb), [!Full Waste Func - Bouncing ball functions](http://alpha.editor.p5js.org/shawn/sketches/H1AOkmgsb), [Optimal States - Each Screen in a function](http://alpha.editor.p5js.org/shawn/sketches/SylPqwKib) -- any other comments
* Heng Tang -- [Rethinking Programming](http://www.stardusteleven.com/2017/10/01/icm-week-4-rethinking-programming/), [Random Shapes Remastered with Functions](http://alpha.editor.p5js.org/Normandanny/sketches/rJGhat0oZ)
* Jenna Xu -- [Blog Post](http://www.xujenna.com/itp_blog/2017/09/28/icm-werk-werk-werk-werk-werk-werk/), [Modularized Gameboy](https://alpha.editor.p5js.org/xujenna/sketches/ByxUjKKsW)
* Lu Wang -- [Blog Post](http://wangluapplication.wixsite.com/iticm/single-post/2017/10/04/Code-arranging-using-function), [washing with function](http://alpha.editor.p5js.org/techlu/sketches/H1AupC-nb)
* Stephanie Paige -- [Issa Confetti Party BlogPost](https://wp.nyu.edu/skyfullof_sp/2017/10/04/issa-confetti-party/), [Confetti Party](https://alpha.editor.p5js.org/stephaniepaige/sketches/rJXAsJz3Z)
* James Huang -- [Blog Post](http://www.jhjameshuang.com/blog/icm/function/), [Traffic Light](https://alpha.editor.p5js.org/pondjames007/sketches/H1dddT1h-)
* Carrie Wang -- [Blog Post](http://carriesijiawang.com/mass-surveillance-projects-around-the-world/), [Mass Surveillance](http://alpha.editor.p5js.org/re7l/sketches/Hyudwe9iZ)
* Huiyi Chen -- [Blog Post](https://chillchillchillblog.wordpress.com/2017/10/04/function-is-great-icm-week-4/), [ITP TV Rearranged with function](http://alpha.editor.p5js.org/Huiyi/sketches/BJf0uhujW)
* Asha Veeraswamy -- [Blog Post](https://wp.nyu.edu/ashaveeraswamy_itp/2017/10/04/icm-week-4-recursive-circles/), [Recursive Circles](http://alpha.editor.p5js.org/AshAvenue/sketches/B1ZKDvf3W)
* Alan Peng -- [Function Practice](http://alpha.editor.p5js.org/boysonhudson/sketches/HJHov2W3W)
* Michael Fuller -- http://alpha.editor.p5js.org/mfuller/sketches/rJ_6Qp-nb  http://alpha.editor.p5js.org/mfuller/sketches/BJpZbQM3b http://alpha.editor.p5js.org/mfuller/sketches/Hy9AP7Mn- http://alpha.editor.p5js.org/mfuller/sketches/SyxrfVz2W
* Arnav -- [Basic](http://alpha.editor.p5js.org/Arnav/sketches/B1pQCvYo-)
* Terrick Gutierrez -- http://alpha.editor.p5js.org/Terrick03/sketches/ByFmfcM3b
## Week 3

#### Assignment
1. In general this week, you should work with rule-based animation, motion, and interaction.  You can use the ideas below or invent your own assignment.  Start by working in pairs/groups as determined in class.  Try pair programming, 1 person at keyboard, the other keeping overall picture.  Can you divide an idea into two parts and combine those parts?  Can you swap sketches and riff of of your partner's work? You can post together or break off and complete the assignment individually.
   * Try making a rollover, button, or slider from scratch.  Compare your code to [the examples below](#examples). Later we'll look at how this compare to interface elements we'll get for free from the browser.
   * Create an algorithmic design with simple parameters.  (One example is [10PRINT](htt://10print.org/), see: [10PRINT example](https://alpha.editor.p5js.org/projects/rkHKL962).
   * Tie the above two together and have an interface element control the visual design or behavior of other elements in your sketch.
2. [Try this quiz](https://itpnyu.github.io/ICM-Quizzes/week3-conditionals-loops/) if you want to test your knowledge.

### READ / WATCH
   * [Videos 3.1-4.2 cover conditionals and loops](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA).
   * [For a preview of next week 5.1-5.4 cover functions](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA).
   * Getting Started with p5.js chapters 9-10

#### Examples
* Motion
    * [bouncing ball](https://alpha.editor.p5js.org/projects/BJKWv5Tn)
    * [10PRINT](https://alpha.editor.p5js.org/projects/rkHKL962)
* GUI
    * [circle rollover](https://alpha.editor.p5js.org/projects/H1kCSqah)
    * [square rollover](https://alpha.editor.p5js.org/projects/rkLfL56h)
    * [button hold down](https://alpha.editor.p5js.org/projects/S16*H9pn)
    * [button switch](https://alpha.editor.p5js.org/projects/Sywrrqa2)
    * [quadrant rollover](https://alpha.editor.p5js.org/projects/Hki1I5ah)
    * [rollover with fade](https://alpha.editor.p5js.org/projects/SkPsHcph)
    * [draggable](https://alpha.editor.p5js.org/projects/B13wH5T3)
    * [knob](https://alpha.editor.p5js.org/projects/HkfFHcp2)
    * [slider](https://alpha.editor.p5js.org/projects/H1LXU9ah)
* [Examples for Videos](https://github.com/CodingTrain/Rainbow-Code/tree/master/Tutorials/P5JS/p5.js)
* [Getting Started with p5 Examples Chapters 9-10](https://github.com/lmccart/gswp5.js-code)
* [Learning Processing examples ported to p5.js Chapters 7-8](https://github.com/shiffman/LearningProcessing-p5.js)

#### Questions ([example questions](Example-Questions))

#### Homework Links
* Shawn Van Every -- [blog post](url to blog), [Rainbow Fish - Array in Array](http://alpha.editor.p5js.org/shawn/sketches/SJ_wbVeoZ), [!Full Waste Button - Bouncing ball with button](http://alpha.editor.p5js.org/shawn/sketches/Skae57xob) -- any other comments

* Asha Veeraswamy & Carrie Wang -- [Carrie's Blog Post](http://carriesijiawang.com/fake-mondrian/), [Asha's Blog Post](https://wp.nyu.edu/ashaveeraswamy_itp/2017/09/25/icm-week-3-fake-mondrian/), [Fake Mondrian](http://alpha.editor.p5js.org/re7l/sketches/HJH8a2zi-)-- Arrays are magical!

* James Huang & Alan Peng -- [James's Blog Post](http://www.jhjameshuang.com/blog/icm/object-debut/), [Alan's Blog Post](https://medium.com/computational-media-by-boys-on-hudson/a-random-galaxy-87a475c42bc4), [A Random Galaxy](http://alpha.editor.p5js.org/pondjames007/sketches/S1hiykvjZ) -- 🤔

* Huiyi Chen & Lu Wang --[Lu's Blog](http://wangluapplication.wixsite.com/iticm/single-post/2017/09/27/TV--itp-TV), [Huiyi's Blog](https://chillchillchillblog.wordpress.com/2017/09/27/icm-week-3-tv/), [ ITP TV ](http://alpha.editor.p5js.org/Huiyi/sketches/BJf0uhujW)

* Michael Fuller & Itay Niv -- [button/slider](http://alpha.editor.p5js.org/mfuller/sketches/HkDGxKdiW
)
 [button/slider](https://alpha.editor.p5js.org/ItayNiv/sketches/B1rnv2djb) & [Sketch](https://alpha.editor.p5js.org/ItayNiv/sketches/ByK982ujb)


* Rebecca Skurnik -- [Ferris Wheel Operator blog](https://wp.nyu.edu/tisch-rebeccaskurnik/2017/09/27/ferris-wheel-operator/)[Ferris Wheel Operator p5 sketch](https://alpha.editor.p5js.org/rebeccaskurnik/sketches/HyO_4CIjW) 

* Arnav Wagh & Heng Tang -- [Heng's Blog](http://heng.hosting.nyu.edu/uncategorized/the-matrix-icm-week-3/), [The Matrix](http://alpha.editor.p5js.org/Arnav/sketches/B1p72VYob)

* Terrick Gutierrez, Stephanie Chambers and Jenna XU -- [Blog Post](https://wp.nyu.edu/skyfullof_sp/2017/09/27/gameboy/), [Gameboy](https://alpha.editor.p5js.org/xujenna/sketches/SJ7qkIFi-), [Tupac] (http://alpha.editor.p5js.org/full/rJdz9LYj-)

## Week 2

0. REVIEW - If you haven't already...
    * Variables [videos 2.1-2.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) and 1st half of Chapter 4 of Getting Started with p5 (up to Example 4-5).
    * `map()` and `random()` videos [2.4 - 2.5](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
1. DO:
    * Create a sketch that includes (all of these):
       * One element controlled by the mouse.
       * One element that changes over time, independently of the mouse.
       * One element that is different every time you run the sketch.
       * _(You can choose to build off of your week 1 design, but I might suggest starting over and working with one or two simple shapes in order to emphasize practicing with variables.  See if you can eliminate all (or as much as you can) hard-coded numbers from the sketch.)_
    * If you are struggling for an idea, take a look at this [clock assignment from Golan Levin's CMU course](http://cmuems.com/2016/60212/deliverables/deliverables-02/) as well as [this video tutorial on making a clock in p5](https://youtu.be/E4RyStef-gY).
    * Here is an optional ["take-home" quiz to test your knowledge](https://itpnyu.github.io/ICM-Quizzes/week2-variables/).
2. READ AND WATCH:
    * Videos
        * Conditionals [3.1 - 3.4](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
        * Loops [4.1 - 4.2](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA)
    * Getting Started with p5:
        * Read Chapters 5 (Response) and 8 (Motion).
        * Read the 2nd half of Chapter 4 on Loops (starting from Example 4-5 thru 4-13).
        * If you're interested, read Chapter 6 on Translate, Rotate and Scale.
3. EXAMPLE CODE:
    * [random painting](https://alpha.editor.p5js.org/projects/HJg8jfcT3)
    * [mouse controlled painting](https://alpha.editor.p5js.org/projects/r1JeQqa3)
    * [moving circle](https://alpha.editor.p5js.org/projects/Bymv7ca2)
    * [arc example](https://alpha.editor.p5js.org/projects/S1LBdmdn)
    * [background fade](https://alpha.editor.p5js.org/projects/BJ6LF4dh)
    * [accompanying video code](https://github.com/CodingTrain/Rainbow-Code/tree/master/p5.js)
    * Learning Processing Examples: [chp03-06](https://github.com/shiffman/LearningProcessing-p5.js)
    * Getting Started with p5 Examples: [04, 05, 06, 08](https://github.com/lmccart/gswp5.js-code).
    * [Animation examples from ICM 2015](https://github.com/ITPNYU/ICM-2015/tree/master/02_animation)

### Questions | [Examples](Example-Questions)
* your question here
* Why mouseX and mouseY can no more get to 0 after moved? -- James
* Can the frameRate function be used more than once in one draw function? If so, how? -- Steph

### Add Your Homework
* Shawn Van Every -- [blog post](url to blog), [Something](http://alpha.editor.p5js.org/) -- any other comments
* Carrie Wang-- [Trippy Geometric Boat](http://carriesijiawang.com/trippy-geometric-boat/), [My p5 Sketch](http://alpha.editor.p5js.org/re7l/sketches/By9nzew9Z) -- Loops are great!
* Rebecca Skurnik-- [Recondite Crayon](https://wp.nyu.edu/tisch-rebeccaskurnik/2017/09/18/recondite-crayon/), [Recondite Crayon](https://alpha.editor.p5js.org/rebeccaskurnik/sketches/r1-yJj3qW)--Can't wait to explore different projects with code!
* Jenna Xu —— [Blog Post](http://www.xujenna.com/itp_blog/), [New Diamond](http://alpha.editor.p5js.org/xujenna/sketches/S1xEbBJsZ)
* James Huang -- [Blog Post](http://www.jhjameshuang.com/blog/icm/transformers/), [Transformer](http://alpha.editor.p5js.org/pondjames007/sketches/H1079xw5-), [Transformer Part2](http://alpha.editor.p5js.org/pondjames007/sketches/ByLjqgD5W) -- mouseX & mouseY are so convenient!
* Asha Veeraswamy -- [Blog Post](https://wp.nyu.edu/ashaveeraswamy_itp/2017/09/20/icm-week-2-hour-of-flower-power/m), [Hour of Flower Power](http://alpha.editor.p5js.org/AshAvenue/sketches/B15AIlP5Z), -- Love HSB Color Mode!
* Terrick Gutierrez -- [Blog Post] (), [Random Circles] (http://alpha.editor.p5js.org/Terrick03/sketches/rkKXdfvqZ)
* Stephanie Paige -- [Blog Post](https://wp.nyu.edu/skyfullof_sp/2017/09/19/pacmaninmotion/), [Pacman:inMotion](http://alpha.editor.p5js.org/stephaniepaige/sketches/HyyP611ob) -- This was tough but with help, I made it happen! Appreciating the progress through the process. :)
* Heng Tang -- [Blog Post](), [Goal! Goal! Goal!](http://alpha.editor.p5js.org/Normandanny/sketches/H12BvlA9Z), -- Will add blog link soon!
* Arnav Wagh -- [some new sketches](https://arnavwaghblog.wordpress.com/2017/09/20/class-2_some-more-sketches/)

* Itay Niv -- [Blog Post](https://wp.nyu.edu/itayniv/2017/09/20/p5-js-versions-on-halftone-camera/
), [Sketch1 - video](https://alpha.editor.p5js.org/ItayNiv/sketches/Bk9bUTpqb), [Sketch2 - interactivity](https://alpha.editor.p5js.org/ItayNiv/sketches/S1pWA3TcZ), [Sketch3 - evolving color](https://alpha.editor.p5js.org/ItayNiv/sketches/SkU1SPJoZ)
* Huiyi Chen -- [Blog Post](https://chillchillchillblog.wordpress.com/2017/09/20/icm-week2/), [New Doraemon](https://alpha.editor.p5js.org/Huiyi/sketches/SyqIfqs5Z),[A Random Abstraction](http://alpha.editor.p5js.org/Huiyi/sketches/r1sFAggsb) -- Tough but fun.
* Lu Wang -- [Blog](http://wangluapplication.wixsite.com/iticm/single-post/2017/09/20/When-you-clean-your-speaker), [Washing!](http://alpha.editor.p5js.org/techlu/sketches/r1E_7KksZ)
* Alan Peng -- [Blog](https://medium.com/computational-media-by-boys-on-hudson/make-things-move-d6f59e1089c3), [Fuji Rocks](https://alpha.editor.p5js.org/boysonhudson/sketches/r1ACXpA5-)
* Michael Fuller -- http://alpha.editor.p5js.org/mfuller/sketches/rkaye9p9Z  can a balloon pull an object -- http://alpha.editor.p5js.org/mfuller/sketches/BJJel5Tc- can a balloon lift an object


## Week 1
* SET UP:
   - Sign up for [a p5.js web editor account](http://alpha.editor.p5js.org)
   - Sign up for the [ITP ICM Google Group](https://groups.google.com/a/itp.nyu.edu/group/icm)
   - Sign up for a [Github Account](http://github.com).  You need it to edit this wiki page.

* DO:
   - Here is an optional ["take-home" quiz to test your knowledge](https://itpnyu.github.io/ICM-Quizzes/week1-drawing/).  We'll be releasing one of these each week for self-study.  We'll discuss answers next week in class.  
   - Create your own screen drawing: self-portrait, alien, monster, etc. Use 2D primitive shapes – `arc()`, `curve()`, `ellipse()`, `line()`, `point()`, `quad()`, `rect()`, `triangle()` – and basic color functions – `background()`, `colorMode()`, `fill()`, `noFill()`, `noStroke()`, `stroke()`. Remember to use `createCanvas()` to specify the dimensions of your window and wrap all of your code inside a `setup()` function. Here's a sample example: [Zoog](http://alpha.editor.p5js.org/projects/Hywk0Ews)
   - Write a blog post about how computation applies to *your* interests.  This could be a subject you've studied, a job you've worked, a personal hobby, or a cause you care about.  What projects do you imagine making this term?  What projects do you love? (Review and contribute to the [ICM Inspiration Wiki page](https://github.com/ITPNYU/ICM-2017/wiki/Inspiration). In the same post (or a new one), document the process of creating your sketches.  What pitfalls did you run into?  What could you not figure out how to do?  How was the experience of using the web editor?  Did you post any issues to github?

* READ AND WATCH:
   - [Videos 1.1 - 1.3](https://www.youtube.com/playlist?list=PLRqwX-V7Uu6Zy51Q-x9tMWIv9cueOFTFA) -- note these were recorded two years ago and reference the desktop editor which we are no longer using.
   - After you do your homework, watch 2.1 - 2.3 to preview next week's discussion.
   - If you prefer books, we suggest Chapters 1-3 of [Getting Started with p5.js](https://www.amazon.com/Getting-Started-p5-js-Interactive-JavaScript/dp/1457186772/). If you are logged into the NYU network you can read it [via safari books online](https://www.safaribooksonline.com/library/view/make-getting-started/9781457186769/).

* ASK QUESTIONS: Contribute at least 1 question below. 

### Questions | [Examples](Example-Questions)
* Can variables be floats? -- Carrie
* Why does a scaled object move? -- Michael
* How can we manipulate objects? --Rebecca
* Is there an easy way to rotate/change dimensions after you've already gotten the object(s) you need? - Steph + Asha
* Is there any way to get the exact coordinates of your objects other than guessing+calculating? (Maybe a plugin that can show a coordinate system on the canvas?) --Huiyi

### Add Your Homework
* Shawn Van Every -- [blog post](url to blog), [martian moon man](http://alpha.editor.p5js.org/shawn/sketches/BklPEB_3) -- any other comments
* Joe Schmoe -- [My Great Blog Post](http://www.google.com/myblog/), [My Great Sketch](http://alpha.editor.p5js.org/shawn/sketches/H1cGTnTtW) -- I loved loved loved ICM this week, you are amazing!
* Terrick Gutierrez -- [My Blog](http://www.terrickgutierrez.com/icm/), [1st Sketch] (https://alpha.editor.p5js.org/Terrick03/sketches/S1NpiApFW) -- Much harder that it seems! Fun tho!
* Carrie Wang -- [My Great Blog Post](http://carriesijiawang.com/icmweek1/), [Geometric Boat](http://alpha.editor.p5js.org/re7l/sketches/rkE6bQycb) -- Can't wait to learn more!
* Rebecca Skurnik -- [Interests in Comp Media](https://wp.nyu.edu/tisch-rebeccaskurnik/category/intro-to-computational-media/), [Pizzaog](https://alpha.editor.p5js.org/rebeccaskurnik/sketches/B1gQawl5-) --Any way around coordinates? 
* Mohammad Hafiyyandi -- [On Computation & Sketching Exercises](https://www.hfyynd.com/single-post/2017/09/10/ICM-Week-1), [Planet for alien habitation](http://alpha.editor.p5js.org/hafiyyandi/sketches/BJh_6rQcb) --Drawing organic shape using coordinates is...tricky
* Michael Fuller --  http://www.michaelfuller56.com/2017/09/08/link/ 1st sketch... glad I got that out of the way
* Weiluen (Alan) Peng -- [My Blog](https://medium.com/computational-media-by-boys-on-hudson), [Random Geometry](https://alpha.editor.p5js.org/boysonhudson/sketches/rkBDXwQcb), [Burger for Your Brain](https://alpha.editor.p5js.org/boysonhudson/sketches/HyuoweX5Z) -- Having more gray hair!
* Stephanie P Chambers -- [MyBlog](https://wp.nyu.edu/skyfullof_sp/2017/09/12/my-first-sketch/), [MySortaPacmans](https://alpha.editor.p5js.org/stephaniepaige/sketches/HJDtnfJc-) -- A little challenging but worth it. Excited to learn more!
* Itay Niv -- [My first blog post](http://blog.itayniv.com/category/icm), 
[1st Sketch - Self Portrait](https://alpha.editor.p5js.org/ItayNiv/sketches/rkOrlUV5-) 
[Documentation for the p5.js sketch](http://blog.itayniv.com/category/icm). 
When loading images from amazon S3 the sketch did not work, any ideas why?
Loading images larger than 100X100 cause sketch to brake, any ideas why?
* Asha Veeraswamy -- [My Great Blog Post](https://wp.nyu.edu/ashaveeraswamy_itp/2017/09/10/class-1-hw-my-great-blog-post-my-great-sketch/), [Flower of Life](http://alpha.editor.p5js.org/AshAvenue/sketches/Hklx1Wr9Z) -- Can't wait to see everyone's creations grow between Week 1 & Week 14! 
* Heng Tang -- [Heng@ITP](http://heng.hosting.nyu.edu/icm/thoughts-on-the-computational-media/), [Fire Extinguisher](http://alpha.editor.p5js.org/Normandanny/sketches/SkpSoW45W) -- Gotta work harder! 
* James Huang -- [First blog post](http://www.jhjameshuang.com/blog/category/icm/), [Fancy Robot](https://alpha.editor.p5js.org/pondjames007/sketches/SknQhhTYb) -- Can't wait to learn more!
* Jenna Xu —— [Blog Posts](http://www.xujenna.com/itp_blog/category/icm/), [Shiny Diamond](https://alpha.editor.p5js.org/xujenna/sketches/Skr7EsS9-)
* Huiyi Chen -- [My Great Blog](https://goo.gl/MU3dKT), [Doraemon](https://alpha.editor.p5js.org/Huiyi/sketches/BkZnBSRF-) -- Feeling like retrieving my high-school maths, working with the coordinate system.
* Lu Wang --[Blog](http://wangluapplication.wixsite.com/iticm/single-post/2017/09/13/Moving-speaker) [Moving Speaker](http://alpha.editor.p5js.org/techlu/sketches/r1W1z8Iqb)
* Arnav Wagh -- [ICM First class blog post](https://arnavwaghblog.wordpress.com/2017/09/13/computational-media-and-my-first-sketch-with-p5-js/)_[First P5.js sketch](https://alpha.editor.p5js.org/Arnav/sketches/HJ1hF4RY-)