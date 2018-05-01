Follow these steps to setup Power Porfolio

1. Clone or download this project
2. rename PowerPortfolio_clean.xlsx to PowerPortfolio.xlsx or copy as PowerPortfolio.xlsx
3. open powerportfolio.xls and modify MinDate(at 'settings' sheet) to fit your portfolio start date.
4. Add or remove currencies from 'Currencys" table (at 'Currencies' sheet).
5. Add or remove Currencies from 'Symbols' table (at 'Securities' sheet) to fit your currencies which set in above step.
6. open Scripts\psConfig.txt, Modify <MinDate> section is same as MinDate which set in step 3.
7. Make sure <ExcelFile> section excel file name is correct.
8. open Command Prompt window and run UpdatePSDate.bat. Make sure a green text appear.
   > `"***** Generated PPS files were checked - no issues found *****"` 

9. Rename PowerPortfolio_demo.pbix to PowerPortfolio.pbix
10. Modify 'Data source settings' to your directory.
11. Refresh data.
