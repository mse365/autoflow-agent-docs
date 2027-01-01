# Actions

Every action step has `"type": "action"` and `"action": <ordinal>`. The ordinal is the number stored in the JSON; the name is the enum value name used for the file names here.

- **Terminating** steps must be the last step in their sequence (`"terminating": true`).
- **Group** steps carry `edges` with nested step sequences.
- Steps with an `app` in [`spec/index.json`](../../spec/index.json) come from a separate app and only exist where that app is installed.

Machine-readable list: [`spec/index.json`](../../spec/index.json). The step pages and specs are generated from the apps that own the steps; see [app-step-docs.md](../app-step-docs.md).

## Control

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Case | `105` |  | yes | [CaseStep](CaseStep.md) |
| Confirm dialog | `5564418` |  | yes | [ConfirmDialog](ConfirmDialog.md) |
| Decision | `100` |  | yes | [Decision](Decision.md) |
| Loop Over Elements | `101` |  | yes | [ForEachLoop](ForEachLoop.md) |
| While Loop | `106` |  | yes | [WhileLoop](WhileLoop.md) |

## Data

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Add to Collection | `201` |  |  | [AddToCollection](AddToCollection.md) |
| Create Collection | `200` |  |  | [CreateCollection](CreateCollection.md) |
| Create Element | `202` |  |  | [ElementCreate](ElementCreate.md) |
| Edit XML/JSON Document | `5564561` |  |  | [EditDocument](EditDocument.md) |
| Encode / Decode | `5564431` |  |  | [EncodeDecode](EncodeDecode.md) |
| Parser | `5564403` |  |  | [Parser](Parser.md) |
| Set Element | `203` |  |  | [ElementSet](ElementSet.md) |

## Documents

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Azure Blob: Get file | `5564421` |  |  | [AzureBlobGet](AzureBlobGet.md) |
| Azure Blob: List files | `5564420` |  |  | [AzureBlobList](AzureBlobList.md) |
| Azure Blob: Upload file | `5564422` |  |  | [AzureBlobPut](AzureBlobPut.md) |
| Create PDF | `5564410` |  |  | [PdfPrint](PdfPrint.md) |
| Create ZIP archive | `5564425` |  |  | [CreateZipArchive](CreateZipArchive.md) |

## Intelligence

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Intelligence | `5564430` |  |  | [Intelligence](Intelligence.md) |

## Records

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Add Item Tracking | `5564417` |  |  | [AddItemTracking](AddItemTracking.md) |
| Add Stamp | `5564428` |  |  | [AddStamp](AddStamp.md) |
| Cancel Stamp | `5564429` |  |  | [CancelStamp](CancelStamp.md) |
| Delete Multiple Records | `5564432` |  |  | [DeleteAll](DeleteAll.md) |
| Delete Record | `5564407` |  |  | [DeleteRecord](DeleteRecord.md) |
| Draw number from number series | `5564554` |  |  | [NoSeriesDraw](NoSeriesDraw.md) |
| Find Records | `5564409` |  |  | [FindRecords](FindRecords.md) |
| Get Dimensions | `5564559` |  |  | [GetDimensions](GetDimensions.md) |
| Insert Record | `5564405` |  |  | [InsertRecord](InsertRecord.md) |
| Make Order from Sales Quote | `5564436` |  |  | [SalesQuoteToOrder](SalesQuoteToOrder.md) |
| Modify Multiple Records | `5564433` |  |  | [ModifyAll](ModifyAll.md) |
| Modify Record | `5564406` |  |  | [ModifyRecord](ModifyRecord.md) |
| Pin Execution | `5564434` |  |  | [PinExecution](PinExecution.md) |
| Rename Record | `5564408` |  |  | [RenameRecord](RenameRecord.md) |
| Set Dimension Values | `5564558` |  |  | [SetDimensionValues](SetDimensionValues.md) |

## SubFlows

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Run SubFlow | `5564411` |  |  | [RunSubFlow](RunSubFlow.md) |
| Start flow | `5564424` |  |  | [StartManualFlow](StartManualFlow.md) |

## Tasks

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Approval task | `5564560` |  | yes | [ApprovalTask](ApprovalTask.md) |
| Form task | `5564426` |  |  | [FormTask](FormTask.md) |
| Read task repeater | `5564427` |  |  | [ReadTaskRepeater](ReadTaskRepeater.md) |
| Selection task | `5564423` |  |  | [SelectionTask](SelectionTask.md) |

## Trigger Responses

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Prevent page close | `5564419` |  |  | [PreventPageClose](PreventPageClose.md) |
| Respond to Webhook | `5564404` |  |  | [RespondToWebhook](RespondToWebhook.md) |
| Return PDF | `5564414` | yes |  | [PdfReturn](PdfReturn.md) |
| Return SubFlow Output | `5564412` | yes |  | [SubFlowOutput](SubFlowOutput.md) |
| Set File Name | `5564416` | yes |  | [SetReportFileName](SetReportFileName.md) |
| Set document field values | `5564530` | yes |  | [SetDocumentField](SetDocumentField.md) |

## Utilities

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| Error | `102` | yes |  | [Error](Error.md) |
| Log | `104` |  |  | [Log](Log.md) |
| Run Codeunit / Report | `5564415` |  |  | [RunCodeunit](RunCodeunit.md) |
| Send Notification | `5564557` |  |  | [SendNotification](SendNotification.md) |
| Sleep | `103` |  |  | [Sleep](Sleep.md) |

## Web

| Action | `action` | Terminating | Group | Page |
|---|---:|:---:|:---:|---|
| HTTP Request | `5564402` |  |  | [HttpRequest](HttpRequest.md) |
| Send Email | `5564413` |  |  | [SendEmail](SendEmail.md) |
