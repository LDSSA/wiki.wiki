This is a short guide to building Learning Units. It is not prescriptive, but more of a set of recommendations. 

Let's jump in! 

## Recapping the structure 

You will produce 3 pieces of material (4 with the presentation, if it is a Small Learning Unit). These are

**A Learning Notebook**
> The Learning Notebook will explain the materials in high detail. This notebook should be mostly focused on **intuitions**, and provide motivations, visualizations, and explain the new concepts in high granularity. It can and should work with examples to showcase why the students are learning the new concepts. Don't worry too about overlap with the Examples Notebook, that one is mainly about common usage patterns. 

**Examples Notebook**
> This will be extremely short, and look a bit like a cheatsheet of "common usage patterns". This notebook should be written by the reviewer. 

**Exercise Notebook**
> The exercise notebook is a sequence of exercises with auto-grading (see how to use nbgrader for details). This is where the students will try to apply the new concepts. Your exercises should be focused on (1) making sure they interact with the concepts (often by simply copy-pasting some code from the Learning Notebook) and (2) understand how to use the common code patterns (which they will probably find in the Examples Notebook). Don't worry if the exercises seem absurdly easy, this is the first time the students interact with these concepts, so there's no need to make things challenging for its own sake. 

**A Presentation (Small Learning Units only).** 
> The presentation should be **the same content** as the Learning Notebook, displayed in a friendly way. Quite simply, you will be "pre-chewing" the material from the Learning Notebook, and giving it to the students on the day in a friendly way. 
> This means that during the bootcamp, the students will learn the concepts and intuitions from your presentation, but not need to take notes, as the Learning Notebook already contains all the material in high granularity. Presentations should not contain material which is not in the Learning Unit.   
> This also means that your presentation does not need to make sense without a presenter. There's no need to fill the presentation with text, and can just be images to support what you are saying. However, don't get lazy and present the notebook: make it engaging, motivating, and **fun**.   

## What will happen in an bootcamp class (SLU)? 
During the bootcamp, the sequence will be approximately the following: 
> First 15 minutes: instructor goes through the presentation, and introduces new topics 

> Minutes 15 to 20: students ask questions, instructor clarifies main points  

> Last 40 minutes: students solve the exercises, using the Learning Notebook and Examples Notebooks for support. 

As you might have noticed, there is no time dedicated to the students reading the Learning Notebook. That is deliberate, as the same content has just been introduced in a highly structured and (hopefully) entertaining way by the instructor. The student will, however, need the Learning Notebook and Examples Notebook as support, as (s)he tries to solve the Exercises. 

## Remember the scope! 

It is **critical** that we stay in scope in our learning units. That means not teaching concepts that have been taught before (feel free to make links to past LUs), and not teaching any concepts that aren't in your Learning Unit's scope. 

Before getting started, look up the [scope of your learning unit](https://docs.google.com/spreadsheets/u/3/d/14XVv6vx0NicWEGeYEE-rhLSxrqeevqTadP_NgbBUF70/edit#gid=0), and think about how you will teach those very specific new concepts. 

Throughout your work, you will inevitably be tempted to add "interesting by-the-ways". You must resist the temptation. Always remember the following: 
> **As instructors, our main responsibility isn't to list, but to curate.**

## Before writing anything, start by seeing how other people explain it

Start by doing a review of the topics. In particular, review how to explain it intuitively, as the topic might now be too second nature to you. I'd go as far as saying that making time for this step is the more critical the better you know the subject. 

Googling the keywords _“ intuitions on ____ “_ and reading a couple of articles to see how other people explain it is a good way to get warmed up. 

You will often find that the best explanations online are superb not because they are highly technical, but because they transmit the concepts in a **highly intuitive manner**. You can, and should, copy some of these explanations, naturally giving attribution to the author. Searching for intuitive explanations will also probably provide you with excellent pictures and ways of representing the problem that you would otherwise take a long time to build from scratch. 

## Intuitive is more important than Precise 
We are trying to create intuitions that the students can take in and remember. This will sometimes require sacrificing temporarity precision for intuition. Examples of this are: 
> Saying "Correlation", when to be precise it should be "Pearson Correlation"   

> Saying that "generally using a Random Forest is a good place to start", instead of trying to qualify that _"except when the calibration of the tails of the probability distribution are more important than the rank ... [more impressive highly technical stuff which adds nothing to the student learning in the short term]"_ 

This is particularly difficult to us, because as domain experts we like to show how much we know. At this level however, it is much more important that the concepts be intuitive. We can (and should) later come back with a simple _"remember when I said correlation? Well, technically I should have said Pearson correlation, because here's a new concept called Spearman"_, but only when that is relevant to them.

Finally, remember that what we're teaching is all in the public domain, our role is to transform it into intuitive easy-to-digest bits. As an example, compair these two ways to explain Variance: 

#### [Highly precise answer, but useless if you don't already have a strong math background](http://mathworld.wolfram.com/Covariance.html)
#### [Highly intuitive explanation](https://stats.stackexchange.com/questions/18058/how-would-you-explain-covariance-to-someone-who-understands-only-the-mean?noredirect=1&lq=1)

## 

## Hide the peripheral code in `utils.py`
When making notebooks, it is inevitable that you will need to do a bit of extra code. This might be a few lines of pre-processing to get or make data to show the new concept (e.g. making a new DataFrame, or using `get_dummies`), or some matplotlib code to produce a good intuitive plot. 

It is essential however that students be isolated from concepts that aren't the ones being taught. In other words, that they don't spend time looking at matplotlib code, because they can't tell what's core from what is peripheral. For this reason, it is best practice to use a small `utils.py` file at the top level where you hide all your code. Don't worry about making this clean or understandable, the student's shouldn't be peaking here. Here is an [example utils file](https://github.com/PedroGFonseca/preping_template_learning_unit/blob/master/SLU6_Intermediate_Statistics/utils.py), in this case for intermediate statistics. 