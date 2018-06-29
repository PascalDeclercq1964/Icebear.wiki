# The simplest report

To create a very basic report use the following code:

`Report report = new Report();`

`report.DataSource = myData;`
`report.AddField("FieldName", width);`
`report.AddField("FieldName", width, HeaderLabel:"Field Label");`

``
use a IEnumerable of a strongly typed object as datasource

` `
adds a field to the detail, 3 pixels to the right of the previous field

`` same as previous line but adds a label in the pageheader section a he same horizontal position

`report.GeneratePDF($"c:\\temp\\Report {DateTime.Now:yyyyMMddhhmmss}.pdf");` Generate the report to a PDF

### Some extra control parameters in the AddField method
* Aligment : Left, Center, Right or justify
* Mask : formatting numbers or date. Use the .net formatstring 
`