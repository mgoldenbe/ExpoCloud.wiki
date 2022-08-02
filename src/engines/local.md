Module ExpoCloud.src.engines.local
==================================

Classes
-------

`LocalEngine(project_folder)`
:   project_folder should be in dot notation, e.g. 'examples.asp'

    ### Class variables

    `TIME_BETWEEN_INSTANCES`
    :   The engine representing the local machine.

    ### Methods

    `create_instance(self, _name, _role)`
    :

    `is_local(self)`
    :

    `kill_instance(self, name)`
    :

    `next_instance_name(self, type)`
    :

    `run_instance(self, name, _ip, role, server_port, max_cpus=None)`
    :