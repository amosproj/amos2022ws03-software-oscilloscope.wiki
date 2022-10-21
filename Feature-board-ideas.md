21.10. Jens Wächtler, Leander Tolksdorf

We collected some ideas for features to add to the feature board.

## General

* Specification of the UDP datagrams containing
  * channel number
  * voltage
  * how to order datapoints? by time or index (...)?
* Specification of how packets are transferred
  * one/multiple data points per datagram?
  * one/multiple channels per UDP socket?

## Generator

* Connect to oscilloscope via ip address
* Send datagrams via UDP to oscilloscope
* Have static setting of curve, amplitude and frequency
* User can dynamically change settings

## Oscilloscope

* Receives datagrams via UDP sockets
* Has some way of determining the order of datapoints
* Web page to visualize data
  * Layout based on real oscilloscope
  * Render grid on canvas
  * Render datapoints on canvas
  * Options:
    * Selection of channels
    * Y-Position of channels
    * Sweep speed
    * Trigger on which channel, trigger levels, hysteresis (what does that mean?)