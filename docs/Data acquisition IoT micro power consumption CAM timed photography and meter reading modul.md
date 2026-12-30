<https://zhuanlan.zhihu.com/p/2045871452369466917>
## Image Upload Service - API HTTP Docking Document
| Service Name: | [DAQ-IOT CAM Upload Server](https://zhida.zhihu.com/search?content_id=276214398&content_type=Article&match_order=1&q=DAQ-IOT+CAM+Upload+Server&zhida_source=entity) |
| --- | --- |
| Document version: | v1.0 |
| Update Date | 2026-06-03 |
| Technology stack: | Python 3 · FastAPI · [Uvicorn](https://zhida.zhihu.com/search?content_id=276214398&content_type=Article&match_order=1&q=Uvicorn&zhida_source=entity) |
### catalogue
1. Environmental dependency
2. Startup method
3. Storage method for receiving files
4. Interface Description
5. Data transmission format
6. Call Example
7. Precautions
### 1. Environmental dependence
Before running the service, please ensure that the following Python dependency packages (see requirements. txt) are installed:
fastapi>=0.110.0
uvicorn>=0.27.0
**Installation command:**
pip install -r requirements.txt
### 2. Startup method
### 2.1 Basic Startup
python camapp.py
The service will start with default parameters:
| parameter | default value | Explanation |
| --- | --- | --- |
| --host | 0.0.0.0 | Listening address (bind all network cards) |
| --port | 8000 | listening port |
| --data-dir | ./data | Image file storage root directory |
### 2.2 Custom Parameter Startup
#Specify port 8100 and data directory as/opt/camdata
python camapp.py --port 8100 --data-dir /opt/camdata
#Only bind the local loopback address (not exposed to the public)
python camapp.py --host 127.0.0.1 --port 8000
### 2.3 Continuous backend operation (optional)
**Linux / macOS：**
nohup python camapp.py --port 8100 --data-dir ./data > camapp.log 2>&1 &
**Windows（PowerShell）：**
Start-Process python -ArgumentList "camapp.py --port 8100" -WindowStyle Hidden
### 3. Storage method for receiving files
### 3.1 Directory Structure
Upload images by **Asset Number（[assetcode](https://zhida.zhihu.com/search?content_id=276214398&content_type=Article&match_order=1&q=assetcode&zhida_source=entity)）** Store in separate directories, with file names **Upload timestamp** Naming, fixed format as. jpg:
<data-dir>/
└── <assetcode>/
├── 20260603101530.jpg
├── 20260603101622.jpg
└── ...
**Example (data dir is)** ./data**， Assetcode is** CAM001**）：**
./data/
└── CAM001/
├── 20260603101530.jpg
└── 20260603102015.jpg
### 3.2 File Naming Rules
| element | rule |
| --- | --- |
| Format | YYYYmmddHHMMSS.jpg |
| example | 20260603101530.jpg |
| time zone | Server local time |
### 3.3 Static file access
After uploading, the image can be accessed directly through HTTP (static resources have been automatically mounted):
Http://<Server IP>:<Port>/data/<assetcode>/<filename>
**Example:**
[http://192.168.1.100:8100/data/CAM001/20260603101530.jpg](https://link.zhihu.com/?target=http%3A//192.168.1.100%3A8100/data/CAM001/20260603101530.jpg)
### 4. Interface Description
### 4.1 Health check ups
| project | Content |
| --- | --- |
| path | GET /about |
| Explanation | Check if the service is running properly and return the current time of the server |
| Authentication | None |
**Response example:**
{
"code": 0,
"msg": "ok",
"data": {
"server\_time": "2026-06-03 10:15:30",
"status": "running"
}
}
### 4.2 Image Upload
| project | Content |
| --- | --- |
| path | POST /bytes/{assetcode} |
| Explanation | Upload the original JPEG image byte stream and save it to disk |
| Authentication | None |
| Content-Type | Application/octet stream (raw binary stream) |
**Path parameters:**
| parameter name | type | Required | Explanation |
| --- | --- | --- | --- |
| assetcode | string | ✅ | Equipment or asset number, used for cataloging storage, cannot contain/or\ |
**Request body:**
* Original JPEG binary data（**No** multipart/form-data，**No** base64）
* Cannot be empty
**Successful response (HTTP 200):**
{
"code": 0,
"msg": "ok",
"data": {
"url": "/data/CAM001/20260603101530.jpg",
"at": "2026-06-03 10:15:30",
"size": 204800
}
}
| field | type | Explanation |
| --- | --- | --- |
| code | int | 0=success, non-zero=failure |
| msg | string | Result Description |
| data.url | string | Image relative access path |
| data.at | string | Server reception time (format: YYYY-MM-DD HH: MM: SS) |
| data.size | int | Number of bytes received |
**Failed response (HTTP 200, non-zero code):**
{
"code": 400,
"msg": "Invalid assetcode",
"data": null
}
**Common error codes:**
| code | Explanation |
| --- | --- |
| 400 | Request parameters are illegal (assetcode contains illegal characters, request body is empty, etc.) |
| 500 | Internal server error (disk write failure, etc.) |
⚠️ **Attention**Regardless of success or failure, the HTTP status code returns 200. Please make sure to determine the business result through the code field in the response body.
### 5. Data transmission format
### 5.1 Request Format
POST /bytes/CAM001 HTTP/1.1
Host: 192.168.1.100:8100
Content-Type: application/octet-stream
Content Length:<number of bytes>
JPEG raw binary data
* The request body is **Original JPEG byte stream**Directly send the content of the image file as a Body
* **No need**Any additional multipart boundaries or base64 encoding
* Content Type is recommended to be set to application/octet stream
### 5.2 Response Format
All interfaces return a unified JSON structure:
{
"code": <int>, //0=success, non-zero=business error
"msg": <string>, //Result description
'data ':<object | null>//Carries data on success, null on failure
}
### 6. Call Example
### 6.1 Python Call
import requests
SERVER = "[http://192.168.1.100:8100](https://link.zhihu.com/?target=http%3A//192.168.1.100%3A8100)"
ASSET\_CODE = "CAM001"
#Read local images
with open("photo.jpg", "rb") as f:
image\_bytes = f.read()
#Upload
response = requests.post(
f"{SERVER}/bytes/{ASSET\_CODE}",
data=image\_bytes,
headers={"Content-Type": "application/octet-stream"},
timeout=10
)
result = response.json()
if result["code"] == 0:
Print (f "Upload successful, access address: {SERVER} {result ['data '] ['url']}")
else:
Print (f "Upload failed: {result ['msg ']}")
### 6.2 cURL Call
curl -X POST "[http://192.168.1.100:8100/bytes/CAM001](https://link.zhihu.com/?target=http%3A//192.168.1.100%3A8100/bytes/CAM001)" \
-H "Content-Type: application/octet-stream" \
--data-binary @photo.jpg
### 6.3 WeChat Mini Program Call
//Send the ArrayBuffer as the raw byte stream
wx.request({
url: '[http://192.168.1.100:8100/bytes/CAM001](https://link.zhihu.com/?target=http%3A//192.168.1.100%3A8100/bytes/CAM001)',
method: 'POST',
data: imageArrayBuffer, // ArrayBuffer， Do not convert to base64
header: {
'Content-Type': 'application/octet-stream'
},
success(res) {
const result = res.data;
if (result.code === 0) {
Console.log ('Upload successful', result. data. url);
}
}
});
### 7. Precautions
### 7.1 Safety related
* ❌ **There is no authentication mechanism for the service**The interface is completely open. Do not expose the service directly to the public network. It is recommended to deploy it in an internal network environment or add access control through Nginx.
* In the assetcode parameter**Prohibited**Including/or \, the server will verify and reject illegal requests to prevent directory traversal attacks.
### 7.2 File Format
* service**Save only byte stream**It does not verify whether it is a valid JPEG format, and the file extension is uniformly fixed as. jpg.
* The caller should ensure that the uploaded content is indeed a valid JPEG image, otherwise the saved file may not open properly.
### 7.3 File Coverage Risk
* The file name is precise to**second-level**（YYYYmmddHHMMSS.jpg）， The same asset-code is**Upload multiple times within the same second**File overwrite will occur. If there are high-frequency continuous shooting scenarios in the business, it is recommended that the client controls the upload frequency or modifies the server naming logic (adding milliseconds/serial number suffixes).
### 7.4 Disk Space
* The service itself**Do not do any cleaning**The images will continue to accumulate. Please regularly clean the data dir directory or configure a scheduled cleaning strategy at the operating system level.
### 7.5 Concurrent and Performance
* The service is based on FastAPI and Uvicorn single process running, suitable for low to medium concurrency scenarios. If you need High Concurrency, you can expand it through the following methods:
#Use multi worker startup (requires modification of startup method)
uvicorn camapp:app --host 0.0.0.0 --port 8100 --workers 4
⚠️ In multi worker mode, the UPLOAD\_SOOT global variable needs to be passed through the environment variable instead of argparse, or read directly from the environment variable in the code.
### 7.6 HTTP Status Code Description
* **All HTTP status codes for responses are** 200, including business errors such as illegal parameters and save failures.
* Please determine success or failure by responding to the code field in the JSON,**The result cannot be judged solely based on the HTTP status code**。
### 7.7 Log
* The service defaults to outputting logs at the DEBUG level, recording assetcode, byte count, and file path for each upload.
* If the log volume is too large, you can modify the level in loggerg.basicConfig to [http://logging.INFO](https://link.zhihu.com/?target=http%3A//logging.INFO)。
### Appendix: Quick Docking Checklist
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/86/86023a84d69f5ebe.jpg)
FastAPI and UVicorn dependencies have been installed
![图片](https://picx.zhimg.com/v2-3c40829a650f96ab57be6975d78f8601_1440w.jpg)
The service has started normally, GET/about returns "status": "running"
![图片](https://picx.zhimg.com/v2-3c40829a650f96ab57be6975d78f8601_1440w.jpg)
Confirm that the data dir directory has write permission
![图片](https://picx.zhimg.com/v2-3c40829a650f96ab57be6975d78f8601_1440w.jpg)
When the client sends a request, the Body is the original JPEG binary, not base64/multipart
![图片](https://picx.zhimg.com/v2-3c40829a650f96ab57be6975d78f8601_1440w.jpg)
Determine the upload result through the response code field (rather than the HTTP status code)
![图片](https://picx.zhimg.com/v2-3c40829a650f96ab57be6975d78f8601_1440w.jpg)
Confirmed service deployment on intranet or added access control
![图片](https://picx.zhimg.com/v2-3c40829a650f96ab57be6975d78f8601_1440w.jpg)
Planned disk space regular cleaning strategy