# System Design

Have you ever had to manage an interface between hardware and software?
Had to manage the interface between software running on two different devices?
Often this comprises of one person keeping an interface document up to date, followed by the team members of each side
updating their code to match the interface document.

This has multiple chances for human error, not to mention it is tedious work for every change.
It would be better if we had a system that could take one description
of an interface between two projects, and output code for all the projects involved. That way when an interface
gets updated, it can be pushed to all projects as an artifact. Individual projects can then generate the files they need.

The underlying addresses or data positions are then accessible to the code as variable names. If the address values
change, it won't matter to the code that uses the interface.

The diagram below shows the main system of reg-mapper.

<!-- Add blank line -->
&nbsp;

![System Diagram](images/System_Diagram.png)

<!-- Add blank line -->
&nbsp;

As you can see there are three types of input into the reg-mapper python code.
#### Command Line Arguments
Arguments passed to the command line tool when called give the user the ability to configure options on the fly.
Arguments set here will override their equivalents in the Tool Configuration file.
#### Register Map Description
This file contains the register map or maps that should be converted into the output languages.
#### Tool Configuration
The Tool Configuration file tells reg-mapper what kind of output files to generate,
and what arguments to pass to each language generator.
