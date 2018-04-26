# What is nbgrader? 
 
nbgrader is "A system for assigning and grading notebooks". For anyone who's ever done a Coursera course, it looks  quite similar to their exercises. 

<img src="https://i.stack.imgur.com/7y2Na.png" width="600" />

In the Academy, we use nbgrader for the Exercise Notebooks. 

# How do I get started? 

1. Build your Exercise Notebook on your own machine, don't worry about nbgrader yet. You can add the asnwers too, nbgrader will hide them for you. 
2. Go to the [LDSSA nbgrader](https://hub.lisbondatascience.org/services/ldssa), and sign in with your GitHub account. If it doesn't work you might need an account on our side, annoy devops on the [#dev-ops](https://ldsacademy.slack.com/messages/C9YRC295X) channel 
3. Assuming you've already made your Exercises, go to Formgrader, and then Add new assignment  

<img src="https://image.ibb.co/hVj4CH/Screen_Shot_2018_04_08_at_8_20_31_PM.png" width="600" />

4. Upload your notebook, and data folder if needed. Open it.  
5. Go to `view —> cell toolbar —> create assignment`
6. By now you should have something like this:

<img src="https://preview.ibb.co/i8nSzx/Screen_Shot_2018_04_08_at_8_38_31_PM.png" width="600" />

# Turning your Exercises Notebook into an auto-graded work of art 

Note: nbgrader is powerful, but it is a heavy piece of tech to use. We'll try to point out the main points here, but you will probably need to see [the documentation](https://nbgrader.readthedocs.io/en/stable/) when you get stuck. 

<img src="https://preview.ibb.co/cbK1Rc/Screen_Shot_2018_04_08_at_8_45_19_PM.png" width="600" />

There are 4 types of cells: 
1. `Read-only` - use these when you want to make a cell be uneditable. Tests will have a different category.   
2. `Manually Graded Answer` - Not very useful, as we don't want to do manual grading  
3. `Autograded Answer` - Where the students will have to fill in code    
4. `Autograder tests` - The unittests that the student's answer will have to pass  

### Autograded Anwer cells 

To make an auto-graded answer cell, just edit your existing exercises so that the solution is between `### BEGIN SOLUTION` and `### END SOLUTION`. 

In order to give the students stucture, you will probably want to have multiple blocks alternating with some instructions. Ideally the students should be focused only on the new concept they have just learned, not on solving python problems. If the concept is easy you can of course give them a very "bare bones" function to complete, but should there be any level of complexity consider giving them the intermediate steps in the form of comments. 

<img src="https://image.ibb.co/gba5Kx/Screen_Shot_2018_04_08_at_8_57_55_PM.png" width="900" />   

_(note: there is probably a less verbose way to do this, but until [this stackoverflow question](https://stackoverflow.com/questions/49720663/in-nbgrader-how-to-show-an-answer-set-to-none-rather-than-show-empty-rows) gets answered, this is what we've got)_

The students will not see the answers, obviously. To see how the students see it, go to the [Manage Assignments](https://hub.lisbondatascience.org/services/ldssa/formgrader#) section, and click `generate` on your assingment (be careful not to mess with other people's assignments). If it loads without problems, click `preview` (the little magnifying glass), and you can open the notebook from the student's view. 

In our case, this is what the student sees: 
<img src="https://image.ibb.co/fqeeCH/Screen_Shot_2018_04_08_at_9_06_27_PM.png" width="900" />   
*Note: There is no need to add `YOUR CODE HERE`. nbgrader will replace all of the code in the solutions block and replace it with this string*

### Expected output (optional) 
While not strictly required for the Exercises to work, it is useful for the students to have some examples of what the output should be, to help them debug. These can be added as normal cells, and don't actually count for evaluation. You can simply grab some output your expect, and paste it in markdown in a cell.  This allows students to check their logic, without having to submit the notebook or reverse engineer the actual tests (especially as sometimes you might want to hide the tests to prevent sneakiness). 

<img src="https://image.ibb.co/hDdHzx/Screen_Shot_2018_04_08_at_9_11_41_PM.png" width="900" />  


### Autograded Test cells 
Great, now to evaluate that the student's implementation actually works. 
<img src="https://image.ibb.co/dbGLKx/Screen_Shot_2018_04_08_at_9_17_45_PM.png" width="900" />  

A few things to notice here:   
1. The cell is now `Autograder tests` (this is relatively easy to get wrong and write `Autograder answer`, which will give you painful debugging problems).   
2. The cell has points. If it raises errors, the student does not get those points. Make your entire Exercise Notebook's points sum 20, so that the grading system is coherent.   
3. In this case, some tests were hidden, and others weren't. There is generally no particular need to hide the tests, but sometimes the answer might be a string, and then it might be too tempting to look it up. Best use common sense here.  
4. Using `math.isclose` may be better than using `isequal` or `==`. For instance, in that last example, the correct answer was `-15.999999999999996`, so we compared it to `-16`, with a tolerance of `abs_tol=0.001`
5. If you want to hide some of the tests (because they show the answer for example), you need to write them between `### BEGIN HIDDEN TESTS` and `### END HIDDEN TESTS`.

### Slightly more open form questions 

Not all questions should be "insert code here". Sometimes we want to test them on their workflow, or ability to explore a dataset. 
This is an example of how to make an open form answer, which can still be validated by the auto-grader (it will check if the answers in the `analysis` dictionary are correct, and if more than 1 answer is viable, the auto-grader's test can just do an `or` operation.
 
<img src="https://image.ibb.co/bxO36c/Screen_Shot_2018_04_08_at_9_24_20_PM.png" width="900" />  

Another good example of this might an exercise where the student must create a model and call it `model`, and the auto-grader checks that that model can predict a hidden test set and get a `roc_auc > 0.85`. 

### Releasing the tests to other teachers and then to students 

Once you are happy with your notebook you will need to

1. Generate the student version
1. Download the student version
1. Place the student version in the GitHub repo that will be released to the students
1. Add and commit the notebook to the repo
1. Make sure that it runs and all exercises can be done
1. Stash the changes
1. Push!

#### Step 1: Generate the student version

From the hub.lisbondatascience.org interface ([link](https://hub.lisbondatascience.org/services/ldssa)), select Formgrader button
<img src="https://i.imgur.com/y0udVl5.png" width="500" />  

This will take you to the nbgrader manage assignments interface:

<img src="https://i.imgur.com/g5uBLuQ.png" width="500" />  

And click on the little student hat icon next to your notebook to
generate the student version

<img src="https://i.imgur.com/z4XaR1P.png" width="500" />  

If everything goes okay, you'll see a success message along with some
log output:

<img src="https://i.imgur.com/B97xXei.png" width="500" />  

#### Step 2: Download the student version

Navigate to the `release` directory and then to your directory:

<img src="https://i.imgur.com/WMGgsYI.png" width="500" /> 

And then check the exercise notebook and hit download:

<img src="https://i.imgur.com/UQ6AO2l.png" width="500" /> 

#### Step 3: Place the student version in the GitHub repo that will be released to the students

Now on your learning unit's branch, put the notebook in your learning unit's directory.
For the bootcamp SLU17 it would go here:

<img src="https://i.imgur.com/3C3qXgm.png" width="500" /> 

#### Step 4: Add and commit the notebook to the repo

It's very important to do this before you test it so that you don't check in a notebook
with solutions in it!

#### Step 5: Make sure that it can be run and done

You already know the answers, make sure that they can be filled in and run! You don't want
it to get to the reviewer and then find out that you forgot the dataset or you forgot
an import or something

#### Step 6: Stash the changes

Stop the notebook and stash your changes so you don't check any solutions into the repo

#### Step 7: Push

At this point, you should have an exercise notebook that is all ready to go! The students should now be able to run these notebooks and get immediate feedback.

### Solution to common problems (please add them here as you find and solve new ones) 

#### `Solution detected in a non-solution cell`
> Probably means you forgot to label a cell as Autograded answer. Go back to the notebook, `view —> cell toolbar —> create assignment`, and check if the cells are correctly labeled.