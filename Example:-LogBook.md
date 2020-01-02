# Purpose
Typically, if the table is too wide to fit one page, the developer has to solve complex task of careful aligning of separate tables on two or more consequent pages. PDFFlow library has unique feature to layout wide table at multiple pages. This example demonstrates this feature by printing a multi-page document that consists of a complex table
that spreads into two-pages layout (centerfold, i.e. half of table columns is printed on the 
left page and half of table columns is printed on the right page).

Pay attention that the developer just defines the table data, all complex work related
to layouting the data, including a complex job of making rows on the left and right sides
of the table matching by the position and height, is made by the library.

Your will not find this mechanism of table splitting in any other PDF library.

The example source is available in [repo](https://github.com/gehtsoft-usa/PDF.Flow/tree/master/Examples/LogBook).

# Prerequisites

1) **Visual Studio 2017** or above is installed.

To install a community version of Visual Studio use the following link: https://visualstudio.microsoft.com/vs/community/
Please make sure that the way you are going to use Visual Studio is allowed by the community license. You may need to buy Standard or Professional Edition.

2) **.NET Core Framework SDK 2.1** or above is installed.

To install the framework use the following link: https://dotnet.microsoft.com/download

# Description

## Input data

The mock data used to generate the table is located in the file **Content/operations_log.json**. It contains a log of sent/received operations with the information about the seller and purchaser.

## Output file
The example creates the file **LogBook.pdf** in the output **bin/(debug|release)/netcoreapp2.1** folder.

# Writing the source code

Main work will be made in a class LogBookCoordinator. It will process each operation from input file and render it as a row of a table. Six columns will be printed at the even page, and the rest four columns will be printed at the odd page. Class Operation will describe one operation from the input file. To create the book we will read the log into collection of operations and pass this collection to the Input method of LogBookCoordinator.

## 1. Create new console application.
1.1.	Run Visual Studio
1.2.	File -> Create -> Console Application (.Net Core)

## 2. Modify class Program.
2.1. In the function **Main()** call WriteLine() to output the text you want to see in the console:
```csharp
Console.WriteLine("Gehtsoft.PDFFlow.Demos");
Console.WriteLine("----------------------");
Console.WriteLine("OPERATIONS LOG BOOK");
Console.WriteLine("----------------------");
```

Create stopwatch to calculate the time of LogBook rendering:

```csharp
Stopwatch sw = Stopwatch.StartNew();
```

Call method to start LogBook generation:

```csharp
ConsoleDemo.Start("LogBook.pdf");
```

After generation is completed, stop the timer, output elapsed time to the console and ask the user to press any key:

```csharp
Console.WriteLine("100% done");
Console.WriteLine("");
sw.Stop();
Console.WriteLine("Time taken: {0} seconds", Math.Round(sw.Elapsed.TotalSeconds,2));
Console.WriteLine("");
Console.WriteLine("Press any key for exit...");
Console.ReadKey();
```

## 3. Describe model:

Abstract class IEntity:
```csharp
public interface IEntity { }
public abstract class Entity : IEntity
{
}
```

Class describing one operation from operation log:

```csharp
[DataContract]
public class Operation:Entity
{
    [DataMember]
    public string Code { get; set; }
    [DataMember]
    public string Manufacturer { get; set; }
    [DataMember]
    public string Model { get; set; }
    [DataMember]
    public string VIN { get; set; }
    [DataMember]
    public DateTime? Received { get; set; }
    [DataMember]
    public string Source { get; set; }
    [DataMember]
    public DateTime? Sent { get; set; }
    [DataMember]
    public string Buyer_Name { get; set; }
    [DataMember]
    public string Buyer_Address { get; set; }
    [DataMember]
    public string Buyer_State { get; set; }
    [DataMember]
    public string Buyer_Zip { get; set; }
    [DataMember]
    public bool Discarded{ get; set; }
    [DataMember]
    public string DiscardReason { get; set; }
    public string FullAddress
    {
        get
        {
            return Buyer_Address + (String.IsNullOrEmpty(Buyer_State) ? "" : (", " + Buyer_State)) +
                (String.IsNullOrEmpty(Buyer_Zip) ? "" : (", " + Buyer_Zip));                    
        }
    }
}
```

