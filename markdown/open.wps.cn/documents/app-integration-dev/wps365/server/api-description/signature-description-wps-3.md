原文：https://open.wps.cn/documents/app-integration-dev/wps365/server/api-description/signature-description-wps-3

# WPS3Signature Algorithm Description

## HeaderDescription

| HeaderName | Is It Required | Description |
| --- | --- | --- |
| Date | Yes | RFC1123Date Format,For example:`Mon, 02 Jan 2006 15:04:05 +0800` |
| Content-Md5 | Yes | WhenHTTPRequestbodyIf Data Exists, CalculateBodyofMD5Value, Otherwise Calculate an Empty StringMD5Value. Then ConvertMD5Value to16Hexadecimal Expression String,Namely:`Format("%x", md5Byte)` |
| X-Auth | Yes | "WPS-3:" + AppId + ":" + sign(AppKey + Content-Md5 + URL + Content-Type + Date) |

* WPS-3: Interface Version, Fixed AsWPS-3
* URL: Without Domain, IncludesuriandqueryParameters, Such As"`/api_url?app_id=aaaa`"
* sign： `sha1(AppKey + Content-Md5 + URL + Content-Type + Date).HexString()`，
Convert the Result Obtained from the Standardsha1Algorithm to16Hexadecimal Expression String, Namely:`Format("%x", sha1Byte)`. Result Is a Complete4032 Lowercase Characters.

## Sample

### DateSample

```
Monday, 02 Jan 2006 15:04:05 MST
Mon, _2 Jan 2006 15:04:05 MST
Mon, 02 Jan 2006 15:04:05 -0700

```

### Content-Md5Sample

```
空字符串计算结果：
Content-Md5: d41d8cd98f00b204e9800998ecf8427e

```

### Complete Example

```
String AppId = "AK123"
String AppKey = "sk456"
String URL = "/api/v1/dosomething?name=xiaoming&age=18"
String ContentType = "application/json"
String Date = "Wed, 03 Nov 2021 02:55:55 GMT"
String RequestBody = ""

sign(AppKey + Content-Md5 + URL + Content-Type + Date)
结果为：695229194add4899ffde601d691a1f2d398e7fab

结果Header：
Date: Wed, 03 Nov 2021 02:55:55 GMT
Content-Md5: d41d8cd98f00b204e9800998ecf8427e
Content-Type: application/json
X-Auth: WPS-3:AK123:695229194add4899ffde601d691a1f2d398e7fab

```

## GoCode Example

```
import (
	"crypto/md5"
	"crypto/sha1"
	"fmt"
	"io"
	"net/http"
	"strings"
	"time"
)

const (
	AppID  = ""
	AppKey = ""
)

func WPS3Sign(request \*http.Request, data []byte) {
	contentType := "application/json"

	m := md5.New()
	m.Write(data)
	contentMd5 := fmt.Sprintf("%x", m.Sum(nil))
	date := time.Now().UTC().Format(http.TimeFormat)

	s := sha1.New()
	io.WriteString(s, AppKey)
	io.WriteString(s, contentMd5)
	io.WriteString(s, request.URL.RequestURI())
	io.WriteString(s, contentType)
	io.WriteString(s, date)
	sign := fmt.Sprintf("%x", s.Sum(nil))
	sign = fmt.Sprintf("WPS-3:%s:%s", AppID, sign)

	request.Header.Set("Content-Md5", contentMd5)
	request.Header.Set("Content-Type", contentType)
	request.Header.Set("Date", date)
	request.Header.Set("X-Auth", sign)
}

```

## PythonCode Example

