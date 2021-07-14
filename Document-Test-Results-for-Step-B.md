### Error: (56) Recv failure: Connection reset bv peer
Successfully built 690d6da58740  
Successfully tagged nusmoney:latest  
~/nodejs-api$ docker run -d -p 8080:8080 nusmoney  
77c7bacdc1564a8b743ac618c28dec46c3ea7dc82c2d5a36b6046c9320040afe  
~/nodejs-api$ curl -i http://localhost:8080/  
curl: (56) Recv failure: Connection reset by peer  
~/nodejs-api$ curl -i http://localhost:8080/  
curl: (56) Recv failure: Connection reset by peer  
~/nodejs-api$ curl -i http://localhost:8080/users/by-user-id/  
curl: (56) Recv failure: Connection reset by peer  

Same error regardless of whether Dockerfile includes or excludes EXPOSE 3306  

### Able to successfully access database server and issue sql commands from command line in Google Cloud Shell Editor.
Google Cloud Shell Editor is not the Docker container instance but at least it shows that there is no underlying database connection server issue.  
~/nodejs-api$ mysql -u root -p -h 34.126.172.116 -P 3306 -D b11_group4  
Enter password:  
mysql> show tables;  
+----------------------+  
| Tables_in_b11_group4 |  
+----------------------+  
| deposit_records      |  
| stock_records        |  
| users                |  
+----------------------+  
3 rows in set (0.00 sec)  