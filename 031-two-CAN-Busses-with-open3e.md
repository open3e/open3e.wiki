If you have two CAN busses eg. can0 for Vitocal and can1 for Vitodens, you need to operate two instances of open3e (requires only a single installation!). To do so 
* make 2 working directories eg. `~/o3evcal` and `~/o3evdens`
* run depictSystem for both systems, eg. `~/o3evcal $ depictSystem -c can0` and `~/o3evdens $ depictSystem -c can1`
* run 2 instances of open3e with different mqtt main topics eg. <br> `~/o3evcal $ open3e --can can0 --mqtt <ip>:1883:open3e/vcal --listen open3e/vcal/cmnd` and  <br> `~/o3evdens $ open3e --can can1 --mqtt <ip>:1883:open3e/vdens --listen open3e/vdens/cmnd`

et voilà :-)

If you're using ioBroker, use two instances of the ioBroker Adapter '[e3oncan](https://github.com/MyHomeMyData/ioBroker.e3oncan)' instead of dealing with open3e.

hint: to make sure Vcal is always on can0 and Vdens is always on can1, ideally use udev to get a fix mapping. see [here](https://github.com/open3e/open3e/blob/00e76f839dc1d8bcc2a311035a137ded7148d4e9/bestPractices/USB%20Adapter%20and%20udev.md#usb-adapter-automatisch-starten-und-konfigurieren-mit-udev-regeln)
