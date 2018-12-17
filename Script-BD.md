-- Database: atmBD

-- DROP DATABASE "atmBD";

CREATE DATABASE "atmBD"
    WITH 
    OWNER = postgres
    ENCODING = 'UTF8'
    LC_COLLATE = 'Spanish_Colombia.1252'
    LC_CTYPE = 'Spanish_Colombia.1252'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;




-- Table: public.bill

-- DROP TABLE public.bill;

CREATE TABLE public.bill
(
    denomination integer NOT NULL,
    amount integer NOT NULL,
    CONSTRAINT bill_pkey PRIMARY KEY (denomination)
)
WITH (
    OIDS = FALSE
)
TABLESPACE pg_default;

ALTER TABLE public.bill
    OWNER to postgres;