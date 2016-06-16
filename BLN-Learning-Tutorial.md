Files accompanying this tutorial can be found here: `probcog/examples/grades-ext/`


## Description of the University Domain 

This tutorial will explain the features of BLN Modeling while creating an example model. This example model describes a university where students take courses and are graded in them. In this model, the grade of the students will depend on several conditions:

* the intelligence level of the student
* the difficulty of the course/test
* whether the student is taking part / has already taken part in similar courses
* whether the professor teaching the course likes the student's advisor

To model this scenario the following (self-describing) predicates and functions are used:

* `takes(student,course)`
* `grade(student,course)`
* `teaches(proessor,course)`
* `advises(advisor,student)`
* `likes(professor, advisor)`
* `difficulty(course)`
* `intelligence(student)`
* `teacherOfLikesAdvisorOf(professor,student)`
* `takesSimilarCourse(student,course)`

The grade of a student will conditionally depend on the intelligence of the student, the difficulty of the course, whether a student has taken any similar courses and whether the professor who teaches the course likes any one of the student's advisors. Of course, students shall only get grades in courses they actually take part in and will get a `None` grade otherwise. In addition to these conditionally probabilities, there are some other interesting things to model, all of these will be described below:

* The `similar` relation should be reflexive, symmetric and transitive
* Advisors and Professors should all be part of a superclass `ScientificStaff`, but only professors should be allowed to teach courses while professors as well as advisors are allowed to advise students.
* The `teacherOfLikesAdvisorOf` predicate should be true as soon as the teacher likes ''any'' advisor of the student.
* The `takesSimilarCourse` predicate should be true as soon as the student takes ''any'' similar course.

## Building the Model Structure 

This section explains how to model the university scenario as a BLN. Domains, predicates and functions will be defined in a declarations file, conditional probability fragments will be defined using the [[Network Editor]], and logical constraints will be defined in an additional text file.

First, we create the BLN model declarations in a in a .blnd file. These files use a notation that is partly based on that of the BLOG language. 

### Types 

First of all, we need to introduce the various types of entities the model contains. The university scenario consists of the types

* `Student`
* `ScientificStaff`
* `Professor`
* `Advisor`
* `Course`
* `Grade`
* `DifficultyLevel`
* `IntelligenceLevel`

which need to be included in the model description. To include a type in the model we simply add the lines

```
  type Student;
  type Course;
  ... 
```

for each of the needed types at the beginning of the description file. Note that all types should start with a capital letter. As stated in the model description, we'd like professors and advisors to be part of a superclass `ScientificStaff`. To get this taxonomy we add these types using the syntax `type Subtype isa SuperType`, i.e.

```
  type ScientificStaff;
  type Professor isa ScientificStaff;
  type Advisor isa ScientificStaff; 
```

These declarations allows us to define predicates and functions which apply to both professors and advisors as well as to define ones that apply only to a specific type. We could also include both types separately by only defining ` type Professor; `, ..., but then we would have problems later when including the predicate `advises` as we would need one advise relation for advisors and one for professors. We could also include only a ` type ScientificStaff; ` and omit the subtypes. However this would make it more difficult to give specific "rights" to certain subtypes. For instance, if we had included only scientific personnel as a type but had wanted to allow only certain subtypes to be allowed to teach courses, we would need a predicate such as `allowedToTeach(ScientificStaff)` to differentiate between entities.

We may want to guarantee certain elements of a given type, e.g. we might want to include the grades from A to F and the special `None` grade which is given when a student doesn't take part in a course. This can be done with the help of the `guaranteed` keyword:

```
  type Grade; 
  guaranteed Grade None,A,B,C,D,F;
```

It should be noted that the domains need not be specified manually if the model is learned from data, provided that all the elements of the domain actually appear in the training database. If an entry that is not part of the guaranteed domain is encountered during learning, it is simply added to its respective domain. Therefore, whenever we can be certain that the whole domain will be learnt we can omit the `guaranteed` line. The corresponding declarations will be added automatically during learning.

