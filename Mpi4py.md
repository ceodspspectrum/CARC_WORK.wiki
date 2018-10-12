# Introduction of MPI in python
Massage passing interface to communicate between processes running in different nodes and cores. 

Python uses the pickle module to represent it data for MPI purpose. It is done via building binary representations of objects to communicate (at sending processes), and restoring them back (at receiving processes). 
Works on standard MPI-2 C++ bindings

**Running the code in CRC Server**
` mpirun -n 4 python script.py`

MPI.Comm is the base class of communicators. The MPI.Intracomm and MPI.Intercomm classes are sublcasses of the MPI.Comm class. The MPI.Comm.Is_inter() method (and MPI.Comm.Is_intra()) can be used to obtain the communicator class. 

The two predefined intracommunicator instances are available: MPI.COMM_SELF and MPI.COMM_WORLD. 

`MPI.Comm.Get_size()` ::The number of processes in a communicator
`MPI.Comm.Get_rank() `:: the calling process rank 
`MPI.Comm.Get_group()`:: Used to retrieve the associated process group from a communicator 
`Support Set operations` ::` MPI.Group.Union()`, `MPI.Group.Intersect()` and `MPI.Group.Difference() `

`MPI.Comm.Create()` and `MPI.Comm.Create_group()` :: creation of new communicators from these groups
`MPI.Comm.Clone()`, `MPI.Comm.Dup()` and `MPI.Comm.Split()` methods, as well methods M`PI.Intracomm.Create_intercomm() `and` MPI.Intercomm.Merge()` :: New communicator instances

## Point-to-Point Communications
 Enables transmission of data between a pair of processes, one side sending, the other receiving.


## Blocking Communications
These functions block the caller until the data buffers involved in the communication can be safely reused by the application program.

`MPI.Comm.Send(), MPI.Comm.Recv() `and `MPI.Comm.Sendrecv() `methods of communicator objects provide support for blocking point-to-point communications within `MPI.Intracomm `and `MPI.Intercomm` instances. 
``` 
from mpi4py import MPI
comm = MPI.COMM_WORLD #Initialize the communication here
rank = comm.Get_rank() #Get to know which task is running
if rank == 0: #First task 
    data = {'a': 47, 'b': 3.14}
    comm.send(data, dest=1, tag=11) #Send this data to the second task
elif rank == 1: 
    data = comm.recv(source=0, tag=11) #Receive the data send via first task
```

## Nonblocking Communications

performance can be significantly increased by overlapping communication and computation. MPI allow the possible overlap of communication and computation. 

Consists of two operations :
 * posting functions, which begin the requested operation
 * test-for-completion functions, which allow to discover whether the requested operation has completed.

 Example : MPI.Comm.Isend() and MPI.Comm.Irecv() methods initiate send and receive operations, respectively.  These methods return a MPI.Request instance, uniquely identifying the started operation. Its completion can be managed using the MPI.Request.Test(), MPI.Request.Wait() and MPI.Request.Cancel() methods. 

```
from mpi4py import MPI

comm = MPI.COMM_WORLD
rank = comm.Get_rank()

if rank == 0:
    data = {'a': 47, 'b': 3.14}
    req = comm.isend(data, dest=1, tag=11) #Initiaze the send operation in the first task
    req.wait() 
elif rank == 1:
    req = comm.irecv(source=0, tag=11) #Look for data send from first task with given tag
    data = req.wait() 
```
.wait() signifies the operation is blocked until data is transmitted or received. 
## Persistent Communications

Often a communication with the same argument list is repeatedly executed within an inner loop. In such cases, communication can be further optimized by using persistent communication, a particular case of nonblocking communication allowing the reduction of the overhead between processes and communication controllers. 

`MPI.Comm.Send_init()` and `MPI.Comm.Recv_init()` methods create persistent requests for a send and receive operation, respectively. These methods return an instance of the `MPI.Prequest` class, a subclass of the `MPI.Request` class. The actual communication can be effectively started using the `MPI.Prequest.Start() `method, and its completion can be managed as previously described.

## Collective Communications

They allow the transmittal of data between multiple processes of a group simultaneously. The functions associated come in blocking versions only.

Global communication functions
* Broadcast data from one member to all members of a group.
`MPI.Comm.Bcast()`

* Gather data from all members to one member of a group.
`MPI.Comm.Gather()`, `MPI.Comm.Allgather()`

* Scatter data from one member to all members of a group.
`MPI.Comm.Scatter()`

`MPI.Comm.Alltoall()` ,`MPI.Comm.Alltoallw()` methods provide support for collective communications of memory buffers.

The lower-case variants `MPI.Comm.bcast()`, `MPI.Comm.scatter()`, `MPI.Comm.gather()`, `MPI.Comm.allgather() `and `MPI.Comm.alltoall()` can communicate general Python objects.  

 The vector variants (which can communicate different amounts of data to each process) `MPI.Comm.Scatterv()`, `MPI.Comm.Gatherv()`, `MPI.Comm.Allgatherv()`, `MPI.Comm.Alltoallv()` and` MPI.Comm.Alltoallw()` are also supported, they can only communicate objects exposing memory buffers.

Global reduction operations on memory buffers are accessible through the `MPI.Comm.Reduce()`, `MPI.Comm.Reduce_scatter`,` MPI.Comm.Allreduce()`, `MPI.Intracomm.Scan()` and `MPI.Intracomm.Exscan()` methods. The lower-case variants `MPI.Comm.reduce(), MPI.Comm.allreduce(), MPI.Intracomm.scan()` and `MPI.Intracomm.exscan() `

 ## ParaParallel Input/Outputllel Input/Output
all MPI input/output operations are performed through instances of the MPI.File class. File handles are obtained by calling the MPI.File.Open() method at all processes within a communicator and providing a file name and the intended access mode. After use, they must be closed by calling the MPI.File.Close() method. Files even can be deleted by calling method MPI.File.Delete().

After creation, files are typically associated with a per-process view. The view defines the current set of data visible and accessible from an open file as an ordered set of elementary datatypes. This data layout can be set and queried with the MPI.File.Set_view() and MPI.File.Get_view() methods respectively.

# Environmental Management
## Initialization and Exit

Module functions `MPI.Init()` or `MPI.Init_thread()` and `MPI.Finalize() `provide MPI initialization and finalization respectively. Module functions `MPI.Is_initialized()` and `MPI.Is_finalized()` provide the respective tests for initialization and finalization.
* The MPI.Get_processor_name() function can be used to access the processor name.
* The values of predefined attributes attached to the world communicator can be obtained by calling the MPI.Comm.Get_attr() 

> Source : https://mpi4py.readthedocs.io/en/stable/overview.html#parallel-input-output

# Now Some hands on
 ## Running Python scripts with MPI 


