# Project 03 - Workbook & Worksheet Basics

This project helps you practice working with multiple worksheets in a single workbook.

## ✅ Goal

- Use multiple worksheets to organize related data.
- Learn how to navigate between sheets and use basic formulas.

## 📄 What to do

1. Open `sales-by-region.csv` in Excel.
2. Create a new worksheet in the same workbook named **Summary**.
3. In **Summary**, enter a table that summarizes total sales by region.
   - For example, use a formula like `=SUMIF('sales-by-region'!B:B, "East", 'sales-by-region'!C:C)`.
4. Try creating a second worksheet named **Top Products** and copy the table header from `sales-by-region`.

## 🧠 Notes

- Each worksheet is like a separate page inside the same file.
- You can reference cells across sheets using `SheetName!Cell`.
- Keep related data together (e.g., all regional sales in one sheet, a summary in another).
