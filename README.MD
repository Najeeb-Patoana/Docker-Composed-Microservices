To build all and run all 4 services , mongo , nodeapp , redis nginx

docker-compose --env-file .env up --build

now check on your localhost or localhost:80

//
docker exec -it my_redis redis-cli ping
//to test the redis service ping message is sent , in reply it give pong 

//
mount binding is enabled means when you change in the code and refresh the localhost , it will show the instant changes because the contAINER AND CODE folder are live/ sync 

//
