Module ExpoCloud.examples.agent_assignment.task
===============================================

Classes
-------

`Task(options, instance, timeout=60)`
:   This is a parent class for Task classes. A Task class's __init__ call it's superclass's __init__ at the end. Each task should have a set self.timeout.

    ### Ancestors (in MRO)

    * src.abstract_task.AbstractTask

    ### Methods

    `group_parameter_titles(self)`
    :   Returns the tuples of titles of columns for parameters that determine groups for counting the number of non-hard instances.

    `hardness_parameters(self)`
    :

    `parameter_titles(self)`
    :   Returns the tuples of titles of columns for parameters for formatted output.
        Global id and id per parameter setting are included by default and should not appear here.

    `parameters(self)`
    :   Returns the tuple of parameters. These parameters are used by the server:
        1. To determine the instance number for each parameter setting.
        2. To provide formatted output.
        Global id and id per parameter setting are included by default and should not appear here.

    `result_titles(self)`
    :   Returns the tuples of titles of columns for results for formatted output.

    `run(self)`
    :