Module ExpoCloud.src.engines.gce.engine
=======================================

Classes
-------

`GCE(config)`
:   The google compute engine.
    
    `config` should have the following keys:
    
    `prefix` - the prefix used for the names of instances
    `project` - the name of the project on the cloud
    `zone` - the name of the zone on the cloud
    `server_image` - the name of the machine image for a server
    `client_image` - the name of the machine image for a server
    `root_folder` - the path to the root folder, e.g. ~/ExpoCloud/
    `project_folder` - dotted path to run_server.py and run_client.py.

    ### Ancestors (in MRO)

    * src.abstract_engine.AbstractEngine

    ### Methods

    `create_instance_raw(self, name, image)`
    :   Creates a new instance based on the image with the given name. If successful, returns the name and internal ip of the new instance, which is formed from the `prefix` and the current timestamp. Otherwise, returns `None`.

    `ip_from_name_(self, name)`
    :   Return the instance's internal IP based on it's name.
        This method should not be invoked directly. Rather, the users of this class should invoke the `create_instance` method.

    `kill_instance(self, name)`
    :   Kills the specified instance.