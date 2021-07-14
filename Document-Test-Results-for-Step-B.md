Successfully built 690d6da58740
Successfully tagged nusmoney:latest
hong1hiem2@cloudshell:~/nodejs-api$ docker run -d -p 8080:8080 nusmoney
77c7bacdc1564a8b743ac618c28dec46c3ea7dc82c2d5a36b6046c9320040afe
hong1hiem2@cloudshell:~/nodejs-api$ curl -i http://localhost:8080/
curl: (56) Recv failure: Connection reset by peer
hong1hiem2@cloudshell:~/nodejs-api$ curl -i http://localhost:8080/
curl: (56) Recv failure: Connection reset by peer
hong1hiem2@cloudshell:~/nodejs-api$