```
import json
import requests
import hashlib
import time

# 应用信息
app_id = ""
app_key = ""
openapi_host = "https://openapi.wps.cn"

def \_sig(content\_md5, url, date):
    sha1 = hashlib.sha1(app_key.encode('utf-8'))
    sha1.update(content_md5.encode('utf-8'))
    sha1.update(url.encode('utf-8'))
    sha1.update("application/json".encode('utf-8'))
    sha1.update(date.encode('utf-8'))

    return "WPS-3:%s:%s" % (app_id, sha1.hexdigest())

def request(method, host, uri, body=None, cookie=None, headers=None):
    requests.packages.urllib3.disable_warnings()

    if method == "PUT" or method == "POST" or method == "DELETE":
        body = json.dumps(body)

    if method == "PUT" or method == "POST" or method == "DELETE":
        content_md5 = hashlib.md5(body.encode('utf-8')).hexdigest()
    else:
        content_md5 = hashlib.md5("".encode('utf-8')).hexdigest()

    date = time.strftime("%a, %d %b %Y %H:%M:%S GMT", time.gmtime())
    # print date
    header = {"Content-type": "application/json"}
    header['X-Auth'] = _sig(content_md5, uri, date)
    header['Date'] = date
    header['Content-Md5'] = content_md5

    if headers != None:
        header = {}
        for key, value in headers.items():
            header[key] = value

    url = "%s%s" % (host, uri)
    r = requests.request(method, url, data=body,
                         headers=header, cookies=cookie, verify=False)

    print("[response]: status=[%d],URL=[%s],data=[%s]" % (r.status_code, url, r.text))
    print("+++\n")

    return r.status_code, r.text

def get\_company\_token():
    url = "/oauthapi/v3/inner/company/token?app\_id=%s" % (app_id)
    print("[request] url:", url, "\n")

    status, rsp = request("GET", openapi_host, url, None, None, None)
    rsp = json.loads(rsp)

    if rsp.__contains__('company\_token'):
        return rsp["company\_token"]
    else:
        print("no company-token found in response, authorized failed")
        exit(-1)

if __name__ == '\_\_main\_\_':
    # 获取token
    company_token = get_company_token()

```

## JavaCode Example

```
import org.apache.commons.codec.digest.DigestUtils;
import org.apache.http.client.methods.CloseableHttpResponse;
import org.apache.http.client.methods.HttpUriRequest;
import org.apache.http.client.methods.RequestBuilder;
import org.apache.http.client.utils.HttpClientUtils;
import org.apache.http.impl.client.HttpClients;
import org.bouncycastle.util.Strings;
import java.io.IOException;

public class WPS3Demo {
    
    public static String appId = "AK123";
    public static String appKey = "sk456";
    public static String url = "https://openapi.wps.cn/api/v1/dosomething?name=xiaoming&age=18";
    public static String uri = "/api/v1/dosomething?name=xiaoming&age=18";
    public static String data = "";
    
    public void main(String[] args) {
        //date RFC1123格式
        String date = "Wed, 03 Nov 2021 02:55:55 GMT";
        //contentMd5
        String contentMd5 = DigestUtils.md5Hex(data);
        //content-type
        String contentType = "application/json";
        //AppKey + Content-Md5 + uri + Content-Type + Date
        String sign = DigestUtils.sha1Hex(appKey + contentMd5 + uri + contentType + date);
        String Auth = "WPS-3:" + appId + ":" + sign;

        /\*\*
 \* Date: Wed, 03 Nov 2021 02:55:55 GMT
 \* Content-Md5: d41d8cd98f00b204e9800998ecf8427e
 \* Content-Type: application/json
 \* X-Auth: WPS-3:AK123:695229194add4899ffde601d691a1f2d398e7fab
 \*/
        HttpUriRequest request = RequestBuilder.get(url)
                .addHeader("Date", date)
                .addHeader("Content-Md5", contentMd5)
                .addHeader("Content-Type", contentType)
                .addHeader("X-Auth", Auth)
                .build();

        CloseableHttpResponse response = null;
        try {
            response = HttpClients.createDefault().execute(request);
            //todo 处理响应结果
        } catch (IOException e) {
            e.printStackTrace();
        } finally {
            HttpClientUtils.closeQuietly(response);
        }
    }
}

```
