<h1 name="lesson-7">Lesson 7: Variables</h1>

[Lesson 7](#lesson-7) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 3](#challenge-3)


<p><strong>Understanding Variables</strong><br>
If you haven't figured it out yet, a <strong>parameter</strong> is the white space on a code block. It lets us input any value we want. So far, we've only used numbers. In the <strong>forward for [ 1 ] seconds</strong> block. The number <strong>1</strong> is the <strong>parameter</strong>.</p>

<img src="images/lesson-07/block-forwardFor.png">

<p>OK, so now we understand what a <strong>parameter</strong> is. But what is a <strong>variable?</strong></p>

1. Create a New Project using the following blocks.

2. Save the project as: <strong>Variables - Change once, update everywhere</strong>

<img src="images/lesson-07/startingBlocks.png">

<p>If we look at the blocks we can see that there are duplicates of the number <strong>2</strong>. Now if we wanted to make the drone fly a longer distance in each direction we would have to change each number. That's too much work for a coder like yourself. Let's make it easier.</p>

3. In the <strong>Functions</strong> category find the <strong>+ New Variable</strong> button and click on it. 

<img src="images/lesson-07/block-newVariable.png">

4. A pop-up window appears called <strong>Create a Variable</strong>. Name the variable: <strong>lowestNum</strong>. (DO NOT check global)

<blockquote><strong>Note:</strong> programmers like to shorten words when coding. <u>Num</u> is short for <u>number</u>.</blockquote>

<img src="images/lesson-07/createAVariablePopUp.png">

5. Click the <strong>Create</strong> button.

6. Notice in the <strong>Functions</strong> category, a block appears with the name you gave it. For this example we used <strong>lowestNum</strong>. 

<img src="images/lesson-07/block-lowestNum.png">

7) Now in the <strong>Functions</strong> category, drag and snap in the 
<strong>set [ select variable ] to [ 0 ]</strong> under the <strong>on start</strong> block.

<img src="images/lesson-07/block-setSelectVariable.png">

8. From the <strong>Functions</strong> category, drag and snap in your variable block over the <strong>[ select variable ]</strong> parameter and change the 

<img src="images/lesson-07/block-setVariableValue0.png">

9. Click on the <strong>[ 0 ]</strong> parameter and change it to <strong>[ 2 ]</strong>.

<img src="images/lesson-07/block-setVariableValue2.png">

10. From the <strong>Functions</strong> category, drag and snap the <strong>lowestNum</strong> variable over all the the blocks with the <strong>parameter</strong> set to the number <strong>2</strong>.

<img src="images/lesson-07/blocks-complete.png">

11) Press the play button to test your code. 

<h3 align="center">Think about it?</h3>

<p>Try changing the number <strong>2</strong> to something else like <strong>3</strong> or <strong>4.5</strong> and test it out. This is one way a variable can be used.</p>

## Challenges

[Lesson 7](#lesson-7) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 3](#challenge-3)


<img name="challenge-1" src="images/lesson-07/challenge-1-title.png">

<p>For this challenge we will use new blocks:</p>

<img src="images/lesson-07/c1-block-upFor.png">

<p>"Up For" moves the Parrot drone upwards for the specified number of seconds.</p>

<p>View the image below. The goal is to use one to two variables and a repeat block to complete the task.</p>

<img src="images/lesson-07/c1-preview.png">

<h3 align="center">Think about it?</h3>

<p>Were you able to complete the challenge? Did you use one or two variables? If you are in a group discuss how you completed the challenge. If you used only one variable be proud and explain it to your group. -- Note: to use one variable you will need to use a math block.</p>

<img name="challenge-2" src="images/lesson-07/challenge-2-title.png">

<p>For this challenge we will use new blocks from the <strong>Math</strong> category:</p>

<img src="images/lesson-07/c2-blocks-addSubtract.png">

<p>In this challenge you can only create a single variable. It is recommended that you set the value equal to the number 1. Use the Addition and Subtraction blocks with the variable to add subtract. Your goal is to match the image and fly in a box/cube. All blocks with parameters must contain the variable.</p>

<img src="images/lesson-07/c2-preview.png">

<h3 align="center">Think about it?</h3>

<p>Were you able to complete the challenge? This challenge takes it up a step because you can only use one variable. You have to figure out how to use the variables with all parameter blocks. -- If you get stuck, try to just do the first part without turning. 
-- Don't give up!</p>

<img name="challenge-3" src="images/lesson-07/challenge-3-title.png">

<p>For this challenge we will use new blocks from the Math category:</p>

<img src="images/lesson-07/c3-block-random.png">

<p>"Pick Random" returns a random number between the two parameters.</p>

<p>For this challenge you can either fly in a circle or fly in a box. You must create a single variable called: <strong>size</strong> and set it to the number <strong>1</strong> by default after the <strong>on start</strong> block. Use the set <strong>[ select variable ] to [ 0 ]</strong> block.</p>

<p>Inside the <strong>repeat</strong> block add another <strong>set [ select variable ] to [ 0 ]</strong> block and replace the <strong>[ select variable ]</strong> with the variable <strong>size</strong>. Replace the parameter <strong>[ 0 ]</strong> with the <strong>pick random</strong> block. Set the first parameter equal to the number <strong>1</strong> and the second number equal to the number <strong>3</strong>. This will re-assign the value of <strong>size</strong> to either 1, 2, or 3 each time the loop runs.</p>

<p>The loop must run at least two times.</p>

<p>If you want to have a little more fun with random numbers, replace the <strong>repeat</strong> block <strong>parameter</strong> with the <strong>pick random</strong> block and set the values to <strong>1</strong> and <strong>3</strong>.</p>

<h3 align="center">Think about it?</h3>

<p>Did you like the random number generator? Were you amazed that you could re-assign a new value to the variable again? In Challenge 2, we incremented the value and returned the increment but the value stayed the same. In this challenge we changed the original value and made it new multiple times within the repeat block. It's a lot to take in for your first time, but just keep creating new code like this and it will start feeling normal.</p>