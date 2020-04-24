This page instructs you to create a new table for additional information desired from the YAML file.

## Frontend
  - In `/*/Yamlyzer/yamlyzer/yamlview/templates/yamlview`, duplicate any of the three files (index_hosts.html,index_network.html,index_software.html) and rename the file to "index_(_MainKey_).html". 
  - Modify the table structure as needed. 
    - For ` <table class="table box-shadow" cellspacing="0" id="tableh">`, modify the id to `tablex` where x is not used by other tables.
    - For <thead>, hardcoding the column names is required.
    - For <tbody>, modify `{% for item in (`_`MainKey`_`) %}` (This _MainKey_ will later be used as object name for dictionary in the backend)
    > `item` is just a variable name but is recommended to use for consistency
  - Modify "index.html"
    - Add ` {% include "yamlview/index_(`_`MainKey`_`)).html" %}` to the end of `<div class="tab-content" id="nav-tabContent">...</div>` right below similar lines.
    - Edit JS for sortable/searchable table
      - In `  $(document).ready( function() {/*TableSorter init*/...});`, 
       1. Add any column that does not need to be sorted `$("#tablex thead th:eq(num)").data("sorter", false);`. num is the index of the column (from left to right starting at 0).
       2. Add the following block below
       ```    
        $("#tablex").tablesorter(
            {theme : "bootstrap",
              sortReset: true,
              headers: { 1: { filter: false }},
              widgets: ["filter"],
              widgetOptions : {
                
              // include column filters
              //filter_columnFilters: true,
              filter_placeholder: { search : 'Search' },
              filter_saveFilters : true,
              filter_cssFilter: [
                'form-control',
                'form-control',
                'form-control'
              ],
              // hide filter row when table is empty
              filter_hideEmpty : true,
              filter_hideFilters : true,
              filter_reset: '.reset'
              }
            }
        );
       ```
      >  Note that `filter_cssFilter: ['form-control','form-control',...],` should have same number of columns and 'form-control'.

> Some weird thing happen to github markdown where the below section appears to be sublist of the above section -- they are parallel.

## Backend
- In `yamlyzer/yamlview/classes/__pycache__`, duplicate any of the existing parsers (such as hosts.py and networks.py) and rename it to _MainKey_.py, modify the file parsing as needed.
- In parse.py
  1. add `from .mainKey import MainKey`
  2. in `def __init__(...): `, init `self.mainKey={}`
  3. in `def getData(self): `, add `self.mainKey=MainKey.render(docs)`. 
  4. In return line, add `"mainKey":self.mainKey` in the {} block. 


