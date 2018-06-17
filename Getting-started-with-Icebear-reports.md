# The simplest report

To create a report use the following code:

`Report report = new Report();`

//use a IEnumerable of a strongly typed object as datasource
`report.DataSource = myData;`

//adds a field to the detail, 3 pixels to the right of the previous field
`report.AddField("FieldName", width); `

// same as previous line but adds a label in the pageheader section a he same horizontal position
`report.AddField("FieldName", width, HeaderLabel:"Field Label"); `

`report.GeneratePDF($"c:\\temp\\Report {DateTime.Now:yyyyMMddhhmmss}.pdf");`

### Some extra control parameters in the AddField method
* Aligment : Left, Center, Right or justify
* Mask : formatting numbers or date. Use the .net formatstring 
`