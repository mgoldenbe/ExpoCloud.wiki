Module ExpoCloud.src.abstract_engine
====================================

Classes
-------

`AbstractEngine(config)`
:   Parent for engines other than the local machine. We assume that the engine supports machine images. The children should implement two methods: `create_instance` returning the name and the internal IP address of the new instance, `kill_instance` killing the instance with the given name and `creation_frequency_limit` returning the number of seconds that needs to pass between two instance creations.
    
    `config` should have the following keys:
    
    `prefix` - the prefix used for the names of instances
    `project` - the name of the project on the cloud
    `zone` - the name of the zone on the cloud
    `server_image` - the name of the machine image for a server
    `client_image` - the name of the machine image for a server
    `root_folder` - the path to the root folder, e.g. ~/ExpoCloud/
    `project_folder` - dotted path to run_server.py and run_client.py.

    ### Methods

    `create_instance(self, name, type)`
    :   Create the instance of the given type.

    `creation_attempt_allowed(self)`
    :   Makes sure that instance creation attempts are performed with exponentially increasing delays.

    `image_name(self, type)`
    :

    `is_local(self)`
    :

    `next_instance_name(self, type)`
    :

    `run_instance(self, name, ip, type, server_port, max_cpus=None)`
    :   Create and run the instance of the given type.