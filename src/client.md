Module ExpoCloud.src.client
===========================

Classes
-------

`Client()`
:   The main client class.
    
    Perform handshake with the server and create the queues:
    self.bye_q - to inform the server when this client is done.
    self.request_tasks_q - to request tasks from the server.
    self.grant_tasks_q - to receive tasks from the server.

    ### Methods

    `apply_domino_effect(self, hard)`
    :   1. Kills the workers that execute tasks harder than `hard`.
        2. Removes tasks harder than `hard` from self.tasks.

    `collect_done(self)`
    :

    `event_to_servers(self, descr, worker=None, task=None)`
    :

    `health_update(self)`
    :

    `kill_overdue(self)`
    :

    `message_to_servers(self, type, body)`
    :   Send message to both primary and backup servers.

    `occupy_workers(self)`
    :

    `process_grant_tasks(self, tasks)`
    :

    `process_messages(self)`
    :

    `process_no_further_tasks(self, _body)`
    :

    `process_resume(self, _body)`
    :

    `process_stop(self, _body)`
    :

    `process_swap_queues(self, _body)`
    :

    `process_worker_done(self, worker, result)`
    :

    `process_worker_messages(self)`
    :

    `process_worker_started(self, worker, _body)`
    :

    `process_workers(self)`
    :

    `request_tasks(self, n: int)`
    :   Request n tasks from the server.

    `run(self)`
    :

`Worker(id, task, queue)`
:   Process objects represent activity that is run in a separate process
    
    The class is analogous to `threading.Thread`

    ### Ancestors (in MRO)

    * multiprocessing.context.Process
    * multiprocessing.process.BaseProcess

    ### Methods

    `my_kill(self)`
    :

    `run(self)`
    :   Method to be run in sub-process; can be overridden in sub-class