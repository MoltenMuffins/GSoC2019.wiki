# Hexagonal Convolution for Cherenkov Telescope Arrays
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

The opportunity to take up the Google Summer of Code programme under CTLearn presents a rare opportunity for me to participate in Astronomy as well as contribute to an open source project that’s related to what I’m studying in school. I’ll also be able to learn best practices under the project mentors while practicing the novel method of hexagonal convolutions. Finally, given that it’s my last year of university, it’s also my final chance to participate in GSoC and I would really appreciate the chance to take part in such a fruitful learning experience.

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
## Hexagonal Convolution
#### Mentors
[Ari Brill](https://github.com/aribrill), [Daniel Nieto](https://github.com/nietootein) and [Tjark Miener](https://github.com/TjarkMiener)

#### Project Description
The current approach of CTLearn is to convert these hexagonal pixel images into conventional square pixel images before passing them through deep learning models with square convolutions and pooling. However, studies have been shown that hexagonal convolution and pooling methods provide better performance over square convolution and pooling methods. It is the intention of the Hexagonal Convolution project to perform hexagonal convolution and pooling on the hexagonal pixel images in order to exploit the benefit of hexagonal convolution.

While packages such as [IndexedConv](https://github.com/IndexedConv/IndexedConv) and [HexagDLy](https://github.com/ai4iacts/hexagdly) implement hexagonal convolution kernels, these packages are based on the PyTorch framework. The goal of the Hexagonal Convolution project would be to implement these methods in Tensorflow within CTLearn.

Work has already been done by Tjark Miener to implement *image shifting* and *axial addressing* image mapping methods from IndexedConv and HexagDLy, leaving the hexagonal convolution function implementation as the main work to be done.


#### Project Deliverables
In order to implement Hexagonal Convolution, hexagonal equivalents of the following tf.layers functions have to be written:
* `conv2d` ->  `hexaconv2d`
* `max_pooling2d` -> `hex_max_pooling2d`
* `average_pooling2d` -> `hex_average_pooling2d`

We will also define a new `hexaconv_block` as an analogue to `conv_block`.

Additionally, if time permits, we will also implement `hexaconv3d`  and `hex_max_pooling3d` as analogues to `conv3d` and `max_pooling3d`.

These functions will be written in Tensorflow as part of CTLearn and the goal is to have these functions have an identical API to that of tf.layers.

## Programme Timeline
Firstly, I'd like to mention that I am currently part of an internship which carries on till *14th June*. While this eats into the first week of the coding period, *I would like to reassure my mentors that I will still be able to contribute 30 hours per week* during my internship by working on CTLearn in the evenings as well as on the weekends. I also plan to further mitigate the impact of my internship through starting early on the project as well as chipping in extra hours in the subsequent weeks where needed to ensure that deliverables are met.

---
#### Pre-GSoC  (1 April - 7 May)
---
* Familiarise myself further with the CTLearn codebase
* Test out the [IndexedConv](https://github.com/IndexedConv/IndexedConv) and [HexagDLy](https://github.com/ai4iacts/hexagdly) libraries on a different image convolution task
* Install a local CTLearn environment and keep it up to date

___
#### Community Bonding Period Begins (7 May - 27 May)
___
During the Community Bonding period I would like to get to know my project mentors better as well as establish our workflow and communication channels to make cooperation easier given that we live in different time zones. 

I would also like to discuss in further detail what other features should be implemented for Hexagonal Convolution, as well as the channels for which the HDF5 CTA Prod3b data for model training can be obtained. This Programme Timeline will be updated based on their feedback and requirements. 

By the end of the Community Bonding Period I should achieve:
* Familiarity with the CTLearn codebase
* Finalise which `tf.layers` functions need Hexagonal Convolution analogues
* Understanding of the current and future objectives of CTLearn
* Understanding of the Data Pipeline for the Cherenkov Telescope Array
* Access to train/test data

___
#### Coding Period Begins
___
#### Week 1 (27 May - 2 June)
- Install latest iteration of CTLearn in a conda env, run benchmark model to verify that environment works
- Define procedure for ETL (Extract, Transform and Load) for CTLearn training data
- Create local copy of CTLearn training data if space permits

#### Week 2 - Week 3 (3 June - 16 June)
* Create hexagonal convolution model using [IndexedConv](https://github.com/IndexedConv/IndexedConv) and [HexagDLy](https://github.com/ai4iacts/hexagdly) in order to establish a baseline for hexagonal convolution which to compare our implementation of Hexagonal Convolution in Tensorflow

#### Week 4 (17 June - 23 June)
- Begin implementation of hexagonal convolution and pooling methods in CTLearning, making reference to (Hoogeboom et al., 2019)
- Implement `hexaconv2d`

___
#### Phase 1 Evaluation (25 June - 29 June)
___
#### Week 5  (24 June - 30 June)
- Implement `hex_max_pooling2d`

#### Week 6 - Week 7 (1 July - 14 July)
* Implement `hex_average_pooling2d`
* Implement `hexaconv_block`
* Build and train simple CNN using implemented functions
* Write tests for the implemented functions
* Generate Pull Request to integrate the Hexagonal Convolution functions into CTLearn
* Review progress with mentors

#### Week 8 (15 July - 21 July)
- Train/Test default CTLearn models with hexagonal convolution implementation in Tensorflow
- Generate notebook demonstrating the hexagonal convolution functions
- Implement `hexaconv3d` and `hex_max_pooling3d` functions, time permiting

___
#### Phase 2 Evaluation (23 July - 27 July)
___
#### Week 9 - Week 10 (22 July - 4 August)
* Optimise Hexagonal Convolution model performance by performing grid search 
* Generate configuration files for optimised models

#### Week 11 - Week 12 (5 August - 18 August)
* Compare model performance to original CTLearn benchmarks as well as PyTorch Hexagonal Convolution implementation
* Compare benchmarks through plots
* List documentation for all steps in CTLearn GitHub

#### Week 13 (19 August - 25 August)
* Finalise documentation for features implemented
* Complete any outstanding tasks
* Add basic hexagonal convolution model performance to CTLearn benchmarks
* Final review of project with mentors
* Generate Pull Request with finalised changes

___
#### Final Evaluation (20 August - 27 August)
___

## GSoC Questionaire

### Have you participated previously in GSoC? When? With which project?
No, I have not been a GSoC participant previously.

### Are you also applying to other projects?
Yes, I am also applying for the Regression project under CTLearn

### Are you eligible to receive payments from Google?
Yes, I am eligible to receive payments from Google.

### How much time do you plan to invest in the project before, during, and after the Summer of Code?
I am currently serving my full-time internship which would last until the 14th of June as part of my graduation requirement. I'm willing to work on evenings and weekends, which would allow me to clock 30 hours of work per week, reducing the impact of my internship. Once I finish my internship I would be able to commit 40 hours a week (a normal work week) until the end of the project. After GSoC I'd like to continue being a part of the open source development of CTLearn as there are little to no opportunities to delve with astrophysics in Singapore.

## References
Hoogeboom, E., Peters, J., Cohen, T., & Welling, M. (2018).*HexaConv*.*arXiv.org*. Retrieved 9 April 2019, from https://arxiv.org/abs/1803.02108

mikael10j, & Thomas Vuillaume. (2019, January 17). IndexedConv/IndexedConv: Less memory consumption (Version v1.1). Zenodo. http://doi.org/10.5281/zenodo.2542664

ai4iacts/hexagdly (2019).*GitHub*. Retrieved 9 April 2019, from https://github.com/ai4iacts/hexagdly