The main procedure for the calculation is written in src/lib/mainCal.js , where the Result object used during calculation was written in src/lib/Result.js .

To help understanding the process, the following procedures will simulate the behavior of the program when it is calculating the admission score of course **JS1212**, with the following HKDSE Results:

|Subject|Grade|
|-------|-----|
|Chinese|5|
|English|3|
|Mathematics|4|
|Liberal Studies|4|
|Physics|3|
|Biology|5|

Before calculation, the program will fetch the information specific to the school and the course, such as the special considerations and the conversion table of the scores on other language subjects. Then, a new Result object using the grades entered when calculating the admission score for each course will be instantiated. 

In the constructor of Result object, the entered scores and the weighted scores will be stored in separate instance variables. After settling all the scores and weightings of main subjects and electives, the scores in M1/M2 and other language subjects will be included or modified according to course specifications. If a weighting limit was specified, it will be calculated after handling the scores of M1/M2 and other language subjects.
> If bonus points are given to subjects with Level 5 or above, it will be applied on the weighted score at this phase.

Considering the example HKDSE result, there is a 2x weighting for English and 1.5x weighting for Mathematics. After this phase, the result object will store a copy of the score as mentioned above, and a weighted version as follows:

|Subject|Weighted Score|
|-------|--------------|
|Chinese|5|
|English|3 * 2 = 6|
|Mathematics|4 * 1.5 = 6|
|Liberal Studies|4|
|Physics|3|
|Biology|5|

After calculating the weighted score for subjects, the program will proceed to determine if the subjects meet the entry requirements of the institution and the course. The non-weighted score will be used in this step. If the requirements were not met, the program will return a change of -1, indicating that there is no chance to admit to that program.

As for the example, JS1212 require the student to achieve at least level 3 in Mathematics and level 3 in one of the these subjects: Physics / Integrated Science / Combined Science (with Physics). The example student matches the minimum requirements, so the calculator will proceed the next step.

The program will start calculating the admission score according to the sequence defined in ```countedSubjects``` array. In this example, the item ```"main"``` will first be considered. According to [definitions](https://github.com/getYourFlag/jupas-score-calculator/wiki/Structure-of-Course-Data), the ```"main"``` option will include all 4 main subjects in the admission score. Hence, the admission score is now 5 + 6 + 6 + 4 = 21. Then, the item ```"2"``` will be considered. This item will instruct the program to add the best 2 subjects in the remaining subjects. Since there are only 2 subjects left, all of them will be included in the admission score. The final admission score is 21 + 5 + 3 = 29.

After getting the admission score, it will be compared to the predicted admission score as listed in ```scores``` to calculate the chance of admitting into the course. The chance of entering the course is determined by the following comparisons.

|When the admission score ......|Chance|
|-------------------------------|------|
|Higher than upper quartile|有把握 (With Confidence)|
|Higher than or equal to median|高 (High)|
|Higher than or equal to lower quartile|中 (Medium)|
|Higher than or equal to minimum|低 (Low)|
|Lower than minimum score|渺茫 (Almost impossible)|

In the example, The admission score 29 is higher than median, but not higher than the upper quartile as estimated. Hence the chance for entering the course is High (高).

The program will repeat the above steps for each course. Then, the calculated chances will be delivered to the Results page for display.