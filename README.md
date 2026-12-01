DBMS Assignment 1 — CampusBites ER Diagram

Summary:

This repository contains the conceptual Entity-Relationship Diagram (ERD) and rule analysis for CampusBites, a campus food delivery app for REVA University. Built in draw.io using Chen notation, the model maps 15 business rules into 10 singular entities (Restaurant, MenuItem, Customer, Address, Order, OrderItem, Rider, Payment, Rating, and PromoCode) with no foreign keys inside entity rectangles.

Key Design Features:

Weak Entity & Identifying Relationship: OrderItem (double rectangle) depends on Order via contains (double diamond) to store quantity and price_at_time, resolving the M:N link between Order and MenuItem.

Unary Relationship: Rider — refers — Rider with referrer (1) and referred (N) role names.

Constraints & Legend: Underlined unique keys (email, licence_number, code), cardinalities (1, N, M), single/double participation lines, and a notation legend.

Files Included:

PGCET2601299_Mohammed_Husain_Farhan_ERD.pdf — Report with 15-rule analysis, ERD, validation table, owner questions, and reflection.

PGCET2601299_Mohammed_Husain_Farhan_ERD.drawio — Editable draw.io diagram source file.

README.md — Repository summary.
