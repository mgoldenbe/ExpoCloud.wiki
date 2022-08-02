Module ExpoCloud.src.server
===========================

Classes
-------

`Server(tasks, engine, backup, max_clients=None, max_cpus_per_client=None, min_group_size=0)`
:   An instance of this class is either a primary or a backup server.
    
    Note that this constructor is only ever involked for building the first primary server.
    `backup` - whether a backup server should be used.
    `min_group_size` - minimal size of group defined by the Task's `group_parameter_titles` method.

    ### Methods

    `accept_handshakes(self)`
    :

    `assume_backup_role(self)`
    :   This method is called after unpickling the primary server object, so as to convert it to a backup server one.

    `assume_primary_role(self)`
    :   Assume the role of the primary server. This is called when primary server failure is detected.

    `create_backup_server_instance(self)`
    :

    `create_client_instance(self)`
    :

    `create_instance(self)`
    :

    `forward_message(self, instance, message_id, type, body)`
    :   Forward messages from clients except health updates to backup server.

    `get_client(self, name)`
    :

    `handle_messages(self)`
    :   Handle messages from instances.

    `handle_primary_server_failure(self)`
    :

    `handshake_from_backup(self, name, port)`
    :

    `handshake_from_client(self, name, port_primary, port_backup)`
    :

    `init_handshake_q(self)`
    :

    `is_backup(self)`
    :

    `is_hard(self, hardness)`
    :   Check whether `hardness` is hard.

    `is_primary(self)`
    :

    `kill_client(self, name)`
    :

    `kill_instance(self, instance)`
    :

    `kill_unhealthy_instances(self)`
    :

    `message_to_instance(self, instance, type, body)`
    :

    `messages_waiting(self, instance)`
    :   Checks whether a message from `instance` can be read.
        If intance is invalid or is not active, return False.
        If there is no message in the inbound queue from the `instance`, return False. Otherwise return True, unless it is the backup server, `instance` is a client and there is no stored message id for this client.

    `n_active_clients(self)`
    :

    `print_results(self)`
    :   Restore the original order of tasks and print results.

    `process_bye(self, client, _body)`
    :

    `process_client_terminated(self, _instance, client_name)`
    :   Process client failure reported by the primary server.

    `process_exception(self, client, descr)`
    :

    `process_health_update(self, instance, _body)`
    :

    `process_log(self, client, descr)`
    :

    `process_message(self, instance, type, body)`
    :

    `process_new_client(self, _instance, body)`
    :

    `process_report_hard_task(self, _client, task_id)`
    :   Handle the overdue task: 
        1. After checking again that the task is minimally hard, add the task to self.min_hard.
        2. Send this task to all clients for application of domino effect. Note: this is suboptimal as far as network capacity is concerned, but simplifies the server, which does not need to maintain which tasks are currently worked on by each client.

    `process_request_tasks(self, client: src.instance.ClientInstance, n: int)`
    :

    `process_result(self, client, body)`
    :

    `resume_clients(self)`
    :

    `run(self)`
    :

    `send_health_update(self)`
    :   Send health update to the other server.

    `stop_clients(self)`
    :

    `tasks_remain(self)`
    :   Return True if tasks to execute remain.