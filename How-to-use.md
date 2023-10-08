Welcome to the UniKeyChainAccess wiki!<br>
This feature allows you to save the app even if it is deleted.<br>
I save it to the keychain, but I don't use any external libraries, so I don't think it's bad in terms of maintainability.<br>

++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>
 `※However, if Apple changes the specifications around the keychain, you will need to respond each time.`<br>
++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>

### Download
After downloading the following, import it into Unity.<br>
[UniKeyChainAccess.unitypackage](https://github.com/Mikan31-ama/UniKeyChainAccess/raw/master/UniKeyChainAccess.unitypackage)<br>


### Preparation 1
KeyChainAccessBuildPostProcessor.cs<br>
Change the code below depending on the version of XCode you are using<br>
`proj.AddBuildProperty(xcodeTarget, "SWIFT_VERSION", "5.7");`<br>
[XCode and Swift version compatibility table](https://developer.apple.com/support/xcode/)<br>

### Preparation 2
SaveData.cs<br>
Be sure to specify a unique string to avoid conflicts with those already saved in the keychain from other projects.<br>
`KeyChain.productUniqueId = "productUniqueId";`<br>

++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>
`※Please take responsibility at your own risk.`<br>
++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>


### How to use

++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>
`※Class data is supported, structures are not supported.`<br>
++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>

SaveData.cs<br>
* Save<br>
Save the data using the Save function<br>
`bool isSaved = SaveData.Save("dataKey", "data")`<br>
arg 1：Key to access data<br>
arg 2：Data string<br>
return：The save is successful : true / saving fails : false<br>

++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>
`※Parse the data you want to save into json and save it`<br>
　`Regarding encryption, it is not implemented in this package as it may be selected by each project.`<br>
　`Please note that if you use it as is, it will be saved without encryption.`<br>
++++++++++++++++++++++++++++++++++++++++++++++++++++++<br>

* Loading<br>
`T loadData = SaveData.Load<T>("dataKey")`<br>
arg 1：Key to access data<br>
return：Loading is successful : Data T / Loading fails : null<br>


* Delete<br>
`bool isDeleted = SaveData.Delete("dataKey")`<br>
arg 1：Key to access data<br>
return：The deletion was successful : true / Deletion fails : false<br>