Options for customizing output:

```csharp
public class PDFSettings
{
    public Box Padding { get; set; }
    public PaperSize PaperSize { get; set; } = PaperSize.A4;
    public PageOrientation Orientation { get; set; } = PageOrientation.Landscape;
    public string HeaderOdd { get; set; }
    public string HeaderEven { get; set; }
    public string BookName { get; set; }
    public DateTime? DateOfPrint { get; set; }
    public DateTime? DateRangeStart { get; set; }
    public DateTime? DateRangeEnd { get; set; }
    public string CustomFilter { get; set; }
    public long NumberOfRecords { get; set; }
    public Action<NewPageCreated> PageChanged { get; set; }
    public Action<TableRowLayoutEventArgs> RowLayout { get; set; }
    public Stroke HeaderLineStyle { get; set; } = Stroke.Solid;
    public string DateFormat { get; set; } = "d/M/yyyy";
    public TextOverflowAction TextOverflowAction { get; set; } = TextOverflowAction.Ellipsis;
    public Stroke DiscardedLineStyle { get; set; } = Stroke.Solid;
    public Color DiscardedLineColor { get; set; } = Color.Black;
    public LinethroughMode DiscardedLineDrawMode { get; set; } = LinethroughMode.TextOnly;
    public uint StartingPage { get; set; }
    public bool DisplayDateRange { get; set; } = false;
}
```

Library allows to strike out a text in a table cell or the whole cell. So we have two options to choose from:

```csharp
public enum LinethroughMode
{
    TextOnly,
    FullRow,
}
```

## 4. Implement class ConsoleDemo.

4.1. Create class:

```csharp
namespace Gehtsoft.PDFFlow.LogBook.ConsoleDemo
{
    public class ConsoleDemo
    {
```

## 4.2. **Declare fields**:

Path to the project directory:

```csharp
private static string ProjectDir;
```

Path to input file:

```csharp
private static string OperationJsonFile;
```

Input directory:

```csharp
private static string OperationJsonContent;
```

## 4.3. Implement **method Start**:
### 4.3.1. This method receives name of PDF file to be created:

```csharp
public static void Start(string fileName)
```

### 4.3.2. **Initialize variables** and fields:

```csharp
var pdfFile = Path.Combine(Environment.CurrentDirectory, fileName);
ProjectDir = Directory.GetCurrentDirectory();
int _id = 1;
DateTime? maxDate = DateTime.ParseExact("1/1/1970", "d/M/yyyy", null);
DateTime? minDate = DateTime.ParseExact("1/1/3000", "d/M/yyyy", null);
```

Read log content:

```csharp
OperationJsonFile = Path.Combine(ProjectDir, "Content", "operations_log.json");
OperationJsonContent = File.ReadAllText(OperationJsonFile);
IEnumerable<Operation> OperationData = JsonConvert.DeserializeObject<List<Operation>>(OperationJsonContent);
```

Flags for showing progress in the console:

```csharp
bool flag_25_done = false;
bool flag_50_done = false;
bool flag_75_done = false;
```

Calculate maximum and minimum dates of operations for showing at the last page of PDF file:

```csharp
foreach (Operation item in OperationData)
{
    item.Code = _id.ToString();
    _id++;
    if ((item.Received != null) && (item.Received < minDate))
    {
        minDate = item.Received;
    }
    if ((item.Sent != null) && (item.Sent < minDate))
    {
        minDate = item.Sent;
    }
    if ((item.Received != null) && (item.Received > maxDate))
    {
        maxDate = item.Received;
    }
    if ((item.Sent != null) && (item.Sent > maxDate))
    {
        maxDate = item.Sent;
    }
}
```
### 4.3.3. **Initialize settings** for customizing output.

Here we can set some custom settings describing how our book will look like. RowLayout event fires for every table row, so we use it for outputing progress into console:

