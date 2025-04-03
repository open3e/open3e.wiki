If you have two CAN busses eg. can0 for Vitocal and can1 for Vitodens, you need to operate two instances of open3e. To do so 
* make 2 working directories eg. `~/o3evcal` and `~/o3evdens`
* run depictSystem for both systems, eg. `~/o3evcal $ depictSystem -c can0` and `~/o3evdens $ depictSystem -c can1`
* run 2 instances of open3e with different mqtt main topics eg. <br> `~/o3evcal $ open3e --can can0 --mqtt <ip>:1883:open3e/vcal --listen open3e/vcal/cmnd` and  <br> `~/o3evdens $ open3e --can can1 --mqtt <ip>:1883:open3e/vdens --listen open3e/vdens/cmnd`

et voilà :-)

If you're using ioBroker, use two instances of the ioBroker Adapter 'e3oncan' instead of dealing with open3e.
  