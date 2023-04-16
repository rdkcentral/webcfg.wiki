## Webconfig is an Asynchronous device configuration PULL & apply Protocol Agent

<img width="1395" alt="Screenshot 2023-03-23 at 9 14 23 PM" src="https://user-images.githubusercontent.com/6973022/227258144-b03cd712-22d2-4b8c-845e-f7161777bf71.png">

## WEBCONFIG – WEB CONFIGURATION PA

* Async Device Pull mechanism to get config instead of runtime device online apply as in webpa
* Configurations stored in cloud; device pulls this whenever it comes online.
* Multipart Doc request & response with root version
* Multipart is HTTP response containing multiple content types or sections separated by boundary
* Webconfig GET response data format is msgpack for faster processing and compressed data
* BLOB (Binary large object) is a structure containing related multiple key value pairs put together based on a use case. This helps to
* push huge configurations and multi-component config
* Webconfig is transparent and will send SET command to apply each config value AS IS to owning components over BUS
* Webconfig is deployed as a separate process on RDKB devices
* Webconfig uses generic bus RBUS
* In RDKB, all config is implemented as BLOBs as that helps in better error handling and self heal.

### Generalized code
* Webconfig code is in github opensource and is designed in a generic way to be deployed easily on RDKB, RDKV or PODs
* Generic code is here https://github.com/xmidt-org/webcfg
* Platform specific code for various platforms is grouped in a single repo https://github.com/xmidt-org/cpeabs

## Sequence flow diagram

<img width="1175" alt="Screenshot 2023-04-16 at 10 22 34 PM" src="https://user-images.githubusercontent.com/6973022/232328235-f6da0aca-8216-418a-bc64-2062d8cfcf24.png">

## Metadata Support

* For handling use case where cloud may have added support to groups/blobs which CPE doesn’t support, a metadata header with a bitmask indicating supported features in CPE will be sent to cloud
* During forced sync/bootup sync, CPE will add a header X-System-Supported-Docs: to the request. This header will contain a bitmask string which indicates what feature is supported in CPE FW.
* Within RDK, each feature will be supported by different components. Hence the subdocs are arranged into groups to form a series of bit masked values separated by commas. Placeholder of each group in the header could be predefined and can be identified by the two MS nibbles. So, cloud may parse the bitstreams as per the group ID shared by RDK. Within each group’s bitmap, cloud can check the bits turned ON to identify supported feature.
* To identify schema version supported by each group, a new metadata header will be added as X-System-Schema-Version with comma separated version numbers along with a bit mask subdoc id. That will ensure cloud knows the schema version of subdoc supported by CPE in each FW release.
* Both version and supported docs information is populated during build time. So, it won’t change during runtime in CPE.

**HTTP header sent to cloud**

X-System-Supported-Docs =16777247,33554435,50331649,67108865,83886081,100663297,117440513,134217729
X-System-Schema-Version =16777217-2.0,16777220-1.3,16777224-2.1,33554433-1.1,67108865-2.0,117440513-3.0

**Webconfig.properties**

WEBCONFIG_SUBDOC_MAP_1=portforwarding:1:true,wan:2:true,lan:3:true,macbinding:4:true,hotspot:5:true,bridge:6:false
WEBCONFIG_SUBDOC_MAP_2=privatessid:1:true,homessid:2:true,radio:3:false

