<https://zhuanlan.zhihu.com/p/637277377>
**1[Siemens PLC](https://zhida.zhihu.com/search?content_id=229748516&content_type=Article&match_order=1&q=Siemens%E8%A5%BF%E9%97%A8%E5%AD%90PLC&zhida_source=entity)Address read and write operations**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/60/6080953126a85df3.jpg)
The B, W, and D in VB263, VW263, and VD263 respectively represent byte type (8-bit), word type (16 bit), and doubleword type (32-bit).  
When passing in an address in this component, there is no need to include a data type. Simply use the corresponding method to read the corresponding type, such as:  
VB263 - client.ReadByte("V263")  
VD263 - client.ReadFloat("V263")  
VD263 - client.ReadInt32("V263")  
DB108.DBW4 - client.ReadUInt16("DB108.4")  
DB1.DBX0.0 - client.ReadBoolean("DB1.0.0")  
DB1.DBD0 - client.ReadFloat("DB1.0")
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/6d/6ddcaab09adb5dca.jpg)
1. When should I not proactively open  
Siemens PLC generally allows up to 8 long connections. So when the number of connections is not enough or during testing, do not actively open it. This way, the component will automatically open and close immediately.  
2. When to proactively open  
When the number of long connections is sufficient and you want to improve read and write performance.  
3. In addition to actively opening connections, batch reading and writing can also greatly improve read and write performance.  
//Batch reading  
Dictionary<string, DataTypeEnum> addresses = new Dictionary<string, DataTypeEnum>();  
addresses.Add("DB4.24", DataTypeEnum.Float);  
addresses.Add("DB1.434.0", DataTypeEnum.Bool);  
addresses.Add("V4109", DataTypeEnum.Byte);  
...  
var result = client.BatchRead(addresses);  
//Batch Writing  
Dictionary<string, object> addresses = new Dictionary<string, object>();  
addresses.Add("DB4.24", (float)1);  
addresses.Add("DB4.0", (float)2);  
addresses.Add("DB1.434.0", true);  
...  
var result = client.BatchWrite(addresses);  
4. [Note] When writing data, it is necessary to specify the data type  
client.Write("DB4.12", 9); //The type written is int  
client.Write("DB4.12", (float)9); //The type written is float  
5、[SiemensClient](https://zhida.zhihu.com/search?content_id=229748516&content_type=Article&match_order=1&q=SiemensClient&zhida_source=entity)It is a thread safe category  
Due to limited PLC long connections, Siemens Client is designed as a thread safe class. Siemens Client can be set as a singleton, and Siemens Client instances can be used to read and write PLC operations between multiple threads.
**II[MitsubishiClient](https://zhida.zhihu.com/search?content_id=229748516&content_type=Article&match_order=1&q=MitsubishiClient&zhida_source=entity)Mitsubishi PLC Address Read and Write Operations**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/0a/0a85dc86ca30154a.jpg)
//1. Instantiate client - Enter correct IP and port  
MitsubishiClient client = new MitsubishiClient(MitsubishiVersion.Qna\_3E, "127.0.0.1",6000);  
//2. Write operation  
client.Write("M100", true);  
client.Write("D200", (short)11);  
client.Write("D210", 33);  
//3. Read operation  
var value1 = client.ReadBoolean("M100").Value;  
var value2 = client.ReadInt16("D200").Value;  
var value3 = client.ReadInt32("D210").Value;  
//4. If there is no active Open, the connection will automatically open and close during each read and write operation, which will greatly reduce read and write efficiency. So it is recommended to manually open and close.  
client.Open();  
//5. Read and write operations will return the result object Result  
var result = client.ReadInt16("D210");  
//5.1 Whether the reading is successful (true or false)  
var isSucceed = result.IsSucceed;  
//5.2 Exception message for failed reading  
var errMsg = result.Err;  
//5.3 Read the actual request message sent by the operation  
var requst = result.Requst;  
//5.4 Read the response message from the server during the operation  
var response = result.Response;  
//5.5 Read values  
var value4 = result.Value;
**III[OmronFinsClient](https://zhida.zhihu.com/search?content_id=229748516&content_type=Article&match_order=1&q=OmronFinsClient&zhida_source=entity)(Omron PLC) Address Read and Write Operations**
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/50/500990f95ad4f91b.jpg)
//1. Instantiate client - Enter correct IP and port  
OmronFinsClient client = new OmronFinsClient("127.0.0.1",6000);  
//2. Write operation  
client.Write("M100", true);  
client.Write("D200", (short)11);  
client.Write("D210", 33);  
//3. Read operation  
var value1 = client.ReadBoolean("M100").Value;  
var value2 = client.ReadInt16("D200").Value;  
var value3 = client.ReadInt32("D210").Value;  
//4. If there is no active Open, the connection will automatically open and close during each read and write operation, which will greatly reduce read and write efficiency. So it is recommended to manually open and close.  
client.Open();  
//5. Read and write operations will return the result object Result  
var result = client.ReadInt16("D210");  
//5.1 Whether the reading is successful (true or false)  
var isSucceed = result.IsSucceed;  
//5.2 Exception message for failed reading  
var errMsg = result.Err;  
//5.3 Read the actual request message sent by the operation  
var requst = result.Requst;  
//5.4 Read the response message from the server during the operation  
var response = result.Response;  
//5.5 Read values  
var value4 = result.Value;
**4[AllenBradleyClient](https://zhida.zhihu.com/search?content_id=229748516&content_type=Article&match_order=1&q=AllenBradleyClient&zhida_source=entity)Rockwell PLC address read and write operations**
//1. Instantiate client - Enter correct IP and port  
AllenBradleyClient client = new AllenBradleyClient("127.0.0.1",44818);  
//2. Write operation   
client.Write("A1", (short)11);   
//3. Read operation  
var value = client.ReadInt16("A1").Value;  
//4. If there is no active Open, the connection will automatically open and close during each read and write operation, which will greatly reduce read and write efficiency. So it is recommended to manually open and close.  
client.Open();  
//5. Read and write operations will return the result object Result  
var result = client.ReadInt16("A1");  
//5.1 Whether the reading is successful (true or false)  
var isSucceed = result.IsSucceed;  
//5.2 Exception message for failed reading  
var errMsg = result.Err;  
//5.3 Read the actual request message sent by the operation  
var requst = result.Requst;  
//5.4 Read the response message from the server during the operation  
var response = result.Response;  
//5.5 Read values  
var value4 = result.Value;
![图片](https://cdn.jsdelivr.net/gh/DAQIOT/blog-images@main/img/53/53279738d484221e.jpg)