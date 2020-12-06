TwitterAPIを叩いて、レスポンスをファイル保存するrubyプログラムです。

```
PLAN = "30day"   # fullarchive  or 30days 
LABEL = "twtterAPP"     # 自分で設定したlabel
BEARER_TOKEN = ""  # 取得したbearer token

require 'net/http'
require 'uri'
require 'json'
require 'pry-byebug'


json_file_path = './tweet_data.json'

# binding.pry
uri = URI.parse("https://api.twitter.com/1.1/tweets/search/#{PLAN}/#{LABEL}.json")

headers = {"Authorization":"Bearer #{BEARER_TOKEN}", "Content-Type": "application/json"} 

data = {"query":"from:Samayouseijin lang:ja",
"maxResults": "11",
"fromDate":"202011050000", 
"toDate":"202012032359"
}

http = Net::HTTP.new(uri.host, uri.port)
http.use_ssl = uri.scheme === "https"

request = Net::HTTP::Post.new(uri.request_uri, headers)
request.body = JSON.generate(data)
response = http.request(request)

output = JSON.pretty_generate(JSON.parse(response.body))

open(json_file_path, 'w') do |io|
  io.write output
end
```