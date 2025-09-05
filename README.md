pip install requests

docker build -t user_service .
docker run -d -p 8001:8001 user_service

docker build -t product_service .
docker run -d -p 8002:8002 product_service

docker build -t order_service .
docker run -d -p 8003:8003 order_service

docker build -t payment_service .
docker run -d -p 8004:8004 payment_service

docker compose up
