# OpenRefine

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/OpenRefine_logo_%282018-present%29.svg/800px-OpenRefine_logo_%282018-present%29.svg.png" width=640>

***

[OpenRefine](https://openrefine.org/) is an open-source desktop application for data cleanup and transformation to other formats, an activity commonly known as [data wrangling](https://en.wikipedia.org/wiki/Data_wrangling). It is similar to spreadsheet applications and can handle [spreadsheet](https://en.wikipedia.org/wiki/Spreadsheet) file formats such as CSV, but it behaves more like a database.

<img src="https://github.com/ua-datalab/AI-for-Public-Health-Professionals/blob/main/images/OpenRefineExample.png" width=900>

### OpenRefine: Guide 

**1. Key Features and Capabilities**
- Clean and transform messy data (detect duplicates, split/join cells, fix errors)
- Explore large datasets interactively without programming
- Reconcile data (link records to standardized values, e.g., linking hospital names to master lists)
- Import/export data in multiple formats: CSV, Excel, TSV, Google Sheets, JSON, etc.
- Track every step with a history of transformations, enabling easy undo/redo

**2. How It Basically Works**
- Load your dataset (CSV, Excel, etc.) into OpenRefine
- Preview and examine data in a table view
- Apply transformations using browser-based tools or simple expressions (no coding required)
- Filter, facet, and cluster data to find and fix inconsistencies
- Export the cleaned dataset for further analysis or sharing

**3. Five Potential Use Cases**
- Clean and standardize patient names, addresses, or diagnoses in survey or registry data
- Normalizing healthcare survey data for consistent analysis
- Remove duplicates and merge records in vaccination or appointment logs
- Auditing and correcting medication lists for inventory management
- Map free-text disease names to standardized codes (ICD-10, SNOMED, etc.)

**4. Benefits of Using OpenRefine**
- Saves time on manual data cleaning, improving data reliability
- Reduces data entry errors, supporting better public health decisions
- No installation required (can be run locally in a browser); free and open-source
- Empowers staff without coding experience to handle complex data tasks

**5. Tutorial References and Further Readings**

- [OpenRefine Download](https://openrefine.org/download.html)
- [OpenRefine GitHub](https://github.com/OpenRefine/OpenRefine)
- [OpenRefine official documentation and tutorials](https://openrefine.org/docs/)
- [OpenRefine Community Forum](https://forum.openrefine.org/)
- [Library Carpentries: Introduction to OpenRefine](https://librarycarpentry.github.io/lc-open-refine/)
- [Data Wrangling Made Easy: An Introduction to OpenRefine (video)](https://youtu.be/NzEWc9OydP8?si=8iWWl6Ut4AFXT9Zv)


<details open>
  <summary><b>6. Example:  General Refine Expression Language (GREL)</b></summary>

The Mass Cell Processor (MCP) is a feature in OpenRefine that allows you to perform operations on multiple cells at once. Here's a guide on how to use it.
  
The MCP feature in OpenRefine lets you apply transformations across multiple cells by writing expressions using the [General Refine Expression Language (GREL)](https://openrefine.org/docs/manual/grel), Python, or other languages.

Here's a step-by-step example:

1. **Open your project** in OpenRefine with your dataset loaded
1. **Select the column** you want to transform by clicking on the column header
1. **Click the dropdown arrow** and select "Edit cells" > "Transform..."
1. **Write your expression** in the expression editor

For example, if you want to convert all text in a column to uppercase:
```
value.toUppercase()
```
The preview will show how your data will be transformed. When satisfied, click "OK" to apply the transformation to all cells in that column.

**Advanced MCP Examples**

**Example 1: Trimming whitespace and standardizing case**
```
value.trim().toLowerCase()
```
**Example 2: Extracting part of a string (first 5 characters)**
```
value.substring(0, 5)
```
**Example 3: Replacing text**
```
value.replace("old text", "new text")
```
**Example 4: Converting date formats**
```
value.toDate("MM/dd/yyyy").toString("yyyy-MM-dd")
```
**Example 5: Using regular expressions**
```
value.match(/\d{3}-\d{3}-\d{4}/)
```

**Common MCP Functions**

* `value.trim()` - Remove leading and trailing whitespace
* `value.replace(s1, s2)` - Replace s1 with s2
* `value.contains(s)` - Check if value contains s
* `value.split(sep)` - Split string into array
* `value.substring(start, length)` - Extract substring
* `value.toNumber()` - Convert to number
* `value.toString()` - Convert to string

</details>

***

Created: 05/13/2025 (C. Lizárraga)

Updated: 05/13/2025 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)