### Functions and Predicates 

The university scenario contains several kinds of functions and predicates. The functions include the difficulty level of a course, the intelligence level of a student and the grade a student gets in a given course. These functions are added to the model description with the lines 

```
  random DifficultyLevel difficulty(Course); 
  random IntelligenceLevel intelligence(Student); 
  random Grade grade(Student, Course); 
```

These lines define the abstract random variables and their corresponding domains. For example, the line `random Grade grade(Student, Course); ` introduces the function `grade` which takes an entity of the types `Student` and `Course` and returns a value from the domain `Grade`.

The relations can be added to the model in two ways: We either define the relations as random predicates with a Boolean domain, e.g.

```
  random Boolean teaches(Professor,Course);
```

or we make use of the Prolog extension of BLN. If we choose the latter option, the values of the corresponding predicates will be computed by Prolog's logical inference before infering the value of the other non-Prolog random variables in the model. Using the Prolog extension is recommended for predicates that have to be fully specified in the evidence or for hard constraints like equivalence relations. A useful application is for predicates which we choose to be under the closed-world assumption because all predicates in Prolog are under this assumption by definition. For the university model we might want the predicates `teaches`, `advises` and `takes` to be under the closed world assumptions as their values should be always known or given in the evidence to perform meaningful inference in the BLN. Also the `similar` predicate should be given to model the similarity of courses. Using Prolog we can easily make this predicate reflexive, symmetric and transitive.
Should we decide to extend the model it might be necessary or wanted to change the defintion of one of the aforementioned predicates, for example we might want to make the `takes` predicate depend on what professor teaches the given course or the difficulty of the course given some other characteristics and attributes of the student. For this model we chose to always specify the values of these predicates and thus include the descriptions

```
  logical Boolean teaches(Professor, Course);
  logical Boolean advises(ScientificPersonal, Student);
  logical Boolean takes(Student, Course);
  logical Boolean similar(Course, Course);
```

### Prolog Rules 

To make the `similar` reflexive, symmetric and transitive we have to add the corresponding Prolog rules to the description file. Another way to include the rules would be to define them as logical constraints. However, in this model we never want to infer the values of the similar predicate and want it to be stated in the evidence for all combination of courses. The Prolog inference will help us in automatically adding all instances of the `similar` for eacg combination of courses to the database. Defining this relation in the logic description would lead to additional inference overhead.

Adding prolog rules to the BLN description file can be easily done using the `prolog` keyword and stating the rule in basic Prolog. Note that we cannot include a line like 
 
```
  prolog similar(c,c1) :- similar(c1,c).
```

in Prolog as it would lead to an infinite recursion. Therefore we have to include another predicate in the model, in this case we include the reflexive, symmetric and transitive version of the `similar` predicate:

```
  logical Boolean similarRST(Course, Course); 
```

and define the `similarRST` relation with the following Prolog rules:

```
  prolog similarRST(C1,C1). 
  prolog similarRST(C1,C2) :- similar(C1,C2). 
  prolog similarRST(C1,C2) :- similar(C2,C1). 
  prolog similarRST(C1,C3) :- similar(C1,C2),similarRST(C2,C3). 
```

The evidence database should contain information about `similar` predicate.

### Conditional Probabilities 

To define the conditional probabilities we use the [[Network Editor]], a graphical interface which helps modelling Bayesian and Bayesian logic networks. In this tutorial, we show how to model the university domain. For each of the predicates and functions defined in the BLN description we create a template node in the network and add edges to define conditional probabilities.