```csharp:
var options = new PDFSettings
{
    Padding = new Box(20, 40, 30, 0),
    PaperSize = PaperSize.A4,
    Orientation = PageOrientation.Landscape,
    HeaderLineStyle = Stroke.Solid,
    HeaderOdd = "Operations Log Book Printout",                
    HeaderEven = "Operations Log Book Printout",
    PageChanged = args =>
    {
        var pageNumber = args.PageNumber;
    },
    RowLayout = args =>
    {
        if ((!flag_25_done) && (args.Row.Index / (_id - 1)) >= 0.25)
        {
            flag_25_done = true;
            Console.WriteLine("25% done");
        }
        if ((!flag_50_done) && (args.Row.Index / (_id - 1)) >= 0.5)
        {
            flag_50_done = true;
            Console.WriteLine("50% done");
        }
        if ((!flag_75_done) && (args.Row.Index / (_id - 1)) >= 0.75)
        {
            flag_75_done = true;
            Console.WriteLine("75% done");
        }
    },
    BookName = "Operations Log Book",
    DateOfPrint = DateTime.Now,
    DateRangeStart = minDate,
    DateRangeEnd = maxDate,
    NumberOfRecords = _id-1,
    DateFormat = "MM/dd/yyyy",
    DiscardedLineStyle = Stroke.Solid,
    DiscardedLineDrawMode = LinethroughMode.TextOnly,
    DiscardedLineColor = Color.Black,
    StartingPage = 1,
    DisplayDateRange = true
};
```

### 4.3.4. Create an instanse of **LogBookCoordinator** (this class will be described below) and call it's **Input method** passing OperationData as a parameter:

```csharp
using (IStreamCoordinator coordinator = new LogBookCoordinator(pdfFile, options, startingPage: 0))
{                
    if (File.Exists(pdfFile))
        File.Delete(pdfFile);
    coordinator.Input(OperationData);
    Console.WriteLine("Generating file "+pdfFile);
    Console.WriteLine("");
}
```

# 5. Implement a class LogBookCoordinator

## 5.1. Create interface with three methods for processing entity:
```csharp
public interface IStreamCoordinator:IDisposable
{
    void Input<T>(T data) where T:IEntity;
    void Input<T>(IEnumerable<T> data) where T:IEntity;
    void Input(IDictionary<string, object> data);
}
```

## 5.2. Create class, **declare fields and initialize them** in the constructor:

```csharp
public class LogBookCoordinator : IStreamCoordinator
{
    #region Fields
    private readonly DocumentBuilder _builder;
    private readonly PDFSettings _options;
    private readonly IStream _stream;
    private bool _disposed;
    private readonly bool _continuous;
    private Table _table;        
    private readonly string DateFormat = "MM/dd/yyyy";
    private readonly IEnumerable<Section> _sections;
    #endregion Fields

    #region Constructors
    public LogBookCoordinator(IStream stream, bool continuous = false)
    {
        _stream = stream;
        _builder = stream.Builder;
        _options = stream.Options;
        DateFormat = _options.DateFormat ?? DateFormat;
        stream.Coordinator = this;
        _continuous = continuous;
        _sections = CreateSections();
        if (continuous)
        {
            BuildSections();
        }
    }
    public LogBookCoordinator(string file, PDFSettings options, int startingPage = 0, bool continuous = false) 
        : this(new DocumentStream(file, options) { StartingPage = startingPage }, continuous) { }
    public LogBookCoordinator(Stream stream, PDFSettings options, int startingPage = 0, bool continuous = false) 
        : this(new DocumentStream(stream, options) { StartingPage = startingPage }, continuous) { }
    #endregion Constructors

```

## 5.3. Implement methods **Input**:

If data parameter is single entity, call Input for one operation, otherwise call input for dictionary:
```csharp
public void Input<T>(T data) where T : IEntity
{
    if (data is Operation entity)
    {
        Input(entity);
    }
    else
    {
        Dictionary<string, object> properties = new Dictionary<string, object>();
        foreach (PropertyInfo info in data.GetProperties())
        {
            properties.Add(info.Name, info.GetValue(data));
        }
        Input((IDictionary<string, object>)properties);
    }
}
```

