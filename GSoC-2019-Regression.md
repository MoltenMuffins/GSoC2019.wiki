# Regression for Cherenkov Telescope Arrays
## Student Information
* **Name**: Evan Chong Tze Kai
* **University**: [Nanyang Technological University](https://www.ntu.edu.sg/Pages/home.aspx)
* **Major**: [Physics and Applied Physics](https://spms.ntu.edu.sg/PhysicsandAppliedPhysics/Pages/Home.aspx)
* **Current Year**: 4th Year (Final Semester)
* **Expected Date of Graduation**: June 2019

## Contact Information
* **Timezone**: GMT+8
* **Email**: evan.tkchong[at]gmail.com
* **GitHub Username**: MoltenMuffins
* **Linkedin**: www.linkedin.com/in/evantkchong
* **StackOverflow**: [MoltenMuffins](https://stackoverflow.com/users/10359765/moltenmuffins)

## Personal Background
My name is Evan and I am in my final year of study at Nanyang Technical University, Singapore where I am majoring in Physics. My degree program has provided me a substantial background in mathematics. It has also covered topics in applied particle physics such as Hadronic/Electro-magnetic cascades and Cherenkov Radiation itself which aids in understanding Cherenkov Telescope operation, as well as its role in both in high-energy physics – using the universe as a particle collider, and in answering unsolved questions in astrophysics.

My interest in the CTLearn project is threefold. Like many kids, I’ve had an interest in Astronomy since my youth. However, Singapore being a small country offers little in the way of any astronomy projects in the industry nor in academia. I’ve also used open source tools such as Gimp or ImageJ, both of which have helped me immensely in my academic work and strengthening my desire to help others in a similar way by contributing to open source tools.  I have also used deep learning in several projects and would like more opportunities to hone my craft with them.

The opportunity to take up the Google Summer of Code programme under CTLearn presents a rare opportunity for me to participate in Astronomy as well as contribute to an open source project that’s related to what I’m studying in school. I’ll also be able to learn best practices under the project mentors while practicing deep learning methods. Finally, given that it’s my last year of university, it’s also my final chance to participate in GSoC and I would really appreciate the chance to take part in such a fruitful learning experience.

## Programming Experience
While my course mainly covered C++ and Matlab programming, I picked up Python myself in order to tackle certain parts of my coursework and find myself most fluent in programming in Python.

I am familiar with the scikit-learn and Tensorflow libraries. Armed with these tools, I worked on an audio classification inference engine for a Singtel (a telecommunications company in Singapore) research group in NTU. While I have learned the abstract usage of machine learning libraries, I’m hoping to learn them more rigorously and to that end am enrolled in the Stanford Machine Learning course on Coursera.

I am comfortable with the use of Anaconda for package management and while I’ve learned how to use Git and GitHub a while back, I haven’t had the opportunity to use it while working with large open source projects such as CTLearn and am looking forward to it!

## Pull Requests
My contributions to the CTLearn repository are listed here.

**Pull Requests:**
* [Environment.yml files for Windows install #102](https://github.com/ctlearn-project/ctlearn/pull/102)

**Ideas Suggested:**
* [Versioning Enviroment.yml for different OS installations?#101](https://github.com/ctlearn-project/ctlearn/issues/101)

---
## Regression
#### Mentors
[Ari Brill](https://github.com/aribrill), [Bryan Kim](https://github.com/bryankim96) and [Tjark Miener](https://github.com/TjarkMiener)

#### Project Description
While CTLearn can already perform classification tasks to distinguish between gamma ray signal and background cosmic-ray signals, the Regression project seeks to mainly tackle two analysis tasks from a gamma ray image or gamma ray images:
1. Estimation of particle energy
2. Estimation of particle arrival direction

Being able to derive these two parameters from experimental data is key to maximising the energy resolution, angular resolution and the sensitivity for the gamma-ray telescopes.

Work has been done by Ari Brill on a data loading library Dl1DataHandler. This library also includes a `reader.py` script which transforms data in the form of 1D vectors into 2D images using mapping tables specific to each telescope type.

The mentors of the project have decided to use Multi-Task Learning as illustrated in Ruder, S. (2017). An overview of this approach is as follows: 
![multi-task learning diagram](https://i.imgur.com/uFhKV85.png)
> Input images are fed into a neural network used as a `feature extractor`.  The output layer for this `feature extractor` will then be used as input for multiple, smaller regression models which are each trained on separate tasks. Together these smaller models make up a `multi-task estimator` which are trained simultaneously. 

This approach should allow us to train a model to estimate particle energy and arrival direction that generalises well on experimental data as the individual tasks would benefit from sharing lower level features.

#### Project Deliverables
Aside from the main deliverables which would be the Multi-Task Learning models we would first need to implement the following:
* A `continuous_load` function based on the work done in Dl1DataHandler which will allow us to load continuous variables (as opposed to discrete variables) in CTLearn. 
* A data pipeline for our energy estimation and angular reconstruction models based on the `continuous_load` function

For the Multi-Task Learning model, making reference to Multitask learning in TensorFlow with the Head API. (2019), we can subdivide the main parts of the model into the `feature extractor` and the `multi-task estimator`.

Starting out, the `feature extractor` will consist of a conventional CNN model culminating in an 1d layer. If time permits, we will explore other `feature extractor` architectures.

The  `multi-task estimator` will consist of multiple regression models, each constituting a single task that feeds from the final layer of `feature extractor`. The number and type of tasks for each model will be defined later on in the project after discussion with the mentors.

The model for particle energy estimation utilising a single gamma ray image will be the main focus of development. Should time permit, this model will be extended to utilise multiple gamma-ray images corresponding to the same event but from different orientations. This model can also be further extended to predict particle arrival direction.

## Programme Timeline
Firstly, I’d like to mention that I am currently part of an internship which carries on till *14th June*. While this eats into the first week of the coding period, *I would like to reassure my mentors that I will still be able to contribute 30 hours per week* during my internship by working on CTLearn in the evenings as well as on the weekends. I also plan to further mitigate the impact of my internship through starting early on the project as well as chipping in extra hours in the subsequent weeks where needed to ensure that deliverables are met.

---
#### Pre-GSoC  (1 April - 7 May)
---
* Familiarise myself further with the CTLearn codebase
* Familiarise myself with the DL1DataHandler codebase
* Install a local CTLearn environment and keep it up to date
* Implement a small scale Multi-Task Learning model on an unrelated dataset
___
#### Community Bonding Period Begins (7 May - 27 May)
___
During the Community Bonding period I would like to get to know my project mentors better as well as establish our workflow and communication channels to make cooperation easier given that we live in different time zones. 

I would also like to discuss in further detail what other features should be implemented for Regression, as well as the channels for which data for model training can be obtained. This Programme Timeline will be updated based on their feedback and requirements. 

By the end of the Community Bonding Period I should achieve:
* Familiarity with the CTLearn codebase
* Familiarity with the DL1DataHandler codebase
* Understanding of the current and future objectives of CTLearn
* Understanding of the Data Pipeline for the Cherenkov Telescope Array
* Access to train/test data
* Establish tasks that will be used for the Multi-Task Learning model

___
#### Coding Period Begins
___
#### Week 1 (27 May - 2 June)
- Install latest iteration of CTLearn and Dl1DataHandler in a conda env, run benchmark model to verify that environment works
- Define procedure for ETL (Extract, Transform and Load) for CTLearn training data
- Create local copy of gamma-ray train/test data if space permits

#### Week 2 - Week 3 (3 June - 16 June)
* Implement function `continuous_load` to load continuous variables into CTLearn with the help of Dl1DataHandler

#### Week 4 (17 June - 23 June)
- Test the implementation of `continuous_load`
- Generate Pull Request and to add `continuous_load` and associated documentation into the CTLearn GitHub

___
#### Phase 1 Evaluation (25 June - 29 June)
___
#### Week 5  (24 June - 30 June)
* Create data pipeline for our Multi-Task Learning model using the implemented `continuous_load` function.

#### Week 6  (1 July - 7 July)
* Create neural network for particle energy estimation based on single telescope model in CTLearn. This will be used as a `Feature Extractor` for our multi-task estimator later on.
* Train and Test neural network
* Review progress with mentors

#### Week 7 - Week 8 (8 July - 21 July)
- For particle energy estimation, build a `Multi-Task Estimator` for 2 tasks that trains on the output of our `Feature Extractor`
- Train and Test neural network
- Optimise neural network via grid search
- If time permits, we will proceed with adding additional tasks in `Multi-Task Estimator`

___
#### Phase 2 Evaluation (23 July - 27 July)
___
#### Week 9 - Week 10 (22 July - 4 August)
* Create configuration files for the best performing model parameters obtained via grid search
* Begin work on `Feature Extractor` for multiple gamma-ray images corresponding to a single event

#### Week 11 - Week 12 (5 August - 18 August)
* Train and Test neural network with new `Feature Extractor` implementation
* Evaluate energy bias and point spread with network
* Extend model to include particle angular reconstruction as an additional task if time permits
* Create notebook describing model implementation and usage as well as relevant plots

#### Week 13 (19 August - 25 August)
* Complete any outstanding tasks
* Add multi-task learning models for energy estimation and angular reconstruction performance to CTLearn benchmarks
* Final review of project with mentors
* Generate Pull Request with finalised implementation and documentation of models

___
#### Final Evaluation (20 August - 27 August)
___

## GSoC Questionaire

### Have you participated previously in GSoC? When? With which project?
No, I have not been a GSoC participant previously.

### Are you also applying to other projects?
Yes, I am also applying for the Hexagonal Convolution project under CTLearn

### Are you eligible to receive payments from Google?
Yes, I am eligible to receive payments from Google.

### How much time do you plan to invest in the project before, during, and after the Summer of Code?
I am currently serving my full-time internship which would last until the 14th of June as part of my graduation requirement. I'm willing to work on evenings and weekends, which would allow me to clock 30 hours of work per week, reducing the impact of my internship. Once I finish my internship I would be able to commit 40 hours a week (a normal work week) until the end of the project. After GSoC I'd like to continue being a part of the open source development of CTLearn as there are little to no opportunities to delve with astrophysics in Singapore.

## References
Ruder, S. (2017).*An Overview of Multi-Task Learning in Deep Neural Networks*.*arXiv.org*. Retrieved 9 April 2019, from https://arxiv.org/abs/1706.05098

Multitask learning in TensorFlow with the Head API. (2019).*Towards Data Science*. Retrieved 9 April 2019, from https://towardsdatascience.com/multitask-learning-in-tensorflow-with-the-head-api-68f2717019df