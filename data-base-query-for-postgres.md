======================**PostgreSQL**===========================================

Create Table
-------------

CREATE TABLE ACCOUNT(
   account_id	BIGSERIAL	NOT NULL,
   account_number  CHAR(50)	NOT NULL,
   current_balance	REAL	NOT NULL,
   CONSTRAINT account_pkey PRIMARY KEY ("account_id")
);

SELECT * FROM ACCOUNT;

DROP TABLE account;


