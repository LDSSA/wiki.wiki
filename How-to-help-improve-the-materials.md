# Context 

Having high quality materials is not just a product of creation, but also of maintenance and iterative improvement. The problem is that while creating content is fun and exciting, maintaining and improving is... not as great. 

That's why it is so crucial that everyone chip in, and look for potential issues, both in the exercise and learning units, and either suggest issues, solve them, or both. 

## How to improve learning units 
There are 3 ways to improve learning units: 
1. Doing the exercises and/or reading the Learning Notebooks and [creating issues]()
2. [Fixing known issues] 
3. Both

All above are valuable, and extremely welcome. All development of new material is done on the intructors' verisons, which are private repos. The reason for this is that the Exercise notebooks are often in NBgrader, so they cannot be changed. If you need access to contribute, go here. 

## How to find issues 
The best way to find issues is to pretend to be a student, and do the materials. If you wish to contribute makes sense to use the [instructors version](duck), as there might be some fixed issues there already. 

When doing the exercises, it is imperative that you don't look up the answers in advance, and that you avoid just "checking if the solution runs". Most real problems are related to insuficient clarity in the instructions, or alternative solutions not passing the asserts, so it is extremely important to solve the problems blind to the solution.  

Issues may be of different types: 
1. The exercise or learning notebook is objectively wrong
2. The instructions are unclear or ambiguous 
3. A correct answer does not pass the asserts 
4. An incorrect answer passes the asserts 
5. Something could be explained more clearly in a different way 

All of these are valuable, and you should [open issues](link) and label them accordingly. 

## How to open issues 
Issues are extremely useful to keep track of what needs fixing, as long as we follow some guidelines. 

1. Keep issues extremely modular. If you found 3 problems, please open 3 issues, otherwise the person fixing them will need to start and maintain a separate checklist. Also, some of them may be `wontfix` whereas others may be important. 
2. Make them reproducible, and non ambiguous. Identify the notebook, and which question/paragraph in the notebook the issue relates to. Assume the author must be able to solve the issue without contacting you to ask what you meant. 
3. Label the issue appropriately. If it relates to a SLU, select the appropriate label, which will make tracking fixes much easier. 
4. Optionally, propose a solution to the problem as the first comment, but don't mix the solution with the problem 
> **Good issue:** _"Question 4 in SLU13 does not run on Windows"_ **||** _first comment "Should replace `ls` with `os.listdir`"_  
> **Less good issue:** _"Question 4 in SLU13 should use os.listdir instead of ls"  
> **Terrible issue:** _"Use os.listdir() in SLU13"_  
5. Open issues on the repo where the problem actually occurs. 

## How to fix issues 
1. Check if the issue is already being fixed by a pull request (it should be mentioned in the PR, if that is the case) 

## How to request access to the instructor's repos 
If you want to contribute but don't have access to the necessary repos, please contact [Pedro](https://github.com/PedroGFonseca/) on pedro[at]lisbondatascience.org

## IAQ 
_(Infrequently asked questions)_

#### Why not fix things directly in the students repo? 
#### Can I just raise issues, and not fix them? 
#### But isn't making pull requests on jupyter notebooks super error prone? 
#### I found something which isn't a bug, but I would have explained it differently. Can I change it? 
#### There is a way more advanced way of solving this! Shouldn't this be the accepted solution?
#### I found a typo. Should I raise an issue? 