Method which gets enumerable collection of operations and then calls Input method for every single operation:

```csharp
public void Input<T>(IEnumerable<T> data) where T : IEntity
{
    foreach (var item in data)
    {
        Input(item);
    }
}
```

Method gets dictionary and then calls Input method for every single operation: 

```csharp
public void Input(IDictionary<string, object> data)
{
    var entity = new Operation();
    foreach (var pair in data)
    {
        PropertyInfo property = typeof(Operation).GetProperty(pair.Key);
        if (property.CanWrite)
            property.SetValue(entity, pair.Value);
        }
        Input(entity);
    }
```
Method gets one operation, adds a row to the table and writes text to the cells of this row. First 6 columns of a table ("Received" information) will be rendered at the first page and the last 4 columns ("Sent" information) will be rendered at the second page.

If operation is discarded, we strike out the whole row or only a text depending on the setting DiscardedLineDrawMode and add a row with the discard reason.

Add row to the table:

```csharp
public void Input(Operation book)
{
    var row = _table.AddRow();
    row.CellsStyle.SetBackColor(Color.White);
    row.SetBackColor(Color.White);
    row.AddTag(book);
    row.CellsStyle.SetMinHeight(0);
```

Strike out discarded operation calling SetStrikethrough method:

```csharp
    if (book.Discarded)
    {
        row.SetFont(Font.Exo(10));
        row.SetItalic();
        row.SetStrikethrough(_options.DiscardedLineDrawMode == LinethroughMode.FullRow, _options.DiscardedLineColor, _options.DiscardedLineStyle);
    }
```

Add cells with the text to the row by calling AddCellToRow() method returning TableRow, or AddCell() method returning TableCell:

```csharp
    // Received  
    row.AddCell(book.Code).AddTag("id");
    row.AddCellToRow(book.Manufacturer).AddCellToRow(book.Model).AddCellToRow(book.VIN)
        .AddCell(book.Received.HasValue ? book.Received.Value.ToString(DateFormat) : "");
    row.AddCell(book.Source);
    // Sent
    row.AddCell(book.Code).AddTag("id");
    row.AddCell(book.Sent.HasValue ? book.Sent.Value.ToString(DateFormat) : "");                
    row.AddCell(book.Buyer_Name);              
    row.AddCell(book.FullAddress);
```           

For discarded operation add new row and print discard reason there:   

```csharp
    if (book.Discarded && book.DiscardReason != null && book.DiscardReason.Length > 0)
    {
        row = _table.AddRow();                
        row.AddTag(book).SetFont(new Font { Name = FontNames.Exo, Size = 8, Italic = true, Color = Color.Gray })
        .SetHorizontalAlignment(HorizontalAlignment.Left).SetBackColor(Color.FromRgba(1.0, 1.0, 0.9))
        .AddCellToRow("")
        .AddCellToRow(book.DiscardReason)
        .AddCellToRow("").AddCellToRow("").AddCellToRow("").AddCellToRow("")
        .AddCellToRow("").AddCellToRow("").AddCellToRow("").AddCellToRow("");
    }
}
```

## 5.4. **Create sections**.

First section is a cover of our book, second section includes a table with operations from input file, and the third section will contain summary information.
Method CreateSections() will be called from LogBookCoordinator constructor.

```csharp
private IEnumerable<Section> CreateSections()
```

Add cover page:

```csharp
var sections = new List<Section>();
var s1 = new Section();
s1.SetMargins(50).SetSize(() => _options.PaperSize).SetOrientation(() =>_options.Orientation)
    .SetNumerationStyle(NumerationStyle.Arabic)
    .AddParagraph("Operations Log")
    .SetAlignment(HorizontalAlignment.Center)
    .SetFontName(FontNames.Exo).SetFontSize(46)
    .SetMargins(50, 0, 0, 0);
s1.AddParagraph("Book")
    .SetAlignment(HorizontalAlignment.Center)
    .SetFontName(FontNames.Exo).SetFontSize(56)
    .SetMargins(10, 0, 0, 0);            
s1.AddParagraph("Powered by PDFFlow")
    .SetFont(new Font{Name = FontNames.Exo,Size = 10,Color = Color.Black})
    .SetBold().SetAlignment(HorizontalAlignment.Right).Margins.Top = 100;            
sections.Add(s1)
```

