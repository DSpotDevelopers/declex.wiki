To execute an action after another (depending of the weather was successful the previous action), it is used a Sequences of Actions.

The general form of a Sequence is:

```java
@Action({"parameters action 1", "parameter action 2", ..., "parameter action N"})
S'N'<Action1, Action2, ..., Action'N'> actionFieldName;
```

Here `N` represents the number of actions used... Right now DecleX supports up to 5 actions in the sequence.

Here is an example:

>In this example, when a button with Id `btnUpload` is pressed, a Mode named `uploadData` is put to upload data to a server. After the upload, in the UI Thread, it is test `isSuccessful()` method to check if the Data was successfully uploaded and display a Toast depending of it. 

```java
@Model(lazy=true)
UploadData uploadData;

@Action({
    "message=\"Uploading Data\" -> :uploadingDialog",
    "uploadData",
    "ui:;savingDialog.dismiss() -> uploadData.isSuccessful()? -> "Data uploaded successfully"
    "An error occurred while uploading the data"
})
S3<ProgressDialog, PutModel, Toast, Toast> btnUpload
```

