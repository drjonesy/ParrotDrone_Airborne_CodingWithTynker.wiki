<h1 name="lesson-6">Lesson 6: The Repeat Block (Loops)</h1>

[Lesson 6](#lesson-6) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 3](#challenge-3)


<p>We are introducing new blocks again.</p>

<img src="images/lesson-06/block-repeat.png">

<p>In this lesson we will be using the <strong>Pitch</strong> (move <strong>forward</strong>) and <strong>Yaw</strong> (turn <strong>right by</strong>) functionality.</p>

1. Create a New Project

2. Drag and snap in a <strong>take off</strong> block

3. In the <strong>Control/Flow</strong> category, scroll-down until the color changes from yellow to orange and find the <strong>repeat</strong> block.

4. Drag and snap this block under the <strong>take off</strong> block.

5. Click on the <strong>repeat</strong> block number. Change the number 10 to 4

6. Inside the <strong>repeat</strong> block, drag and snap in a <strong>stop</strong> block.

7. Inside the <strong>repeat</strong> block and under the <strong>stop</strong> block, drag and snap in a <strong>forward for [ 2 ] seconds</strong> block.

8. Inside the <strong>repeat</strong> block, drag and snap in a <strong>turn right by [ 90 ] degrees</strong>.

9. Under the <strong>repeat</strong> block, drag and snap on a <strong>land</strong> block. 

10. Save the project as: <strong>Repeat - Fly in a Square</strong>

11. Press the <strong>Play</strong> button and test your code. The drone should fly in a square.

<img src="images/lesson-06/blocks-complete.png">

## Challenges

[Lesson 6](#lesson-6) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 3](#challenge-3)


<img name="challenge-1" src="images/lesson-06/challenge-1-title.png">

<p>This challenge should be pretty obvious. Just like the lesson, duplicate the functionality so the drone flies in a number 8 path. It can be a boxed 8. Mimic the picture below. -- Advanced option: Make the drone fly forward, then backwards to create an 8.</p>

<img src="images/lesson-06/c1-preview.png">

<h3 align="center">Think about it?</h3>

<p>Which option did you choose? Did you do something different? Did you do both? Was it easy or hard? Are you starting to understand how the repeat block works?</p>

<img name="challenge-2" src="images/lesson-06/challenge-2-title.png">

<p>OK, so flying in an 8 pattern is cool, but we want our drone to smoothly fly in a circle. For this challenge we will use new blocks:</p>

<img src="images/lesson-06/c2-block-startRotatingLeft.png">

<p>"Start Rotating Left" starts the Parrot drone rotating counter-clockwise. The drone continues rotating until it receives a "Stop", a "Start Rotating Right", a "Rotate Right", or an "Emergency" command.</p>

<img src="images/lesson-06/c2-block-startRotatingRight.png">

<p>"Start Rotating Right" starts the Parrot drone rotating clockwise. The drone continues rotating until it receives a "Stop", a "Start Rotating Right", a "Rotate Right", or an "Emergency" command.</p>

<img src="images/lesson-06/c2-block-setSpeed.png">

<p>Use "Set Speed" to set Parrot drone to the specified speed.</p>

<blockquote>
	<p><strong>Note:</strong> For this challenge you will need two of the blocks above and a <strong>forward</strong> or a <strong>backward</strong> block.</p>
	<p>You will have to figure out the correct order, speed percentage, and number of seconds needed to fly in a full circle.</p>
</blockquote>

1. Create a New Project and Choose the direction you want to fly your circle: Left or Right.

2. Before using a repeat block, you must build the code for your drone to successfully fly in a full 360 degree circle without stopping.

3. Once your drone flies in full 360 degree circle, place the blocks inside a repeat block and make the drone fly at least 3 circles before landing.

<h3 align="center">Think about it?</h3>

<p>Did you successfully fly in a circle using three blocks? What order did you place the blocks in? How many seconds did you use for each block? How many times did you fly in a circle.</p>

<img name="challenge-3" src="images/lesson-06/challenge-3-title.png">

<p>You should now know how to fly a full circle. The last challenge is for you to use a repeat block and fly the path around a NASCAR track. Use the image below as a reference.</p>

<img src="images/lesson-06/c3-preview.png">

<h3 align="center">Think about it?</h3>

<p>Was it easier or harder to code than creating a full circle? Did you build it successfully or were there any additional challenges? Were you able to make it fly without stopping? Be proud if you could make it fly without stopping, we couldn't.</p>