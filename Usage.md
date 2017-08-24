### Configure the gem (optional)

`Fusion::Client` requires 2 parameters for initialization: 
1. `username`: Your company's username.
2. `password`: Your company's password.

These 2 parameters can be passed to the initializer when instantiating a
client or configured using an initializer (recommended). 

Sample Initializer: `config/initializers/fusion_client.rb`
```ruby
Fusion::Client.configure do |config|
  config.username = [your username]
  config.password = [your password]
end
```

### Instantiate the client

Instantiating the client is pretty straightforward:
```ruby
client = Fusion::Client.new
```
or if you didn't use an initializer you will need to pass those
configuration values in here:
```ruby
client = Fusion::Client.new(username: [your username], password: [your
password])
```

### Send a job
The `add_job` method takes 3 required parameters: `template`, `data`,
`proof`:

|parameter|description|sample value|
| ------------- | ------------- | ------------- | 
|template|`string` name of template to be used for this job|9X6PostCard|
|data|`string` tab separated values, one row per fulfillment. The first row contains column headers.|`id	contract_id	fulfillment_id	property_id	front_pdf_filename	front_pdf_page	front_html	back_pdf_filename	back_pdf_page	back_html\r\n1	1234	12345	1000241243	v4_calculatorkid_front.pdf	1	<!doctype html><html><div style='color:white; width:800px; text-align:center; font-size:16px; top:335px; left:-200px; position:fixed; font-family:sans serif; '>1234 Main Street,</div><div style='color:white; width:800px; text-align:center; font-size:14px; top:411px; left:-204px; position:fixed;font-family:sans-serif; '>Use your personal keycode: ABCD-123-AAAA</div></html>	v4_calculatorkid_back.pdf	1	<!doctype html><html><div style='color:white; width:800px; text-align:center; font-size:16px; top:35px; left:0px; position:fixed; font-family:sans-serif; '>Dear John,</div><div style='color:white; width:800px; text-align:center; font-size:16px; top:151px; left:0px; position:fixed;font-family:sans-serif; '>Enter keycode ABCD-123-AAAA</div></html>\r\n`|
|proof|`boolean` Set to `true` if this call should generate a proof, `false` if this is a job that should go to print|false|

Example:
```ruby
fc = Fusion::Client.new
fc.add_job(template: template, data: data, proof: false)
```
Response:
```ruby
{
  "OutputInBytes":null,
  "OutputURL":"https://fusionpro1450.cloudapp.net/download/GetCompositionFile?id=1503580336&type=Output",
  "response":
  {
    "FulfillmentIDs":["12345"],
    "JobID":"1061817135",
    "Message":""
  }
}
```

### Create a proof
To create a proof, call the `add_job` method with exactly 1 row of data,
and `proof: true`

### Cancel a job
The `cancel_job` method can be used to cancel a job that hasn't been completed yet:

|parameter|description|sample value|
| ------------- | ------------- | ------------- | 
|job_id|`string` id of the job to cancel|'1061163959'|

Example:
```ruby
fc = Fusion::Client.new
fc.cancel_job(job_id: '1061163959')
```
Response:
```ruby
{"FulfillmentIDs" => ["12345"], "JobID" => "1061163959", "Message" => ""}
```

### Bypass the timer
As the name implies, the `bypass_timer` method can be used to skip the holding timer on a job and cause it to be executed immediately. 

|parameter|description|sample value|
| ------------- | ------------- | ------------- | 
|job_id|`string` id of the job to bypass the timer of|'1061163959'|

```ruby
fc = Fusion::Client.new
fc.bypass_timer(job_id: '1061163959')
```
Response:
```ruby
{"FulfillmentIDs" => ["12345"], "JobID" => "1061163959", "Message" => ""}
```