Add main section with a table containing operations log. Then set Section's properties (size, orientation and numeration style):

```csharp
var s2 = new Section();
s2.SetMargins(_options.Padding).SetSize(() => _options.PaperSize).SetOrientation(() => _options.Orientation).SetNumerationStyle(NumerationStyle.Arabic).Page.PageNumberStart = _options.StartingPage - 1;
```

Call AddLayouts() method (will be described later) which adds headers and footers above the table and below the table in the current section:

```csharp
AddLayouts(s2);
```

Call Section's method **AddTable()** to add table to the second section and save it to the _table variable. Set repeatHeaders to true. which means that you will see table header at every page, not only at the beginning of a table. Then set needed font, style, color, borders, alignment and other table options:

```csharp
_table = s2.AddTable(table =>
{
    table.SetRepeatHeaders(true).RowLayout = _options.RowLayout;
    var titleFont = new Font
    {
        Name = FontNames.Exo,
        Size = 10,
        Bold = true
    };
    table.ContentRowStyle.Font = titleFont.Clone().SetBold(false);
    table.ContentRowStyle.SetBackColor(Color.White);
    table.SetBackColor(Color.White);
                
    var headerStyle = table.HeaderRowStyle.Clone().SetFont(titleFont)
        .SetBackColor(Color.FromRgba(0.8, 0.8, 0.8))
        .SetHorizontalAlignment(HorizontalAlignment.Left)
        .SetBorderStyle(Stroke.None, Stroke.None);                     
    table.HeaderRowStyle = headerStyle;
    string id = "";
    int rowIndex = 0;
    void FormatRow(TableRow r, string tag)
    {
        if (r.RowType != TableRowType.Title)
        {
            if (r.Tag is Operation book)
            {
                foreach (var cell in r.Cells.Where(x => x.Tag != null && x.Tag.ToString() == tag))
                {
                    var index = r.Cells.IndexOf(cell);
                    var col = table.Columns[index];
                    cell.SetHorizontalAlignment(HorizontalAlignment.Center);                    
                    if (book.Code == id && r.Index != rowIndex)
                    {
                        cell.Content.Clear();
                        cell.Style.Border.Top.Style = Stroke.None;
                    }
                }
                rowIndex = r.Index;
                id = book.Code;
            }
        }
    }
    table.RowAdded = row => { FormatRow(row, "id"); };                
    table.SetPartialBorders(false).SetRepeatHeaders(true).ContentRowStyle.SetBorderStyle(Stroke.None, Stroke.None).SetOverflowAction(_options.TextOverflowAction);
```

Call Table's method **AddTitleRow()**, configure row's style and add cells. You will see title row at every page. Add empty title above the first column calling AddCell(""). Next column we will call "Description of model" and we'll see it at every even page. Then call AddCell("", 5) where second parameter is colspan, which means that next 5 cells will be merged together.

```csharp
    table.AddTitleRow(r =>
    {
        var style = r.CellsStyle.Clone().SetHorizontalAlignment(HorizontalAlignment.Left)
            .SetVerticalAlignment(VerticalAlignment.Bottom).SetBackColor(Color.White)
            .SetMinHeight(25).SetFont(new Font { Name = FontNames.Exo, Size = 13 });
        style.Border = new Border();
        style.SetBorderStyle(Stroke.None);
        style.Border.Top.Style = Stroke.Solid;
        r.AddCell("").SetStyle(style);
        r.AddCell("Description of model").SetStyle(style);
        r.AddCell("", 5).SetStyle(style);
        r.AddCell("Reciept").SetStyle(style);
        r.AddCell("", 3).SetStyle(style);
    });
```

