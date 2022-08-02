The following is a developer documentation.

# Table of Contents

* [abstract\_engine](#abstract_engine)
  * [AbstractEngine](#abstract_engine.AbstractEngine)
    * [\_\_init\_\_](#abstract_engine.AbstractEngine.__init__)
    * [creation\_attempt\_allowed](#abstract_engine.AbstractEngine.creation_attempt_allowed)
    * [create\_instance](#abstract_engine.AbstractEngine.create_instance)
    * [run\_instance](#abstract_engine.AbstractEngine.run_instance)
* [abstract\_task](#abstract_task)
  * [AbstractTask](#abstract_task.AbstractTask)
    * [Hardness](#abstract_task.AbstractTask.Hardness)
    * [group\_parameter\_titles](#abstract_task.AbstractTask.group_parameter_titles)
    * [group\_parameters](#abstract_task.AbstractTask.group_parameters)
    * [parameter\_titles](#abstract_task.AbstractTask.parameter_titles)
    * [parameters](#abstract_task.AbstractTask.parameters)
    * [result\_titles](#abstract_task.AbstractTask.result_titles)
    * [\_\_repr\_\_](#abstract_task.AbstractTask.__repr__)
* [client](#client)
  * [Client](#client.Client)
    * [\_\_init\_\_](#client.Client.__init__)
    * [message\_to\_servers](#client.Client.message_to_servers)
    * [apply\_domino\_effect](#client.Client.apply_domino_effect)
    * [request\_tasks](#client.Client.request_tasks)
* [constants](#constants)
  * [Constants](#constants.Constants)
* [instance](#instance)
  * [Instance](#instance.Instance)
    * [\_\_init\_\_](#instance.Instance.__init__)
    * [create](#instance.Instance.create)
    * [is\_healthy](#instance.Instance.is_healthy)
  * [ClientInstance](#instance.ClientInstance)
    * [\_\_init\_\_](#instance.ClientInstance.__init__)
    * [connect](#instance.ClientInstance.connect)
  * [BackupServerInstance](#instance.BackupServerInstance)
    * [\_\_init\_\_](#instance.BackupServerInstance.__init__)
  * [PrimaryServerInstance](#instance.PrimaryServerInstance)
* [run\_backup](#run_backup)
* [server](#server)
  * [Server](#server.Server)
    * [\_\_init\_\_](#server.Server.__init__)
    * [tasks\_remain](#server.Server.tasks_remain)
    * [is\_hard](#server.Server.is_hard)
    * [print\_results](#server.Server.print_results)
    * [assume\_backup\_role](#server.Server.assume_backup_role)
    * [assume\_primary\_role](#server.Server.assume_primary_role)
    * [send\_health\_update](#server.Server.send_health_update)
    * [messages\_waiting](#server.Server.messages_waiting)
    * [forward\_message](#server.Server.forward_message)
    * [process\_report\_hard\_task](#server.Server.process_report_hard_task)
    * [process\_client\_terminated](#server.Server.process_client_terminated)
    * [handle\_messages](#server.Server.handle_messages)
* [util](#util)
  * [get\_guest\_qs](#util.get_guest_qs)
  * [handle\_exception](#util.handle_exception)
  * [filter\_indices](#util.filter_indices)
  * [list2str](#util.list2str)
  * [set2str](#util.set2str)
  * [all\_lt](#util.all_lt)
  * [all\_le](#util.all_le)
  * [filter\_out](#util.filter_out)
  * [tuple\_to\_csv](#util.tuple_to_csv)
* Engines
  * [local](#local)
    * [LocalEngine](#local.LocalEngine)
      * [TIME\_BETWEEN\_INSTANCES](#local.LocalEngine.TIME_BETWEEN_INSTANCES)
      * [\_\_init\_\_](#local.LocalEngine.__init__)
  * GCE
    * [engine](#engine)
      * [GCE](#engine.GCE)
        * [create\_instance\_raw](#engine.GCE.create_instance_raw)
        * [kill\_instance](#engine.GCE.kill_instance)
        * [ip\_from\_name\_](#engine.GCE.ip_from_name_)
* [bnb](#bnb)
* [instance](#instance)
  * [Instance](#instance.Instance)
    * [\_\_init\_\_](#instance.Instance.__init__)
    * [create](#instance.Instance.create)
    * [is\_healthy](#instance.Instance.is_healthy)
  * [ClientInstance](#instance.ClientInstance)
    * [\_\_init\_\_](#instance.ClientInstance.__init__)
    * [connect](#instance.ClientInstance.connect)
  * [BackupServerInstance](#instance.BackupServerInstance)
    * [\_\_init\_\_](#instance.BackupServerInstance.__init__)
  * [PrimaryServerInstance](#instance.PrimaryServerInstance)
* [run\_client](#run_client)
* [run\_server](#run_server)
* [task](#task)

<a id="abstract_engine"></a>

# abstract\_engine

<a id="abstract_engine.AbstractEngine"></a>

## AbstractEngine Objects

```python
class AbstractEngine()
```

Parent for engines other than the local machine. We assume that the engine supports machine images. The children should implement two methods: `create_instance` returning the name and the internal IP address of the new instance, `kill_instance` killing the instance with the given name and `creation_frequency_limit` returning the number of seconds that needs to pass between two instance creations.

<a id="abstract_engine.AbstractEngine.__init__"></a>

#### \_\_init\_\_

```python
def __init__(config)
```

`config` should have the following keys:

`prefix` - the prefix used for the names of instances
`project` - the name of the project on the cloud
`zone` - the name of the zone on the cloud
`server_image` - the name of the machine image for a server
`client_image` - the name of the machine image for a server
`root_folder` - the path to the root folder, e.g. ~/ExpoCloud/
`project_folder` - dotted path to run_server.py and run_client.py.

<a id="abstract_engine.AbstractEngine.creation_attempt_allowed"></a>

#### creation\_attempt\_allowed

```python
def creation_attempt_allowed()
```

Makes sure that instance creation attempts are performed with exponentially increasing delays.

<a id="abstract_engine.AbstractEngine.create_instance"></a>

#### create\_instance

```python
def create_instance(name, type)
```

Create the instance of the given type.

<a id="abstract_engine.AbstractEngine.run_instance"></a>

#### run\_instance

```python
def run_instance(name, ip, type, server_port, max_cpus=None)
```

Create and run the instance of the given type.

<a id="abstract_task"></a>

# abstract\_task

<a id="abstract_task.AbstractTask"></a>

## AbstractTask Objects

```python
class AbstractTask()
```

This is a parent class for Task classes. A Task class's __init__ call it's superclass's __init__ at the end. Each task should have a set self.timeout.

<a id="abstract_task.AbstractTask.Hardness"></a>

## Hardness Objects

```python
class Hardness()
```

Each Task object has `self.hardness`, which is an instance of the Hardness class. It's instantiation depends on the existence of hardness_parameters() method in Task. 

The AbstractTask.Hardness class provides default comparators. A Task class can overwrite these comparators or anyother method of AbstractTask.Hardness by subclassing it's own Hardness class from AbstractTask.Hardness.

<a id="abstract_task.AbstractTask.Hardness.__lt__"></a>

#### \_\_lt\_\_

```python
def __lt__(other)
```

Returns true if this task is strictly easier than the `other` task.
The following implementation relies on the existence of the hardness_parameters() function.

<a id="abstract_task.AbstractTask.Hardness.__le__"></a>

#### \_\_le\_\_

```python
def __le__(other)
```

Returns true if this task is easier than or of the same hardness as the `other` task.
The following implementation relies on the existence of the hardness_parameters() function.

<a id="abstract_task.AbstractTask.group_parameter_titles"></a>

#### group\_parameter\_titles

```python
def group_parameter_titles()
```

Returns the tuples of titles of columns for parameters that determine groups for counting the number of non-hard instances.

<a id="abstract_task.AbstractTask.group_parameters"></a>

#### group\_parameters

```python
def group_parameters()
```

Returns the parameters that determine groups for counting the number of non-hard instances. This method should not be overrided.

<a id="abstract_task.AbstractTask.parameter_titles"></a>

#### parameter\_titles

```python
def parameter_titles()
```

Returns the tuples of titles of columns for parameters for formatted output.
Global id and id per parameter setting are included by default and should not appear here.

<a id="abstract_task.AbstractTask.parameters"></a>

#### parameters

```python
def parameters()
```

Returns the tuple of parameters. These parameters are used by the server:
1. To determine the instance number for each parameter setting.
2. To provide formatted output.
Global id and id per parameter setting are included by default and should not appear here.

<a id="abstract_task.AbstractTask.result_titles"></a>

#### result\_titles

```python
def result_titles()
```

Returns the tuples of titles of columns for results for formatted output.

<a id="abstract_task.AbstractTask.__repr__"></a>

#### \_\_repr\_\_

```python
def __repr__()
```

For easy printing of containers of tasks.

<a id="client"></a>

# client

<a id="client.Client"></a>

## Client Objects

```python
class Client()
```

The main client class.

<a id="client.Client.__init__"></a>

#### \_\_init\_\_

```python
def __init__()
```

Perform handshake with the server and create the queues:
self.bye_q - to inform the server when this client is done.
self.request_tasks_q - to request tasks from the server.
self.grant_tasks_q - to receive tasks from the server.

<a id="client.Client.message_to_servers"></a>

#### message\_to\_servers

```python
def message_to_servers(type, body)
```

Send message to both primary and backup servers.

<a id="client.Client.apply_domino_effect"></a>

#### apply\_domino\_effect

```python
def apply_domino_effect(hard)
```

1. Kills the workers that execute tasks harder than `hard`.
2. Removes tasks harder than `hard` from self.tasks.

<a id="client.Client.request_tasks"></a>

#### request\_tasks

```python
def request_tasks(n: int)
```

Request n tasks from the server.

<a id="constants"></a>

# constants

<a id="constants.Constants"></a>

## Constants Objects

```python
class Constants()
```

The constants used throughout the framework. All times are in seconds.

<a id="instance"></a>

# instance

<a id="instance.Instance"></a>

## Instance Objects

```python
class Instance()
```

<a id="instance.Instance.__init__"></a>

#### \_\_init\_\_

```python
def __init__(role, engine)
```

Objects of this class represent instances.
`role` - either InstanceRole.CLIENT or InstanceRole.BACKUP_SERVER.
`engine` - an instance of either AbstractEngine's subclass or LocalEngine.

<a id="instance.Instance.create"></a>

#### create

```python
def create()
```

Create the instance

<a id="instance.Instance.is_healthy"></a>

#### is\_healthy

```python
def is_healthy(tasks_remain: bool)
```

`task remain` - a Boolean indicating whether there are still tasks remaining.
Returns true if the instance is healthy, i.e. either:
- The instance has no IP address (so that no real instance had been created) and there are task remaining.
- The instance has an IP address, but is not active (i.e. has not shaken hands with the primary server). For client instance, we also require that there still be tasks remaining as indicated. For all types of instances, INSTANCE_MAX_NON_ACTIVE_TIME has not passed since its creation.
- It is active and HEALTH_UPDATE_LIMIT has not passed since last health 
  update.

<a id="instance.ClientInstance"></a>

## ClientInstance Objects

```python
class ClientInstance(Instance)
```

<a id="instance.ClientInstance.__init__"></a>

#### \_\_init\_\_

```python
def __init__(engine, tasks_from_failed)
```

Objects of this class represent clients. 
`engine` - an instance of either AbstractEngine's subclass or LocalEngine.
`tasks_from_failed` - the list to which the tasks assigned to this client are to be appended should this client fail.

<a id="instance.ClientInstance.connect"></a>

#### connect

```python
def connect(server_role: str)
```

Connect to the appropriate queues

<a id="instance.BackupServerInstance"></a>

## BackupServerInstance Objects

```python
class BackupServerInstance(Instance)
```

Objects of this class represent backup servers.

<a id="instance.BackupServerInstance.__init__"></a>

#### \_\_init\_\_

```python
def __init__(engine)
```

`engine` - an instance of either AbstractEngine's subclass or LocalEngine.

<a id="instance.PrimaryServerInstance"></a>

## PrimaryServerInstance Objects

```python
class PrimaryServerInstance()
```

In backup server, an object of this class represents the primary server. Note that this class does not inherit from `Instance`.

<a id="run_backup"></a>

# run\_backup

<a id="server"></a>

# server

<a id="server.Server"></a>

## Server Objects

```python
class Server()
```

An instance of this class is either a primary or a backup server.

<a id="server.Server.__init__"></a>

#### \_\_init\_\_

```python
def __init__(tasks,
             engine,
             backup,
             max_clients=None,
             max_cpus_per_client=None,
             min_group_size=0)
```

Note that this constructor is only ever involked for building the first primary server.
`backup` - whether a backup server should be used.
`min_group_size` - minimal size of group defined by the Task's `group_parameter_titles` method.

<a id="server.Server.tasks_remain"></a>

#### tasks\_remain

```python
def tasks_remain()
```

Return True if tasks to execute remain.

<a id="server.Server.is_hard"></a>

#### is\_hard

```python
def is_hard(hardness)
```

Check whether `hardness` is hard.

<a id="server.Server.print_results"></a>

#### print\_results

```python
def print_results()
```

Restore the original order of tasks and print results.

<a id="server.Server.assume_backup_role"></a>

#### assume\_backup\_role

```python
def assume_backup_role()
```

This method is called after unpickling the primary server object, so as to convert it to a backup server one.

<a id="server.Server.assume_primary_role"></a>

#### assume\_primary\_role

```python
def assume_primary_role()
```

Assume the role of the primary server. This is called when primary server failure is detected.

<a id="server.Server.send_health_update"></a>

#### send\_health\_update

```python
def send_health_update()
```

Send health update to the other server.

<a id="server.Server.messages_waiting"></a>

#### messages\_waiting

```python
def messages_waiting(instance)
```

Checks whether a message from `instance` can be read.
If intance is invalid or is not active, return False.
If there is no message in the inbound queue from the `instance`, return False. Otherwise return True, unless it is the backup server, `instance` is a client and there is no stored message id for this client.

<a id="server.Server.forward_message"></a>

#### forward\_message

```python
def forward_message(instance, message_id, type, body)
```

Forward messages from clients except health updates to backup server.

<a id="server.Server.process_report_hard_task"></a>

#### process\_report\_hard\_task

```python
def process_report_hard_task(_client, task_id)
```

Handle the overdue task:
1. After checking again that the task is minimally hard, add the task to self.min_hard.
2. Send this task to all clients for application of domino effect. Note: this is suboptimal as far as network capacity is concerned, but simplifies the server, which does not need to maintain which tasks are currently worked on by each client.

<a id="server.Server.process_client_terminated"></a>

#### process\_client\_terminated

```python
def process_client_terminated(_instance, client_name)
```

Process client failure reported by the primary server.

<a id="server.Server.handle_messages"></a>

#### handle\_messages

```python
def handle_messages()
```

Handle messages from instances.

<a id="util"></a>

# util

<a id="util.get_guest_qs"></a>

#### get\_guest\_qs

```python
def get_guest_qs(ip, port, q_names)
```

Get queues owned by another instance. The caller should handle the exceptions.

<a id="util.handle_exception"></a>

#### handle\_exception

```python
def handle_exception(e: Exception,
                     msg: str,
                     exit_flag: bool = True,
                     to_primary_q=None)
```

Print the custom error message and the exception and exit unless exit_flag==False.

<a id="util.filter_indices"></a>

#### filter\_indices

```python
def filter_indices(arr, cond)
```

Filter elements of arr, so only indices satisfying the predicate `cond` remain.

<a id="util.list2str"></a>

#### list2str

```python
def list2str(assignment, sep=';')
```

Convert list to str using `sep` as separator

<a id="util.set2str"></a>

#### set2str

```python
def set2str(s, sep=';')
```

Convert set to string using `sep` as separator. The elements are sorted.

<a id="util.all_lt"></a>

#### all\_lt

```python
def all_lt(t1, t2)
```

Returns True if t1 and t2 are of same length and all elements of t1 are strictly smaller than the corresponding elements of t2.

<a id="util.all_le"></a>

#### all\_le

```python
def all_le(t1, t2)
```

Returns True if t1 and t2 are of same length and all elements of t1 are smaller or equal to the corresponding elements of t2.

<a id="util.filter_out"></a>

#### filter\_out

```python
def filter_out(t1: Tuple, t2: Tuple)
```

Returns the tuple of elements in t1 that are not in t2.

<a id="util.tuple_to_csv"></a>

#### tuple\_to\_csv

```python
def tuple_to_csv(t)
```

Return comma-separated values based on tuple.

<a id="local"></a>

# local

<a id="local.LocalEngine"></a>

## LocalEngine Objects

```python
class LocalEngine()
```

<a id="local.LocalEngine.TIME_BETWEEN_INSTANCES"></a>

#### TIME\_BETWEEN\_INSTANCES

The engine representing the local machine.

<a id="local.LocalEngine.__init__"></a>

#### \_\_init\_\_

```python
def __init__(project_folder)
```

project_folder should be in dot notation, e.g. 'examples.asp'

<a id="engine"></a>

# engine

<a id="engine.GCE"></a>

## GCE Objects

```python
class GCE(AbstractEngine)
```

The google compute engine.

<a id="engine.GCE.create_instance_raw"></a>

#### create\_instance\_raw

```python
def create_instance_raw(name, image)
```

Creates a new instance based on the image with the given name. If successful, returns the name and internal ip of the new instance, which is formed from the `prefix` and the current timestamp. Otherwise, returns `None`.

<a id="engine.GCE.kill_instance"></a>

#### kill\_instance

```python
def kill_instance(name)
```

Kills the specified instance.

<a id="engine.GCE.ip_from_name_"></a>

#### ip\_from\_name\_

```python
def ip_from_name_(name)
```

Return the instance's internal IP based on it's name.
This method should not be invoked directly. Rather, the users of this class should invoke the `create_instance` method.

<a id="bnb"></a>

# bnb

<a id="instance"></a>

# instance

<a id="instance.Instance"></a>

## Instance Objects

```python
class Instance()
```

<a id="instance.Instance.__init__"></a>

#### \_\_init\_\_

```python
def __init__(role, engine)
```

Objects of this class represent instances.
`role` - either InstanceRole.CLIENT or InstanceRole.BACKUP_SERVER.
`engine` - an instance of either AbstractEngine's subclass or LocalEngine.

<a id="instance.Instance.create"></a>

#### create

```python
def create()
```

Create the instance

<a id="instance.Instance.is_healthy"></a>

#### is\_healthy

```python
def is_healthy(tasks_remain: bool)
```

`task remain` - a Boolean indicating whether there are still tasks remaining.
Returns true if the instance is healthy, i.e. either:
- The instance has no IP address (so that no real instance had been created) and there are task remaining.
- The instance has an IP address, but is not active (i.e. has not shaken hands with the primary server). For client instance, we also require that there still be tasks remaining as indicated. For all types of instances, INSTANCE_MAX_NON_ACTIVE_TIME has not passed since its creation.
- It is active and HEALTH_UPDATE_LIMIT has not passed since last health 
  update.

<a id="instance.ClientInstance"></a>

## ClientInstance Objects

```python
class ClientInstance(Instance)
```

<a id="instance.ClientInstance.__init__"></a>

#### \_\_init\_\_

```python
def __init__(engine, tasks_from_failed)
```

Objects of this class represent clients. 
`engine` - an instance of either AbstractEngine's subclass or LocalEngine.
`tasks_from_failed` - the list to which the tasks assigned to this client are to be appended should this client fail.

<a id="instance.ClientInstance.connect"></a>

#### connect

```python
def connect(server_role: str)
```

Connect to the appropriate queues

<a id="instance.BackupServerInstance"></a>

## BackupServerInstance Objects

```python
class BackupServerInstance(Instance)
```

Objects of this class represent backup servers.

<a id="instance.BackupServerInstance.__init__"></a>

#### \_\_init\_\_

```python
def __init__(engine)
```

`engine` - an instance of either AbstractEngine's subclass or LocalEngine.

<a id="instance.PrimaryServerInstance"></a>

## PrimaryServerInstance Objects

```python
class PrimaryServerInstance()
```

In backup server, an object of this class represents the primary server. Note that this class does not inherit from `Instance`.

<a id="run_client"></a>

# run\_client

<a id="run_server"></a>

# run\_server

<a id="task"></a>

# task

