run this script just anywhere...

```
import time
import json
import threading
import paho.mqtt.client as mqtt

# MQTT-Broker -------------
BROKER = "192.168.1.106"   # anpassen!
PORT = 1883
TOPIC = "open3e/cmnd"
mqtt_client = mqtt.Client()

#--------------------------
# hier die Jobs definieren!
#--------------------------
joblist = [
    # (interval/0.1s, addr, [did1, did2, ...])
    (100, 0x680, [256]),   # 10 sec
    (50, 0x680, [257, 258]),
    (30, 0x68c, [456, 567, 678]),
    (5, 0x6a1, [378]),    # 0,5 sec
    # ... soviele du willst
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