
# Get-LockpathReport

| Property    | Value                                                                                                                             |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------- |
| URL         | <http://[instance> name]:[port]/ReportService/ExportReport                                                                        |
| Method      | GET                                                                                                                               |
| Input       | Id (Integer): The Id of the desired report <br/> File extension CSV, Excel .xlsx, or PDF                                          |
| Permissions | The authentication account must have Read General Access and Print/Export General Access permissions to the applicable component. |
| Responses   | The XML and JSON responses will include the exported data in the requested format.                                                |
