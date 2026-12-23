# Purple -- Online Shopping Website

## Smart Retail Management System \| Week 02 -- ER Model

This folder contains the Week 02 Entity--Relationship (ER) model
deliverables for **Purple**, based on the Week 01 Software Requirements
Specification (SRS).

## Project overview

Purple is an online shopping website. Its database supports product
categories and catalogue management, inventory, customer accounts,
checkout and orders, payment recording, supplier details, employee
roles, reports and audit logging.

## Files

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `ER_diagram.png`                    Image version of the ER diagram.

  `ER_diagram.pdf`                    Printable PDF version of the ER
                                      diagram.

  `entities.docx`                     Companion document explaining
                                      entities, attributes, keys,
                                      relationships, cardinality,
                                      participation, modelling features
                                      and assumptions.

  `README.md`                         Project and submission information.
  -----------------------------------------------------------------------

## Main entities

-   `CATEGORY` -- product category information.
-   `PRODUCT` -- product name, price, stock quantity, reorder level and
    active status.
-   `SUPPLIER` -- supplier and contact details.
-   `CUSTOMER` -- registered customer account details.
-   `EMPLOYEE` -- staff details and role.
-   `SALES_ORDER` -- customer order, date, status, delivery fee,
    discount and total.
-   `ORDER_ITEM` -- products, quantities and prices within an order.
-   `PAYMENT` -- amount, method, status and gateway reference.
-   `AUDIT_LOG` -- records important create, update and delete actions.

Supporting entities `PERSON` and `STORE` are added to demonstrate the
ISA hierarchy and ternary relationship required by the Week 02 guide.

## Important SRS relationship rules

-   Every product belongs to exactly one category and exactly one
    supplier.
-   A customer can place zero or many orders; each order belongs to one
    customer.
-   An order contains one or more order items; each item belongs to one
    order.
-   Each order item refers to one product; a product may appear in many
    order items.
-   An order can have zero or one payment record because
    `PAYMENT.order_id` is unique in the SRS.
-   An order is marked `Confirmed` only after a successful payment is
    recorded.
-   Employee activities are associated with audit log records.

## Required modelling features

1.  **Ternary relationship -- `SUPPLIES_TO`:** connects `SUPPLIER`,
    `PRODUCT` and `STORE`. The model preserves the SRS rule that each
    product has exactly one supplier. `STORE` is an added assumption
    because the SRS does not specify multiple stores.
2.  **ISA hierarchy:** `PERSON` is the parent entity; `CUSTOMER` and
    `EMPLOYEE` are subtypes. This is an additional modelling structure,
    not explicitly specified in the SRS.
3.  **Composition:** `ORDER_ITEM` depends on its owning `SALES_ORDER`.
    The SRS primary key `order_item_id` is retained.
4.  **Aggregation:** the `SUPPLIES_TO` arrangement is treated as a unit
    that an `EMPLOYEE` can approve through `APPROVES`. This approval
    process is an added assumption for the Week 02 feature.

## Derived values

-   `Line_Total = Quantity × Unit_Price`
-   `Total_Amount = Sum of Line_Totals + Delivery_Fee − Discount_Amount`

These are logically derived from order items and order-level charges.

## Example transaction for verification

One customer places an order containing two items:

-   Face Cream: 2 × ₹50 = ₹100
-   Shampoo: 1 × ₹120 = ₹120
-   Subtotal: ₹220
-   Delivery fee: ₹30
-   Discount: ₹20
-   Order total and successful payment: ₹230

The order begins as `Pending Payment`, changes to `Confirmed` after
successful payment, stock is reduced, and relevant actions are recorded
in `AUDIT_LOG`.

## Assumptions and notes

-   `PERSON`, `STORE` and `APPROVES` are added to satisfy the Week 02
    modelling-feature requirements; they are not explicitly specified in
    Week 01.
-   The ternary relationship must preserve the SRS rule that every
    product has exactly one supplier.
-   `ORDER_ITEM` keeps `order_item_id` as its primary key; it is not
    replaced with a partial `Line_No` key.
-   `PAYMENT.order_id` is unique, so the model allows at most one
    payment record per order.
-   Confirm additional assumptions with the project supervisor before
    implementation.

## Submission checklist

-   [ ] `ER_diagram.png` included.
-   [ ] `ER_diagram.pdf` included.
-   [ ] `entities.docx` included.
-   [ ] Attributes and keys checked against Week 01 SRS.
-   [ ] Cardinality and participation checked.
-   [ ] Diagram is readable at print size.
-   [ ] Files committed to `week02_er_model/` in `smart-retail-rdbms`.

## Git commands

Run these commands from the root of the `smart-retail-rdbms` repository:

``` bash
git add week02_er_model/
git commit -m "Add Week 02 ER model and documentation"
git push
```
