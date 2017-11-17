<h1 name="lesson-8">Lesson 8: Functions</h1>

[Lesson 8](#lesson-8) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 2 (Help)](#challenge-2-help)


<p>This will be our last chapter in this book. Once you understand functions you can do almost anything.<br>

<p><strong>Understanding Functions</strong><br>
In Lesson 7 we learned about variables. <strong>Variables</strong> are blocks that can hold any type of value. You will be surprised to know that <strong>functions</strong> can have <strong>functions</strong> within them.</p>

<p>A <strong>function</strong> is a custom block like a <strong>variable</strong> that holds other blocks. It lets us use a group of code blocks multiple times.</p>

<p>Now you might be thinking of the <strong>repeat</strong> block. If you are that's good. The repeat block is a function, we just can't see how it works. But don't worry about that.</p>

<p>For now, let's build a <strong>function</strong> so we can start making the most awesome programs.</p>

1. Create a New Project

2. Below is Lesson 4 Challenge 2

<img src="images/lesson-08/preview-L4-C2.png">

3. In this challenge we had to land and wait on each helipad for a minimum of 2 seconds. 

4. Your code for landing may have looked like this...

<img src="images/lesson-08/startingBlocks.png">

5. For the challenge, you had to duplicate this code twice.

6. Using <strong>functions</strong> we can assign these blocks to the new function called: <strong>reCharge</strong>.

7. In the <strong>Functions</strong> category find the <strong>+ New Function</strong> button and click it.

<img src="images/lesson-08/block-newFunction.png">

8. Just like the variable, a pop-up window will show called: <strong>Create Function</strong>

<img src="images/lesson-08/popup-createFunction.png">

9. Set the Function Name to: <strong>reCharge</strong> and click the <strong>Create</strong> button.

10. A purple block will appear on the stage with your function's name.

<img src="images/lesson-08/block-reCharge.png">

11. Take the helipad code and snap it under the <strong>reCharge</strong> function block.

<img src="images/lesson-08/function-reCharge.png">

12. Your function now exists. Look in the <strong>Functions</strong> category towards the top. You should see two new blocks, both called: <strong>reCharge</strong>.

<img src="images/lesson-08/blocks-reCharge.png">

13. OK, using simple logic, let's fly in a box. We will use a loop and at every corner before we turn and take off we need to <strong>reCharge</strong>. This is visual example of the code inside the loop.

<img src="images/lesson-08/preview-reChargePattern.png">

14. Here is what the loop will look like if it is run 4 times.

<img src="images/lesson-08/preview-reChargeLoop.png">

15. Here is the full code with the <strong>repeat</strong> block and <strong>reCharge</strong> function inside.

<img src="images/lesson-08/blocks-complete.png">

16. The moment we step into the <strong>repeat</strong> block the drone flies forward 1 second, and then it runs the <strong>reCharge</strong> function which entails (stop, land, wait 4 seconds, take off), the drone then turns right by 90 degrees, and the process repeats 3 more times and lands.

17. We used a function to convert 4 blocks into 1 block.

<h3 align="center">Think about it?</h3>

<p>This was a very basic example but an important one. You now understand that you can shrink multiple blocks into one function and reuse the function over and over saving time. What else could you do with functions... Try out the challenges... </p>

## Challenges

[Lesson 8](#lesson-8) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 2 (Help)](#challenge-2-help)


<img name="challenge-1" src="images/lesson-08/challenge-1-title.png">

<p>If you haven't guessed yet by the title, you can add parameters to your function. If it's not already open, open up Lesson 8 with all code you created in it.</p>

<p>When we created the function <strong>reCharge </strong>the pop-up window had the option to add a <strong>parameter</strong>.</p>

<img src="images/lesson-08/c1-popup-createFunctionAndCode.png">

1. Open Lesson 8.

2. Locate the <strong>reCharge</strong> function block. Find the white pencil surrounded by the black oval (pill). Click on it. This will open a similar window to the <strong>Create Function</strong> called <strong>Edit Function.</strong>

3. In the <strong>Edit Function</strong> window you can <u>add</u> or <u>remove</u> <strong>parameters</strong> from the function. 

4. In this challenge, click on the <strong>+ Add Parameter</strong> button.

5. Name the new parameter: <strong>waitNumSec</strong>. - This is that word shortening again. 

<blockquote>waitNumSec = Wait a certain number of seconds.</blockquote>

<img src="images/lesson-08/c1-popup-editFunction.png">

6. Click the <strong>Save</strong> button

7. Notice the function block changes and now has a prefilled <u>custom variable</u> called: <strong>waitNumSec</strong>

<img src="images/lesson-08/c1-block-reChargeParameterNoBlocks.png">

8. Place your finger on top of the new parameter variable: <strong>waitNumSec</strong>. Drag it down and over the number <strong>4</strong> in the <strong>wait</strong> block.

9) Your <strong>reCharge</strong> function should look similar to the code below.

<img src="images/lesson-08/c1-block-reChargeParameterBlocks.png">

10. To see the updated changes in the <strong>reCharge</strong> function block on the left, you need to switch to a different category like <strong>Library</strong> and then back to the <strong>Functions</strong>.

11. Your blocks on the left side should now be updated.

<img src="images/lesson-08/c1-blocks-reChargeParameters.png">

12. Continue onto next page for the challenge...

13) The challenge is simple. The code below is the old block of code.

