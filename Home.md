Welcome to the desktop-plug wiki!
## /安骏
```text
安骏物流接口调试
```
#### 公共Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 公共Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 公共Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /安骏/桌面插件
```text
暂无描述
```
#### 公共Header参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 公共Query参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 公共Body参数
参数名 | 示例值 | 参数描述
--- | --- | ---
暂无参数
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
## /安骏/桌面插件/检测桌面插件是否启动
```text
暂无描述
```
#### 接口状态
> 已完成

#### 接口URL
> http://localhost:3000

#### 请求方式
> GET

#### Content-Type
> form-data

#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 200,
	"msg": "桌面插件已开启!",
	"data": null,
	"extra": null
}
```
## /安骏/桌面插件/输出文件到默认打印机
```text
暂无描述
```
#### 接口状态
> 开发中

#### 接口URL
> http://localhost:3000/v1/printer?type=url&file=http://anjunggl.oss-cn-shenzhen.aliyuncs.com/upload/LOGISTICS_CHANNEL_LABEL/CHILE/2021-12-31/880001249159.pdf?Expires%3D4102243200%26OSSAccessKeyId%3DLTAI5tADYknrzcgCodatngSe%26Signature%3DPFRPHTPtnF0tfy6xNzHHy3z63rw%3D

#### 请求方式
> POST

#### Content-Type
> form-data

#### 请求Query参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
type | url | String | 是 | url:文件网络路径;file:上传文件
file | http://anjunggl.oss-cn-shenzhen.aliyuncs.com/upload/LOGISTICS_CHANNEL_LABEL/CHILE/2021-12-31/880001249159.pdf?Expires=4102243200&OSSAccessKeyId=LTAI5tADYknrzcgCodatngSe&Signature=PFRPHTPtnF0tfy6xNzHHy3z63rw= | String | 是 | -
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 200,
	"msg": "",
	"data": null,
	"extra": null
}
```
## /安骏/桌面插件/获取本机串口列表
```text
暂无描述
```
#### 接口状态
> 开发中

#### 接口URL
> http://localhost:3000/v1/scale/ports

#### 请求方式
> GET

#### Content-Type
> form-data

#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 200,
	"msg": "",
	"data": [
		"COM1"
	],
	"extra": null
}
```
## /安骏/桌面插件/打开指定串口并开始读数
```text
暂无描述
```
#### 接口状态
> 开发中

#### 接口URL
> http://127.0.0.1:3000/v1/scale/open?comPort=com3&baudRate=9600&dataBits=8&scaleType=TSC-L

#### 请求方式
> POST

#### Content-Type
> form-data

#### 请求Query参数
参数名 | 示例值 | 参数类型 | 是否必填 | 参数描述
--- | --- | --- | --- | ---
comPort | com3 | Text | 是 | 串口
baudRate | 9600 | Text | 否 | 比特率,范围300-460800
dataBits | 8 | Text | 否 | 串口数据位,范围[5,6,7,8]中一个
scaleType | TSC-L | Text | 否 | 电子秤类型,不同电子秤数据适配方式不同:TSC-L/PRIX-3FIT
#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 200,
	"msg": "",
	"data": null,
	"extra": null
}
```
## /安骏/桌面插件/关闭当前电子秤
```text
暂无描述
```
#### 接口状态
> 开发中

#### 接口URL
> http://127.0.0.1:3000/v1/scale/close

#### 请求方式
> POST

#### Content-Type
> form-data

#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 成功响应示例
```javascript
{
	"code": 200,
	"msg": "",
	"data": null,
	"extra": null
}
```
## /安骏/桌面插件/获取电子秤读数
```text
暂无描述
```
#### 接口状态
> 开发中

#### 接口URL
> http://127.0.0.1:3000/v1/scale/weight

#### 请求方式
> GET

#### Content-Type
> form-data

#### 预执行脚本
```javascript
暂无预执行脚本
```
#### 后执行脚本
```javascript
暂无后执行脚本
```
#### 错误响应示例
```javascript
{
	"code": 200,
	"msg": "未打开相应电子秤串口,无法读取数据!",
	"data": null,
	"extra": null
}
```