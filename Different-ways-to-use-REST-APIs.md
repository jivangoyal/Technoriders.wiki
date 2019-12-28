
**HttpWebRequest**: 
- The original way to consume HTTP requests in .Net Framework
- Does not block user thread and keep it responsive while downloading data
- Allows compression
-Gives control over every aspect of the request/response object, like timeouts, cookies, headers, protocols. 

https://gist.github.com/jivangoyal/057214423dcc9404baea71ed4ed3a33d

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

