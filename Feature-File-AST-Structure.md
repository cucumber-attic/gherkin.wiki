## Feature
* location : Location
* language : string
* tags : list of Tag
* keyword : string
* title : string
* description: string
* background : Background
* feature_elements : list of (Scenario or Scenario Outline)
* comments : list of Comment

## Background
* location : Location
* keyword : string 
* title : string
* description: string
* steps : list of Step

## Scenario
* location : Location
* tags : list of Tag
* keyword : string 
* title : string
* description: string
* steps : list of Step

## ScenarioOutline
* location : Location
* tags : list of Tag
* keyword : string 
* title : string
* description: string
* steps : list of OutlineStep
* examples_tables : list of ExamplesTable

## ExamplesTable
* location : Location
* tags : list of Tag
* keyword : string 
* title : string
* description: string
* header : TableRow
* example_rows : list of TableRow

## Step
* location : Location
* keyword : string 
* name : string
* data_table_arg : DataTable
* doc_string_arg : DocString

## OutlineStep
like Step

## DocString
* location : Location
* content_type : ???
* content : string

## DataTable
* location : Location
* rows : list of TableRow

## TableRow
* location : Location
* cells : list of string

## Tag
* location : Location
* name : string

## Comment
* location : Location
* value : string

## Location
* filepath : string
* line_number : int
* line_position : int