Call method **AddColumnPercent()** with header text as first parameter and value in percents as second parameter to add second header to the table and automatically calculate column's width.
Total width of the columns is 200%, that's why table will be splitted into two pages: 6 columns will be printed at the even page and 4 columns at the odd page.

```csharp
    var headerRowStyle = table.HeaderRowStyle.Clone();                
    table.AddColumnPercent("#", 5).SetStyle(headerRowStyle);
    table.AddColumnPercent("Manufacturer", 24).SetStyle(headerRowStyle);             
    table.AddColumnPercent("Model", 16).SetStyle(headerRowStyle);
    table.AddColumnPercent("VIN", 24).SetStyle(headerRowStyle);
    table.AddColumnPercent("Date Received", 16).SetStyle(headerRowStyle);
    table.AddColumnPercent("Source", 15).SetStyle(headerRowStyle);
    table.AddColumnPercent("#", 5).SetStyle(headerRowStyle);
    table.AddColumnPercent("Date Sent", 16).SetStyle(headerRowStyle);
    table.AddColumnPercent("Buyer Name", 30).SetStyle(headerRowStyle);
    table.AddColumnPercent("Buyer Address", 49).SetStyle(headerRowStyle);
});
sections.Add(s2);
```

Add the last section with the summary information and return collection of Sections:


```csharp
var s3 = new Section();
string dateFormat = DateFormat;
var font = new Font
{
    Name = FontNames.Exo,
    Size = 11f
};
s3.SetMargins(60).SetSize(() => _options.PaperSize).SetOrientation(() => _options.Orientation)
    .SetNumerationStyle(NumerationStyle.Arabic)
    .AddParagraph("Book Name").SetAlignment(HorizontalAlignment.Center)
    .SetMargins(250, 0, 0, 0).SetFont(font);
s3.AddParagraph(_options.BookName).SetAlignment(HorizontalAlignment.Center)
    .SetFont(font).SetBold();
s3.AddParagraph("Date of Print").SetAlignment(HorizontalAlignment.Center)
    .SetMargins(10, 0, 0, 0).SetFont(font);            
s3.AddParagraph(_options.DateOfPrint.Value.ToString(dateFormat))
    .SetAlignment(HorizontalAlignment.Center).SetFont(font).SetBold();
s3.AddParagraph("Date range").SetAlignment(HorizontalAlignment.Center)
    .SetMargins(10, 0, 0, 0).SetFont(font);
s3.AddParagraph(string.Concat(_options.DateRangeStart.Value.ToString(dateFormat), " - ", _options.DateRangeEnd.Value.ToString(dateFormat)))
    .SetAlignment(HorizontalAlignment.Center).SetFont(font).SetBold();
s3.AddParagraph("Number of Records").SetAlignment(HorizontalAlignment.Center)
    .SetMargins(10, 0, 0, 0).SetFont(font);
s3.AddParagraph(_options.NumberOfRecords.ToString()).SetAlignment(HorizontalAlignment.Center)
    .SetFont(font).SetBold();
sections.Add(s3);
return sections;
}
```

Create method BuildSections() to add sections to DocumentBuilder. It can be made by calling DocumentBuilder's method **AddSection()**:

```csharp
private void BuildSections()
{
    foreach (Section section in _sections)
    {
        _builder.AddSection(section);
    }
}
```

# 6. Add repeating headers and footers

Implement AddLayouts() method. Call AddHeader(true) to add Odd header, AddHeader(false) to add Even header. Same with the footers:

```csharp
private void AddLayouts(Section section)
{
    AddHeader(true);  
    AddHeader(false); 
    AddFooter(true);  
    AddFooter(false); 
```

In order to **add header** to the section, create AddHeader() method. Call **section.Layout.AddOddPage()** to create LayoutPage which will be printed only at Odd pages of the section. Call AddEvenPage() to print layout content only at Even pages. Method **AddRepeatingArea()** adds header to the layout. You can add as many repeating areas as you wish. Then add content to the area using configurer action:

