## Time for communication

The time for a communication cycle (request & response) does vary. It depends mainly on the current bus traffic and the length of the requested data. Since CAN is a multi-master system, the bus access got to get arbitrated, and the 0x680+ identifiers used with open3e are relatively low priority in a range 0 - 0x7ff.

In a system with VX3 and Vcal after 226104 DID request the following values for one communication cycle turned out:

* minimum: 2ms
* maximum: 140ms
* average: 8ms 

So usually communication does not take too long, but if you prefer to request some 'slow' values less frequently than others, you may do. I did a small python script for you where you can define groups of dids requested with a defined interval:

## The script

run this script just anywhere...

```
import time
import json
import threading
import paho.mqtt.client as mqtt

# MQTT-Broker -------------
BROKER = "192.168.1.106"   # adjust!
PORT = 1883
TOPIC = "open3e/cmnd"
mqtt_client = mqtt.Client()

#----------------------------------------
# define jobs and request intervals here
#----------------------------------------
joblist = [
    # (interval/0.1s, addr, [did1, did2, ...])
    (100, 0x680, [256]),   # 10 sec
    (50, 0x680, [257, 258]),
    (30, 0x68c, [456, 567, 678]),
    (5, 0x6a1, [378]),    # 0,5 sec
    # ... as much as you like
]

queue = []

def publish_thread_funct():
    while(True):
        if len(queue) > 0:
            addrlst = queue.pop(0)
            data = {"mode":"read","addr":addrlst[0],"data":addrlst[1]}    # replace "read" by "read-json" in case
            jstr = json.dumps(data, separators=(',',':'))
            mqtt_client.publish(TOPIC, jstr)
        time.sleep(0.02)  # max 50 pro sec

def main():
    counter = 0
    try:
        mqtt_client.connect(BROKER, PORT, 60)
        publish_thread = threading.Thread(target=publish_thread_funct, daemon=True)
        publish_thread.start()
        # the main loop ++++++++
        while(True):
            for intvl,addr,dids in joblist:
                if(counter % intvl == 0):
                    queue.append((addr,dids))
            counter += 1
            time.sleep(0.1)
    except Exception as e:
        print(e)
    finally:
        mqtt_client.disconnect()

if __name__ == "__main__":
    main()
```

to lower the resource consumption, you may replace `time.sleep(0.1)` at the end of the main loop by `time.sleep(1)`, that changes the unit/granularity of the request interval in the joblist to 1 second.

[diff_jobs_diff_intervals.py](https://github.com/user-attachments/files/25025670/diff_jobs_diff_intervals.py)
