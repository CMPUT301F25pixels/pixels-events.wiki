## 23rd Oct, 2025
## Attendees 
1. Aara Likun Vanatia
2. Saachi Gupta
3. Krupal Shah
4. Qendrim Beka
5. Ansh Patel
6. Hiritikk Kumar 

## Agenda
* Quick discussion of Project #2
* Discussion of Project #3.

## Minutes
* Where / how do we start the project
* Suggestion: start with 2 people working on it at the beginning and then iteratively work from there. (Evolutionary Prototyping).
* Make sure to use branches (main, develop, each person ...)
* Do blackbox testing (test internal code more than the views) and not whitebox testing
* 75% of the user stories would be testable. 
* Pages, Fragments and Firebase database in the UML. Looking for aggregation, navigabiity and do not forget the numbers
* 40% grade => building user stories (45 - 50% of user stories done); 40% => testing and javadocs; 20% => UML diagram (grade split for Project #3)
* Starting today there will be sprints where tasks would be assigned and they need to be delivered by the next lab session. (Client perspective)
* Recommendation of software practices: 
    * Could do all async and come together for merging the code; 
    * Ask other members if there is any issue and if they need help with issues; 
    * organize the code so that all fragments, model, views, firebase etc. are in different folder. 
    * Do not make a messy code.
* GitHub Actions
    * If we have different branches and try to merge the code, there is a chance the previous code stops working. 
    * GitHub actions will run the app everytime a merge happens, and if the test fails we can prevent the merge.
    * It adds a layer of safety net to prevent the code from crashing