```csharp
void AddHeader(bool isOddPage)
{
    string SentOrReceived = isOddPage ? "SENT" : "RECEIVED";
    string DescriptionOrReceipt = isOddPage ? "Receipt" : "Description of Model";
    string HeaderText = isOddPage ? _options.HeaderOdd : _options.HeaderEven;
    LayoutPage LayoutPage = isOddPage ? section.Layout.AddOddPage() : section.Layout.AddEvenPage();
    LayoutPage.AddRepeatingArea(section.Page, 50, areaConfig: area =>
    {
        area.AddTable(table =>
        {
            table.SetBorderStyle(Stroke.None);
            table.Border.SetWidth(0.0f);
            table.Width = 0;
            table.AddRow(row =>
            {
                row.CellsStyle.Border = new Border();
                row.CellsStyle.Border.SetWidth(0.0f);
                row.SetBorderStyle(Stroke.None);
                row.AddCell(SentOrReceived)                            
                    .SetHorizontalAlignment(HorizontalAlignment.Left)
                    .SetFont(Font.Exo(24));
                row.AddCell(HeaderText).SetPadding(0, 0, 10, 0)
                    .SetHorizontalAlignment(HorizontalAlignment.Right)
                    .SetFont(Font.Exo(10));
            });
        });
    });
}
```

**Adding footer** is the same as adding header. The difference is in the optional parameter **isFooter** in the AddRepeatingArea() method:

```csharp
void AddFooter(bool isOddPage)
{
    LayoutPage LayoutPage = isOddPage ? section.Layout.AddOddPage() : section.Layout.AddEvenPage();
    LayoutPage.AddRepeatingArea(section.Page, 30, true, areaConfig: area =>
    {
        area.AddItem<Table>(table =>
        {
            table.SetBorderStyle(Stroke.None);
            table.Border.SetWidth(0.0f);
            table.ContentRowStyle.SetBorderStyle(Stroke.None).Border.SetWidth(0.0f);
            table.AddRow(row =>
            {
                row.CellsStyle.Border = new Border();
                row.CellsStyle.Border.SetWidth(0.0f);
                row.SetBorderStyle(Stroke.None);                                        
                row.AddCell().SetFont(default)
                    .AddParagraph().SetFont(new Font { Name = FontNames.Exo, Size = 10 })
                    .AddTextToParagraph("Page ").AddPageNumber()
                    .AddTextToParagraph(" | ").AddText(_options.BookName).SetBold();
                var parDate = row.AddCell().SetFont(default)
                    .SetHorizontalAlignment(HorizontalAlignment.Right)
                    .AddParagraph().SetFont(new Font { Name = FontNames.Exo, Size = 10 });
                parDate.AddTextToParagraph("Date Of Print ")
                    .AddText(_options.DateOfPrint.Value.ToString("MM/dd/yyyy")).SetBold();
                if (_options.DisplayDateRange && _options.DateRangeStart.HasValue && _options.DateRangeEnd.HasValue)
                {
                    parDate.AddTextToParagraph(" | Date Range ")
                    .AddText($"{_options.DateRangeStart.Value:MM/dd/yyyy} - {_options.DateRangeEnd.Value:MM/dd/yyyy}").SetBold();
                }                           
            });
        });
    });
}    
```

# 7. Dispose stream:
```csharp
public void Dispose()
{
    Dispose(true);
    GC.SuppressFinalize(this);
}
protected virtual void Dispose(bool disposing)
{
    if (_disposed)
        return;
    if (disposing)
    {
        if (_stream != null)
        {
            if (!_continuous)
                BuildSections();
                _stream.Dispose();
        }
    }
    _disposed = true;
}
```
# 8. Generated **PDF file** should look as shown below:

Odd Page:

![Odd page](http://docs.gehtsoftusa.com/bin/res/pdf/LogBookImg2.png)

Even Page:

![Even page](http://docs.gehtsoftusa.com/bin/res/pdf/LogBookImg3.png)

[Download PDF Example](http://docs.gehtsoftusa.com/bin/res/pdf/LogBook.pdf)