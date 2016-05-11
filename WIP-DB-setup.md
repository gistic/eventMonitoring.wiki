```
CREATE USER eventyzeruser WITH PASSWORD 'eventyzerpassword';
/Applications/Postgres.app/Contents/Versions/9.4/bin/createdb eventyzerdb
GRANT ALL PRIVILEGES ON DATABASE "eventyzerdb" TO eventyzeruser;


CREATE TABLE "public"."user" (
    "id" serial,
    "twitterId" text NOT NULL,
    "twitterHandle" text NOT NULL,
    "email" text,
    "deafultConfig" text,
    PRIMARY KEY ("id"),
    UNIQUE ("twitterId"),
    UNIQUE ("twitterHandle"),
    UNIQUE ("email")
);

ALTER TABLE "public"."user" ADD COLUMN "active" boolean NOT NULL DEFAULT ‘FALSE’;

ALTER TABLE "public"."user"
  ADD COLUMN "firstName" text NOT NULL,
  ADD COLUMN "lastName" text;


GRANT ALL PRIVILEGES ON TABLE public.user TO eventyzeruser;
GRANT ALL PRIVILEGES ON SEQUENCE public.user_id_seq TO eventyzeruser;
```