![Conditional probabilities in the univsersity model](https://raw.github.com/wiki/opcode81/ProbCog/images/UniversityTutorial_network_complete.png)

As stated above, in the university we want a student's grade to conditionally depend on

* the intelligence level of the student
* the difficulty of the course/test
* whether the student is taking part / has already taken part in similar courses
* whether the professor teaching the course likes the student's advisor

![Partial CPT of grades](https://raw.github.com/wiki/opcode81/ProbCog/images/UniversityTutorial_network_CPT.png)

We add edges in the network to model these dependencies. The predicates `takesSimilarCourse` and `teacherOfLikesAdvisorOf` are special. For example the `teacherOfLikesAdvisorOf(c,s)` predicate depends on 

* whether a professor `p1` teaches a given course
* whether there exists is an advisor `p2` for the student
* whether the professor `p1` likes the advisor `p2`

However, we can't construct a conditional probability table for this random variable as it depends on a variable set of parents. Each pair of professors and advisors as well as their associated `likes` relation is a parent and the `teacherOfLikesAdvisorOf` predicate is true if and only if the professor teaching the course likes at least one of the students advisors. The `takesSimilarCourse` predicate creates the same problems as it depends on whether there exists another course which the student appends and thus will have a variable number of parents in the instantiation depending on the number of courses in the world and thus we cannot define a template CPT for this predicate as well.

To get the desired result we have two possibilities that we show both in this tutorial. One is to define the predicate with the use of logical formulas, which we use for the `takesSimilarCourse` predicate. Another way is to apply a combination function. The node

```
  OR:teacherOfLikesAdvisorOf(c,s)|p1,p2
```

with the parents `teaches(p1,c)`, `advises(p2,s)` and `likes(p1,p2)` is true if and only if there exist elements `p1` and `p2` such that the parents evaluate to true.

### First Order Logic

Another way to include logical formulas in the BLN is to define them in the Logic Description File. There we can define formulas containing all predicates and functions while the Prolog rules can obviously only be used for those that are defined as `logical Boolean` in the BLN description. For example the rule

```
  likes(p,p).
```

states that every person likes himself. This would be equivalent to the prolog rule

  prolog likes(C1,C1).

if the `likes` predicate were to be defined as a Prolog predicate. In this model we use a logical formula to define the `takesSimilarCourse` predicate:

```
  takesSimilarCourse(p,c) <=> (EXIST c2 (similarRST(c,c2) ^ takes(p,c) ^ takes(p,c2) ^ 
                                         !(c=c2)).
```

## Obtaining Training Data

We consider two ways in which we might obtain training data for a model:

* We [[artificially generate data|Generating synthetic data]] based on a stochastic process model.
* We [[already have (real-world) data and only need to represent it appropriately|Making existing data accessible]].

For more information on how these cases can be handled, please follow the links. Either way, we can have a Jython generator script that will generate the database in ProbCog's unified data representation format; let's assume that the script is called `gen.py`.

To create a training database that we can use to learn BLN parameters from our generator script, we use the [[Database Generation|genDB tool]]. This tool can be used to construct BLN/BLOG as well as MLN databases. To create a BLN database trainUniversity.blogdb from our generator script gen.py, we issue the command

```
  genDB -b gen.py trainUniversity
```

## Learning 

We use the [[BLN Learning Tool]] to learn the entries of the conditional probability tables in the university model from the trainings database. The probabilities are learnt based on maximum likelihood, which, as in Bayesian networks, reduces to counting relative frequencies of parent-child occurrences in the data, as these already constitute a sufficient statistic. 

In the learning tool's GUI, we select the files we created thus far (network, declarations file and training database). Then we set the option to ''ignore data on undefined predicates'' (because the generator includes some predicates we do not reference in the moedl) and finally press the ''Learn'' button at the bottom. This gives us an updated network (.pmml or .xml) as well as an updated BLN declarations file (.blnd).

![The Learning Tool](https://raw.github.com/wiki/opcode81/ProbCog/images/UniversityTutorial_blnlearn.jpg)

In the university model, we have to make a slight adjustment in the learnt conditional probabilitiy network. As the `similarRST` variable is not defined in the training database it will be assumed as being false for all instances of pairs of courses. Therefore we need to alter the learnt CPTs in a way that the true entry for `similarRST` is non-zero.