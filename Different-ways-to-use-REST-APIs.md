
**HttpWebRequest**: 
- The original way to consume HTTP requests in .Net Framework
- Does not block user thread and keep it responsive while downloading data
- Allows compression and gives control over every aspect of the request/response object, like timeouts, cookies, headers, protocols. 

[Gist code snippet](https://gist.githubusercontent.com/jivangoyal/057214423dcc9404baea71ed4ed3a33d/raw/8ea22434f63d8d273f96ac5fa99e1ad04624b1f2/HttpWebRequest)


```
using System.Net;

HttpWebRequest httpWebRequest = WebRequest.Create("http://example.com")  as HttpWebRequest;;

httpWebRequest.ContentType = "application/json";
httpWebRequest.UserAgent = "Nothing";

using (var webResponseStream = webRequest.GetResponse().GetResponseStream())
{
	using (var streamReader = new StreamReader(webResponseStream))
	{
		string jsonResponse = streamReader.ReadToEnd();
		//ToDo: Deserialize jsonResponse to class object
	}
}
```

**WebClient**: 
- A simple but limited wrapper with higher-level abstraction built on top of HttpWebRequest, available in older .Net versions
- Can provide progress reporting
- Does not reuse resolved DNS or configured cookies
- For concurrent requests, each request need its own webClient object
- Mocking/Testing difficult
- Also supports FTP
- Both Synchronous & Asynchronous methods available for IO bound requests
- requires less code, easier to use
- slightly (on the order of a few milliseconds) slower than using HttpWebRequest directly
- runs on the user interface thread that cause thread not responsive while downloading data, if synchronous
- Does not allow compression

[Gist code snippet](https://gist.githubusercontent.com/jivangoyal/057214423dcc9404baea71ed4ed3a33d/raw/e1dca93f7237844cf150a2b2c6e6d5b1561c2daf/WebClient)
```
using System.Net;

 var webClient = new WebClient();
 webClient.Headers.Add("User-Agent", "Nothing");
 webClient.Encoding = Encoding.UTF8;

 var stringResponse = webClient.DownloadString("http://example.com");
 //ToDo: Deserialize jsonResponse to class object
```

**HttpClient**:
- Created in .Net 4.5 framework for the growing need of web API REST calls
- No progress reporting supported
- Can reuse resolved DNS or cooky configuration and other authentication
- Single httpClient can make concurrent requests
- Mocking/Testing easier
- FTP not supported
- All IO bound methods are asynchronous
- supports `await`

```
+--------------------------------------------+--------------------------------------------+
|               WebClient                    |               HttpClient                   |
+--------------------------------------------+--------------------------------------------+
| Available in older versions of .NET        | .NET 4.5 only.  Created to support the     |
|                                            | growing need of the Web API REST calls     |
+--------------------------------------------+--------------------------------------------+
| WinRT applications cannot use WebClient    | HTTPClient can be used with WinRT          |
+--------------------------------------------+--------------------------------------------+
| Provides progress reporting for downloads  | No progress reporting for downloads        |
+--------------------------------------------+--------------------------------------------+
| Does not reuse resolved DNS,               | Can reuse resolved DNS, cookie             |
| configured cookies                         | configuration and other authentication     |
+--------------------------------------------+--------------------------------------------+
| You need to new up a WebClient to          | Single HttpClient can make concurrent      |
| make concurrent requests.                  | requests                                   |
+--------------------------------------------+--------------------------------------------+
| Thin layer over WebRequest and             | Thin layer of HttpWebRequest and           |
| WebResponse                                | HttpWebResponse                            |
+--------------------------------------------+--------------------------------------------+
| Mocking and testing WebClient is difficult | Mocking and testing HttpClient is easy     |
+--------------------------------------------+--------------------------------------------+
| Supports FTP                               | No support for FTP                         |
+--------------------------------------------+--------------------------------------------+
| Both Synchronous and Asynchronous methods  | All IO bound methods in                    |
| are available for IO bound requests        | HTTPClient are asynchronous                |
+--------------------------------------------+--------------------------------------------+
```