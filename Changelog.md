### 1.0.0-rc.2
* fixed date parsing errors

### 1.0.0-rc.1
* added new features
  * event mode
      * new events
	  	* Workbook : 'done', 'error'
		* Sheet : 'row', 'done', 'error'
	  * new function
	  	* Workbook : work
* deprecated some functions
	* workbook.cleanUp();

### 0.4.2
* added another way to encoding.
	* TextDecoder

### 0.4.1
* fixed a error handling BOUNDSHEET.
* converted Buffer to Uint8Array.
* update iconv-lite version.
* cherry pick v0.3.6 into this branch.

### 0.4.0
* refactored to minimize memory usage and handle large xls files.

### 0.3.8
* updated update iconv-lite version
	* v0.2.11 to v0.6.2
* fixed iconv-lite supported encoding names

### 0.3.7
* fixed deriveEncoding() call error.

### 0.3.6
* fixed XL_ARRAY parsing error.
* fixed fuction deriveEncoding() call missing.
* fixed missing 'use strict' in common.js.

### 0.3.5
* fixed a error handling BOUNDSHEET.

### 0.3.4
* rename './test'  to './examples'.
* fixed example error.

### 0.3.3
* fixed a deprecation warning
	* Calling an asynchronous function without callback is deprecated.

### 0.3.2
* fixed util.format() method format specifier error.
* code formatting with Prettier.
### 0.3.0
* fixed a deprecation warning
	* 'new Buffer(size)' or 'new Buffer(array)' emits a deprecation warning.
	
### 0.2.5
* fixed bugs
	* crash when opening an EXCEL file contained hyperlink, text box, form control, note, table.

### 0.2.4
* used lowerCamelCase for inner variables, properties and function names.  
    * moved to javascript naming conventions from python.
* added 'toCountryName' function
* added 'lastUser' property
* fixed bugs

### 0.2.2
* fixed bugs

### 0.2.1  
* added 'onDemand' option
* add api
	* workbook.cleanUp()
* fixed bugs

### 0.2.0
* changed api  

|Before | After|
|-----------|-----------|
|workbook.nsheets | workbook.sheet.count|
|workbook.codepage | workbook.codePage|
|workbook.sheets() function | workbook.sheets property|
|workbook.sheetByIndex() | workbook.sheet.byIndex()|
|workbook.sheetByName() | workbook.sheet.byName()|
|workbook.sheetNames() function | workbook.sheetNames property|
|workbook.sheetList | removed, recommand workbook.sheetNames property|
|workbook.getSheets() | removed, inner function|
|workbook.fakeGlobalsGetSheet() | removed, inner function|
|workbook.getBOF() | removed, inner function|
|workbook.datemode | workbook.dateMode|
|sheet.ncols | sheet.column.count|
|sheet.nrows | sheet.row.count|
|sheet.number | sheet.index|
|sheet.cellValue() | sheet.cell.getRaw()|
|sheet.cellObj() | removed|
|sheet.cellType() | sheet.cell.getType()|
|sheet.cellXFIndex() | sheet.cell.getXFIndex()|
|sheet.row() | sheet.row.getValues()|
|sheet.rowLength() | sheet.row.getCount()|
|sheet.rowTypes() | sheet.row.getTypes()|
|sheet.rowValues() | sheet.row.getValues()|

* fixed bugs

### 0.1.2  
* fixed bugs

### 0.1.0
* first commit
	