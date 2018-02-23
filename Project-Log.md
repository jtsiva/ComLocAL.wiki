**2/23/18**

Still some crazy awful lag in communication. It should not take minutes to send 1000 packets back and forth. Created an issue to track...

Going to stop playing with Crochet because it looks like I won't need that for the foreseeable future. Instead, I'm aiming at a multihop video streaming application to demo that will not rely on Dronology code.

**2/16/18**

Perspective Broker implementation has been completed up through the interface. Writing unit tests for everything. I realized (with the help of coverage.py) that I'm missing a chunk of the Com module so I need to fix that.

Meeting with SBFD was enlightening because it appears that the first use case for ComLocAL is multi-hop video/image streaming.

Picking up another project that will, hopefully, fit in nicely with the rest of this work.

**2/12/18**

It turns out that UDP communication internally is unreliable, and after looking at my code, I realized that I was trying to force my protocol based on UDP to behave like all of the examples based on TCP. I have now start re-implementing things with Perspective Broker over TCP. This allows remote procedure calls very smoothly. After re-implementing RadioManager, WiFiManager, and starting on the Com module, I have reduced the amount of code needed as well as the complexity of it. To help make sure all the pieces are working as they should, I have also started unit testing with trial. Yes, this is all taking much longer than I thought it would, but at least I'm more confident about this approach.

I had a meeting with the Dronology group and I have an idea about how to integrate ComLocAL. Essentially, I need to replace some calls to dronekit-python that carry out the connection operations, sending, and receiving. The only changes that the Dronology group needs to make is to use the mavlink/dronekit libraries to construct the strings that need to be sent which can then be passed to my software.

I have been putting a disproportionate amount of work into programming these last two weeks, so I'm going to try to put a little more work into reading literature and constructing the framework for a paper this week.


**2/2/18**

The Com stack is complete and I was able to implement a half-asynchronous interface by utilizing another library called Crochet. What this does is that it allows me to run the Twisted event loop in the background and allow users of the interface to make synchronous writes. Reads, write results, and command results are all still asynchronous with user-provided callback methods. Some preliminary testing using a ping pong sort of program shows that everything works (and helped me shake out some more bugs), but it takes a really long time to send 1000 packets. I'm looking into using deferreds and threads to let the internal Com stack operations run while the datagramReceived function can return quickly. I have not tested this yet. I am behind where I thought I would be at this point, but my plan of attack is the following:

Finish up testing WiFi UDP -> implement connection-based communication with WiFi and BT -> implement broadcast BT

**1/26/18**

The transition to Twisted is going fairly well. Thus far, I have set up a RadioManager, which is used for registering new radios to be made available to upper levels, a WiFiManager which carries out the UDP communication, and I have started work on the rest of the network stack. My approach right now is to design CL, RL, and ML without touching Twisted; rather, the Com container/module will register callbacks to handle reads and writes from the stack to the actual Twisted reads and writes. I'm trying to focus on each layer providing functionality which could then be used by the Com module to make higher level decisions (how often to ping, which entries in the network graph are too old to rely upon, etc.). Also, I'm playing around with networkx to represent the network in the RL which is nice because then I can split up the graph based on which links I want to use (only WiFi, for instance) and use the built-in shortest path algorithms.

**1/19/18**

Figured out the bug that was causing the program to hang. The fix was just to use a subproc call to hcitool, which is less than ideal. I've decided to use the Twisted library to manage all of the network operations and for daemonization. I found a helpful tutorial at: http://krondo.com/an-introduction-to-asynchronous-programming-and-twisted/

Though one of my goals is to add design docs to the wiki, I will briefly cover what I am imagining for the code structure:

| interface |

`--------------`

`| Com   |\`

`| Msg   | \`

`| Route |  -- daemon`

`| Conn  | /`

`------------------------------`

`|Radio| |WiFi| |BT| |UWB| |LTE|  -- daemons`

Where each of the radios is a daemon that handles communication over the corresponding hardware. They would also handle ranging requests from the future Loc stack. The Radio object itself is an echo server and maybe a radio hw registry so that each new radio manager daemon tells the Radio object that it exists so that the upper levels of the stack know what is available.

**1/16/18**

Playing around with the idea of using this page as an ongoing project log.
