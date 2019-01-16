1. Follow instruction here to setup object_detection lib: https://github.com/tensorflow/models/blob/master/research/object_detection/g3doc/installation.md

2. Setup Redis
* $ wget http://download.redis.io/redis-stable.tar.gz
* $ tar xvzf redis-stable.tar.gz
* $ cd redis-stable
* $ make
* $ sudo make install

3. Start Redis
* $ redis-server

4. Start server:
* $ cd ImageAnalysisAds.WebAPI
* $ python3 server.py
The webservice will be running on 5002 port by default

5. Test with curl:
* $ cd ImageAnalysisAds.WebAPI
* $ curl -X POST -F image=@test.jpg http://localhost:5002/imageads/v1.0/images/predict

**Result should be:**
{
  "predictions": {
    "detection_box": "[0.37697646 0.25165397 0.9848136  0.899767  ]", 
    "detection_classes": "cups", 
    "detection_scores": "0.9819971"
  }, 
  "success": true
}
**From server side:**
image id: cec61d87-f916-46f6-b2d8-c93125d64df6
output: b'{"detection_classes": "cups", "detection_scores": "0.6152561", "detection_box": "[0.18463501 0.1380111  0.95551455 0.76022416]"}'
127.0.0.1 - - [25/Dec/2018 14:40:15] "POST /predict HTTP/1.1" 200 -

6. Start server 2 for overlaying:
* $ cd ImageAnalysisAds.WebAPI
* $ python3 server2.py
The webservice will be running on 5003 port by default

7. Test with curl for overlaying:
* $ cd ImageAnalysisAds.WebAPI
* $ curl -i -H "Content-Type: application/json" -X POST -d '{"image":"cup.jpg", "label": "cup-label.jpg","result":"result.jpg"}' http://localhost:5002/imageads/v1.0/images/overlay

For Windows, it needs to escape the double quote:
* curl -i -H "Content-Type: application/json" -X POST -d "{\\"image\\":\\"cup.jpg\\", \\"label\\": \\"cup-label.jpg\\",\\"result\\":\\"result.jpg\\"}" http://localhost:5002/imageads/v1.0/images/overlay

From 'resource' folder to get labels
* curl -i -H "Content-Type: application/json" -X POST -d "{\\"image\\":\\"cup.jpg\\", \\"label\\": \\"..\\resouces\\cup-label.jpg\\",\\"result\\":\\"..\\resouces\\result.jpg\\"}" http://localhost:5002/imageads/v1.0/images/overlay


