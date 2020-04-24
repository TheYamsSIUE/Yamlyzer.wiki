This page instructs you to create a new table for additional information desired from the YAML file.

## Frontend
- In `/*/Yamlyzer/yamlyzer/yamlview/templates/yamlview`, duplicate any of the three files (index_hosts.html,index_network.html,index_software.html) and rename the file to "index_(_MainKey_).html". 
- Modify the table structure as needed. 
  - For ` <table class="table box-shadow" cellspacing="0" id="tableh">`, modify the id to `tablex` where x is not used by other tables.
  - For <thead>, hardcoding the column names is required.
  - For <tbody>, modify `{% for item in (`_`MainKey`_`) %}` (This _MainKey_ will later be used as object name for dictionary in the backend)
    - `item` is just a variable name but is recommended to use for consistency
- Modify "index.html"
  - Add ` {% include "yamlview/index_(`_`MainKey`_`)).html" %}` to the end of `<div class="tab-content" id="nav-tabContent">...</div>` right below similar lines.
  - Edit JS for sortable/searchable table
    - In `  $(document).ready( function() {/*TableSorter init*/...});`, 
       - First, add any column that does not need to be sorted `$("#tablex thead th:eq(num)").data("sorter", false);`. num is the index of the column (from left to right starting at 0).
       - Second, add the following block below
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
              // if true, filters are collapsed initially, but can be revealed by hovering over the grey bar immediately
              // below the header row. Additionally, tabbing through the document will open the filter row
              // in v2.26.6, this option will also accept a function
              filter_hideFilters : true,
              filter_reset: '.reset'
              }
            }
        );
       ```
       Note that `filter_cssFilter: ['form-control','form-control',...],` should have same numer of columns and 'form-control'.

# Backend
- In `yamlyzer/yamlview/classes/__pycache__`

