```
CREATE TABLE transactions (
    id            bigserial,
    payer         varchar(20),
    amount        integer,
    time          integer,
    group_id      bigint,
    PRIMARY KEY (id)
);

--beneficiari
CREATE TABLE payees (
    id               bigserial,
    transaction_id   bigint references transactions(id), -- FK Transactions.Id
    payee            varchar(20),--# User Id
    PRIMARY KEY (id)
);

CREATE TABLE authorizations (
    id               bigserial,
    authorizer       varchar(20), --User Id
    authorized       varchar(20)--User Id
);
```