<img src="images/lesson-08/c1-blocks-old-code.png">

14) Create a new variable called: <strong>num_4</strong>

15) Under the <strong>on start</strong> block set the <strong>num_4</strong> variable to the number <strong>4</strong>.

16) Replace the old <strong>reCharge</strong> function block with the updated version.

17) Set the parameters for the <strong>repeat</strong> block and <strong>reCharge</strong> block to <strong>num_4</strong>.

18) Save project as: <strong>Functions with Parameters</strong>

<h3 align="center">Think about it?</h3>

<p>What did you think about this project? Are you starting to understand functions better? In the next challenge we will add more than one parameter to a function.</p>

<img name="challenge-2" src="images/lesson-08/challenge-2-title.png">

<p>For this challenge we will use new blocks:</p>

<img src="images/lesson-08/c2-block-compareEqualsTo.png">

<img src="images/lesson-08/c2-blocks-if-elseIf-else.png">

1. Create a New Project	
								
2. ReCreate the <strong>reCharge</strong> function from the last challenge with the parameter <strong>waitNumSecs</strong>.

3. Create a New Function called: <strong>randomFlight</strong> with a single parameter called: <strong>number</strong>

4. Drag and snap in an <strong>if else</strong> block under <strong>randomFlight</strong>.

5. Click the plus sign next to <strong>else</strong> so there are three options.

6. Using the <strong>Math</strong> blocks. 
	<br>Set the <strong>if</strong> parameter to: <strong>[ number ] = [ 0 ]</strong> 
	<br>Set <strong>if else</strong> to <strong>[ number ] = [ 1 ]</strong>

7. Under the <strong>if</strong>, insert the block <strong>left for [ 2 ] seconds</strong>. 
    <br>Under the <strong>else if</strong>, insert the block r<strong>ight for [ 2 ] seconds</strong>.
    <br>Under the <strong>else</strong>, insert the block <strong>forward for [ 1.5 ] seconds</strong>.

8. Create a New Function called: <strong>randomPattern</strong>. Give it <u>2</u> parameters. Name the parameters <strong>randNum1</strong> and <strong>randNum2</strong>.

9. Create two new variables: <strong>num_1</strong> and <strong>num_2</strong>.

10. Set the values of both <strong>num_1</strong> and <strong>num_2</strong> under the <strong>on start</strong> block.
    <br>Set the value of <strong>num_1 = pick random [ 0 ] to [ 2 ]</strong>
    <br>Set the value of <strong>num_2 = pick random [ 1 ] to [ 4 ]</strong>

11. Under function <strong>randomPattern</strong> attach a <strong>repeat</strong> block. 
    <br>Put <strong>randNum2</strong> in the <strong>repeat</strong> block parameter.

12. Inside the <strong>repeat</strong> block snap in the function <strong>randomFlight</strong>. For the <strong>randomFlight</strong> parameter, drag in the variable parameter <strong>randNum2</strong>.

