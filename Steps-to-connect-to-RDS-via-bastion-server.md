## Access the bastion server via SSH on local  
`$ ssh -i <secretKeyName> ubuntu@<publicIpAdress>`  
## Access RDS via endpoint　　
`$ psql -h <RDS-ENDPOINT> -p <port#> -U <userName> -d <dbName>`  