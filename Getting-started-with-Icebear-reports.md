# The simplest report

To create a very basic report use the following code:

    Report report = new Report(); 
    report.DataSource = myData;  

use a IEnumerable of a strongly typed object as datasource

    report.AddField("FieldName", width);  
    report.AddField("FieldName", width, HeaderLabel:"Field Label"); 
adds a field to the detail starting at the left margin and a second field, 3 pixels to the right of the previous field. The second field will have a label in the pageheader section a the same horizontal position  

    report.GeneratePDF($"c:\\temp\\Report {DateTime.Now:yyyyMMddhhmmss}.pdf");   
Generate the report to a PDF

    report.Print(WindowsPrinterName);

### Some extra control parameters in the AddField method
* Aligment : Left, Center, Right or justify
* Mask : formatting numbers or date. Use the .net formatstring 