13. Inside the <strong>repeat</strong> block and under the <strong>randomFlight</strong> function, drag and snap in the <strong>reCharge</strong> function. For the <strong>reCharge</strong> parameter, drag in the variable parameter <strong>randNum1</strong>.

14. Now under the <strong>set [ num_2 ]</strong> block, snap in the <strong>randomPattern</strong> block. 
    <br>Set the parameter <strong>randNum1</strong> to <strong>num_1</strong>.
    <br>Set the parameter <strong>randNum2</strong> to <strong>num_2</strong>.

15. After the <strong>randomPattern</strong> block, snap in a <strong>land</strong> block.

<h3 align="center">Think about it?</h3>

<p>That was the last project. Was it hard or easy for you? If it was hard that is to be expected. We did a lot. If you couldn't figure it out, don't worry. On the next few pages we will break down the code for this challenge and show you how we built the code.</p>

<p>If you have any additional questions about the code blocks remember to use the help monster. You can also try visiting my free site at:</p>

<img name="challenge-2-help" src="images/lesson-08/challenge-2-title-help.png">

[Lesson 8](#lesson-8) | [Challenge 1](#challenge-1) | [Challenge 2](#challenge-2) | [Challenge 2 (Help)](#challenge-2-help)


<p>In this section we will explain Lesson 8 Challenge 2 by breaking it up into how we built each function.</p>

#### <u>Building the reCharge function</u>

1. Take a look at the function below.

<img src="images/lesson-08/c2-help-function-reCharge.png">

2. To build the <strong>reCharge</strong> block. We created a new function called reCharge and gave it one <strong>parameter</strong> named: <strong>waitNumSecs</strong>.

3. We then set the <strong>wait</strong> block parameter to the <u>parameter variable</u> <strong>waitNumSecs</strong>.

4. By doing this, when we use the the <strong>reCharge</strong> block and set the parameter to <strong>4</strong> or any other number, it assigns the <strong>wait</strong> block the parameter value of the <strong>reCharge</strong> block.

#### <u>Building the randomFlight function</u>

1. Take a look at the randomPattern function below.

<img src="images/lesson-08/c2-help-function-randomFlight.png">

2. This function is what might have made this challenge hard. This function uses two new blocks: the <strong>" = "</strong> block or <strong>equal</strong> block and <strong>if, if else, else</strong> block.

3. The <strong>" = "</strong> block compares two values. In our example we are comparing the <strong>number</strong> parameter variable to <u>three possible answers</u>.

<img src="images/lesson-08/c2-help-blocks-compareTo.png">

4. The 1st test checks if <strong>number = 0</strong> and the 2nd test checks if <strong>number = 1</strong>.
<br> - If the first two tests fail, then the last <strong>else</strong> block runs its code ignoring the first two tests.

#### <u>Building the randomPattern function</u>

1. Take a look at the <strong>randomPattern</strong> function below.

2. Notice the parameter names <strong>randNum1</strong> and <strong>randNum2</strong>. 

<img src="images/lesson-08/c2-help-function-randomPattern.png">

3. All this function does is run a <strong>repeat</strong> block the number of times the value of <strong>randNum2</strong>. Within the <strong>repeat</strong> block it runs the function <strong>randomFlight</strong> and assigns the parameter variable <strong>number</strong> to the value of <strong>randNum2</strong>. Next, it runs the function <strong>reCharge</strong> and assigns the parameter variable <strong>waitNumSecs</strong> to the value of <strong>randNum1</strong>.

4. Finally, we use the <strong>on start</strong> block and set the values for the two variables we created: <strong>num_1</strong> is set to random number from <strong>0</strong> to <strong>2</strong> and <strong>num_2</strong> is set to random number from <strong>1</strong> to <strong>4</strong>. We then run the function <strong>randomPattern</strong> and assign the <strong>randNum1</strong> to <strong>num_1</strong> and <strong>randNum2</strong> to<strong> num_2</strong>. Finish with <strong>a land</strong> block.

<img src="images/lesson-08/c2-help-blocks-onStartToLand.png">
