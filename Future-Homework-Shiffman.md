## Week 5

###  Read / Watch
* Object Video tutorials:
    * [Intro to ES6 OOP](https://www.youtube.com/watch?v=xG2Vbnv0wvg)
    * [Writing a Class](https://www.youtube.com/watch?v=T-HGdc8L-7w)
    * [Constructor Arguments](https://www.youtube.com/watch?v=rHiSsgFRgx4)
    * More videos about objects coming soon. . .
* Array Video tutorials:
    * [What is an array?](https://www.youtube.com/watch?v=VIQoUghHSxU)
    * [Arrays and loops](https://www.youtube.com/watch?v=RXWO3mFuW-I)
    * More videos about arrays coming soon. . .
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