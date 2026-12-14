# Movie Rental Data Warehouse Design

**Course:** Data Warehousing / Data Architecture  
**Project:** High-Level Data Warehouse Design from an OLTP Movie Rental System  
**Team members:** Omar Abu Dhair (University ID: 12216884); Mohammad Daraghmeh (University ID: 12240286)  
**Instructor:** Momen Abu Ghazaleh  
**Submission date:** December 14, 2026

## 1. Introduction

The Sakila movie-rental database is an OLTP system. It records day-to-day transactions such as rentals and payments and stores operational details across related tables. Its normalized structure is useful for transaction processing, but answering analytical questions requires joining many tables repeatedly.

This project proposes a dimensional data warehouse organized around rental and payment business processes. Fact tables store measurable events, while dimensions provide the descriptive context used to group and filter those events. The accompanying Jupyter notebook demonstrates a course-level ETL flow from MySQL Sakila into a separate MySQL target database.

## 2. Business Questions

The proposed warehouse is designed to answer these questions:

1. Which films are rented most often? This helps identify popular titles.
2. Which films generate the highest payment revenue? This supports film performance analysis.
3. Which categories have the most rentals and payment revenue? This helps compare customer interest and revenue by genre.
4. Which stores generate the highest payment revenue? This supports store performance comparisons.
5. Which customers rent most often and generate the most revenue? This helps describe customer activity.
6. How many rentals and how much revenue are associated with each staff member? This supports operational performance analysis.
7. How do rentals and revenue change over time? A date dimension supports day, month, quarter, and year reporting.
8. Which cities and countries are associated with the most active customers? Customer location attributes support geographic analysis.

The notebook demonstrates film rental counts, revenue by film, category rental and revenue totals, and store revenue. The dimensional design also supports the customer, staff, location, and time questions.

## 3. Dimensional Model Design

### 3.1 Selected business processes

The selected processes are **film rental transactions** and **payment transactions**. They are separate processes and therefore use separate fact tables. A rental row measures rental activity; a payment row measures money received. Payment amount is not stored in the rental fact because a payment is a separate event.

### 3.2 Fact tables and grain

| Fact table | Grain: one row represents | Measures | Main dimensions |
|---|---|---|---|
| `fact_rental` | One rental transaction (`rental_id`) | `rental_count` = 1; elapsed rental days may be calculated from rental and return dates when returned | Date (rental and return roles), Customer, Film, Store, Staff |
| `fact_payment` | One payment transaction (`payment_id`) | `payment_amount`; `payment_count` = 1 | Date (payment role), Customer, Film, Store, Staff |

`rental_id` and `payment_id` identify source transactions and can be retained as degenerate transaction identifiers. A payment is associated with a film through payment → rental → inventory → film. A null return date is valid for a rental that has not yet been returned.

### 3.3 Dimension tables

| Dimension | Example attributes | Source OLTP tables | Purpose |
|---|---|---|---|
| `dim_date` | Date key, full date, day, month, quarter, year, weekday | Rental, Payment | Supports time analysis. Date is used in different roles for rental date, return date, and payment date. |
| `dim_customer` | Customer ID, name, email, active status, address, district, city, country | Customer, Address, City, Country | Supports customer and geographic analysis. |
| `dim_film` | Film ID, title, description, release year, rating, rental duration, rental rate, language | Film, Language | Supports film popularity and revenue analysis. |
| `dim_category` | Category ID, category name | Category | Groups films by category. |
| `dim_store` | Store ID, address, district, city, country | Store, Address, City, Country | Supports store and location comparisons. |
| `dim_staff` | Staff ID, name, email, active status, store | Staff | Supports staff performance analysis. |

Dimension primary keys should be warehouse-generated **surrogate keys**. Source IDs are retained as business identifiers so ETL can look up the corresponding surrogate key before loading facts.

### 3.4 Film-category bridge

A film can belong to more than one category, and each category can contain many films. `bridge_film_category` stores one row for each unique film-category pair. Its key is the pair (`film_key`, `category_key`). The film remains one row in `dim_film`; category membership is stored in the bridge rather than duplicating the film dimension.

When category totals are calculated, a film associated with multiple categories contributes to each of them. Therefore, category subtotals can add up to more than the overall total across films. This is expected for this many-to-many relationship.

### 3.5 Schema choice

The design is a **fact constellation (galaxy) with a bridge table**: rental and payment facts share conformed dimensions, and the bridge resolves the many-to-many film-category relationship.



## 4. Dimensional Model Diagram

The diagram shows the fact tables, dimensions, primary keys, foreign keys, shared dimensions, and the film-category bridge.

