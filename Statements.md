These are the statements used in the application:

# runSQL

The statements are in the sql files.

# runLoader

```
INSERT INTO benchmarksql.district 
(d_id, d_w_id, d_ytd, d_tax, d_next_o_id, d_name, d_street_1, d_street_2, d_city, d_state, d_zip) 
VALUES 
(?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?);

INSERT INTO benchmarksql.item
(i_id, i_name, i_price, i_data, i_im_id)
VALUES
(?, ?, ?, ?, ?)

INSERT INTO benchmarksql.customer 
(c_id, c_d_id, c_w_id, c_discount, c_credit, c_last, c_first, c_credit_lim, c_balance, c_ytd_payment, c_payment_cnt, c_delivery_cnt, c_street_1, c_street_2, c_city, c_state, c_zip, " + "c_phone, c_since, c_middle, c_data) 
VALUES
(?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)

INSERT INTO benchmarksql.history 
(hist_id, h_c_id, h_c_d_id, h_c_w_id, h_d_id, h_w_id, h_date, h_amount, h_data)
VALUES
(?, ?, ?, ?, ?, ?, ?, ?, ?)

INSERT INTO benchmarksql.oorder 
(o_id, o_w_id,  o_d_id, o_c_id, o_carrier_id, o_ol_cnt, o_all_local, o_entry_d)
VALUES
(?, ?, ?, ?, ?, ?, ?, ?)

INSERT INTO benchmarksql.order_line 
(ol_w_id, ol_d_id, ol_o_id, " + "ol_number, ol_i_id, ol_delivery_d, ol_amount, ol_supply_w_id, ol_quantity, ol_dist_info)
VALUES
(?, ?, ?, ?, ?, ?, ?, ?, ?, ?)

INSERT INTO benchmarksql.new_order
(no_w_id, no_d_id, no_o_id)
VALUES
(?, ?, ?)

INSERT INTO benchmarksql.stock 
(s_i_id, s_w_id, s_quantity, s_ytd, s_order_cnt, s_remote_cnt, s_data, s_dist_01, s_dist_02, s_dist_03, s_dist_04, s_dist_05, s_dist_06, s_dist_07, s_dist_08, s_dist_09, s_dist_10)
VALUES
(?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)

INSERT INTO benchmarksql.warehouse 
(w_id, w_ytd, w_tax, w_name, w_street_1, w_street_2, w_city, w_state, w_zip)
VALUES
(?, ?, ?, ?, ?, ?, ?, ?, ?)
```

# runBenchmark

These are the statement run during a benchmark.

## deliveryTransaction

```
SELECT
 no_o_id
FROM benchmarksql.new_order
WHERE no_d_id = ?
AND no_w_id = ?
ORDER BY no_o_id ASC;

DELETE FROM benchmarksql.new_order 
WHERE no_d_id = ? 
 AND no_w_id = ? 
 AND no_o_id = ? "

SELECT
 o_c_id
FROM benchmarksql.oorder
WHERE o_id = ?
AND o_d_id = ?
AND o_w_id = ?

UPDATE benchmarksql.oorder
SET
 o_carrier_id = ?
WHERE o_id = ?
 AND o_d_id = ?
 AND o_w_id = ?

UPDATE benchmarksql.order_line 
SET 
 ol_delivery_d = ? 
WHERE ol_o_id = ? 
 AND ol_d_id = ? 
 AND ol_w_id = ? 

SELECT
 SUM(ol_amount) AS ol_total
FROM benchmarksql.order_line
WHERE ol_o_id = ?
 AND ol_d_id = ?
 AND ol_w_id = ?

UPDATE benchmarksql.customer
SET
 c_balance = c_balance + ?, 
 c_delivery_cnt = c_delivery_cnt + 1 
WHERE c_id = ?
 AND c_d_id = ?
 AND c_w_id = ?
```

## orderStatusTransaction

```
SELECT
 count(*) AS namecnt
FROM benchmarksql.customer
WHERE c_last = ? 
 AND c_d_id = ?
 AND c_w_id = ?

SELECT
 c_balance,
 c_first,
 c_middle,
 c_id
FROM benchmarksql.customer
WHERE c_last = ?
 AND c_d_id = ?
 AND c_w_id = ?
ORDER BY
 c_w_id,
 c_d_id,
 c_last,
 c_first

SELECT
 c_balance,
 c_first,
 c_middle,
 c_last
FROM benchmarksql.customer
WHERE c_id = ?
 AND c_d_id = ?
 AND c_w_id = ?

SELECT
 MAX(o_id) AS maxorderid
FROM benchmarksql.oorder
WHERE o_w_id = ?
 AND o_d_id = ?
 AND o_c_id = ?

SELECT
 o_carrier_id,
 o_entry_d
FROM benchmarksql.oorder
WHERE o_w_id = ?
 AND o_d_id = ?
 AND o_c_id = ?
 AND o_id = ?

SELECT
 ol_i_id,
 ol_supply_w_id,
 ol_quantity,
 ol_amount,
 ol_delivery_d
FROM benchmarksql.order_line
WHERE ol_o_id = ?
 AND ol_d_id =?
 AND ol_w_id = ?
```

