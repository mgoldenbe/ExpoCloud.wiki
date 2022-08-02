Module ExpoCloud.src.instance
=============================

Functions
---------

    
`is_backup(instance)`
:   

    
`is_client(instance)`
:   

    
`is_primary(instance)`
:   

Classes
-------

`BackupServerInstance(engine)`
:   Objects of this class represent backup servers. 
    
    `engine` - an instance of either AbstractEngine's subclass or LocalEngine.

    ### Ancestors (in MRO)

    * ExpoCloud.src.instance.Instance

    ### Methods

    `shake_hands(self)`
    :

`ClientInstance(engine, tasks_from_failed)`
:   Objects of this class represent clients. 
    `engine` - an instance of either AbstractEngine's subclass or LocalEngine.
    `tasks_from_failed` - the list to which the tasks assigned to this client are to be appended should this client fail.

    ### Ancestors (in MRO)

    * ExpoCloud.src.instance.Instance

    ### Methods

    `connect(self, server_role: str)`
    :   Connect to the appropriate queues

    `init_files(self, parent_dir)`
    :

    `register_tasks(self, tasks)`
    :

    `shake_hands(self, server_role, parent_dir: str)`
    :

    `unregister_domino(self, tasks, hardness)`
    :

    `unregister_task(self, t_id)`
    :

`Instance(role, engine)`
:   Objects of this class represent instances.
    `role` - either InstanceRole.CLIENT or InstanceRole.BACKUP_SERVER.
    `engine` - an instance of either AbstractEngine's subclass or LocalEngine.

    ### Descendants

    * ExpoCloud.src.instance.BackupServerInstance
    * ExpoCloud.src.instance.ClientInstance

    ### Methods

    `create(self)`
    :   Create the instance

    `is_healthy(self, tasks_remain: bool)`
    :   `task remain` - a Boolean indicating whether there are still tasks remaining.
        Returns true if the instance is healthy, i.e. either:
        - The instance has no IP address (so that no real instance had been created) and there are task remaining.
        - The instance has an IP address, but is not active (i.e. has not shaken hands with the primary server). For client instance, we also require that there still be tasks remaining as indicated. For all types of instances, INSTANCE_MAX_NON_ACTIVE_TIME has not passed since its creation.
        - It is active and HEALTH_UPDATE_LIMIT has not passed since last health 
          update.

    `run(self, server_port, max_cpus=None)`
    :

    `shake_hands(self)`
    :

`PrimaryServerInstance(my_port)`
:   In backup server, an object of this class represents the primary server. Note that this class does not inherit from `Instance`.

    ### Methods

    `is_healthy(self)`
    :