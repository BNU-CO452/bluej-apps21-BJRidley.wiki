# App21-02: Grades
## Description
This application is modelled on the real situation of completing a BSc (Hons) Degree at Bucks New University, if 
you are unfamiliar with that please read [The BSc Awards wiki page](https://github.com/BNU-CO452/BlueJ-Apps/wiki/BSc-Awards).

The applications is used to calculate the final mark and grade for a student who has completed four modules as part of their course.  To complete a module the students must be awarded a mark of 40% or more.

In this first version of the App you can assume that there will only ever be four modules in a course, and no final grade can calculated unless the student has completed four modules (passed with a mark of 40% or more).  

You can use an ArrayList to store 4 modules, or you can simply have four attributes in a Course, one for each of the modules.

## Basic Requirements
The application must have the following features
1. It can create a Student object.
2. It can create a Course object.
3. A student can be enrolled on a course.
4. It can create a Module with a title, a module code and credit.
5. Module details can be printed.
5. A course must consist of four modules.
7. Four modules can be added to a course.
8. The student's course and four modules can be printed

## Main Requirements

1. A percentage mark (0-100) can be awarded to a student for each module
2. The course and its four modules and the marks can be printed.
3. A grade can be calculated and printed for each mark
4. An average grade can be calculated for a student having completed 4 modules in a course.
5. Print a student transcript of the course grade and the marks/grades for the four modules.

Marks are always whole numbers and they can be converted into grades using the following conversion table:-

* Mark  0        = NS (Not submitted)
* Marks 1 - 39   = F
* Marks 40 - 49  = D
* Marks 50 - 59  = C
* Marks 60 - 69  = B
* Marks 70 - 100 = A

## Advanced Requirements
1. Add a list of students to the course class.
2. Print out an enrolment list for a course.

## Design

![Class Diagram](https://github.com/BNU-CO452/bluej-apps21-BJRidley/blob/master/app212-grades/tests/Tests02%20screenshot.png)

## Testing Stage 1

The following tests should be carried out first without any coding:-

1. Create and print a student with your name
2. Create a course with your course details
3. Enrol the student on the course
4. Print the student's course
4. Create a module (co452 Programming Concepts)
5. Add the module to the course.
6. Create a ModuleMark
7. Set a value for the ModuleMark
8. Add a ModuleMark to a student
9. Print out the Transcript.

## Testing Stage 2
You will see that the Student class cannot print out grades, module details or marks.  

Code needs to be added to:-

1. Add four modules to a course.
2. Print out the course with four modules
3. Award test marks for all four modules in the Student class
4. Print out the Student Transcript with four module marks
5. Convert a mark into a grade (in the course class)
6. Print out the Student Transcript with four grades.
7. Calculate an average mark and grade for the Student's course.
8. Print out the average mark and grade in the Student transcript.

The tests can be completed using the BlueJ object-bench and some test code.  The results recorded in the terminal window and saved as a text file.
The text file should be stored in the repository, and a link to that file added here.

<em>  </em>

[Link to the Terminal Window Tests Stage 1](https://github.com/BNU-CO452/bluej-apps21-BJRidley/blob/master/app212-grades/tests/test01.txt)     
[Link to the Terminal Window Tests Stage 2](https://github.com/BNU-CO452/bluej-apps21-BJRidley/blob/master/app212-grades/tests/test02.txt)

## Real Marking System
![BNU-CMS](https://github.com/BNU-CO452/BlueJ-Apps/blob/master/images/bnu-cms.jpg)

## Evaluation
A list of up to 5 possible limitations of its functionality or improvements that could be made to this application to make it more useful

<em>To be Added by the student</em>

1. **Limitation** - With pre-setting names and ID numbers, to my understanding this is only useful for setting up one student. The same goes for the 'automation' in setting up the modules. Even if you created separate student objects, it implies they would all be doing the same modules.
2. **Feature** - Being able add a feature to import and export information from a spreadsheet or database would make the functionality of the application a lot more appealing as it could possibly speed up the processing of multiple students at once.
3. **Feature** - Similar to above, but also having the app linked to external systems such as black board in order to be able to get test results and such from there.
4. **Feature/Improvement** - Linking to above, more features could be added such as adding the ability to total up and average tests scores for a particular module, similar to how it currently works for 4 modules, in order to then store the averaged/actual value of the module to set the value rather than having to do so manually.
