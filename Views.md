## There is a list and output of views from db

`Show_Orders View`
| id\_order | product\_name | price | quantity | total\_price | payment\_type | Date\_ | cashier | Adress | id\_payment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | americano | 17 | 1 | 17 | CARD | 2022-01-28 | Bolsoi Valentina | str.Stefan cel Mare 47 | 1 |
| 2 | cappucino | 22 | 2 | 44 | CASH | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 2 |
| 3 | americano | 17 | 5 | 85 | CASH | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 2 |
| 4 | cappucino | 22 | 5 | 110 | CARD | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 3 |
| 5 | mochaccino | 25 | 2 | 50 | CARD | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 3 |


`Orders_Current_Month View`
| id\_order | product\_name | price | quantity | total\_price | payment\_type | Date\_ | cashier | Adress | id\_payment |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | americano | 17 | 1 | 17 | CARD | 2022-01-28 | Bolsoi Valentina | str.Stefan cel Mare 47 | 1 |
| 2 | cappucino | 22 | 2 | 44 | CASH | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 2 |
| 3 | americano | 17 | 5 | 85 | CASH | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 2 |
| 4 | cappucino | 22 | 5 | 110 | CARD | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 3 |
| 5 | mochaccino | 25 | 2 | 50 | CARD | 2022-01-29 | Bolsoi Valentina | str.Stefan cel Mare 47 | 3 |


`Schedule View`
| id\_schedule | Name | Adress | date\_ |
| :--- | :--- | :--- | :--- |
| 1 | Bolsoi Valentina | str.Stefan cel Mare 47 | 2022-01-28 |
| 2 | Bolsoi Valentina | str.Stefan cel Mare 47 | 2022-01-29 |
| 5 | Covrig Petru | str.Cuza Voda 128 | 2022-01-28 |
| 6 | Covrig Petru | str.Cuza Voda 128 | 2022-01-29 |
| 4 | Frunza Sanda | str.Stefan cel Mare 47 | 2022-01-21 |
| 3 | Frunza Sanda | str.Stefan cel Mare 47 | 2022-01-30 |
| 7 | Zgardan Razvan | str.Cuza Voda 128 | 2022-01-30 |
| 8 | Zgardan Razvan | str.Cuza Voda 128 | 2022-01-31 |


`Payment_Statistics View`
| Id\_Payment | Paid | payment\_date | Adress | Cashier |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 17 | 28-01-2022 | str.Stefan cel Mare 47 | Bolsoi Valentina |
| 2 | 129 | 29-01-2022 | str.Stefan cel Mare 47 | Bolsoi Valentina |
| 3 | 160 | 29-01-2022 | str.Stefan cel Mare 47 | Bolsoi Valentina |


`Payments_For_Today View`
| Id\_Payment | Paid | Payment\_Date | Adress | Cashier |
| :--- | :--- | :--- | :--- | :--- |


`Payments_Current_Month View`
| Id\_Payment | Paid | Payment\_Date | Adress | Cashier |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 17 | 28-01-2022 | str.Stefan cel Mare 47 | Bolsoi Valentina |
| 2 | 129 | 29-01-2022 | str.Stefan cel Mare 47 | Bolsoi Valentina |
| 3 | 160 | 29-01-2022 | str.Stefan cel Mare 47 | Bolsoi Valentina |
