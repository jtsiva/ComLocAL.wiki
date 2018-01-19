**1/19/18**

Figured out the bug that was causing the program to hang. The fix was just to use a subproc call to hcitool which is less than ideal. I've decided to use the Twisted library to manage all of the network operations and for daemonization. I found a helpful tutorial at: http://krondo.com/an-introduction-to-asynchronous-programming-and-twisted/

Though one of my goals is to add design docs to the wiki, I will briefly cover what I am imagining for the code structure:

`
interface

-----------

 -------
| Com   |\
| Msg   | \
| Route |  -- daemon
| Conn  | /
 -------

 -----   ----   --   ---   ---  \
|Radio| |WiFi| |BT| |UWB| |LTE|  -- daemons
 -----   ----   --   ---   ---  /
`

Where each of the radios is a daemon that handles communication over the corresponding hardware. That would also handle ranging requests from the future Loc stack. The Radio object itself is an echo server and maybe a radio hw registry so that each new radio manager daemon tells the Radio object that it exists so that the upper levels of the stack know what is available.

**1/16/18**

Playing around with the idea of using this page as an ongoing project log.