## newOrderTransaction

```
SELECT
 c_discount,
 c_last,
 c_credit,
 w_tax
FROM benchmarksql.customer, benchmarksql.warehouse
WHERE w_id = ?
 AND w_id = c_w_id
 AND c_d_id = ?
 AND c_id = ?

SELECT
 d_next_o_id,
 d_tax
FROM benchmarksql.district
WHERE d_id = ?
 AND d_w_id = ?
FOR UPDATE

INSERT INTO benchmarksql.NEW_ORDER
 (no_o_id, no_d_id, no_w_id) 
 VALUES
 ( ?, ?, ?)

UPDATE benchmarksql.district
SET
 d_next_o_id = d_next_o_id + 1
WHERE d_id = ?
 AND d_w_id = ?

INSERT INTO benchmarksql.OORDER
 (o_id, o_d_id, o_w_id, o_c_id, o_entry_d, o_ol_cnt, o_all_local)
 VALUES
 (?, ?, ?, ?, ?, ?, ?)

SELECT
 i_price,
 i_name,
 i_data
FROM benchmarksql.item
WHERE i_id = ?

SELECT
 s_quantity,
 s_data,
 s_dist_01,
 s_dist_02,
 s_dist_03,
 s_dist_04,
 s_dist_05, 
s_dist_06,
 s_dist_07,
 s_dist_08,
 s_dist_09,
 s_dist_10
FROM benchmarksql.stock
WHERE s_i_id = ?
 AND s_w_id = ?
FOR UPDATE

UPDATE benchmarksql.stock
SET
 s_quantity = ?,
 s_ytd = s_ytd + ?,
 s_remote_cnt = s_remote_cnt + ? 
WHERE s_i_id = ?
 AND s_w_id = ?

INSERT INTO benchmarksql.order_line
 (ol_o_id, ol_d_id, ol_w_id, ol_number, ol_i_id, ol_supply_w_id, ol_quantity, ol_amount, ol_dist_info)
 VALUES
 (?,?,?,?,?,?,?,?,?)
```

## stockLevelTransaction

```
SELECT
 d_next_o_id
FROM benchmarksql.district
WHERE d_w_id = ?
 AND d_id = ?

SELECT
 COUNT(DISTINCT (s_i_id)) AS stock_count
FROM benchmarksql.order_line, benchmarksql.stock
WHERE ol_w_id = ?
 AND ol_d_id = ?
 AND ol_o_id < ?
 AND ol_o_id >= ? - 20
 AND s_w_id = ?
 AND s_i_id = ol_i_id
 AND s_quantity < ?
```

## paymentTransaction

```
UPDATE benchmarksql.warehouse
SET
 w_ytd = w_ytd + ?  
WHERE w_id = ? 

SELECT
 w_street_1,
 w_street_2,
 w_city,
 w_state,
 w_zip,
 w_name
FROM benchmarksql.warehouse
WHERE w_id = ?

UPDATE benchmarksql.district
SET
 d_ytd = d_ytd + ? 
WHERE d_w_id = ?
 AND d_id = ?

SELECT
 d_street_1,
 d_street_2,
 d_city,
 d_state,
 d_zip,
 d_name
FROM benchmarksql.district
WHERE d_w_id = ?
 AND d_id = ?

SELECT
 count(*) AS namecnt
FROM benchmarksql.customer 
WHERE c_last = ?
 AND c_d_id = ?
 AND c_w_id = ?

SELECT
 c_first,
 c_middle,
 c_id,
 c_street_1,
 c_street_2,
 c_city,
 c_state,
 c_zip,
 c_phone,
 c_credit,
 c_credit_lim,
 c_discount,
 c_balance,
 c_since 
FROM benchmarksql.customer
WHERE c_w_id = ?
 AND c_d_id = ?
 AND c_last = ? 
ORDER BY
 c_w_id,
 c_d_id,
 c_last,
 c_first

SELECT
 c_first,
 c_middle,
 c_last,
 c_street_1,
 c_street_2,
 c_city,
 c_state,
 c_zip,
 c_phone,
 c_credit,
 c_credit_lim,
 c_discount,
 c_balance,
 c_since 
FROM benchmarksql.customer
WHERE c_w_id = ?
 AND c_d_id = ?
 AND c_id = ?

SELECT
 c_data
FROM benchmarksql.customer
WHERE c_w_id = ?
 AND c_d_id = ?
 AND c_id = ?

UPDATE benchmarksql.customer
SET
 c_balance = ?,
 c_data = ? 
WHERE c_w_id = ?
 AND c_d_id = ?
 AND c_id = ?

UPDATE benchmarksql.customer
SET c_balance = ?
WHERE c_w_id = ?
 AND c_d_id = ?
 AND c_id = ?

INSERT INTO benchmarksql.history
(h_c_d_id, h_c_w_id, h_c_id, h_d_id, h_w_id, h_date, h_amount, h_data)
VALUES
(?,?,?,?,?,?,?,?)
```
