Each course was constructed into an object, stored under an object in src/data/courseData.json. Take JS1215 as an example:
```javascript
    "1215": {
        "code": "JS1215",
        "school": "CityU",
        "name": "理學士(測量學)",
        "engName": "BSc Surveying",
        "requirements": {
            "chinese": 3,
            "english": 3,
            "ls": 2,
            "maths": 3,
            "CSCP Phy CSBP IS": 3
        },
        "scores": {
            "median": 28,
            "lq": 28
        },
        "countedSubjects": ["main", 2],
        "weighting": {
            "english": 2,
            "maths": 1.5
        },
        "notice": "本學科為2019年聯招學科JS1201之分拆學科，參考收生分數取自上年之綜合學科。"
```
The key for the course object is its course code in jupas (without the JS prefix).

The purpose of each key in the course object is listed as follows:

* **code (type: string)**: The course code as listed in JUPAS, for displaying in the results.
* **school (type: string)**: The code for each institutions, as referenced in the table:

|school|code|
|------|----|
|The University of Hong Kong|HKU|
|The Chinese University of Hong Kong|CU|
|The Hong Kong University of Science and Technology|UST|
|City University of Hong Kong|CityU|
|The Hong Kong Polytechnic University|PolyU|
|Hong Kong Baptist University|BU|
|Lingnan University|LU|
|The Education University of Hong Kong|EDU|
|The Open University of Hong Kong|OU / OU_SSSDP (Depending on course type)|
|Caritas Institute of Higher Education|CIHK_SSSDP|
|Chu Hai College of Higher Education|CHC_SSSDP|
|The Hang Seng University of Hong Kong|HSU_SSSDP|
|Tung Wah College|TWC_SSSDP|
|Technological and Higher Education Institute of Hong Kong, Vocational Training Council|VTC_SSSDP|

* **name / engName (type: string)**: Chinese name and English name of the course respectively.
* **requirements (type: object)**: 
The minimum entrance requirements to enter the program. The institution's general entrance requirements is not needed in this object, as it would be determined automatically by the "school" variable. 
Each required subject and the corresponding grade forms a key-value pair. 
Multiple subjects can be specified in one key. If do so, the calculator will consider the requirement as fulfilled as long as one of the listed subject meets the grade requirement.

* **scores (type: object)**:
Stores the predicted admission score of the course. There are four accepted keys: uq (Upper quartile), median, lq (Lower quartile) and min (Minimum score). median and lq is required for each course, while uq and min are optional. If uq or min was not given, the calculator will predict the uq and min scores by the difference between median and lq automatically.
> If median and lq has the same score, the differences will be determined by a floor division of lq by 20.

* **countedSubjects (type: array)**:
The subjects to be counted in the admission score for the course. The calculator will add the scores of the corresponding subjects by the order of the array, and exclude the calculated subjects as calculation continues. The valid values for the array is listed below:

|Values|Meaning|
|------|-------|
|1-6 (Number)|The best X subjects as indicated|
|"main"|Four main subjects (Chinese, English, Mathematics, Liberal Studies|
|"{subject}"|The corresponding subject|
|"{subjectA} {subjectB}"|The best subject among the listed ones (separated by spaces)|
|"{subject}:{ratio}"|Select the grade of the subject, then multiple by the ratio before adding to admission score|
|"{subjectA} {subjectB}:{ratio}|Find the best subject after weighting as noted by ratio, then add the weighted score to admission score|
|"{subjectA} {subjectB}:{ratioA}/{subjectC}:{ratioB}|Find the best subject after weighting by the respective ratio (Subjects A & B will multiply ratioA, Subject C will multiply ratio B), then add the weighted score to admission score|

* **weighting (type: object)**:
The weighting applied to the subject grades before calculating the admission scores. Each key-value pair represents the subject and the weighting respectively.

* **notice (type: string, optional)**:
The notice to be shown in the results table. Courses with notice will be shown with a pale red background in results table. A modal with the notice will be displayed when the user clicks on the subject name.