Module ExpoCloud.src.util
=========================

Functions
---------

    
`all_le(t1, t2)`
:   Returns True if t1 and t2 are of same length and all elements of t1 are smaller or equal to the corresponding elements of t2.

    
`all_lt(t1, t2)`
:   Returns True if t1 and t2 are of same length and all elements of t1 are strictly smaller than the corresponding elements of t2.

    
`attempt_command(command, n_attempts=3)`
:   

    
`command_arg_ip()`
:   

    
`command_arg_max_cpus()`
:   

    
`command_arg_name()`
:   

    
`command_arg_port()`
:   

    
`filter_indices(arr, cond)`
:   Filter elements of arr, so only indices satisfying the predicate `cond` remain.

    
`filter_out(t1: Tuple[], t2: Tuple[])`
:   Returns the tuple of elements in t1 that are not in t2.

    
`get_guest_qs(ip, port, q_names)`
:   Get queues owned by another instance. The caller should handle the exceptions.

    
`get_project_root() ‑> pathlib.Path`
:   

    
`get_unused_port()`
:   

    
`handle_exception(e: Exception, msg: str, exit_flag: bool = True, to_primary_q=None)`
:   Print the custom error message and the exception and exit unless exit_flag==False.

    
`handshake(my_role, my_port1, my_port2=None)`
:   

    
`list2str(assignment, sep=';')`
:   Convert list to str using `sep` as separator

    
`make_manager(q_names, port)`
:   

    
`my_ip()`
:   

    
`my_name()`
:   

    
`myeprint(cond, str)`
:   

    
`myprint(cond, str, err_flag=False)`
:   

    
`next_instance_name(role, prefix, instance_id)`
:   

    
`output_folder(instance_name=None)`
:   

    
`pickled_file_name(path)`
:   

    
`remote_execute(ip, command)`
:   

    
`remote_replace(ip, source_folder, dest_folder)`
:   

    
`scp_command(ip, source_folder, dest_folder)`
:   

    
`set2str(s, sep=';')`
:   Convert set to string using `sep` as separator. The elements are sorted.

    
`short_now_str()`
:   

    
`short_timestamp(timestamp)`
:   

    
`ssh_command(ip, command)`
:   

    
`tuple_to_csv(t)`
:   Return comma-separated values based on tuple.

Classes
-------

`InstanceRole()`
:   

    ### Class variables

    `BACKUP_SERVER`
    :

    `CLIENT`
    :

    `PRIMARY_SERVER`
    :

`MessageType()`
:   

    ### Class variables

    `APPLY_DOMINO_EFFECT`
    :

    `BYE`
    :

    `CLIENT_TERMINATED`
    :

    `EXCEPTION`
    :

    `GRANT_TASKS`
    :

    `HEALTH_UPDATE`
    :

    `LOG`
    :

    `MESSAGE_FROM_CLIENT`
    :

    `NEW_CLIENT`
    :

    `NO_FURTHER_TASKS`
    :

    `REPORT_HARD_TASK`
    :

    `REQUEST_TASKS`
    :

    `RESULT`
    :

    `RESUME`
    :

    `STARTED`
    :

    `STOP`
    :

    `SWAP_QUEUES`
    :

    `WORKER_DONE`
    :

    `WORKER_STARTED`
    :