node /home/pi/skyway-iot/skyway-signaling-gateway/app

node /home/pi/skyway-iot/skyway-siru-device/examples/metrics

```        
node /home/pi/skyway-iot/skyway-signaling-gateway/app

node /home/pi/skyway-iot/skyway-siru-device/examples/metrics
        
 gst-launch-1.0 v4l2src device=/dev/video0 ! \
  video/x-raw,width=640,height=480,framerate=30/1 ! \
  videoscale ! videorate ! videoconvert ! timeoverlay ! \
  omxh264enc target-bitrate=2000000 control-rate=variable ! \
  h264parse ! rtph264pay config-interval=1 pt=96 ! \
    udpsink host=127.0.0.1 port=5004 \
alsasrc device=plughw:0,0 ! \
  audioconvert ! queue ! \
  audioresample ! \
  audio/x-raw,channels=1,rate=16000 ! \
  opusenc bitrate=20000 ! \
    rtpopuspay ! udpsink host=127.0.0.1 port=5002 
```