```mermaid
erDiagram
    DIM_DATE ||--o{ FACT_RENTAL : rental_date
    DIM_DATE o|--o{ FACT_RENTAL : return_date
    DIM_DATE ||--o{ FACT_PAYMENT : payment_date
    DIM_CUSTOMER ||--o{ FACT_RENTAL : customer
    DIM_CUSTOMER ||--o{ FACT_PAYMENT : customer
    DIM_FILM ||--o{ FACT_RENTAL : film
    DIM_FILM ||--o{ FACT_PAYMENT : film
    DIM_STORE ||--o{ FACT_RENTAL : store
    DIM_STORE ||--o{ FACT_PAYMENT : store
    DIM_STAFF ||--o{ FACT_RENTAL : staff
    DIM_STAFF ||--o{ FACT_PAYMENT : staff
    DIM_FILM ||--o{ BRIDGE_FILM_CATEGORY : film
    DIM_CATEGORY ||--o{ BRIDGE_FILM_CATEGORY : category

    DIM_DATE {
        int date_key PK
        date full_date
        int day_number
        int month_number
        int quarter_number
        int year_number
    }
    DIM_CUSTOMER {
        int customer_key PK
        int customer_id
        string full_name
        string email
        string active_status
        string city
        string country
    }
    DIM_FILM {
        int film_key PK
        int film_id
        string title
        int release_year
        string rating
        int rental_duration
        string language
    }
    DIM_CATEGORY {
        int category_key PK
        int category_id
        string category_name
    }
    DIM_STORE {
        int store_key PK
        int store_id
        string city
        string country
    }
    DIM_STAFF {
        int staff_key PK
        int staff_id
        string full_name
        string active_status
    }
    BRIDGE_FILM_CATEGORY {
        int film_key PK, FK
        int category_key PK, FK
    }
    FACT_RENTAL {
        int rental_id PK
        int rental_date_key FK
        int return_date_key FK
        int customer_key FK
        int film_key FK
        int store_key FK
        int staff_key FK
        int rental_count
    }
    FACT_PAYMENT {
        int payment_id PK
        int payment_date_key FK
        int customer_key FK
        int film_key FK
        int store_key FK
        int staff_key FK
        decimal payment_amount
        int payment_count
    }
```

## 5. ETL Design

### 5.1 Extract

The source is the Sakila MySQL database. Extract `rental` and `payment` for the two transaction facts. Extract `inventory` to connect rentals and payments to films and stores. Extract `customer`, `film`, `language`, `category`, `film_category`, `store`, `staff`, `address`, `city`, and `country` to build descriptive dimensions and the film-category bridge. Extract transaction dates for the date dimension.

The notebook uses SQL queries to select source fields and join related OLTP tables. It reads source query results into Pandas DataFrames with `read_sql`.

### 5.2 Transform

- Preserve the grain: one record per rental in `fact_rental` and one record per payment in `fact_payment`.
- Set `rental_count` and `payment_count` to 1 so event counts can be summed.
- Keep payment amount as a measure of the payment fact.
- Join customer and store records to address, city, and country for readable location attributes.
- Connect payment to film through its rental and inventory records.
- Keep one row per film and one row per category; store film-category pairs in the bridge.
- In the full dimensional design, create surrogate keys for dimensions and look them up when loading facts. The current notebook prototype retains Sakila IDs to demonstrate the ETL methods covered in class without adding unintroduced key-generation code.
- Build date keys from rental, return, and payment dates in the full design. Date-dimension generation is described by the model but not implemented in the current notebook prototype.
- Preserve missing return dates as null because they may represent rentals that are still open.

### 5.3 Load

Load dimensions before facts so fact records can reference the corresponding dimension keys. Load the film-category bridge after film and category. Load `fact_rental` and `fact_payment` after their dimensions. The notebook demonstrates this order and loads DataFrames into MySQL using Pandas `to_sql` with `if_exists="replace"` and `index=False`. This is a repeatable classroom prototype: each run replaces the target tables. A production incremental load would use insert/update logic and maintain surrogate-key mappings; that behavior is outside the notebook implementation.

## 6. Data Quality Considerations

The notebook includes exploratory and post-load checks for row/column shape, data types, missing values, and duplicate rows. The ETL design should also apply these rules:

1. **Grain uniqueness:** `rental_id` must occur once in `fact_rental`; `payment_id` must occur once in `fact_payment`.
2. **Dimension business-key uniqueness:** each source customer, film, store, and staff ID should map to one dimension record.
3. **Referential integrity:** every fact foreign key should match a row in its dimension; every bridge pair should match an existing film and category.
4. **Valid measures:** payment amounts should be non-negative; rental and payment count measures should equal 1 per transaction row.
5. **Valid dates:** a returned rental should not have a return date earlier than its rental date. A missing return date is allowed for an open rental.
6. **Row-count reconciliation:** compare source and loaded transaction counts to identify missing or duplicated records.
7. **Many-to-many handling:** each film-category pair should occur once in the bridge. Category subtotals may exceed the overall film total because a film may belong to several categories.

Do not remove every row with a missing value: a null return date has a valid business meaning. Any duplicate removal should be based on the appropriate business key and grain, not on assumptions about whole-row equality.

## 7. Conclusion

The proposed design organizes the movie-rental data around two clear business processes: rentals and payments. Separate fact tables preserve each process’s grain, while shared date, customer, film, store, and staff dimensions support consistent analysis. A film-category bridge represents the many-to-many category relationship without duplicating films. The ETL plan explains how the Sakila OLTP data is extracted, transformed, loaded, and checked. The notebook provides a MySQL and Pandas demonstration of the classroom ETL pattern; the date dimension and surrogate-key mapping remain part of the high-level design rather than the physical prototype.

## Submission checklist

- Team names and university IDs, instructor, and submission date are listed above.
- Keep the report and the working notebook in the same GitHub project folder.
- Save the notebook after its successful run so the output tables and charts are included.
- Confirm the report diagram renders on GitHub, or export the Mermaid diagram as an image if the instructor requires an image file.
- Add the GitHub repository link when submitting.
