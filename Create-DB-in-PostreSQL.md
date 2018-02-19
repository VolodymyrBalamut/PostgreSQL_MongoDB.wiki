# 1) Create DATABASE
## For delete  db:
   DROP DATABASE "MusicHub";
***
## For create db, input your owner, if you have other.


CREATE DATABASE "MusicHub"
  WITH OWNER = postgres
       ENCODING = 'UTF8'
       TABLESPACE = pg_default
       LC_COLLATE = 'en_US.UTF-8'
       LC_CTYPE = 'en_US.UTF-8'
       CONNECTION LIMIT = -1;
# 2) Create table clips

## For delete table clips:
DROP TABLE public.clips; 

***
## For create table clips:
***
CREATE TABLE public.clips
(
  id integer NOT NULL DEFAULT nextval('clips_id_seq'::regclass),
  name character varying(255),
  url character varying(255),
  performer_id integer,
  style_id integer,
  CONSTRAINT clips_pkey PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE public.clips
  OWNER TO postgres;

# 3) Create table styles
## For delete table styles
   DROP TABLE public.styles; 
***
## For create table styles
CREATE TABLE public.styles
(
  id integer NOT NULL DEFAULT nextval('styles_id_seq'::regclass),
  name character varying(255),
  description text,
  CONSTRAINT styles_pkey PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE public.styles
  OWNER TO postgres;

# 4) Create table artists 
## for delete table styles
   DROP TABLE public.artists; 
***
## For create table styles

CREATE TABLE public.artists
(
  id integer NOT NULL,
  name character varying(255),
  country_code integer,
  CONSTRAINT artists_pkey PRIMARY KEY (id)
)
WITH (
  OIDS=FALSE
);
ALTER TABLE public.artists
  OWNER TO postgres;