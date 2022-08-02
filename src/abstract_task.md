Module ExpoCloud.src.abstract_task
==================================

Classes
-------

`AbstractTask()`
:   This is a parent class for Task classes. A Task class's __init__ call it's superclass's __init__ at the end. Each task should have a set self.timeout.

    ### Class variables

    `Hardness`
    :   Each Task object has `self.hardness`, which is an instance of the Hardness class. It's instantiation depends on the existence of hardness_parameters() method in Task. 
        
        The AbstractTask.Hardness class provides default comparators. A Task class can overwrite these comparators or anyother method of AbstractTask.Hardness by subclassing it's own Hardness class from AbstractTask.Hardness.

    ### Methods

    `group_parameter_titles(self)`
    :   Returns the tuples of titles of columns for parameters that determine groups for counting the number of non-hard instances.

    `group_parameters(self)`
    :   Returns the parameters that determine groups for counting the number of non-hard instances. This method should not be overrided.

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