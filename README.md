# 🏠 Urban Home Insight — Data Cleaning (SQL)

A SQL data-cleaning portfolio project on the **Nashville Housing** dataset, focused on turning a messy raw property-sales table into an analysis-ready one.

## 📌 What This Covers

- **Standardizing date formats** (converting `SaleDate` to a proper `DATE` type)
- **Populating missing `PropertyAddress` values** by self-joining on matching `ParcelID`
- **Splitting combined address fields** into separate `Address`, `City`, and `State` columns (for both property and owner addresses)
- **Standardizing categorical values** (e.g. normalizing `Y`/`N` to `Yes`/`No` in `SoldAsVacant`)
- **Identifying and removing duplicate rows** using `ROW_NUMBER()` with `PARTITION BY`
- **Dropping unused columns** after cleaning

## 🛠️ Techniques Used

- Self-joins for null-value backfilling
- `SUBSTRING` / `CHARINDEX` and `PARSENAME` for string splitting
- `CASE` statements for value standardization
- Window functions (`ROW_NUMBER() OVER (PARTITION BY ...)`) for duplicate detection
- `ALTER TABLE` / `UPDATE` / `DROP COLUMN` for schema cleanup

## 📂 Files

- [`Urban Home Insight(Data Cleaning) .sql`](<Urban Home Insight(Data Cleaning) .sql>) — full cleaning script, step by step

## 🧰 Tech Stack

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
