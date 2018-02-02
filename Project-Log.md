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
