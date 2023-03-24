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




