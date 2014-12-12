## Event-driven architecture

Polling should be eliminated from all interactions. The [host agent](NoHostAgentConcept) is replaced with simple sshd to enable streaming of the status information, similarly the web user interface will use sockets to fetch data from the controller. In the internal processing, tools like quartz jobs should very rarely if ever happen.