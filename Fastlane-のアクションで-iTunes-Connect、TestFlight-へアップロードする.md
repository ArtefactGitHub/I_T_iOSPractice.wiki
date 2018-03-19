## iTunes Connect へのアップロード  
https://docs.fastlane.tools/actions/upload_to_app_store/

```
Verifying the upload via the HTML file can be disabled by either adding
`force true` to your Deliverfile or using `fastlane deliver --force`
```
と出るので force:true を指定した方が良さそう。  

```
To not be asked about this value, you can specify it using 'username'
Your Apple ID Username:
```
と入力を促されてしまうので、 username:~~ とオプション指定した方が良さそう。  


## TestFlight  
https://docs.fastlane.tools/actions/pilot/
```
# If you are using pilot via the fastlane action, add the following to your Fastfile
ENV["DELIVER_ITMSTRANSPORTER_ADDITIONAL_UPLOAD_PARAMETERS"] = "-t DAV"
```
Firewall 関連？の問題を解消するための設定。  

```
To not be asked about this value, you can specify it using 'username'
Your Apple ID Username:
```
と入力を促されてしまうので、 username:~~ とオプション指定した方が良さそう。  

