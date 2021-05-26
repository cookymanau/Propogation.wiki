PropoPlot requires that you use either WSJT-X or JTDX attached to either your radio or to an internet based SDR or a RCForb radio.  Any noise source, as long as you can route it through your sound card.

For the purposes of this, timing is not that important, as long as JTDX or WSJT can decode the signals.

You MUST set a UDP port in WSJT-X or JTDX.  The UDP port is the address that thes programs use to send data out into the wild where we can decode them.


## WSJT-X
WSJT-X - File \ Settings \ Reporting \ UDP Server.  Set the IP address to your local PC and the UDP Server Port Number to something like 2237 or 2238.. It doesnt matter too much.  Put a tick in the three checkboxes.  

## JTDX
JTDX  - File \ Settings \ Reporting \ Primary UDP Server.  Set the IP address to your PC's IP address.  Set the UDP Server port number to 2237, or 2238.. and put a tick in the three checkboxes.

When you start PropoPlot, choose that UDP port selected in WSJT-X/JTDX from the drop down selector or just type it into the UDP Port edit box if its not in the drop down box.

The UDP port is NOT remembered between sessions.  So choose a number already in the drop down if you can.

If you are using two WSJT clients at the same time...choose different UDP ports!
