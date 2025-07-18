Welcome to the ClientAPI wiki!

# Para o build do docker
docker build -t client-api -f ./docker/Dockerfile .

docker run -d -p 5000:80 --name client-api-container client-api
