# mimSim Simulation Software

__mimSim Simulation Software__ is a graphical application software designed for creating and simulating models of discrete events systems. The script language of the software is the Python programming language, and the software itself is developed in the Python programming language.

The model consists of blocks that are interconnected by connections. The connection is established between the output and input ports of the two blocks. A block performs certain operations on model entities and objects. Entities are dynamic objects that are created and destroyed during simulation execution and move through model blocks. Static objects (we will call them only objects) are created at the beginning of the simulation execution and serve to limit the movement of entities through the model, collect statistics, generate times according to a certain distribution and perform certain operations on the model. Objects are graphically displayed as blocks without ports. In addition to blocks, entities and objects in the model, there is another unique object that serves to plan the execution of the simulation model and is called experiment. After the execution of the simulation model, the simulation results are displayed in a consolidated report. Figure 1 shows the graphical interface with the loaded model.

The software is characterized by the so-called drag&drop interface by which blocks and objects, which are on the palette (Figure 1), are dragged onto the model sheet. After dragging, blocks and objects can be arranged on the model list as desired. Also, by clicking on the input or output port of the block and dragging it is possible to connect two different blocks. The model sheet is of infinite size and can be moved, enlarged and reduced as desired. Blocks and objects of the model can be selected, their properties can be changed, deleted and copied.

![mimSim Simulation Software screenshot](https://github.com/user-attachments/assets/d874068a-c851-460f-bd7b-92addb8619e7)
Figure 1. _Screenshot of mimSim Simulation software_

In the mimSim simulation software, there are two types of reports and one output. The first report shows the simulation results and can be generated and displayed after completing a simulation experiment (Figure 2). The second report can be generated at any point in time, and its purpose is to provide a detailed and clear description of the model. The output is used to show intermediate results and messages during the execution of the simulation model.

![mimSim Simulation Software report screenshot](https://github.com/user-attachments/assets/2129f330-ecca-47ba-84cb-ef0832a4a214)
Figure 2. _Screenshot of mimSim Simulation software report_

"Since Python is a software scripting language, is it necessary to have a good knowledge of that programming language?" is one of the first questions that a non-programming user would ask. The answer to this question is that some knowledge of the Python programming language is necessary, but that the level of knowledge necessary to use the software can mostly be learned through the examples provided. Usage of the language is straightforward and simple, except in a few situations which will be explained later. Of course, if you're a Python guru, that's fantastic, and maybe you can use that knowledge to make some very complex models with the application of 2D or 3D animation.

Another question that is often asked is "Why is the software called mimSim?". The first part of the name is obtained by shortening the word mimic, which means imitation. Considering that the abbreviated form of the word mimic rhymes with sim, that name for the software was accepted. So, the name of the software could be interpreted as imitation by simulation. Mime should not be associated with the word meme, whose meaning goes beyond the scope of simulation and is more related to certain cultural and social phenomena. The original name of the software was PYES (Python Event Scheduling), after Java Beans, Python Peas (pyes is read the same as peas).

Someone who has experience in using simulation software for discrete stochastic simulation could also ask "Why create a new software when there are already serious alternative software, some of which are free?" The vast majority of serious simulation software is commercial. Some of these software have been developed for many years and have a lot of possibilities both in terms of simulation and animation, and it would be logical to use them, but the licenses for using such software are very large (in the range of several thousand, even tens of thousands of dollars). Some software are trapped in their development environment, which is sometimes extremely hardware demanding. Almost all of them are extremely complex and difficult to present in a one-semester course. There are also free simulation software, but they are more the exception than the rule and all suffer from certain shortcomings and limitations.

At the end of the introduction, here are few words regarding the technical implementation of the software itself. It is difficult to create application simulation software that does not use some programming language internally. Different software uses different languages, some of which have solutions unique to that software. mimSim uses Python for several reasons. It is a modern language that has a clean and relatively simple syntax. It is also popular and well documented with many libraries. The graphical interface of the software is implemented using the `tkinter` library, where the model is drawn using the `tkpath` library. Model reports are generated and displayed using web technologies (HTML, CSS, JSON) and are pregenerated with the `jinja2` library. The extension of the model is .sim. It is a zipped text file saved in tabular JSON format. This means that it is possible to change the content of the model programmatically or manually.

The software installation contains a large number of different sample models from which it is possible to familiarize yourself with the capabilities of this version of the software.

## Simulation Strategy

The software uses a time-advance mechanism based on event scheduling. Events are placed in a future events list, sorted by time and priority. The next event is executed, and unconditional events are scheduled.

Events can be conditional (waiting for a condition, like resource release) or unconditional (scheduled for a specific time, like entity arrival). Conditional events wait in queues, which form in front of blocked blocks (e.g., Server, Seize, Barrier, or Queue blocks with limited capacity).

Unconditional events occur in Source, Delay, and Server blocks. Other blocks perform operations on entities, objects, or system states (e.g., Sink removes entities, Change modifies attributes, Release frees resources, Branch routes entities).

## Objects and Blocks

Static objects are represented as blocks without ports, while blocks with ports (input, output, or both) represent model components. Most blocks have input and output ports, except Source (output only) and Sink (input only).

Block names must follow Python identifier rules (start with a letter or underscore, no numbers at the start, no reserved keywords, and case-sensitive). The software ensures unique and valid names.

Double-clicking a block or right-clicking and selecting "Properties" opens a properties form. Changes are confirmed with "OK," canceled with "Cancel," or applied without closing with "Apply."

Blocks can be accessed in Python code using variables matching their names. Some objects can be called (e.g., distributions, Select), returning values, while others are accessed via properties.

Common Block Properties:

- `entries`: Number of entities that entered the block.

- `current`: Current number of entities in the block.

- `maximum`: Maximum number of entities in the block.

average_time: Average time entities spend in the block.

average_contents: Average number of entities in the block.

Global Functions and Variables:

name(e): Entity class name.

time(): Simulation time in default units.

tu(): Default time unit.

starttime(): Simulation start time.

duration(): Elapsed simulation time.

Time units: millisecond, second, minute, hour, day, week.

reset: Global boolean for warm-up period control.

