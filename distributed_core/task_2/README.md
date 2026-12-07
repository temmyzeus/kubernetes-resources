
```shell
kubectl exec -it postgres-db -c postgres-db -n distributed-core -- bash

psql -h localhost -p 5432 -U postgres
\?
\dn -> list schemas
\dt -> list tables

create table users (
  id serial primary key,
  name varchar(100) not null,
  email varchar(100) not null unique
);

insert into public.users (name, email) values 
    ('John Doe', 'john.doe@example.com'),
    ('Uzumaki Naruto', 'naruto.uzumaki@example.com'),
    ('Sung Jin Woo', 'sung.jin.woo@example.com');

select * from public.users;
```

Deployment -> Replicaset -> Pod


postgres-deployment-65b4fd6f9c-mncjm 
|-> postgres-deployment-65b4fd6f9c-mncjm
|-> postgres-deployment-557d49cdbb-ts8hp

1. Deployed postgres on a single replica, wrote some data to a table. After a deployment rollout, all data wa lost. Pod names keep chaningafter each deployment.