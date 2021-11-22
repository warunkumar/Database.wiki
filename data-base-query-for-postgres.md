======================**PostgreSQL**=====================================================

Create Table
-------------

CREATE TABLE ACCOUNT(
   account_id	BIGINT	NOT NULL,
   account_number  BIGINT	NOT NULL,
   current_balance	REAL	NOT NULL,
   CONSTRAINT account_pkey PRIMARY KEY ("account_id")
);

SELECT * FROM ACCOUNT;

