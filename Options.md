## Access
Access the options via **Tools -->Options** and search for RestEase:
![Goto Options](https://github.com/StefH/RestEase-Client-Generator/raw/master/resources/goto-options.png)

### General
| Name | Description |
| - | - |
| Array Type | Array type to use. The default is Array 'T[]'.
| Fail on OpenApi Errors | Don't generate the file if errors are detected when parsing the specification file. The default value is 'False'.
| Use DateTimeOffset | Use DateTimeOffset instead of DateTime. The default value is 'False'.
| Namespace for the Api | Append this namespace for the Api. The default value is 'Api'.
| Namespace for the Models | Append this namespace for the Models. The default value is 'Models'.
| Use .RestEaseOptions file | Read and write .RestEaseOptions file which can be used to overwrite some Visual Studio global RestEase options. The default value is 'True'. See also [user-options](https://github.com/StefH/RestEase-Client-Generator/wiki/Options#user-options).
| Update .RestEaseOptions file with new options | Update the .RestEaseOptions file when new options are added to the Visual Studio global RestEase options. The default value is 'True'.

### Interface
| Name | Description |
| - | - |
| Append Async | Append Async postfix to all methods. The default value is 'True'.
| Add Authorization header | Add an Authorization header to the generated interface. The default value is 'False'.
| Method ReturnType | The ReturnType to use for the methods. The default value is 'Type'. For more details see https://github.com/canton7/RestEase#return-types.
| Type for multipart/form-data | The MultipartFormData FileType to use. The default value is 'byte[]'.
| Type for application/octet-stream | The ApplicationOctetStream Type to use. The default value is 'byte[]'.
| Generate MultipartFormData Extension methods | Generate Extension methods for MultipartFormData methods. The default value is 'True'.
| Generate FormUrlEncoded Extension methods | Generate Extension methods for FormUrlEncoded methods. The default value is 'True'.
| Generate ApplicationOctetStream Extension methods | Generate Extension methods for ApplicationOctetStream methods. The default value is 'True'.
| Return Object from Method | Return Object from Method when Response is defined but no Model is specified. The default value is 'False'.
| Preferred Content-Type | Preferred Content-Type to use when both 'application/json' and 'application/xml' are defined. The default value is 'application/json'.
| Force Content-Type to 'application/json' | Always use Content-Type 'application/json', also when multiple Content-Types are are defined. The default value is 'False'.
| Use OperationId as method name | Use the OperationId as method name, if valid. The default value is 'False'.
| Preferred SecurityDefinition | Preferred SecurityDefinition type to add to the interface. The default value is 'Automatic'.
| Make NonRequired parameters optional | Append '= null' to optional parameters in the interface methods. The default value is 'True'.
| Define headers interface | Define all method-headers on the interface. The default value is 'False'.

### Models
| Name | Description |
| - | - |
| Generate properties as nullable for OpenApi 2.0 | Generate all (primitive) properties as nullable for OpenApi 2.0, the default value is 'False'.
| Support 'x-nullable' | Support vendor extension 'x-nullable' to indicate a property as nullable for OpenApi 2.0, the default value is 'False'.

### Screenshot
![Settings](https://github.com/StefH/RestEase-Client-Generator/raw/master/resources/settings.png)

## User Options
Note that it's also possible to override some global options.
When you generate the C# client code, an additional file `{filename}.RestEaseOptions` is added like this:
```
{/*Use this file to overrule the RestEase Client Generator Options*/
  "ApiNamespace": "Api"/*Append this namespace for the Api. The default value is 'Api'.*/,
  "AppendAsync": true/*Append Async postfix to all methods. The default value is 'True'.*/,
  "ApplicationOctetStreamType": "byte[]"/*The ApplicationOctetStream Type to use. The default value is 'byte[]'. Possible values are: 'byte[]', 'Stream'.*/,
  "ArrayType": "T[]"/*The Array type to use. The default is Array 'T[]'. Possible values are: 'T[]', 'IEnumerable<T>', 'IList<T>', 'ICollection<T>', 'List<T>'.*/,
  "DefineAllMethodHeadersOnInterface": false/*Define all method-headers on the interface. The default value is 'False'.*/,
  "FailOnOpenApiErrors": false/*Don't generate the file if errors are detected when parsing the specification file. The default value is 'False'.*/,
  "ForceContentTypeToApplicationJson": false/*Always use Content-Type 'application/json', also when multiple Content-Types are are defined. The default value is 'False'.*/,
  "GenerateApplicationOctetStreamExtensionMethods": true/*Generate Extension methods for ApplicationOctetStream methods. The default value is 'True'.*/,
  "GenerateFormUrlEncodedExtensionMethods": true/*Generate Extension methods for FormUrlEncoded methods. The default value is 'True'.*/,
  "GenerateMultipartFormDataExtensionMethods": true/*Generate Extension methods for MultipartFormData methods. The default value is 'True'.*/,
  "GeneratePrimitivePropertiesAsNullableForOpenApi20": false/*Generate all (primitive) properties as nullable for OpenApi 2.0, the default value is 'False'.*/,
  "GenerationType": "Api and Models"/*Define what should be generated. The default value is 'Api and Models'. Possible values are: 'Api', 'Models', 'Api and Models'.*/,
  "MakeNonRequiredParametersOptional": true/*Append '= null' to optional parameters in the interface methods. The default value is 'True'.*/,
  "MethodReturnType": "T"/*The ReturnType to use for the methods. The default value is 'T'. For more details see https://github.com/canton7/RestEase#return-types. Possible values are: 'T', 'string', 'HttpResponseMessage', 'Response<T>', 'Stream'.*/,
  "ModelsNamespace": "Models"/*Append this namespace for the Models. The default value is 'Models'.*/,
  "MultipartFormDataFileType": "byte[]"/*The MultipartFormData FileType to use. The default value is 'byte[]'. Possible values are: 'byte[]', 'Stream'.*/,
  "PreferredContentType": "application/json"/*Preferred Content-Type to use when both 'application/json' and 'application/xml' are defined. The default value is 'application/json'. Possible values are: 'application/json', 'application/xml'.*/,
  "PreferredSecurityDefinitionType": "Automatic"/*Preferred SecurityDefinition type to add to the interface. The default value is 'Automatic'. Possible values are: 'None', 'Automatic', 'Fixed', 'Header', 'Query'.*/,
  "ReturnObjectFromMethodWhenResponseIsDefinedButNoModelIsSpecified": false/*Return Object from Method when Response is defined but no Model is specified. The default value is 'False'.*/,
  "SupportExtensionXNullable": false/*Support vendor extension 'x-nullable' to indicate a property as nullable for OpenApi 2.0, the default value is 'False'.*/,
  "UpdateUserOptionsWithNewOptions": true/*Update the .RestEaseOptions file when new options are added to the Visual Studio global RestEase options. The default value is 'True'.*/,
  "UseDateTimeOffset": false/*Use DateTimeOffset instead of DateTime. The default value is 'False'.*/,
  "UseOperationIdAsMethodName": true/*Use the OperationId as method name, if valid. The default value is 'True'.*/
}
```